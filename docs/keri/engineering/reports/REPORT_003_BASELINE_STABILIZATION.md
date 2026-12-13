# KERI-816 Engineering Report 003 — Baseline Stabilization

## Result

The isolated SDL2 build and existing regression suite completed successfully with ROM downloads disabled. Acid800 reported no regressions, and a separate diagnostic capture recorded suite totals of 25 passed, 31 failed and 2 skipped. A traced playback run reached the checksum-controlled end-of-recording exit with status 0. Erik's Star Raiders manual acceptance test remains outstanding.

Assignment: [Assignment 003](../assignments/ASSIGNMENT_003_BASELINE_STABILIZATION.md). Previous findings: [Report 002](REPORT_002_BASELINE_VALIDATION.md).

## Repository and build provenance

The branch was `keri-816` and the working tree clean before synchronization. A fast-forward-only pull advanced HEAD from `86ffc908` to `536ff0e349fbf7415874f1e2535f5d1b4dfb461e`. The original source baseline remains `98cc2dc749867c9c7317a0271ba062a6c797f886`. `git diff --name-status 98cc2dc7 HEAD` showed only additions under `docs/keri/` and the root `AGENTS.md`. There were no changes to tracked emulator source or build definitions.

Repository checks and snapshot creation were run from the repository root:

```sh
git branch --show-current
git --no-optional-locks status --porcelain=v1 --untracked-files=all
git pull --ff-only origin keri-816
git rev-parse HEAD
git diff --name-status 98cc2dc7 HEAD
mkdir -p /home/etschopp/keri-builds && mktemp -d /home/etschopp/keri-builds/keri-816-536ff0e3-XXXXXXXX
git archive HEAD | tar -x -C /home/etschopp/keri-builds/keri-816-536ff0e3-LkSUWjll
```

The new unique snapshot and build directory is `/home/etschopp/keri-builds/keri-816-536ff0e3-LkSUWjll`. It contains a fresh archive of the tracked HEAD and no pre-existing objects. Existing workspace build files and configuration were preserved. The path is persistent rather than under `/tmp`, although it is local to this workstation.

## Configuration and compilation

Commands below ran in the snapshot directory. Logs are retained there.

```sh
cd /home/etschopp/keri-builds/keri-816-536ff0e3-LkSUWjll
set -o pipefail; ./autogen.sh 2>&1 | tee autogen.log
set -o pipefail; ./configure --with-video=sdl2 --with-sound=sdl2 --disable-download 2>&1 | tee configure-output.log
set -o pipefail; make -j"$(nproc)" 2>&1 | tee build.log
```

All three commands returned 0. The host used GCC 13.3.0 and SDL2 2.30.0. Configuration reported SDL2 video and sound, cycle-exact mode, event recording, built-in Altirra ROMs and OpenGL enabled. No compiler warnings appeared in `build.log`; the C flags included `-Werror`. Regeneration repeated the known warning:

```text
configure.ac:174: warning: _AC_COMPILER_EXEEXT was called before AC_NO_EXECUTABLES
```

The change from Report 002's configuration is `--disable-download`. Configuration reported `Using download?: no` and `src/config.h` has `HAVE_DOWNLOAD` undefined. The build links without libcurl. The other reported emulator settings remain consistent with Report 002. No dependencies were installed and no system-wide installation was performed.

## ROM download investigation

In [src/atari.c](../../../../src/atari.c), the automatic ROM download path is compiled only with `HAVE_DOWNLOAD`. It runs after initialization when Acid800 is not active and the selected OS version is unavailable or belongs to the built-in ROM range. It is therefore possible to request the built-in Altirra OS and still trigger the automatic download attempt. Report 002 logged a name-resolution failure on that path. The log establishes DNS resolution failed in that execution but does not establish the underlying network cause.

The supported configure option `--disable-download`, defined in [configure.ac](../../../../configure.ac), removes this path from the build. The offline tests below used no network ROM downloads. Explicit `-xl-rev altirra` and `-basic-rev altirra` select the built-in XL OS and BASIC respectively. [src/sysrom.c](../../../../src/sysrom.c) maps these selections to the compiled-in Altirra data and the image loader copies that data into emulated memory. Test commands used `-config /dev/null` to avoid changing the existing user configuration.

## Regression suite and Acid800 totals

```sh
set -o pipefail; make check 2>&1 | tee check.log
```

The command returned 0. Its Acid800 run completed with:

```text
acid800: 24 success, 28 expected failures, 2 skipped, 0 unexpected passes, 0 FAILED, 0 missing
```

The named counts cover 54 collected entries and include the expected skip of the 65C816 tests. They do not represent the suite's internal totals. The existing expectation file was not modified.

To capture the internal totals without changing source or the existing expectations, a second offline run used the emulator's existing baseline-output behavior with a new diagnostic file in the isolated build:

```sh
set -o pipefail; SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ./src/atari800 -config /dev/null -xl-rev altirra -nosound -nobasic -turbo -acid800 acid800-observed.txt test/acid800.atr 2>&1 | tee acid800-totals.log
head -1 acid800-observed.txt
cmp test/acid800.expected acid800-observed.txt
```

The run returned 0, the diagnostic file recorded `TOTALS 25 31 2`, and `cmp` returned 0. The diagnostic output was byte-for-byte identical to the existing expected file, including the named entries. These are expected known failures, not new regressions. The file `acid800-observed.txt` is a diagnostic capture, not a replacement expectation.

## Playback completion evidence

The `make check` playback invocation returned 0 without checksum mismatch messages or ROM download attempts. It selected the built-in Altirra XL OS and BASIC. A separate traced run used the same emulator arguments from the snapshot root:

```sh
set -o pipefail; SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy strace -o playback.trace -e trace=openat,read,close,exit_group ./src/atari800 -config /dev/null -xl -xl-rev altirra -basic -basic-rev altirra -nosound -turbo -playback test/playback.rec 2>&1 | tee playback.log
set -o pipefail; SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy strace -k -o playback-exit.trace -e trace=exit_group ./src/atari800 -config /dev/null -xl -xl-rev altirra -basic -basic-rev altirra -nosound -turbo -playback test/playback.rec 2>&1 | tee playback-exit.log
addr2line -e src/atari800 -f -i 0x60a44
```

Both runs returned 0. `playback.trace` records the recording opening, reads, end of file and `exit_group(0)`. File EOF at the system-call layer can reflect buffered input, so it does not alone establish emulated playback completion. The second trace records the exit stack inside `INPUT_Frame`; resolving the call-site address identifies `update_adler32_of_screen` at [src/input.c:912](../../../../src/input.c#L912). This is the code path reached when playback is active and the gzip stream is at EOF. It exits with 1 if any accumulated screen Adler-32 comparisons failed and 0 otherwise. No mismatch message appeared. Together with the explicit ROM options and compiled-in ROM mappings, this supports normal completion using the intended built-in ROM selections and no detected screen checksum errors. It does not establish that all possible behavior or cartridge compatibility is correct.

Both dummy-video regression runs printed the known OpenGL dynamic-loading warning and resolution fallback. SDL continued with its software path. No graphical application was launched.

## Manual Star Raiders acceptance preparation

The executable is `/home/etschopp/keri-builds/keri-816-536ff0e3-LkSUWjll/src/atari800`. From a graphical desktop session, an example using Erik's own legally obtained cartridge image is:

```sh
/home/etschopp/keri-builds/keri-816-536ff0e3-LkSUWjll/src/atari800 -config /dev/null -no-autosave-config -xl -xl-rev altirra -cart /path/to/your/StarRaiders.car
```

Replace the example path with the local image. A raw image may require selecting a cartridge type when prompted. The Altirra OS is a replacement ROM, so a game-specific issue may require reviewing machine and OS selection. The [usage documentation](../../../../DOC/USAGE) describes cartridge and ROM options. No cartridge image was supplied or published, and only Erik can confirm the manual acceptance result.

## Final status and outstanding items

Before this report was written, `git --no-optional-locks status --short --branch --untracked-files=all` showed a clean `keri-816` branch up to date with the locally recorded remote. The expected pending change is this untracked report:

```text
?? docs/keri/engineering/reports/REPORT_003_BASELINE_STABILIZATION.md
```

The Autoconf warning, headless OpenGL fallback, known Acid800 failures, and manual Star Raiders acceptance remain open. The previous DNS failure's underlying cause remains undetermined; disabling the optional download feature avoids that path. The persistent logs and traces remain on the workstation and may contain local paths. No tracked source, build definitions or test expectations were changed. No commit or push was made.
