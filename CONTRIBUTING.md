# Contributing

Thank you for improving GridDyn Power Management. Contributions must preserve the project’s advisory-only boundary and should make the system easier to review, test, and operate.

## Before changing code

1. Read the relevant contract in `GridDyn_Interface_Agent_Ollama/AGENT_CONTRACT.md` or `AGENT_REVIEW_CONTRACT.md`.
2. Read [GOALS_AND_OBJECTIVES.md](docs/GOALS_AND_OBJECTIVES.md) and [ARCHITECTURE.md](docs/ARCHITECTURE.md) when changing data flow, packaging, or safety boundaries.
3. Search for existing tests and schemas before adding a new behavior.
4. Keep vendored `GridDyn-main`, `HELICS-main`, and `ollama-main` sources unchanged unless the change is explicitly an upstream synchronization.

## Required checks

From the repository root:

```bash
python -m compileall -q packaging compliance GridDyn_Interface_Agent_Ollama
python -m unittest discover -s GridDyn_Interface_Agent_Ollama/tests -p "test_*.py"
compliance/run_compliance_checks.sh
```

Packaging changes should also verify the archive contract and, on Windows, build and launch both executables with the supported Zig toolchain.

## Safety requirements

- Do not add a grid-control endpoint, direct actuator command, or implicit write path.
- Keep demo, synthetic, inferred, recommended, and observed data distinguishable.
- Require evidence IDs for agent claims and candidate solutions.
- Keep approval flags on every suggested resolution.
- Validate external URLs, archive paths, file sizes, and subprocess arguments.
- Do not silently download or execute unreviewed scripts.
- Add a regression test for every security or safety boundary change.

## Pull requests

Each pull request should explain:

- the user or operator problem addressed;
- the goal/objective affected;
- the files and boundaries changed;
- the tests and checks run;
- any known limitations or release gates;
- whether documentation, schemas, or evidence manifests changed.

Use the pull-request template in `.github/pull_request_template.md`. Keep commits focused and avoid mixing vendored-source updates with project-owned behavior changes.

## Reporting security issues

Do not publish credentials, private telemetry, infrastructure addresses, or exploitable details in a public issue. Follow [SECURITY.md](SECURITY.md).
