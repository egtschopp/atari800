# KERI-816 Engineering Report 004 — CPU, Memory and ANTIC

## Status and scope

This report completes the source investigation requested by [Assignment 004](../assignments/ASSIGNMENT_004_CPU_MEMORY_ANTIC.md). The examined branch was `keri-816` at `a6558de089933fde6e6b84d28a827af004a61506`, with original source baseline `98cc2dc749867c9c7317a0271ba062a6c797f886`. The working tree was clean before the fast-forward-only synchronization, which reported that the branch was already up to date. Earlier documentation-only changes are recorded in [Report 003](REPORT_003_BASELINE_STABILIZATION.md).

Findings below describe the emulator implementation at that revision. Source comments are evidence of implementation intent, not independent proof of physical Atari behavior. Interface candidates and validation suggestions are proposals for architectural review. No 65C816 integration design, memory map, clock ratio or arbitration policy is selected here. The 6502 reference core remains the comparison target.

Historical Atari hardware manuals, the Altirra hardware reference and W65C816 documentation were not identified in the repository's `DOC/` and KERI documentation examined for this assignment. No independent hardware claims are asserted on that basis. Specific research questions for Sam appear near the end of this report.

## 1. Initialization and execution

The SDL entry point and core flow can be summarized as follows. Optional configurations and error paths are omitted.

```text
src/sdl/main.c main
  -> Atari800_Initialise
       -> initialize ROM, devices, platform, ANTIC, GTIA, PIA, POKEY
       -> Atari800_InitialiseMachine
            -> ESC_ClearAll; load_roms
            -> MEMORY_InitialiseMachine
                 -> initialize RAM, ROM, hardware mappings and banking
                 -> Atari800_Coldstart
                      -> PBI_Reset; PIA_Reset; ANTIC_Reset; CPU_Reset
                      -> CARTRIDGE_ColdStart; coldstart flag
            -> Devices_UpdatePatches
  -> loop: Atari800_Frame -> platform display when requested
       -> Devices_Frame; INPUT_Frame; GTIA_Frame
       -> ANTIC_Frame -> scanline work and CPU_GO intervals
       -> POKEY_Frame; ACIDTEST_Frame when enabled; other frame services
```

See [src/sdl/main.c:184](../../../../src/sdl/main.c#L184), [src/atari.c:353](../../../../src/atari.c#L353), [src/memory.c:197](../../../../src/memory.c#L197), [src/memory.c:337](../../../../src/memory.c#L337) and [src/atari.c:1445](../../../../src/atari.c#L1445). Frame-skipping and build options select other paths, including `ANTIC_Frame` with a drawing/collision argument; presentation is not identical to emulation progress.

Cold reset calls `PIA_Reset` before `CPU_Reset`; the source explicitly associates that order with visibility of the OS reset vector. The CPU reset clears its IRQ state, initializes P and S, and reads `$FFFC` from direct memory. The code comments say GTIA and POKEY have no reset pin; that is recorded here as emulator source context, not independently verified hardware history. See [src/atari.c:265](../../../../src/atari.c#L265) and [src/cpu.c:2490](../../../../src/cpu.c#L2490).

Warm reset differs by machine. The 400/800 path sets ANTIC status and calls `CPU_NMI`, with an Axlon bank action when applicable. The other path resets PBI, PIA, ANTIC and CPU. Cold reset additionally cold-starts the cartridge. See [src/atari.c:236](../../../../src/atari.c#L236). New core integration must preserve the selected machine's reset ordering and distinguish the two reset paths.

## 2. Timing, DMA and interrupts

### Emulated scheduling

```text
ANTIC_Frame
  -> per scanline: POKEY_Scanline, PMG DMA, display-list work
  -> choose mode/width/scroll-dependent cycle map when applicable
  -> CPU_GO at display-list interrupt and line boundaries
       -> execute whole instructions while ANTIC_xpos < limit
       -> device register accesses can update timing or halt state
  -> GTIA scanline/render work and end-of-line accounting
  -> vertical blank: set NMIST, optionally CPU_NMI, finish frame
```

In [src/antic.h:39](../../../../src/antic.h#L39), `ANTIC_xpos` is the current scanline clock position, `ANTIC_xpos_limit` the current CPU execution limit, and `ANTIC_screenline_cpu_clock` the main clock at the start of a line. The source defines 114 clock cycles per scanline, a WSYNC resume position of 106 and NMI status/NMI positions of 6 and 12. These are emulator constants. The normal core increments timing by instruction costs, and execution can pass a limit at an instruction boundary. Position can also extend into the next line.

With `NEW_CYCLE_EXACT`, active drawing uses [src/cycle_map.c:29](../../../../src/cycle_map.c#L29) tables translating between CPU-available cycle positions and ANTIC scanline positions. The map accounts for modeled stolen slots including refresh and playfield/font/index fetches. [src/antic.c:2968](../../../../src/antic.c#L2968) chooses a map according to mode, width, scrolling and load state. [src/antic.c:432](../../../../src/antic.c#L432) converts at line end. [src/cpu.c:871](../../../../src/cpu.c#L871) converts CPU position for a pending POKEY IRQ comparison. Outside applicable active drawing and in the non-cycle-exact path, the code uses direct position accounting and explicit cycle additions.

This is an emulator scheduling and timing model, with instruction-level execution and specialized adjustments. It does not itself demonstrate a physical per-bus-cycle arbitration model. It should not be assumed to cover every CPU read, write, refresh and DMA interaction precisely. [src/antic.c:2793](../../../../src/antic.c#L2793) identifies a playfield fetch approximation, and [src/antic.c:3187](../../../../src/antic.c#L3187) marks cycle-exact overscreen work as a TODO. `draw_display` and compilation branches affect paths and must be included in any equivalence study.

### WSYNC and interrupt entry

An ANTIC register write reaches [src/antic.c:4039](../../../../src/antic.c#L4039). Depending on current position, limit and stolen-cycle state, it advances `ANTIC_xpos` to the release position or sets `ANTIC_wsync_halt` and forces the current `CPU_GO` slice to end. At the next [CPU_GO entry](../../../../src/cpu.c#L574), the halt persists until the supplied limit reaches the appropriate release point. In cycle-exact drawing, mapped cycles and `ANTIC_delayed_wsync` alter the result. A scheduler adapter must preserve these observable interactions, including writes close to boundaries and instructions that cross a slice.

ANTIC sets NMIST and calls `CPU_NMI()` for enabled display-list and vertical-blank events at its scheduled positions ([DLI](../../../../src/antic.c#L3011), [VBLANK](../../../../src/antic.c#L3188)). `CPU_NMI` pushes the current PC and status on page one, sets I, reads `$FFFA` directly and adds seven emulated cycles. Pending maskable IRQs use `CPU_IRQ`, check I and the current execution limit, push state, read `$FFFE` and add seven cycles ([src/cpu.c:374](../../../../src/cpu.c#L374)). POKEY advances at scanline boundaries and can signal IRQ; the cycle-exact CPU path additionally considers a pending timer IRQ position ([src/pokey.c:543](../../../../src/pokey.c#L543), [src/cpu.c:871](../../../../src/cpu.c#L871)). BRK shares the IRQ vector in the current core. Interrupt line level, sampling, delayed NMI and state exposure are coupling points, not interchangeable generic callbacks without timing semantics.

## 3. CPU state and 16-bit assumptions

The public CPU interface exposes `CPU_GO(int limit)`, reset, NMI, an IRQ flag, 16-bit `CPU_regPC` and 8-bit A, X, Y, P and S ([src/cpu.h:45](../../../../src/cpu.h#L45)). The interpreter copies several registers into local variables and uses separate local flag representations, synchronizing them around escapes and other boundaries ([src/cpu.c:198](../../../../src/cpu.c#L198)). External consumers therefore cannot safely assume every public register is current at arbitrary points during execution.

| Area | Verified implementation and implication |
|---|---|
| Fetch | `GET_CODE_BYTE` reads `MEMORY_mem` directly, or uses a pointer under `PC_PTR`; instruction fetch bypasses normal hardware dispatch. See [src/cpu.c:141](../../../../src/cpu.c#L141). |
| Address calculations | Effective addresses and public memory interfaces use 16-bit address types. Absolute/indexed and indirect addressing are constructed in the interpreter; wider bank-aware accesses require more than enlarging PC. See [src/cpu.c:238](../../../../src/cpu.c#L238). |
| Zero page | Indexed zero-page operations cast to `UBYTE`. `zGetWord` has a `WRAP_ZPAGE` variant; without it the direct word macro can read the next byte at `$0100`. The chosen build settings must be checked when characterizing edge behavior. |
| Stack | `PH` and `PL` index `$0100 + S`, with 8-bit S. Interrupt entry and return use these helpers. Native stack behavior would need a separate model. |
| Vectors | Reset, NMI and IRQ/BRK use direct little-endian reads at `$FFFC`, `$FFFA` and `$FFFE`. This assumes mapped vector bytes are already visible in the direct array. |
| Wrapping | `WRAP_64K` and `PC_PTR` affect edge fetching; `CPU65C02` changes the indirect-JMP page-wrap case, not the entire processor into a 65C02 or 65C816. Direct word helpers and the extra array bytes require case-by-case review. See [src/cpu.c:29](../../../../src/cpu.c#L29), [src/cpu.c:694](../../../../src/cpu.c#L694) and [src/cpu.c:1560](../../../../src/cpu.c#L1560). |
| Data and I/O | `MEMORY_GetByte` and `MEMORY_PutByte` generally dispatch hardware accesses, while direct helpers bypass attributes and side effects. Read-modify-write handling has special cycle-exact variants and a documented GTIA limitation ([src/cpu.c:163](../../../../src/cpu.c#L163)). |
| Escapes | The core treats `$D2` and `$F2` as emulator escape instructions in this configuration. `ESC_Run` validates a 16-bit PC and handlers directly use CPU globals ([src/cpu.c:2290](../../../../src/cpu.c#L2290), [src/esc.c:101](../../../../src/esc.c#L101)). Their collision with instructions in a prospective new core must be resolved through an explicitly scoped mechanism. |

Additional compile-time paths include `NEW_CYCLE_EXACT`, `PAGED_ATTRIB`, `CYCLES_PER_OPCODE`, `NO_GOTO`, `PREFETCH_CODE`, host endianness/unaligned access, and `FALCON_CPUASM`. The alternate assembly core has explicit limitations for some switches ([src/cpu.c:337](../../../../src/cpu.c#L337)). The validated SDL2 build in Report 003 used cycle-exact mode, no paged attributes and no per-opcode update; it does not validate every variant.

## 4. Memory map, banking and ANTIC visibility

`MEMORY_mem[65536 + 2]` is the CPU-visible working array, while separate backing arrays hold ROMs and banked memory. Direct macros read and write this array without I/O dispatch. Ordinary reads/writes use either per-byte `MEMORY_attrib` or the `PAGED_ATTRIB` function maps, with safe reads for side-effect-sensitive inspection ([src/memory.h:9](../../../../src/memory.h#L9), [src/memory.h:53](../../../../src/memory.h#L53)). Bulk copies and direct pointers are widely used, so a future bus API must account for them rather than simply wrapping the existing byte macros.

For standard Atari computer mappings the paged variant dispatches `$D0xx` GTIA, `$D1xx` PBI, `$D2xx` POKEY, `$D3xx` PIA, `$D4xx` ANTIC, `$D5xx` cartridge and `$D6xx`/`$D7xx` PBI ([src/memory.c:303](../../../../src/memory.c#L303)). The other attribute variant routes through hardware dispatch, and 5200 and expansion configurations differ. Cartridge windows and control accesses can change what is mapped, with memory enable/disable helpers invoked from [src/cartridge.c](../../../../src/cartridge.c). This is an inventory of existing mappings, not a proposed KERI map.

PIA PORTB output and direction changes call `MEMORY_HandlePORTB` with effective old and new values ([src/pia.c:351](../../../../src/pia.c#L351)). In XL/XE configurations, [src/memory.c:731](../../../../src/memory.c#L731) manages `$4000–$7FFF` banking, OS ROM, BASIC/game visibility, self-test and optional MapRAM. It copies the old and new CPU banks between backing storage and the visible array. For applicable 128K and Compy Shop configurations, `ANTIC_xe_ptr` can point at a different bank when ANTIC and CPU views differ. Other supported expansion sizes have their own bank-bit behavior. ROM and self-test overlays have additional interactions; the mapping cannot be reduced to a single global bank number.

ANTIC accesses are not uniform. [ANTIC_GetDLByte](../../../../src/antic.c#L2765) selects `ANTIC_xe_ptr` in the relevant window or calls `MEMORY_GetByte`, then wraps the display-list address within a 1 KiB region. [antic_load](../../../../src/antic.c#L2794) uses direct bulk copies, a different ANTIC bank pointer or hardware-aware copies for `$Dxxx`, and models 4 KiB playfield address wrapping. Player/missile and character fetch paths also choose direct or alternate-bank pointers ([src/antic.c:813](../../../../src/antic.c#L813), [src/antic.c:1465](../../../../src/antic.c#L1465)). The `PAGED_MEM` path differs. These are source behaviors and known approximations; their correspondence to particular boards and expansions requires independent research.

## 5. Other integration dependencies

- **GTIA** receives scanline and player/missile work from ANTIC, and register changes can affect rendering during a scanline. CPU read-modify-write timing has GTIA-specific handling.
- **POKEY** shares IRQ timing and `ANTIC_xpos`-related calculations with the core. Frame-level audio and scanline-level timer activity have distinct call sites.
- **OS/device patches** write escape opcodes into mapped ROM and depend on 16-bit addresses and register globals. A new core must not accidentally reinterpret ordinary instructions as host traps or expose traps outside the intended mapping.
- **Monitor** disassembly, register display, breakpoints and safe reads rely on the current register and address conventions ([src/monitor.c:907](../../../../src/monitor.c#L907)). Debugger inspection should retain a no-side-effect access path.
- **Save states** serialize 8-bit CPU registers, a 16-bit PC and IRQ state. `CPU_StateSave` also calls `MEMORY_StateSave`; restore reverses the corresponding components ([src/cpu.c:2506](../../../../src/cpu.c#L2506), [src/statesav.c:357](../../../../src/statesav.c#L357)). Core identity, additional state, timing, memory views and version compatibility need an explicit future policy.

## 6. Candidate boundaries for review

The following are alternatives for subsequent design, not finalized interfaces or authorization to implement them.

| Boundary | Candidate and advantage | Tradeoff and unresolved detail |
|---|---|---|
| Core selection | Keep the current 6502 core as reference and place a machine-facing adapter around reset, run, interrupts, state and debug access. This limits disruption to validated behavior. | Existing globals, callbacks and ANTIC-owned limits still leak through the adapter. Synchronization and exact run/stop semantics need definition. |
| Core selection | A shared processor interface for both cores could let a machine select a core without device code depending on register layout. | A lowest-common-denominator interface can hide needed interrupt sampling, execution-mode and cycle-boundary details. The adapter may need capabilities and explicit state access. |
| Memory | Introduce bank-aware transactions that identify initiator and access intent, with separate CPU, ANTIC and debugger views. This makes side effects and 24-bit addresses explicit. | Routing every byte through callbacks can cost performance and change existing ordering. Existing direct fetches, pointers, bulk copies and map-changing I/O need audited fast paths and equivalence tests. |
| Memory | A page-mapped or direct-window fast path with slow dispatch for I/O can preserve speed. | Cache invalidation, bank transitions, wrap boundaries and DMA visibility are more complex. It must not bypass side effects or accidentally conflate CPU and ANTIC mappings. |
| Timing | A machine-level scheduler could own time and ask cores/devices to advance to events. This reduces direct dependency on ANTIC globals. | Existing `CPU_GO` can overshoot at instruction boundaries and WSYNC can alter its current limit. A simple cycle budget is insufficient unless event ordering and overshoot are specified. |
| Timing | Retain the existing ANTIC-driven scheduler through a compatibility adapter for initial core experiments. | This retains legacy timing assumptions and may constrain a faster or differently timed core. It is useful as a reference, not evidence that arbitrary speed ratios work. |

Questions requiring a design decision include transaction widths and wrapping, time units and rational clock relationships, exact stop/interrupt semantics, DMA read/write ordering, clock-domain ownership, escape compatibility, ROM mapping, save-state versioning, debug interfaces and behavior across machine modes. Do not infer a final KERI design from these options.

## 7. Existing validation and gaps

The `make check` rules run Acid800 and recorded input playback ([src/Makefile.am:329](../../../../src/Makefile.am#L329)). Report 003 records successful execution, observed internal totals of 25 pass/31 fail/2 skip and a byte-for-byte match with `test/acid800.expected`. The named result `CPU: 65C816 tests` is skipped; the documented suite can exercise selected bank and address cases when applicable ([test/README.html:223](../../../../test/README.html#L223)). Existing expected failures include WSYNC and other ANTIC, POKEY and GTIA timing cases. A passing comparison preserves the known baseline; it does not certify the accuracy of those failing cases. Playback checks recorded screen checksums, not all peripheral behavior.

Incremental validation candidates are:

1. Preserve the current 6502 build, recorded expectations and replay as a reference. Compare behavior across scheduler and memory adapter changes before any new-core work.
2. Add focused future tests for reset and interrupt vectors, flag and stack state, instruction boundaries, zero-page and 64 KiB wrapping, I/O side effects, read-modify-write, and escape decoding. Include compile-time variants where supported.
3. Test CPU versus ANTIC bank views, PORTB direction and output changes, ROM overlays, self-test, cartridge switching, and save/restore at mapping transitions.
4. Exercise DLI, VBLANK, POKEY IRQ and WSYNC around instruction and DMA boundaries, with drawing and skipped-frame paths. Use targeted traces and reference measurements where available; do not silently rewrite established expected results.
5. For a future 65C816 core, add independently sourced processor conformance cases and bank-boundary tests, then run the applicable Acid800 65C816 cases with a documented memory configuration. Preserve the legacy 6502 gate separately.
6. Repeat recorded input playback and use Erik's Star Raiders manual test as a legacy regression gate. Checkpoint 002 records that Erik confirmed steering, firing, sound and navigation on the validated build. Only Erik can confirm a later manual run. This game is a useful application test, not proof of universal compatibility.

No tests or builds were run for this read-only assignment. Report 003's test evidence is historical evidence for its own build, not a new execution at this HEAD.

## 8. Questions for Sam's historical research

Please identify exact manual editions, page/section references and any board or revision dependencies for the following. Treat disagreements between references and emulator behavior as findings for review, not as authorization to change code.

1. **Atari timing and arbitration.** What do the Atari and Altirra references specify for scanline clock units, refresh, player/missile, display-list, playfield and character DMA, CPU read/write phases and cycle stealing? Which effects vary with mode, scrolling, display state or board revision?
2. **Interrupts and WSYNC.** What are the documented or measured DLI/VBLANK/NMI and POKEY IRQ assertion and sampling rules, including writes to WSYNC near DMA slots, instruction boundaries and read-modify-write operations? Which emulator approximations or known Acid800 failures matter to legacy applications?
3. **Memory views.** For the specific XL/XE models and supported expansions, what do manuals say about PORTB direction, CPU and ANTIC bank selection, ROM and self-test overlays, reset state, DMA visibility and display-list/playfield wrapping? Distinguish base hardware from third-party expansion behavior.
4. **W65C816 semantics.** Which revision and operating conditions should be used as the reference for emulation/native mode reset, vectors, interrupt entry, register widths, program/data banks, stack and direct page, address wrapping, instruction fetch, and bus signals? How do these compare with legacy 6502 edge cases and emulator escape opcode values?
5. **Application evidence.** In the original Star Raiders and other available application sources, which concrete routines depend on WSYNC, DLI, undocumented instructions, page wrapping, cartridge or SIO behavior? Supply source locations and distinguish observed behavior from inferred requirements. Avoid publishing restricted source material.
6. **Compatibility scope.** Which timings and mappings are supported by authoritative documentation versus measured or disputed? Identify any variant-specific acceptance targets needed before later architecture decisions.

## 9. Remaining decisions and repository status

Architectural review must resolve the target machine modes, processor and bus contract, speed and DMA relationship, bank-zero compatibility, ANTIC-visible address space, firmware and patch policy, state format and validation thresholds. Historical research above remains open. Assignment 005 follows review and its own detailed assignment; it was not started.

The following commands established state and synchronization, followed by read-only `rg`, `sed`, `cat` and `ls` source inspection:

```sh
git --no-optional-locks status --short --branch --untracked-files=all
git branch --show-current
git pull --ff-only origin keri-816
git rev-parse HEAD
```

Before this report was created the working tree was clean. The expected pending change is this untracked report. No emulator source or build definitions, dependencies, test expectations or other tracked files were changed. No build, commit or push was performed. Publication awaits Erik's approval.
