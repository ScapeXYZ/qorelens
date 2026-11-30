# Testing and reproduction

## Quick evaluation

Follow the [judge walkthrough](../JUDGE_TEST.md) for a wallet-free evaluation. No local installation, wallet extension or testnet funds are required.

## Developer setup

Use a separate checkout with LF line endings.

    git -c core.autocrlf=false clone https://github.com/ScapeXYZ/qorelens.git
    cd qorelens
    npm ci
    npm run build
    npm run lint
    npm run format:check
    npm test
    npx playwright install chromium
    npm run test:browser
    forge test -vv

Build before running tests that depend on generated assets.

### Verified environment

| Tool     | Tested version |
| -------- | -------------- |
| Git      | 2.55.0         |
| Node.js  | 24.14.1        |
| npm      | 11.18.0        |
| Foundry  | 1.7.1          |
| Gitleaks | 8.30.1         |

These are tested versions, not minimum requirements.

### Windows line endings

Git configurations with core.autocrlf=true may convert LF files to CRLF, causing formatting warnings and different hashes for copied text assets.

For formatting checks on an existing CRLF checkout:

    npm run format:check -- --end-of-line auto

For byte-for-byte asset reproduction, use an LF checkout.

## Automated test coverage

| Suite      | Fresh audit result |
| ---------- | ------------------ |
| Vitest     | 16/16 passed       |
| Playwright | 6/6 passed         |
| Foundry    | 2/2 passed         |
| Total      | 24/24 passed       |

Browser tests cover fixture verification, report export, responsive layouts, accessibility checks, mock-provider rejection and historical report handling.

Foundry tests were executed locally and are not part of the frozen Pages CI workflow.

Automated fixture tests do not replace live wallet or blockchain evidence.

## Frozen deployment and reproducibility

The [frozen release](https://github.com/ScapeXYZ/qorelens/tree/v1.0.0) remains unchanged.

The final audit confirmed:

- All eight hosted application assets match the frozen manifest.
- All eight assets rebuilt from commit cf2f46e with LF line endings match the frozen deployment.
- Generated build metadata contains timestamps and commit information. The complete generated manifest is therefore not expected to be identical.

See the [final audit record](../evidence/final-audit-20261201.md), [original live-integrity record](../evidence/live-integrity-20261124-015741-452.json) and [close-out ledger](../evidence/closeout-ledger.md).

### Check the deployed bundle

Git Bash:

    curl -fLsS https://scapexyz.github.io/qorelens/app.js -o app.js
    sha256sum app.js

PowerShell:

    curl.exe -fLsS https://scapexyz.github.io/qorelens/app.js -o app.js
    Get-FileHash -Algorithm SHA256 -LiteralPath ./app.js

Expected SHA-256:

    014ea592456d5a74a989f3f9da0158afb6609defebc7e7c950fc1f61544daa60

Compare the other assets against the [published build manifest](https://scapexyz.github.io/qorelens/build.json).

## Report integrity

The [report importer](../src/report/integrity.mjs#L88) separates the integrity block. The [canonicalizer](../src/report/integrity.mjs#L14) recursively sorts object keys, preserves array order and serializes the remaining values as JSON. SHA-256 is computed over the resulting UTF-8 bytes.

A matching digest establishes consistency with the stored digest. It does not authenticate the author, prove the observations are true or establish that the producing page was unmodified.

Imported reports are historical evidence and do not replace the current live verification matrix.

## Security checks

    gitleaks git --redact --log-opts="--all" .
    npm audit --audit-level=low
    npm audit --omit=dev --audit-level=low

The final audit reported no detected Git-history secrets and no known dependency vulnerabilities. These checks are limited to their configured detection rules and available advisory data.

## Historical diagnostic command

The package.json diag command references a feasibility diagnostic script that is not available in the public checkout. It is not required for the supported application build, automated tests or judge evaluation.

## CI and evidence

- [Frozen Pages CI run](https://github.com/ScapeXYZ/qorelens/actions/runs/45053626379)
- [Acceptance manifest](../evidence/acceptance-manifest.json)
- [Final audit record](../evidence/final-audit-20261201.md)
- [Judge walkthrough](../JUDGE_TEST.md)
