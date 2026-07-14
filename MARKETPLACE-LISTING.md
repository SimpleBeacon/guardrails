# GitHub Marketplace Listing — SimpleBeacon AI Guardrails

Copy-paste into the Marketplace publisher when tagging `v1.0.0` on [github.com/simplebeacon/guardrails](https://github.com/simplebeacon/guardrails).

---

## Listing name

**SimpleBeacon AI Guardrails**

---

## Tagline (≤ 125 characters)

**The AI Circuit Breaker for PRs — block credential leaks and AI slop before merge.**

Alternate A: `Stop AI-generated leaks in every pull request. Diff-scoped scan, PR comments, merge gate.`

Alternate B: `PR guardrails for AI-assisted teams. Scan diffs, post findings, fail the check.`

---

## Short description (Marketplace card)

SimpleBeacon scans only the files changed in your pull request, flags hardcoded secrets and AI-generated debris, posts a structured review comment, and **blocks merge** when your gate fails. Free community mode works without a license. Team tier unlocks multi-repo telemetry and the **Merges Blocked This Week** dashboard.

---

## Full description (Markdown)

### Stop bad AI code from reaching main

Every PR gets an **AI Circuit Breaker** pass:

- **Diff-scoped scanning** — only changed files, not your whole monorepo
- **Structured PR comments** — severity breakdown, file links, fix hints
- **Merge gate** — exit code `1` when findings meet your `fail-on` threshold
- **Job summary** — gate status in the Actions tab

### Built for engineering leads

| Mode | Price | What you get |
|------|-------|--------------|
| **Community** | Free | PR diff scan, comments, gate, fail-open on license outage |
| **Team Guardrails** | $49/mo | License token, team dashboard, CI telemetry |
| **Team Growth** | $149/mo | Multi-repo metrics, consolidated compliance trends |

Community mode requires **no token**. Invalid tokens fail closed; license server outages fail open to sandbox so **your pipelines never break**.

### 60-second setup

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0   # required for diff scans

- uses: simplebeacon/guardrails@v1
  with:
    license-token: ${{ secrets.SIMPLEBEACON_LICENSE_TOKEN }}
    fail-on: high
```

### Why teams choose SimpleBeacon over generic linters

- Purpose-built for **AI-assisted development** (placeholder debris, markdown fences, fiction KPIs)
- **Entropy-assisted** secret detection beyond static regex
- **Zero source upload** — scan runs in your GitHub runner
- Team dashboard proves ROI: *"We blocked 4 credential leaks this week"*

### Links

- Homepage: https://simplebeacon.ai
- Pricing: https://simplebeacon.ai/pricing
- Docs: https://github.com/simplebeacon/guardrails#readme
- Support: https://github.com/simplebeacon/guardrails/issues

---

## Categories (primary → secondary)

1. **Code quality** (primary)
2. **Security** (secondary)

Also acceptable: `Testing`, `Continuous integration`

---

## Search keywords / tags

`security`, `code-quality`, `pull-request`, `ai`, `credentials`, `secrets`, `compliance`, `gate`, `ci`, `github-actions`, `devops`, `static-analysis`

---

## Branding

| Field | Value |
|-------|-------|
| Icon | Shield (512×512 PNG, blue `#2563eb` on dark or white) |
| Color | `blue` |
| Author | `SimpleBeacon.ai` |

---

## Pricing model (Marketplace form)

- **Free action** — Community tier (no payment required to use the action)
- Paid Team features sold at https://simplebeacon.ai/pricing via Stripe (external)

---

## Version notes for v1.0.0

```
Initial Marketplace release.

- Composite action: diff-scoped scan, PR comment, merge gate, job summary
- Community sandbox (no token) + Team license token support
- Requires fetch-depth: 0 on checkout for PR diff scans
- Installs simplebeacon@latest from npm — no native compile dependencies
```

---

## Screenshots (recommended)

1. **PR comment** — AI Circuit Breaker summary with severity pills
2. **Failed check** — red X on PR with merge blocked
3. **Dashboard card** — "Merges Blocked This Week" metric
4. **Workflow YAML** — 8-line quickstart snippet

---

## Pre-publish checklist

- [ ] Public repo `simplebeacon/guardrails` pushed (not monorepo)
- [ ] Tag `v1.0.0` + floating `v1`
- [ ] Smoke test workflow green
- [ ] `simplebeacon@latest` on npm includes diff + telemetry
- [ ] Stripe `startup_monthly` ($49) and `growth_monthly` ($149) price IDs in production env
- [ ] Live verification PR on dummy repo (see LIVE-VERIFICATION.md)
