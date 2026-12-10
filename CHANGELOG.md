# Changelog

## Unreleased — GitHub documentation and packaging clarity

- Reorganized the root README around the project goal, objectives, architecture, current status, safety boundaries, and release gates.
- Added goals/objectives, architecture, roadmap, contribution, security, issue-template, and pull-request documentation.
- Removed stale design language that implied current control authority or a calibrated failure-probability model.
- Documented the Windows setup/launcher flow, update checks, WebView2 prerequisite, and Smart Systems icon resource.
- Integrated a shared Zig toolchain resolver for both Windows launcher builders, including `GRIDDYN_ZIG`, PATH discovery, a pinned x86_64 Windows compile target, and icon-resource include handling.
- Excluded generated third-party desktop dependency staging from project-owned compliance analysis.
- Added a dedicated downloader icon for `GridDynSetup.exe` and a native Windows progress dialog for setup downloads and long-running prerequisite operations.
- Added the packaged `GridDyn_Interface_Agent_Ollama/utility_evidence/` domain corpus for RTU/SCADA semantics, utility-grid values, historical utility-event analysis, an Ollama `Modelfile`, a 100-case held-out benchmark, hallucination checks, and SHA-256 accuracy certificates. This is retrieval context, not pretrained weights.
- Hardened the utility benchmark against Ollama thinking-mode and alternate response envelopes, added a strict JSON output example/retry path, and separated format/label failures from factual hallucination and safety failures.
- Pinned the official Ollama v0.40.21 Windows installer with a SHA-256 manifest, embedded it only in `GridDynSetup.exe`, and added streamed archive writing so the approximately 1.89 GiB optional runtime does not require multiple full in-memory copies during packaging.
- Preserved the Raspberry Pi boundary: the Pi runs only the RTU simulator.
