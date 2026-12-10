# Security and Safety Reporting

GridDyn Power Management is an advisory prototype for simulation and controlled development environments. It must not be connected directly to energized equipment or used as a substitute for utility protection, SCADA, EMS, or operator procedures.

## Report privately when possible

Use the repository host’s private vulnerability-reporting or security-advisory feature when it is enabled. If no private channel is available, contact the repository maintainer before publishing technical details. Do not include credentials, private keys, sensitive telemetry, customer information, or infrastructure addresses in an issue.

## Reportable concerns

Please report:

- a path that can issue or simulate an unintended control action;
- a bypass of the evidence/review gate;
- unsafe archive extraction, update handling, or dependency execution;
- exposure of local services beyond their intended boundary;
- leakage of sensitive telemetry or credentials;
- a reproducible crash or integrity failure that could mislead an operator.

Include the affected version or commit, operating system, minimal reproduction steps, expected behavior, actual behavior, and whether the issue affects demo-only or live integration paths.

Until a fix is reviewed, keep the affected component disconnected from operational equipment and use only synthetic or sanitized data.
