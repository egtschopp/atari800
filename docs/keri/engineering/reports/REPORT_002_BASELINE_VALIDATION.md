# KERI-816 Engineering Report 002 — Baseline Validation

## Scope and repository state

Assignment: [Engineering Assignment 002](../assignments/ASSIGNMENT_002_BASELINE_VALIDATION.md). Source baseline: `98cc2dc749867c9c7317a0271ba062a6c797f886`. Validated HEAD: `efd57f8e10bb9fa95921e50012be0812c63883d1` on `keri-816`.

The working tree was clean before pulling. `git pull --ff-only origin keri-816` advanced the branch from `bb6da244` to `efd57f8e`. `git diff --name-status 98cc2dc7 HEAD` showed only three additions under `docs/keri`, consisting of the README, Report 001 and Assignment 002. No tracked emulator source or build definitions differed from the source baseline.

Commands used for these checks:

```sh
git --no-optional-locks status --short --branch --untracked-files=all
git branch --show-current
git pull --ff-only origin keri-816
git log --oneline 98cc2dc7..HEAD
git diff --name-status 98cc2dc7 HEAD
git rev-parse HEAD
```

## Build preparation and configuration

The existing `configure`, `Makefile.in` and `src/Makefile.in` were older than `configure.ac` and `src/Makefile.am`, and are generated rather than tracked files. The existing workspace also contained objects from an earlier build. Fresh generation was therefore appropriate. To avoid stale files and preserve unrelated workspace artifacts, the build used a fresh `git archive HEAD` snapshot at `/tmp/keri-816-baseline-MGMXX8IV`. This snapshot contains the tracked files at the validated HEAD and starts without generated build files or compiled objects. The executable and logs are temporary and may be removed by the operating system.

The host is Pop!_OS 24.04 LTS with GCC 13.3.0 and SDL2 2.30.0. No dependencies were installed. Exact preparation and build commands were:

```sh
mktemp -d /tmp/keri-816-baseline-XXXXXXXX
# The command returned /tmp/keri-816-baseline-MGMXX8IV.
git archive HEAD | tar -x -C /tmp/keri-816-baseline-MGMXX8IV
cd /tmp/keri-816-baseline-MGMXX8IV
./autogen.sh
./configure --with-video=sdl2 --with-sound=sdl2
set -o pipefail; make -j"$(nproc)" 2>&1 | tee /tmp/keri-816-baseline-MGMXX8IV-build.log
set -o pipefail; make check 2>&1 | tee /tmp/keri-816-baseline-MGMXX8IV-check.log
```

`./autogen.sh` succeeded with this Autoconf warning:

```text
configure.ac:174: warning: _AC_COMPILER_EXEEXT was called before AC_NO_EXECUTABLES
```

Configuration succeeded and reported SDL2 for both video and sound, cycle-exact mode enabled and the built-in Altirra BIOS enabled. The configuration enabled OpenGL and automatic ROM download. Optional LAME and readline support were not found or enabled. Compilation succeeded with exit status 0. The compiler emitted no warnings in the captured build log. The selected C flags included `-Werror`.

## Regression results

`make check` returned exit status 0. Its Acid800 invocation completed and printed:

```text
acid800: 24 success, 28 expected failures, 2 skipped, 0 unexpected passes, 0 FAILED, 0 missing
```

The recorded `TOTALS` in `test/acid800.expected` are 25 passed, 31 failed and 2 skipped. Those are the suite's own totals, while the printed 24/28/2 counts are individually recognized test entries. They are different measures and should not be compared as if they were the same count. The checker reads the suite totals and compares them to the stored totals when available. It printed no total-change warning and reported no unexpected failures or missing expected entries. The run did not separately print the actual suite totals, so their individual values cannot be independently confirmed from this log. The expected 65C816 test was skipped. Expectations were not changed.

The second check ran the recorded input playback. `make check` returned zero and no `adler32 does not match` messages appeared. In `src/input.c`, completion of playback exits with zero when no frame checksum errors were recorded. However, this invocation also printed:

```text
Downloading ROMs to /dev/rom ...
Download failed: Couldn't resolve host name
Downloading ROMs failed
```

The source shows this download attempt is nonfatal. It occurs during initialization when the selected OS is a built-in ROM, including the Altirra selection used by the playback command. The playback command returned successfully despite the message. The failed network request remains an unresolved environmental issue and the playback result should be read with that qualification. No corrective changes or retry were attempted after this unexpected failure.

Both headless invocations reported that SDL's dummy video driver could not dynamically open OpenGL and fell back to a 1024x768 available resolution while using a 336x240 windowed video mode. The tests continued and returned zero.

## Executable and manual acceptance

The locally compiled executable is:

```text
/tmp/keri-816-baseline-MGMXX8IV/src/atari800
```

Launch it from a graphical session with:

```sh
/tmp/keri-816-baseline-MGMXX8IV/src/atari800
```

Erik's manual acceptance test, booting and playing the original Atari Star Raiders cartridge, has not been performed or confirmed.

## Final repository status and outstanding issues

Before writing this report, `git --no-optional-locks status --short --branch --untracked-files=all` showed a clean `keri-816` branch up to date with the locally recorded `origin/keri-816`. The expected documentation change is this untracked report:

```text
?? docs/keri/engineering/reports/REPORT_002_BASELINE_VALIDATION.md
```

No emulator source, build definitions or test expectations were changed. No system-wide installation, commit or push was performed. The nonfatal ROM download failure, the headless OpenGL fallback, and the manual Star Raiders acceptance test remain for review. The temporary build and logs are outside the repository.
