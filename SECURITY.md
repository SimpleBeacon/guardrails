# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| v1.x    | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in SimpleBeacon AI Guardrails, please report it responsibly:

1. **Do not open a public GitHub issue.**
2. Email **security@simplebeacon.ai** with a description of the vulnerability and steps to reproduce.
3. You will receive an acknowledgment within 48 hours.
4. We will investigate and, if confirmed, release a fix within 7 days for critical issues.

## Scope

- The `action.yml` composite action steps and shell scripts
- Credential handling in the PR comment and annotation steps
- License token transmission and storage

Out of scope (report to the [main monorepo](https://github.com/simplebeacon/simplebeacon)):

- Scanner rule engines and pattern matching logic
- CLI scan logic and file I/O
- Dashboard backend and authentication

## Disclosure Policy

We follow coordinated disclosure. Once a fix is released, we will publish a GitHub Security Advisory and credit the reporter (unless they prefer to remain anonymous).
