# Assignment 004 — CPU–Memory–ANTIC architectural investigation

Authorized by Erik, 2026-12-13. Phase 1. Read-only investigation of emulator source; report drafting permitted. Follow root AGENTS.md. Source baseline `98cc2dc7`.

## Objectives

1. Trace machine initialization, reset, frame and scanline execution; identify CPU_GO limits, timing units, interrupt entry points and WSYNC behavior.
2. Inventory 16-bit address assumptions, register state, instruction fetch, direct memory accesses, zero page, stack, vectors, wrapping and memory-mapped I/O. Include compile-time variants and relevant source references.
3. Trace ANTIC DMA, CPU cycle availability, memory visibility, XL/XE banking and PIA PORTB interactions; distinguish emulated scheduling from physical bus arbitration.
4. Identify coupling to GTIA, POKEY, cartridge mapping, OS escapes, monitor and save states where relevant to CPU or memory integration.
5. Propose candidate interface boundaries for selectable 6502/65C816 execution, bank-aware memory access and independent machine timing. Compare tradeoffs; do not finalize interfaces, clock ratios, memory map or MMU design. Preserve existing 6502 reference core.
6. Identify relevant existing tests and coverage gaps, including Acid800 65C816 skips and legacy timing tests. Recommend incremental validation and Star Raiders regression gates.

## Deliverable

`docs/keri/engineering/reports/REPORT_004_CPU_MEMORY_ANTIC.md`: source paths and line references, call graphs, timing and memory-access inventory, risks, candidate boundaries, open questions and recommended next steps. Distinguish verified source behavior, historical hardware facts (cite available manuals), assumptions and proposals. If manuals are unavailable locally, identify gaps for Sam's review rather than inventing facts.

## Constraints

Verify clean branch and synchronize fast-forward only per AGENTS.md. No emulator source changes, builds, dependency installs, test expectation changes or unrelated fixes. No commits or pushes without separate approval. Stop on unexpected changes or blockers. Assignment 005 follows architectural review of this report; do not start it automatically.
