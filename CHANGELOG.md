# Changelog

All notable changes to SimpleBeacon AI Guardrails will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.0] - 2026-07-14

### Added

- Initial GitHub Marketplace release
- Composite action with 5 inputs: `token`, `license-token`, `fail-on`, `full-scan`, `base-ref`
- PR comment with AI Circuit Breaker summary
- Inline annotations for high/critical findings on changed files
- GitHub Actions job summary with gate pass/fail
- Gate evaluation with configurable severity threshold (`fail-on`)
- Diff-only scan mode (default) and full-repo scan mode
- Community tier (no token) with full guardrail functionality
- Team tier with dashboard telemetry via license token
- Fail-open policy: pipeline downgrades to Community mode on license server outage
- Smoke test workflow with intentional leak fixture
- Marketplace listing: Code quality (primary), Security (secondary)
