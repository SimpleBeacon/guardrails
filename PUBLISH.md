# GitHub Marketplace Publication Guide

Use this checklist when pushing `simplebeacon-guardrails-public/` to **github.com/simplebeacon/guardrails**.

## 1. Create the public repository

```bash
cd simplebeacon-guardrails-public
git init
git add action.yml README.md LICENSE .github/
git commit -m "Initial SimpleBeacon AI Guardrails action for Marketplace"
git branch -M main
git remote add origin git@github.com:simplebeacon/guardrails.git
git push -u origin main
```

Do **not** push the monorepo. This folder is the entire public product surface.

## 2. Tag a release

Marketplace actions resolve from semver tags:

```bash
git tag v1.0.0
git push origin v1.0.0
git tag v1
git push origin v1 --force   # floating major tag for @v1 consumers
```

## 3. Enable GitHub Marketplace listing

1. Open **Settings → Actions → General** — allow GitHub Actions
2. Open **Releases → Draft new release** on `v1.0.0`
3. Check **Publish this Action to the GitHub Marketplace**
4. Fill listing:
   - **Name:** SimpleBeacon AI Guardrails
   - **Category:** Code quality (primary), Security (secondary)
   - **Icon:** 512×512 PNG shield logo
   - **Description:** The AI Circuit Breaker for PRs
   - **Homepage:** https://simplebeacon.ai
   - **Pricing:** Free action; paid Team tier via simplebeacon.ai

## 4. Configure repository secrets (maintainers only)

| Secret | Purpose |
|--------|---------|
| `SIMPLEBEACON_LICENSE_TOKEN` | Enables paid-tier telemetry smoke job |

## 5. Verify smoke tests pass

After push, confirm `.github/workflows/smoke-test.yml`:

- **gate-blocks-intentional-leak** — passes (expects action failure on fixture)
- **validate-action-metadata** — passes

## 6. Stripe ↔ license token mapping (production)

Wire checkouts on simplebeacon.ai before first customer:

| Customer offer | Stripe product key | Env var for Price ID |
|----------------|-------------------|----------------------|
| $49/mo Team Guardrails | `startup_monthly` | `STRIPE_PRICE_ID_STARTUP_MONTHLY` |
| $149/mo Team Growth | `growth_monthly` | `STRIPE_PRICE_ID_GROWTH_MONTHLY` |

Webhook at `/api/simplebeacon/billing/webhook` issues `SIMPLEBEACON_LICENSE_TOKEN` via email.

## 7. npm dependency

The action installs `simplebeacon@latest` from npm. Before Marketplace launch:

```bash
cd packages/simplebeacon-cli
npm publish   # ensure latest gate/diff/telemetry code is on npm
```

## 8. Post-launch

- [ ] Add Marketplace badge to simplebeacon.ai homepage
- [ ] Pin quickstart in docs navigation
- [ ] Run [LIVE-VERIFICATION.md](./LIVE-VERIFICATION.md) on a dummy customer repo
- [ ] Monitor first 10 installs for `fetch-depth: 1` support tickets
