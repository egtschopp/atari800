# KERI Project — Checkpoint 002
December 13, 2026

## Engineering
Phase 0 accepted; Phase 1 authorized. Repository egtschopp/atari800, branch keri-816. Original baseline 98cc2dc7; validated build 536ff0e3; last known published HEAD 767a97e6 (not refreshed). Compilation and regression tests passed; Erik confirmed Star Raiders steering, firing, sound and navigation on isolated validated build. No emulator source changes as of last verified checkpoint. Assignments 001 reviewed, 002–003 accepted, 004 published and authorized; 005–007 approved scope pending detailed design/review; 008 requires future authorization. Next: Assignment 004 CPU–Memory–ANTIC investigation. Research does not expand assignment scope.

## Architecture
KERI I: Atari800 foundation, 65C816, legacy CGIA/POKEY, proposed MARIA II, MINNIE/GUMBY, separate computer and console boards, SIO and cartridge compatibility, native expansion bus with optional ISA bridge. Memory and timing design remain open. NetrOS portable OS-9-inspired direction; later 68000 and NetBSD roadmap. Each generation should become a compatibility subsystem of its successor. Preserve timing, DMA, interrupts and peripherals. Distinguish historical facts, proposals and validated behavior.

## Historical research
Star Raiders original listing, reconstructed sources and Lorenz Wiest analysis; Eastern Front APX documentation and source archives; Crawford collection including SCRAM, Energy Czar PNG listings, Wizard, Excalibur and Last of the Incas; Pinball Construction Set source; ICD MIO firmware ATR. Star Raiders II: 1983 design and program notes, 2013 retrospective, controls, six archive ATRs (D1_11_5, D1_SRC_4_4_85, D3_A_11_5, D3_B_11_5, D3_SRC_4_4_85, SR_Design_Document_Fix), additional Wilmunder_Star_Raiders_II_8-2 ATR, Circle Around a Point workbook. Preserve originals. Directory findings and workbook analysis are preliminary; no complete builds established. MIO filesystem and source extraction unresolved. Disk 2 existence unknown.

## Application-driven design
Candidate benchmarks: Neubauer and Wilmunder rotation, Wilmunder fractional multiplication, 17-point fixed-cost lines, wireframes, framebuffer switching; Crawford scrolling and AI; MIO peripheral transfers. Measure cycles, memory, numerical accuracy and bus utilization before choosing MARIA II acceleration. Historical prototype preservation and native adaptations are separate projects, subject to permissions.

## Toolchains
- https://sourceforge.net/p/atari-action/code/ci/master/tree/ — ICD historical baseline, JAC candidate native compiler, ALFRED editor.
- https://sourceforge.net/p/atari-oss-action/code/ci/master/tree/ — independent reference; Erik observed eleven asm files, README and GPL text.
- https://github.com/mkur/actionc — Rust cross-compiler, experimental IR; add to clone list.
- Effectus — Action! translation via Mad Pascal, research lead.
- https://github.com/tebe6502/Mad-Pascal — Pascal candidate.
- https://github.com/tebe6502/Mad-Assembler — assembler candidate, 65816 support to evaluate.
- cc65 legacy C; native C toolchain TBD; NitrOS-9 and NetBSD research.
Action! proposed direction: preserve source compatibility, separate semantics from processor-specific backend, investigate 65C816/68000 and portable C translation, retain native interactive and modern cross-development, collaborate with community. No compiler selected or modified; build reproducibility, licenses and current language extensions need verification.

## Library
Project source-file limit reached. Proposed separate private atari-research-library repository, subject to rights; keep restricted materials local. Preserve original archives, provenance, checksums. Keep emulator repository focused on engineering. No library repository created yet.

## Next steps
Execute authorized 004 via Codex, review report and obtain publication approval. Clone research toolchains separately when convenient. Later catalogue archives, resolve dependencies and reproduce historical builds. No new engineering assignments authorized by this checkpoint. No fictional time advanced.

Preserve the past, but give it a future.
