# KERI engineering task queue

Updated: 2026-12-13

Read root `AGENTS.md`. Erik authorizes execution and publication. Checking the queue alone does not authorize implementation. Sam maintains review and assignment status; Codex reports results.

[Checkpoint 001 — Phase 0 accepted](CHECKPOINT_001_PHASE_0.md). Phase 1 and assignments 004–007 approved by Erik on 2026-12-13 for sequential investigation and design, not implementation.

| ID | Task | Status | Record |
|---|---|---|---|
| 001 | Repository investigation | Reviewed | [Report 001](reports/REPORT_001_REPOSITORY_INVESTIGATION.md) |
| 002 | Baseline validation | Accepted; qualifications resolved or documented in 003 | [Assignment](assignments/ASSIGNMENT_002_BASELINE_VALIDATION.md), [Report](reports/REPORT_002_BASELINE_VALIDATION.md) |
| 003 | Baseline stabilization and acceptance preparation | Accepted; Erik confirmed Star Raiders on validated build | [Assignment](assignments/ASSIGNMENT_003_BASELINE_STABILIZATION.md), [Report](reports/REPORT_003_BASELINE_STABILIZATION.md) |
| 004 | CPU–Memory–ANTIC investigation | Published; authorized; ready for execution | [Assignment 004](assignments/ASSIGNMENT_004_CPU_MEMORY_ANTIC.md) |
| 005 | 65C816 integration design | Approved scope; pending 004 review and detailed assignment | Pending |
| 006 | Memory map and bus architecture | Approved scope; pending 005 review and detailed assignment | Pending |
| 007 | Timing and DMA arbitration | Approved scope; pending 006 review and detailed assignment | Pending |

## Open items
- Preserve known baseline limitations recorded in checkpoint 001; no unrelated fixes authorized.
- Later: developer kit reconciliation and motherboard specification.

## Handoff
Erik asks Codex: "Check the engineering queue." Codex synchronizes safely and reports available work. Assignment 004 is explicitly authorized; Erik may direct Codex to begin it. Separate approval is required for report publication. Erik asks Sam: "Review the latest engineering report." Do not automatically start subsequent assignments; review and detailed assignment publication must precede execution. No direct agent messaging or automatic execution is implied.
