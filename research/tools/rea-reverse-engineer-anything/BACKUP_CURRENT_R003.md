# REA — Reverse Engineer Anything | Research and Qualification
PROJECT_ID: VDP
CONTROL: VDP-BASIC (existing; identity reconciliation remains open)
RELATED_NODE: VDP-RE-SOFTWARE-001 (provisional registration; NOT treated as an activated receiver)
SOURCE_ORIGIN: BASIC CHAT, direct owner-requested evaluation on 29NOV26
RECORD_DATE: 01DEC26
RESEARCH_ID: VDP-RE-TOOL-REA-20261201-R001
STATUS: RESEARCHED / CANDIDATE / NOT INSTALLED / NOT FIELD QUALIFIED
PROVENANCE: User request; original GitHub repository and documentation inspected using connected GitHub read tools, no local program executed.

## Primary verified upstream identity
- Official repository: https://github.com/morluto/rea
- Project name: REA — Reverse Engineer Anything
- Maintainer/repository owner: morluto
- Website: https://rea.tools/
- NPM package: https://www.npmjs.com/package/rea-agents
- Source README: https://github.com/morluto/rea/blob/main/README.md
- License indicated by upstream README: MIT. Verify current LICENSE before any distribution or embedding.
- Original repository not archived when checked via connected GitHub get_repo (29NOV26).
- Beware similarly named repositories and imitation distribution channels. Prefer the official GitHub, rea.tools and rea-agents package.

## Capabilities grounded in upstream docs
- Local MCP-connected reverse engineering agent tools and CLI.
- Native PE/ELF/Mach-O binaries through supported external analysis providers (Hopper, Ghidra, IDA, Kuna).
- Functions, pseudocode, assembly, strings, symbols, calls and references, evidence-backed findings.
- JavaScript/Electron application graph, module/import tracing; static JavaScript inspection without a native decompiler.
- .NET/managed artifact work and supported supplementary format/header inspections; actual target support varies.
- Binary/header workflows documented for GPU code objects, IL2CPP metadata, Go/Rust binaries, Unity/Godot assets and other named formats; inspect per-target support before claiming full decompilation.
- Selected runtime instrumentation/debugging/browser/network workflows may execute code or interact with devices and therefore MUST remain separately authorized.
- Example upstream showcase: x86 DX-Ball sound-pan helper reconstructed and validated against 3,205 execution cases and 63 compiled function bytes. This is an upstream claim, not an independently repeated benchmark.

## Requirements / architecture
- Source docs requirement: Node.js 22.x >=22.23.4, 24.x >=24.22.1, or 26.12.1+; npm. Confirm versions and machine architecture at setup.
- Runs on Windows, macOS, Linux (supported versions per official installation documentation).
- Typical setup: npx rea-agents setup
- Alternative direct CLI: npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json
- For reproducibility, pin an audited package version after a controlled pilot; avoid unreviewed latest in production.
- On phone: use mobile as control, with analysis on remote workstation/VM; do not imply native Android hosting or ChatGPT plugin availability.
- Separate REA CLI/MCP permissions from ChatGPT account permissions; there is no existing REA installation in this work.

## Security / authority boundaries
- Upstream SECURITY.md: REA operates with host process permissions and is NOT a general-purpose sandbox.
- Data-only static inspection should not execute the target app, but tools/providers are executables and parsing alone does not isolate analysis engines.
- Runtime/debugger/desktop/browser/network actions can launch or attach to programs, write files, communicate with systems and devices.
- Never run an unknown target in the owner's primary workstation. Prefer disposable, isolated and snapshotted VM with no production credentials.
- Preserve source binaries; record original SHA256, file size, source, authorization, target platform and evidence IDs.
- Distinguish observed disassembly and verified behavior from interpretation/inference and reconstructed implementation.
- Do not access third-party protected software or hardware without proper authorization. No bypassing owner permissions.
- Setup previews and requests explicit approval for configuration changes; no setup or deployment authorized by research request alone.
- PBG R010 governed rollout to VDP is NOT verified; record stays VDP source-backed research, not new directory registration or central authority.

## Fit to existing owner work
- High: Rubicon desktop 3D scanner PC software/firmware recovery, where legitimately held binaries and device interface captures exist.
- High: earlier CPU-Z/GPU-Z-class Windows software experiment.
- Moderate: app build comparisons, compiled plugin analysis, firmware formats, embedded tools and device communication.
- Conditional: Honda/vehicle ECU firmware analysis, if source, authorization, supported format and necessary interface are verified.
- Low direct relevance: purely mechanical reverse engineering, physical scanning, dimensional metrology and CAD.
- Related existing GitHub software repository: https://github.com/gluten-free/PC-Software-Utilities-Apps-Etc
- Cross-reference only; do not alter distinct hardware, SEABEE, MUSHEEN or 3DP project state.

## Qualification pilot, not yet executed
1. Isolate test VM; capture OS, host, Node, REA package version and provider versions.
2. Select legally held, non-sensitive known-good test binary with independently known input/output behavior.
3. SHA256 source and ensure read-only immutable original; create analysis copy.
4. Run static-only REA inspection; retain raw evidence and a bounded normalized summary.
5. Compare extracted call graph, symbols, decompiled logic and edge cases to known behavior.
6. For one reconstructed routine, compile a local reimplementation; test known cases and negative cases.
7. Measure setup cost, run time, token consumption, evidence completeness, false claims and replayability.
8. Gate any runtime/process/network exploration on separate explicit authorization.
9. Decide ACCEPT / REJECT / DEFER using receipts. No automatic installation.

## Sources (direct upstream)
https://github.com/morluto/rea/blob/main/README.md
https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md
https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md
https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md
https://github.com/morluto/rea/blob/main/SECURITY.md
https://rea.tools/showcase/dx-ball/
https://docs.google.com/document/d/1o3F9VjJquJe2fv0oO2l7vQN7WBL2iqkX3Q2pNBzYPG4/edit

## Restrictions and unresolved points
- No REA binaries or packages installed; no analysis engine configured; no pilot data generated.
- GitHub repository is an owner-associated SOFTWARE record, NOT a declaration that VDP has adopted GitHub as canonical (VDP LIVE control says Drive primary, GitHub deferred).
- VDP-RE-SOFTWARE-001 and VDP-RE-HARDWARE-001 were newly assigned provisional node IDs in the VDP Oct 15 directory, historic IDs unresolved.
- Do not fabricate receiver acknowledgments, purchase costs, scans, decrypted firmware, test results, new project/node IDs or control approvals.

## TURN_RECORD — VDP-RE-TOOL-REA-TURN-20261201-001
USER_ORDER: Persist all earlier REA findings to suitable already existing repositories, provide evidence of commits/readbacks and backup history, then find same-day Honda motorcycle key cutting.
DISPATCH: Existing VDP incubator RE-Software context; VDP Google Drive remains canonical; GitHub PC-software repository is a secondary topic-specific research copy. No unrelated repo write.
RESULT_GITHUB: This file and separate source-backed backup generations persisted via authenticated GitHub Git Data/Contents APIs; readbacks checked after writes. See commit receipts in final assistant response. No installer executed.
RESULT_DRIVE: Separate native Google Doc, CURRENT and PREVIOUS (if verified), with provider readback to be recorded independently.
RECOVERY: Preserve upstream links, this file revision history and backup filenames. Do not overwrite an existing software artifact or invent installation status.
NEXT_GATE: Source-linked pilot on a locally accessible, authorized test binary with repeatable test cases.

## PROVIDER READBACK CLOSEOUT — R003 / 01DEC26
DRIVE_CANONICAL: https://docs.google.com/document/d/1HRYbrHkHn58WR7n5OodrocjNeOXGJRuZEsLjdN3biJs/edit
DRIVE_PREVIOUS_R001: https://docs.google.com/document/d/165StBUXc4Qe51U5ySD8oyHo4Wljtgeqk-VpA8pcUtI8/edit
DRIVE_CURRENT_R002: https://docs.google.com/document/d/1qYcu4IlmpRHbb8Ww32rdgHAp9IXBHFqcnwtNqSzy14g/edit
DRIVE_PROVIDER_READBACK: PASS; LIVE and CURRENT are content-identical; PREVIOUS lacks new turn record and retains original R001 source research.
GITHUB_R002_PROVIDER_READBACK: PASS; canonical matched CURRENT_R002, PREVIOUS_R001 and TURN_RECORD independently matched expected historical content.
NOTE: The authoritative VDP control document itself was read but NOT modified. VDP specialist identity and central PBG adoption remain unresolved. No REA installation or execution has been claimed.
