# GitHub Actions Marketplace Listing

## Listing Details

- **Name:** SimpleBeacon AI Guardrails
- **Category:** Code quality (primary), Security (secondary)
- **Icon:** Shield (blue)
- **Homepage:** https://simplebeacon.ai
- **Pricing:** Free action; paid Team tier via simplebeacon.ai

## Short Description (for Marketplace card)

The AI Circuit Breaker for PRs. Catch security leaks, compliance drift, and rogue logic in AI-generated code before it merges.

## Full Description (for Marketplace page)

SimpleBeacon scans every pull request for AI-generated risks — credential leaks, hallucinated dependencies, compliance drift, and rogue logic — then posts a structured review comment and **blocks the merge** when your quality gate fails.

**No configuration required.** Add the workflow file, open a PR, and get instant feedback.

### What you get on every PR

- **PR comment** — AI Circuit Breaker summary with severity breakdown, file links, and fix hints
- **Merge block** — Exit code 1 when findings meet your `fail-on` threshold
- **Job summary** — Gate pass/fail at a glance in the Actions tab
- **Inline annotations** — High/critical findings annotated on changed files

### Pricing

| Plan | Price | Best for |
|------|-------|----------|
| Community | Free | Solo devs & evaluation |
| Team Guardrails | $49/mo | Team leads blocking bad merges |
| Team Growth | $149/mo | Multi-repo engineering orgs |

Checkout at [simplebeacon.ai/pricing](https://simplebeacon.ai/pricing).

### Fail-open guarantee

If the licensing server is unreachable, the pipeline downgrades to Community mode and prints a warning. **Your deployments never break because of a network timeout.** Invalid tokens fail closed.

### Privacy

SimpleBeacon runs entirely in the GitHub Action runner. Your source code is never transmitted to our servers. Team tier sends only metadata (scan counts, gate results) — never source code or file contents.
