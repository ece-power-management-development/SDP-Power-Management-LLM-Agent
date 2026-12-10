# GridDyn Power Management

GridDyn Power Management is an advisory-only power-system situational-awareness and decision-support prototype. It combines GridDyn-compatible analysis, RTU/SCADA telemetry normalization, deterministic screening, evidence checks, and an optional local AI agent to help an operator understand possible grid issues before selecting a human-approved study or response.

The project is not a protection relay, SCADA command system, automatic dispatch controller, or certified utility operating tool. It does not issue grid-control commands.

## Project goal

Provide a traceable workflow that turns observed or simulated grid telemetry into:

1. RTU Values
2. Current State of Grid
3. Possible Issues from Detected RTU Values
4. Suggested Resolution
5. Result if Suggestion is Chosen

The operator remains responsible for validating the evidence, reviewing constraints, and approving any action outside the simulator.

## Goals and objectives

| Goal | Objective |
| --- | --- |
| Situational awareness | Normalize RTU, IED, PMU, weather, and simulation values into typed, evidence-linked observations with units, timestamps, provenance, and quality states. |
| Deterministic analysis | Screen for overload, thermal aging, voltage/frequency problems, reserve shortfall, protection events, telemetry quality failures, wildfire conditions, and time-to-limit concerns. |
| Human-centered operation | Present the five-stage workflow in a native Windows desktop window, a development browser view, and a terminal interface. |
| Safe AI assistance | Allow an optional local AI agent to summarize validated evidence while requiring evidence IDs, explicit unknowns, approval-required solutions, and rejection of direct control commands. |
| Co-simulation | Connect a native GridDyn/HELICS environment and a Raspberry Pi RTU simulator without placing the physics model or control path on the Pi. |
| Traceability | Preserve raw outputs, evidence records, review decisions, validation notes, and scientific-source limitations. |
| Deployability | Produce a Windows primary launcher and setup executable that bundle the reviewed runtime, check prerequisites, and perform a read-only update check. |
| Engineering assurance | Maintain project-owned secure/high-integrity boundary checks and document where qualified analyzers, independent review, and formal verification are still required. |

See the detailed [goals and objectives](docs/GOALS_AND_OBJECTIVES.md) for acceptance criteria and non-goals.

## Architecture

\`\`\`mermaid
flowchart TD
    RTU["RTU / PMU / GridDyn telemetry"] --> ONT["Ontology and quality checks"]
    PI["Raspberry Pi RTU simulator"] --> RTU
    ONT --> SCREEN["Deterministic screening"]
    SCREEN --> REVIEW["Evidence and review gate"]
    AGENT["Optional local AI agent"] --> REVIEW
    REVIEW --> UI["Operator UI, CLI, and reports"]
\`\`\`

The system is intentionally separated into boundaries:

- The ontology maps protocol-neutral observations to assets, hazards, risks, constraints, and evidence.
- The deterministic compiler produces the baseline assessment and does not depend on an LLM.
- The review gate rejects unsupported claims, stale or missing evidence, direct command fields, and unapproved solutions.
- The AI agent is optional and local; it does not replace deterministic checks or human review.
- The Pi process simulates an RTU federate and republishes read-only telemetry. It does not run GridDyn or actuate equipment.

See [architecture and data flow](docs/ARCHITECTURE.md) for component responsibilities and deployment boundaries.

## Current status

### Implemented

- Five-stage operator dashboard with native Windows hosting through WebView2.
- Terminal compiler and offline demo scenarios.
- SCADA/RTU ontology for DNP3, Modbus, IEC 61850, and IEC 60870-5-104-oriented data.
- Read-only HELICS gateway and Raspberry Pi RTU simulator.
- Evidence-linked AI-agent contract and review workflow.
- Scientific-evidence retrieval gate using a curated manifest.
- Packaged RTU/SCADA and utility-event evidence corpus with an Ollama Modelfile, a 100-case held-out accuracy gate, and hallucination/safety checks.
- Windows setup and primary-launcher source build with update checks and the supplied Smart Systems icon resource.
- Project-owned compliance baseline and automated tests.

### Current release gates

- Build the final Windows executables on Windows with Zig.
- Configure and host the deployment update manifest.
- Validate against the intended native GridDyn and HELICS installations.
- Run qualified language-specific analyzers and complete independent release review.
- Declare a project license and deployment/support policy before public distribution.

The current source validation snapshot is 66 passing tests plus Python compilation and the project-owned compliance baseline. Optional qualified analyzers are not bundled with this repository and must be run separately for a release assurance case.

## Quick start

### Offline demo

From the repository root:

\`\`\`bash
python power_management_compiler.py --demo --no-services
\`\`\`

### Development dashboard

\`\`\`bash
python power_management_compiler.py
\`\`\`

On Windows, the project launcher opens the native dashboard window. On other platforms, the development path uses the local browser view.

### Terminal workflow

\`\`\`bash
python power_management_compiler.py --cli --demo --no-services
\`\`\`

### Test and compliance checks

\`\`\`bash
python -m unittest discover -s GridDyn_Interface_Agent_Ollama/tests -p "test_*.py"
compliance/run_compliance_checks.sh
\`\`\`

The compliance profile is an engineering baseline. It is not a claim of MISRA, CERT, AUTOSAR, JSF AV, SPARK, or any other formal certification.

## Windows packaging

The Windows package produces two executables:

- \`GridDynPowerManagement.exe\`: primary launcher; checks updates, then launches the application.
- \`GridDynSetup.exe\`: setup launcher; stages the bundle, checks prerequisites and updates, then launches the primary launcher by default.

Build on Windows with Python 3.12 and Zig installed or available through the build wrapper:

\`\`\`powershell
powershell -ExecutionPolicy Bypass \`
  -File .\packaging\build_windows_installer.ps1 \`
  -InstallPrerequisites \`
  -RefreshDesktopDeps
\`\`\`

The output files are written to \`dist\\\`. Use \`--no-launch\` with the setup executable to install without opening the application. The native Windows icon is sourced from \`packaging/assets/griddyn_launcher.png\`, converted to \`packaging/assets/griddyn_launcher.ico\`, and linked through \`packaging/griddyn_launcher.rc\`.

Both entry points support a read-only update check. Configure \`GRIDDYN_UPDATE_MANIFEST_URL\` or pass \`-UpdateManifestUrl\` to the build wrapper. The update service validates HTTPS, versions, URLs, and optional SHA-256 metadata but does not replace binaries automatically.

The full packaging procedure is documented in [packaging/README.md](packaging/README.md).

## Raspberry Pi RTU simulator

The Pi runs only the RTU simulator. It subscribes to GridDyn telemetry over HELICS, applies the configured point map, republishes canonical RTU values, and reports telemetry quality to the gateway.

\`\`\`bash
python3.13 -m venv ~/gridrtu-venv
source ~/gridrtu-venv/bin/activate
python -m pip install -r GridDyn_Interface_Agent_Ollama/requirements-helics.txt
python GridDyn_Interface_Agent_Ollama/rtu_simulator.py \`
  --config GridDyn_Interface_Agent_Ollama/rtu_simulator_config.json
\`\`\`

Physical GPIO or electrical I/O requires appropriately rated, isolated interface hardware. The simulator must not be connected directly to grid voltage or protection equipment.

## Repository map

| Path | Purpose |
| --- | --- |
| \`power_management_compiler.py\` | Project-root launcher for the dashboard and compiler. |
| \`GridDyn_Interface_Agent_Ollama/\` | Dashboard, deterministic compiler, ontology, gateway, agent contract, RTU simulator, and tests. |
| \`packaging/\` | Windows launcher, setup bootstrapper, runtime bundling, update checks, and icon resources. |
| \`compliance/\` | Project-owned secure/high-integrity baseline checks and machine-readable obligations. |
| \`Information/\` | Project background and dependency notes. |
| \`docs/\` | Goals, architecture, roadmap, and GitHub-facing project documentation. |
| \`GridDyn-main/\`, \`HELICS-main/\`, \`ollama-main/\` | Vendored upstream source trees; do not modify as part of project-owned boundary work. |

## Safety and scope boundaries

- The software is advisory-only and has no grid-control endpoint.
- Suggestions are approval-required previews, not commands.
- Synthetic/demo data is labeled and must not be presented as live utility telemetry.
- Missing, stale, invalid, conflicting, or held telemetry remains visible to the operator.
- The native GridDyn runtime, PyHELICS, and model files remain optional external components. \`GridDynSetup.exe\` carries a pinned Ollama Windows runtime installer, but the runtime is installed only when the operator selects an \`agent\` or \`full\` setup profile.
- The project does not claim production reliability, automatic failure probabilities, formal safety certification, or compliance certification.

## Roadmap

See [ROADMAP.md](docs/ROADMAP.md) for the current release sequence and remaining work.

## Contributing

Before opening a pull request, read [CONTRIBUTING.md](CONTRIBUTING.md). Changes that affect telemetry interpretation, safety boundaries, packaging, or agent review must include tests and an explanation of the evidence or contract being preserved.

## License and project governance

No project license is declared in this source package yet. A license, maintainer contact, contribution policy, and release governance should be added before public redistribution or production use.
