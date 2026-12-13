# KERI-816 — Initial Repository Investigation

**Baseline:** Atari800 `98cc2dc7`  
**Development branch:** `keri-816`  
**Investigation mode:** Read-only

## 1. Git repository verification

| Property | Verified result |
|---|---|
| Current branch | `keri-816` |
| Tracking branch | `origin/keri-816` |
| HEAD | `98cc2dc749867c9c7317a0271ba062a6c797f886` |
| Baseline match | **Exact match** |
| Working tree | **Clean** |
| Staged changes | None |
| Untracked files | None reported |
| Local synchronization | Up to date with locally recorded upstream |

The baseline commit message is:

> -record-video and -record-audio: record from the command line

The repository is in the expected starting state for KERI-816 development. Remote synchronization was assessed using local Git metadata without fetching.

## 2. Build system and recommended procedure

### Build system

Atari800 uses **GNU Autotools** with GNU Make.

| File | Purpose |
|---|---|
| [autogen.sh](../../../../autogen.sh) | Generates the Autotools build infrastructure |
| [configure.ac](../../../../configure.ac) | Defines configuration options and dependency detection |
| [Makefile.am](../../../../Makefile.am) | Top-level build definitions |
| [src/Makefile.am](../../../../src/Makefile.am) | Emulator sources, compilation rules and automated tests |
| [DOC/INSTALL](../../../../DOC/INSTALL) | Installation and compilation instructions |
| [.github/workflows/build.yml](../../../../.github/workflows/build.yml) | Continuous integration build procedure |

Generated configuration files, Makefiles and compiled object files already exist in this workspace. These are consistent with an earlier build and are excluded from normal Git status.

### Local development environment

The following were verified through read-only inspection.

| Component | Installed version |
|---|---|
| Operating system | Pop!_OS 24.04 LTS |
| build-essential | 12.10ubuntu1 |
| Autoconf | 2.71 |
| Automake | 1.16.5 |
| SDL2 development libraries | 2.30.0 |
| pkg-config | 1.8.1 |

The repository requires SDL2 **2.26.0 or newer**, according to [configure.ac:302](../../../../configure.ac#L302). The installed SDL2 version satisfies that requirement.

The existing generated `src/config.h` also has SDL2 enabled.

### Recommended future build procedure

**These commands are recommendations only. None were executed.**

For a fresh development environment, the following packages provide a suitable starting point, including optional features used by the Linux CI build.

```bash
sudo apt install build-essential autoconf automake libtool pkg-config \
    libsdl2-dev zlib1g-dev libreadline-dev libgl1-mesa-dev \
    libpng-dev libcurl4-openssl-dev libmp3lame-dev
```

From the repository root, bootstrap a fresh checkout with:

```bash
./autogen.sh
```

Then configure and compile:

```bash
./configure --with-video=sdl2 --with-sound=sdl2
make -j"$(nproc)"
```

Run the resulting emulator locally with:

```bash
./src/atari800
```

Run the regression tests with:

```bash
make check
```

For closer alignment with the repository's Linux CI configuration, use:

```bash
./configure --with-opengl --with-readline --with-mp3=lame \
    --with-video=sdl2 --with-sound=sdl2
```

I recommend explicitly selecting SDL2 for both video and audio throughout early KERI-816 development. This will keep the host environment consistent while we evaluate changes to the emulated hardware.

There is no need for a system-wide `make install` during development.

## 3. Source code architecture

The principal emulation components are concentrated in `src/`.

### Component inventory

| Component | Primary implementation | Header | Responsibilities |
|---|---|---|---|
| 6502 CPU | [cpu.c](../../../../src/cpu.c) | [cpu.h](../../../../src/cpu.h) | Instruction execution, registers, addressing modes, interrupts and cycle accounting |
| Memory | [memory.c](../../../../src/memory.c) | [memory.h](../../../../src/memory.h) | RAM, ROM, memory-mapped I/O, banking and memory expansion |
| ANTIC | [antic.c](../../../../src/antic.c) | [antic.h](../../../../src/antic.h) | Display lists, DMA, scanline timing, video generation and NMIs |
| GTIA | [gtia.c](../../../../src/gtia.c) | [gtia.h](../../../../src/gtia.h) | Player/missile graphics, colors, priorities, collisions and console inputs |
| POKEY | [pokey.c](../../../../src/pokey.c) | [pokey.h](../../../../src/pokey.h) | Audio registers, timers, keyboard, serial communication and IRQs |
| PIA | [pia.c](../../../../src/pia.c) | [pia.h](../../../../src/pia.h) | Peripheral ports, joystick interfaces, memory banking and SIO control |
| SIO | [sio.c](../../../../src/sio.c) | [sio.h](../../../../src/sio.h) | Serial peripheral communication, disk images and command processing |
| Cartridges | [cartridge.c](../../../../src/cartridge.c) | [cartridge.h](../../../../src/cartridge.h) | Cartridge loading, mapping, bank switching and reset |
| Machine initialization | [atari.c](../../../../src/atari.c) | [atari.h](../../../../src/atari.h) | Machine selection, subsystem initialization, reset and frame coordination |

### Important supporting files

| File | Responsibility |
|---|---|
| [src/sdl/main.c](../../../../src/sdl/main.c) | SDL application entry point and main emulation loop |
| [src/sysrom.c](../../../../src/sysrom.c) | Operating system and BASIC ROM management |
| [src/cartridge_info.c](../../../../src/cartridge_info.c) | Cartridge type definitions and metadata |
| [src/pokeysnd.c](../../../../src/pokeysnd.c) | POKEY sound synthesis |
| [src/mzpokeysnd.c](../../../../src/mzpokeysnd.c) | Alternative POKEY sound synthesis |
| [src/input.c](../../../../src/input.c) | Host input translation |
| [src/screen.c](../../../../src/screen.c) | Emulated display buffer management |
| [src/devices.c](../../../../src/devices.c) | Emulated devices and operating system integration |
| [src/esc.c](../../../../src/esc.c) | Emulator escape instructions and OS patches |
| [src/pbi.c](../../../../src/pbi.c) | Parallel Bus Interface expansion support |
| [src/statesav.c](../../../../src/statesav.c) | Emulator state serialization |
| [src/monitor.c](../../../../src/monitor.c) | Built-in machine-language monitor and debugging facilities |

The existing organization provides reasonably distinct hardware modules, although several modules share global state and timing information.

## 4. How the components interact

### 4.1 Overall architecture

The following is a simplified representation of the existing emulator.

```text
                     SDL Host Platform
                     src/sdl/main.c
                            |
                            v
                     Machine Control
                        atari.c
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
        Input             ANTIC           Devices
       input.c           antic.c          devices.c
                            |
                  Scanline scheduling
                            |
             +--------------+--------------+
             |              |              |
             v              v              v
          6502 CPU         GTIA           POKEY
           cpu.c           gtia.c         pokey.c
             |                              |
             v                              v
       Memory subsystem                    SIO
      memory.c / memory.h                  sio.c
             |                              ^
       +-----+------+                       |
       |     |      |                       |
       v     v      v                       |
      RAM   ROM  Cartridges                PIA
                                         pia.c
```

The most important architectural observation is that **ANTIC plays a central role in scheduling CPU execution**. CPU execution, video timing and memory access are closely coupled.

### 4.2 Machine initialization

Key entry points include:

| Function | Location |
|---|---|
| `main()` | [src/sdl/main.c](../../../../src/sdl/main.c) |
| `Atari800_Initialise()` | [src/atari.c:397](../../../../src/atari.c#L397) |
| `Atari800_InitialiseMachine()` | [src/atari.c:353](../../../../src/atari.c#L353) |
| `MEMORY_InitialiseMachine()` | [src/memory.c:197](../../../../src/memory.c#L197) |
| `Atari800_Coldstart()` | [src/atari.c:265](../../../../src/atari.c#L265) |

The startup sequence is approximately:

```text
main()
  └── Atari800_Initialise()
        ├── Read configuration and command-line options
        ├── Initialize ROM and peripheral support
        ├── Initialize SDL platform services
        ├── Initialize ANTIC, GTIA, PIA and POKEY
        └── Atari800_InitialiseMachine()
              ├── Clear emulator escape handlers
              ├── Load machine ROMs
              ├── Configure machine-specific settings
              ├── MEMORY_InitialiseMachine()
              │     ├── Establish memory mappings
              │     └── Atari800_Coldstart()
              └── Update operating system patches
```

Cold-start ordering is significant.

```text
PBI_Reset()
PIA_Reset()
ANTIC_Reset()
CPU_Reset()
CARTRIDGE_ColdStart()
```

The source explicitly documents that PIA reset must precede CPU reset so the CPU reads its reset vector from the operating system ROM.

This dependency will be important when defining KERI-816 reset behavior.

### 4.3 Main emulation loop

The SDL frontend repeatedly calls `Atari800_Frame()` and presents completed display frames.

See [src/sdl/main.c:227](../../../../src/sdl/main.c#L227) and [src/atari.c:1445](../../../../src/atari.c#L1445).

A simplified frame consists of:

```text
Atari800_Frame()
  ├── Process emulator controls
  ├── Devices_Frame()
  ├── INPUT_Frame()
  ├── GTIA_Frame()
  ├── ANTIC_Frame()
  │     └── Process individual scanlines
  │           ├── Advance POKEY timing
  │           ├── Perform ANTIC DMA
  │           ├── Execute CPU instructions
  │           ├── Generate applicable interrupts
  │           └── Render graphics with GTIA
  ├── POKEY_Frame()
  ├── Process recording and test facilities
  └── Synchronize emulation timing
```

Display presentation occurs through the platform layer when required.

### 4.4 CPU and ANTIC timing

The primary CPU execution interface is:

```c
void CPU_GO(int limit);
```

See [src/cpu.h:49](../../../../src/cpu.h#L49).

ANTIC repeatedly calls this function during scanline processing in [src/antic.c:2850](../../../../src/antic.c#L2850).

ANTIC determines execution opportunities according to factors including:

- Horizontal scanline position.
- Display-list processing.
- Video DMA requirements.
- Display-list interrupts.
- Vertical blank interrupts.
- WSYNC behavior.
- Available CPU cycles.

The CPU executes instructions until it reaches the applicable timing limit.

ANTIC also invokes `CPU_NMI()` for enabled non-maskable interrupts, while POKEY can generate maskable IRQs.

**KERI-816 implication:** Any future CPU replacement must preserve the relationship between processor execution time and Atari peripheral timing. This becomes particularly important if the 65C816 operates at a higher clock frequency.

### 4.5 Memory management and hardware registers

The memory subsystem is one of the most significant areas for KERI-816.

The existing implementation declares:

```c
extern UBYTE MEMORY_mem[65536 + 2];
```

See [src/memory.h:38](../../../../src/memory.h#L38).

This represents the conventional 64 KiB CPU-visible address space with two additional implementation bytes.

The emulator supports extended physical memory through banking mechanisms.

Two broad categories of memory access exist.

| Interface | Behavior |
|---|---|
| `MEMORY_GetByte()` | Reads memory with hardware dispatch where applicable |
| `MEMORY_PutByte()` | Writes memory with RAM, ROM and hardware handling |
| `MEMORY_dGetByte()` | Direct access to the underlying memory array |
| `MEMORY_dPutByte()` | Direct write to the underlying memory array |

The distinction is important because the CPU uses direct access in several performance-sensitive paths, including instruction fetching.

See [src/cpu.c:159](../../../../src/cpu.c#L159).

#### Conventional Atari computer hardware map

The following summarizes the standard computer I/O pages represented in [src/memory.c:303](../../../../src/memory.c#L303).

| Address range | Device |
|---|---|
| `$D000–$D0FF` | GTIA |
| `$D100–$D1FF` | PBI and expansion hardware |
| `$D200–$D2FF` | POKEY |
| `$D300–$D3FF` | PIA |
| `$D400–$D4FF` | ANTIC |
| `$D500–$D5FF` | Cartridge control and bank switching |

Specific machine configurations and expansion devices can alter the mapping.

For example, a CPU write to `$D400` can be dispatched to `ANTIC_PutByte()`, allowing the emulated processor to configure the video hardware.

### 4.6 ANTIC and GTIA

ANTIC and GTIA cooperate to generate the visible display.

**ANTIC** handles:

- Display-list interpretation.
- Screen memory fetching.
- Character and graphics mode processing.
- DMA scheduling.
- Scanline progression.
- Display-related interrupt timing.

**GTIA** handles:

- Player/missile graphics.
- Color registers.
- Graphics priorities.
- Collision detection.
- GTIA-specific display modes.
- Console switch state.

The boundary between these components is particularly relevant if KERI-816 eventually supports enhanced graphics or additional video memory.

### 4.7 POKEY, PIA and SIO

These three modules cooperate to implement serial peripheral communication.

```text
             6502 CPU
                |
        Memory-mapped I/O
                |
         +------+------+
         |             |
         v             v
       POKEY          PIA
         |             |
     Serial data   Command control
         |             |
         +------+------+
                |
                v
               SIO
                |
        Emulated peripherals
                |
          Disk image files
```

POKEY provides serial data transfer and interrupt timing. PIA controls the SIO command signal.

Relevant calls include:

- `SIO_PutByte()` from POKEY.
- `SIO_GetByte()` from POKEY.
- `SIO_SwitchCommandFrame()` from PIA.

See [src/pokey.c](../../../../src/pokey.c), [src/pia.c:115](../../../../src/pia.c#L115) and [src/sio.c](../../../../src/sio.c).

There is also an accelerated operating system patch mechanism. The escape subsystem installs `SIO_Handler()` at the Atari OS SIO vector `$E459` when the applicable patch is enabled.

See [src/esc.c:250](../../../../src/esc.c#L250).

Consequently, future CPU compatibility testing should cover both ordinary serial emulation and accelerated OS-level SIO.

### 4.8 PIA and memory banking

On XL/XE machines, PIA PORTB participates in memory configuration.

PIA writes invoke:

```c
MEMORY_HandlePORTB(...)
```

See [src/pia.c:368](../../../../src/pia.c#L368) and [src/memory.c:731](../../../../src/memory.c#L731).

This mechanism controls machine-dependent features such as:

- Operating system ROM visibility.
- BASIC ROM visibility.
- Self-test ROM mapping.
- Extended memory banking.
- CPU and ANTIC access to extended memory.

It is an existing precedent for hardware-controlled memory mapping that deserves further study before defining KERI-816's memory architecture.

### 4.9 Cartridge handling

The cartridge subsystem handles cartridge image loading, cartridge type identification, memory windows and bank-selection behavior.

Typical cartridge windows include:

| Address range | Typical use |
|---|---|
| `$8000–$9FFF` | Lower cartridge window |
| `$A000–$BFFF` | Upper cartridge window |
| `$D500–$D5FF` | Cartridge control registers |

Exact behavior depends on the cartridge hardware being emulated.

The cartridge subsystem also restores power-up mapping during a machine cold start.

## 5. Existing automated tests

The repository contains an existing automated regression framework accessible through `make check`.

The relevant rules are defined in [src/Makefile.am:329](../../../../src/Makefile.am#L329).

### 5.1 Acid800 hardware regression suite

| File | Purpose |
|---|---|
| [test/acid800.atr](../../../../test/acid800.atr) | Bootable hardware test disk |
| [test/acid800.expected](../../../../test/acid800.expected) | Recorded expected results |
| [test/README.html](../../../../test/README.html) | Test documentation |
| [src/acidtest.c](../../../../src/acidtest.c) | Automated result collection and comparison |
| [src/acidtest.h](../../../../src/acidtest.h) | Test interface |

The test suite runs headlessly using SDL dummy video and audio drivers, the Altirra replacement operating system and turbo mode.

The existing expected-results file records these suite totals:

| Result | Recorded total |
|---|---:|
| Passed | 25 |
| Failed | 31 |
| Skipped | 2 |
| **Total** | **58** |

These are stored baseline values. I did not execute the tests.

The regression mechanism accommodates known failures. Changes that introduce regressions or missing results can fail the automated check.

The baseline should therefore be preserved during initial development.

### 5.2 Existing 65C816 test coverage

**An especially useful finding for KERI-816 is that Acid800 already contains 65C816-specific tests.**

The existing baseline includes:

```text
SKIP    CPU: 65C816 tests
```

The test documentation describes coverage of:

- Basic 65C816 functionality.
- Program Bank Register selection.
- Data Bank Register selection.
- Bank-zero addressing.
- Stack behavior in emulation mode.
- Address wrapping across bank boundaries.
- 24-bit addressing.
- Access to memory in bank `$01`.

See [test/README.html:223](../../../../test/README.html#L223).

These tests are automatically skipped when a compatible CPU is not detected. Some require accessible extended memory.

The documentation also warns that installing a 65C816 can affect existing timing-sensitive tests.

This gives KERI-816 a useful starting point for processor and memory validation, although additional dedicated tests will be needed.

### 5.3 Input playback regression test

The second automated check uses [test/playback.rec](../../../../test/playback.rec).

It:

- Starts an XL configuration.
- Uses Altirra OS and BASIC.
- Replays recorded joystick input.
- Checks rendered screen output against the recording.

The test exits with an error if the expected screen output differs during playback.

### 5.4 Library test program

An additional test program exists at [src/libatari800/libatari800_test.c](../../../../src/libatari800/libatari800_test.c).

It is associated with the `libatari800` library build and is separate from the standard SDL `make check` regression sequence.

### 5.5 Continuous integration

The Linux AMD64 GitHub Actions workflow builds the emulator with SDL2 and runs `make check`.

See [.github/workflows/build.yml:18–37](../../../../.github/workflows/build.yml#L18-L37).

I did not identify a comprehensive standalone unit-test framework for individual CPU instructions, memory transactions or hardware registers. Existing automated coverage is primarily integration-oriented.

## 6. Preliminary architectural observations for KERI-816

Assuming KERI-816 is intended to introduce a 65C816-compatible processor, the following areas deserve priority during architectural review.

| Area | Existing implementation | KERI-816 consideration |
|---|---|---|
| CPU registers | 6502 register model | Native and emulation modes, variable register widths |
| Program counter | 16-bit `CPU_regPC` | Program bank and 24-bit instruction addresses |
| Memory | 64 KiB visible memory array | Expanded address space and bank-aware access |
| Instruction fetching | Direct memory access | Bank-aware instruction fetching |
| Stack | 6502 page-one behavior | Native-mode stack and emulation-mode compatibility |
| Interrupts | Existing 6502 vectors and state | Native-mode vectors and additional processor state |
| Timing | ANTIC-controlled execution limits | CPU clock ratios and DMA synchronization |
| Video DMA | Existing Atari memory mappings | Define ANTIC visibility into extended memory |
| OS patches | 6502 escape mechanisms | Compatibility with expanded instruction decoding |
| Save states | Existing machine and register serialization | Additional CPU and memory state |
| Monitor | Existing processor debugging facilities | 24-bit addresses and 65C816 disassembly |
| Regression tests | Acid800 and playback | Separate legacy and KERI-816 expectations |

### Highest-risk integration areas

#### 1. CPU and memory coupling

The existing CPU implementation assumes a 16-bit environment in multiple places. Changing the program counter width alone would leave instruction fetching, addressing modes, stack operations and direct memory accesses unresolved.

#### 2. ANTIC timing

A faster processor would require an explicit relationship between CPU cycles, ANTIC cycles and peripheral timing.

Maintaining legacy Atari timing compatibility should be an early design objective.

#### 3. CPU-visible versus ANTIC-visible memory

A 65C816 can address substantially more memory than the existing Atari CPU environment.

The architecture will need to specify which memory ANTIC can access, how existing XL/XE banking behaves, and how bank-zero hardware registers are decoded.

#### 4. Backward compatibility

I recommend preserving the existing 6502 implementation as a reference configuration during experimental development.

This would allow the project to compare legacy behavior against the recorded baseline while introducing the KERI-816 machine configuration independently.

## 7. Uncertainties requiring architectural review

The following decisions remain open. I have made no implementation assumptions about their final answers.

- **Processor model:** Exact 65C816 implementation and compatibility requirements.
- **Clock speed:** Original Atari timing, accelerated operation or selectable speeds.
- **Memory capacity:** Initial installed RAM and maximum supported physical address space.
- **Bank zero:** Degree of compatibility with the existing XL/XE memory map.
- **ANTIC DMA:** Whether ANTIC remains limited to conventional Atari memory.
- **Firmware:** Existing Atari OS, modified Atari OS or a new KERI operating system.
- **Machine identity:** Separate emulated machine type or configurable extension of an existing machine.
- **Test strategy:** Which existing timing and undocumented-instruction tests remain applicable.

The actual build success and runtime regression results also remain unverified because this assignment explicitly excludes compilation and execution.

## 8. Recommended next investigation

Before writing implementation code, I recommend a second read-only investigation focused on the **CPU–memory–ANTIC relationship**, producing:

1. An inventory of 16-bit address assumptions.
2. A map of CPU execution and interrupt entry points.
3. An inventory of direct memory accesses.
4. A description of ANTIC DMA and CPU cycle synchronization.
5. A proposed interface for selectable 6502 and 65C816 execution.
6. A preliminary KERI-816 memory map and compatibility specification.

That investigation would establish the information needed to make an informed processor integration decision.

---

**Investigation complete.** The repository remains clean on `keri-816` at baseline `98cc2dc7`.

No files were modified, dependencies installed, builds performed, tests executed or commits created.
