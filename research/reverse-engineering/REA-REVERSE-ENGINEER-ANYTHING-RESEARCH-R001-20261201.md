# REA — Reverse Engineer Anything — Research and Qualification R001
PROJECT_ID: BASIC CHAT / PBG R010
RESEARCH_ID: BASIC-RESEARCH-REA-20261201-R001
SOURCE: https://github.com/morluto/rea
STATUS: RESEARCHED / CANDIDATE / NOT INSTALLED / NOT QUALIFIED
RECORDED: 01DEC26 (America/New_York)
AUTHORITY: DIRECT OWNER — preserve research in existing relevant repositories. No software installation or purchase authorized by this instruction.

## Discovery and identity
- Original project: `morluto/rea`, “REA: Reverse Engineer Anything”.
- Official site: https://rea.tools/
- Package: https://www.npmjs.com/package/rea-agents
- License: repository advertises MIT; dependencies / commercial analysis engines may have different licenses.
- GitHub connector verified original repository ID 1209966933, default branch `main`, not archived at research time.
- Original README blob SHA on previous inspection: `d6f1a30cb05a07fbfd1d923f44f7ca569e000b1b`; it may change. Treat as a provenance snapshot, not a version pin.
- Previous assistant claim of ~484,000 stars and 117,000 forks was not independently reverified with reliable stable source; DO NOT treat those metrics as qualification evidence.

## Confirmed upstream capabilities (README / supported-targets)
- MCP and CLI interface for AI-assisted, evidence-linked reverse engineering.
- Static inspection of native binaries with externally configured Hopper, Ghidra, IDA or Kuna; JavaScript/Electron offline app analysis; selected .NET, firmware and runtime workflows, format parsers for PE, ELF, GPU objects, archives and model artifacts.
- Agent may request decompilation, pseudocode, strings, symbols, xrefs, call relationships; observational results require verification.
- Native analysis requires independently available provider software and platform-specific setup.
- `docs/reference/supported-targets.md` states Node.js 22.x >=22.23.4, 24.x >=24.22.1 or 26.12.1+, plus npm (requirements can change).
- Quick setup: `npx rea-agents setup`, but this command was NOT run on an owner machine.
- CLI static JS example: `npx -y rea-agents@latest analyze-javascript-application /absolute/path/to/app --json` — pin version in actual qualification.
- Upstream security policy: tools run with host privileges; REA is NOT an execution sandbox. Static parsing may invoke trusted analysis tools. Runtime debugging/instrumentation can execute programs, modify files or access networks.

## Owner-specific use cases (prospective, not completed)
1. Legacy Rubicon desktop 3D scanner software: installer and DLL inventory, app control and device interfaces, version comparisons — after obtaining authorized binaries.
2. Reverse-engineering software tools and undocumented file formats from prior research.
3. Mobile / desktop application feature tracing to support independently developed implementations.
4. Overclockers Bible: examine proprietary utility outputs / compiled helpers as supporting evidence, not authoritative hardware constraints.
5. Honda electronics: firmware and diagnostic application research where lawfully obtained; not a substitute for oscilloscope and electrical diagnosis.
6. Physical mechanical reverse engineering: low direct benefit; retain 3D scanning/metrology approach.

## Proposed bounded qualification — NOT EXECUTED
- Isolated Windows/Linux VM or temporary analysis workstation. Snapshot environment.
- Obtain small owned/authorized example program with known input/output behavior, hash untouched original with SHA-256, use a working copy.
- Read-only static analysis first. Record provider and REA exact versions, inputs, operations, evidence IDs, code paths, inferred logic, counterexamples and verified behavior.
- Compare reconstructed helper against known golden tests, record pass/fail, elapsed investigation time, operator cost. Reject unsupported or invented details.
- Only after PASS consider hardware/firmware use cases. No installs, runtime execution, third-party binaries, external publication or code deployment from this research order.

## Links / evidence
- https://github.com/morluto/rea/blob/main/README.md
- https://github.com/morluto/rea/blob/main/docs/reference/supported-targets.md
- https://github.com/morluto/rea/blob/main/docs/getting-started/installation.md
- https://github.com/morluto/rea/blob/main/docs/getting-started/cli.md
- https://github.com/morluto/rea/blob/main/SECURITY.md
- https://github.com/morluto/rea/blob/main/LICENSE

## Boundaries and next action
- REA is CANDIDATE, not “installed” or “field-tested”.
- Preserve user-authorized installed tools and owner configuration; avoid collecting confidential target material in public repos.
- When a workstation is available: inspect exact released package and dependency integrity; baseline and dry-run setup before any approved install.
- Cross-repository copies are archival evidence, not a newly registered PBG node or grant of ownership over other projects.
