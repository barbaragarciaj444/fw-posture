# Security Policy

## Supported Versions

Security patches and rule updates are provided for the current major release:

| Version | Supported          |
| ------- | ------------------ |
| 1.0.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

If you identify a bug, false negative in rule parsing, or security concern:

1. **Please do not** disclose security-sensitive issues in public Issues.
2. Submit details privately via GitHub's **Private Vulnerability Reporting** under the **Security** tab.
3. Provide your OS version, PowerShell/Python runtime version, and reproduction steps.

We aim to acknowledge all reports within **48 hours**.

## Operational Scope

`fw-posture` is strictly a read-only defensive auditing script. It does not alter firewall rules, open ports, or transmit host telemetry externally.
