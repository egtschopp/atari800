# KERI-816 Engineering Assignment 002 — Baseline Validation

Status: Approved for publication; execute when directed by Erik.
Source baseline: `98cc2dc7`. Development branch: `keri-816`.

## Objectives

1. Verify the branch and clean working tree. Record current HEAD. Confirm that changes since the original source baseline are documentation-only; HEAD is expected to have advanced through documentation commits.
2. Inspect existing generated build files and determine whether regeneration is needed following the upstream update. Ensure stale objects do not contaminate the baseline build.
3. Configure and compile Atari800 using SDL2 video and audio support.
4. Execute the existing automated regression suite using `make check`.
5. Compare actual Acid800 results with the recorded expectations (25 passed, 31 failed, 2 skipped, as reported in Report 001). Distinguish expected failures from regressions.
6. Report the input playback regression result.
7. Report executable location and the command for launching the locally compiled emulator.
8. Verify Git working tree status after compilation and testing.

## Constraints

- Do not modify tracked emulator source or build definitions.
- Do not install dependencies without explicit approval.
- Do not perform a system-wide installation.
- Do not change regression expectations or fix existing emulator bugs.
- Generated build files and compilation artifacts are permitted. Do not delete unrelated local files.
- Stop and report unexpected build or test failures before attempting corrective changes.
- Do not commit or push changes until Erik explicitly approves.

## Deliverable

Save the baseline validation report to `docs/keri/engineering/reports/REPORT_002_BASELINE_VALIDATION.md`. Include exact commands, compiler warnings, test results, executable location, source baseline and current HEAD, final repository status and unresolved issues. Identify the report itself as an expected documentation change. If blocked, save a partial report explaining the blocker.

The final manual acceptance test will be performed by Erik: booting and playing the original Atari Star Raiders cartridge. Do not claim that this test has passed until Erik confirms it.

Reference: [Report 001](../reports/REPORT_001_REPOSITORY_INVESTIGATION.md).
