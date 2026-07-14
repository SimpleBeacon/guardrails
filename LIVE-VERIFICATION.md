# Live Verification — Before First Paying Customer

Run this on a **dummy repository** (not your monorepo) with the Marketplace action installed.

## Prerequisites

- [ ] `simplebeacon/guardrails@v1` published and smoke tests green
- [ ] `simplebeacon@latest` on npm includes diff scan + telemetry
- [ ] Stripe `$49` and `$149` checkouts live on simplebeacon.ai
- [ ] Test license token in `SIMPLEBEACON_LICENSE_TOKEN` secret

## Workflow (copy to dummy repo)

```yaml
name: SimpleBeacon Live Verification

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: simplebeacon/guardrails@v1
        with:
          license-token: ${{ secrets.SIMPLEBEACON_LICENSE_TOKEN }}
          fail-on: high
          full-scan: false
```

## Sanity checklist

```
┌────────────────────────────────────────────────────────┐
│             LIVE VERIFICATION SANITY CHECK             │
├────────────────────────────────────────────────────────┤
│ 1. Open PR introducing an intentional leak/bug         │
│    └── Add fake AWS key pattern in a new .js file      │
├────────────────────────────────────────────────────────┤
│ 2. Verify GitHub Action exit behavior                  │
│    └── Exit code 1 — merge button blocked              │
├────────────────────────────────────────────────────────┤
│ 3. Verify PR comment                                   │
│    └── AI Circuit Breaker comment with file + severity │
├────────────────────────────────────────────────────────┤
│ 4. Check centralized web dashboard                     │
│    └── "Merges Blocked This Week" increments by +1     │
├────────────────────────────────────────────────────────┤
│ 5. Merge a clean PR (no findings)                      │
│    └── Exit code 0 — gate passes                       │
└────────────────────────────────────────────────────────┘
```

## Expected dashboard snapshot (Team tier)

After step 4, [simplebeacon.ai/dashboard](https://simplebeacon.ai/dashboard) should show:

| Metric | Expected |
|--------|----------|
| `total_scans` | +1 per CI run |
| `gates_tripped` | +1 when gate fails |
| `criticals_blocked` | ≥1 if critical severity triggered |
| `merges_blocked_this_week` | Matches failed gate count |

## Rollback criteria

Do **not** share Marketplace link with customers if:

- Gate passes on intentional credential leak
- Invalid token does not fail closed
- Paid token does not increment dashboard metrics within 60 seconds
- PR comment missing on `pull_request` events

## Sign-off

| Role | Name | Date | Pass |
|------|------|------|------|
| Engineering | | | ☐ |
| GTM / Sales | | | ☐ |
