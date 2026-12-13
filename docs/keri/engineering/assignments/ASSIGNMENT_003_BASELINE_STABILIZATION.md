# Assignment 003 — Baseline stabilization and acceptance preparation

Execute only on Erik's authorization. Follow root AGENTS.md. Source baseline `98cc2dc7`; documentation-only HEAD advances are expected.

## Objectives
1. Verify branch, clean tree and documentation-only differences from source baseline.
2. Create a persistent isolated build snapshot outside the repository, suggested `~/keri-builds/` with a unique versioned subdirectory. Do not overwrite existing builds. Regenerate Autotools files and build SDL2 video/audio using Report 002 as reference. Preserve commands and logs.
3. Investigate the nonfatal ROM download DNS failure in Report 002. Inspect configuration and initialization paths; identify supported options for disabling automatic downloads and selecting built-in Altirra ROMs. Prefer offline testing without changing tracked source or existing user configuration. Do not download proprietary ROMs.
4. Run the existing regression checks in the isolated build. Verify Acid800 results against existing expectations, capture internal totals if available without source changes, and establish evidence that input playback reaches normal completion with intended ROM and checksum checks. If evidence is insufficient, mark playback unverified. Record any configuration differences from Report 002.
5. Prepare persistent executable path and graphical launch instructions for Erik's Star Raiders test using his own legally obtained cartridge image. Do not launch graphical applications remotely or claim manual acceptance.

## Constraints
No tracked source/build-definition changes, test expectation changes, dependency installation, system-wide installation, unrelated cleanup, or network ROM downloads. Preserve existing files. Stop on unexpected failures and report before corrective changes. Known Report 002 warnings may be investigated within this scope. Do not commit or push without separate approval.

## Deliverable
Save `docs/keri/engineering/reports/REPORT_003_BASELINE_STABILIZATION.md` with exact commands, paths, configuration, logs/results, evidence of playback completion, outstanding issues, and final Git status. If blocked, save a partial report. Reference [Report 002](../reports/REPORT_002_BASELINE_VALIDATION.md). Manual acceptance remains Erik's responsibility.
