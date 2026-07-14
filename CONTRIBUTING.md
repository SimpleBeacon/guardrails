# Contributing to SimpleBeacon AI Guardrails

Thank you for your interest in improving SimpleBeacon! This repository contains the **GitHub Action wrapper** that invokes the SimpleBeacon CLI (`npx simplebeacon@latest`). The scan engine itself lives in the [main monorepo](https://github.com/simplebeacon/simplebeacon) and is published to npm.

## What you can contribute here

- **action.yml** — input definitions, step logic, branding
- **smoke-test.yml** — test coverage for the composite action
- **README.md** — documentation, examples, troubleshooting
- **Issue reports** — bugs, false positives, feature requests

## What belongs in the monorepo

- Scanner rule engines and pattern definitions
- CLI command logic (`scan`, `comment`, `init`)
- License token generation and validation
- Dashboard and web UI

## Pull request process

1. Fork this repository
2. Create a branch: `git checkout -b fix/my-improvement`
3. Make your changes to `action.yml`, workflows, or docs
4. Ensure `smoke-test.yml` passes on your fork
5. Open a PR with a clear description of what changed and why
6. Reference any related issues (`Closes #123`)

## Local testing

```bash
# Validate action.yml syntax
node -e "const y = require('js-yaml').load(require('fs').readFileSync('action.yml','utf8')); console.log('action.yml OK:', y.name)"

# Test the action in a real repo
# (Requires a GitHub repo with Actions enabled)
git init test-repo && cd test-repo
echo 'const AWS_KEY = "AKIAIOSFODNN7EXAMPLE";' > leak.js
# Create .github/workflows/test.yml referencing your fork
```

## Release process (maintainers only)

See [PUBLISH.md](./PUBLISH.md) for the full release checklist.

## Questions?

- Open an [issue](https://github.com/simplebeacon/guardrails/issues)
- Email: support@simplebeacon.ai
