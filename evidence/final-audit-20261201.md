# Final submission verification record

## Audit scope

- Execution date: 30 November 2026 (WAT).
- Public repository: ScapeXYZ/qorelens.
- Audited commit: cf2f46ec48c00397aefe21dddf542c763ced05d5.
- Frozen application release: v1.0.0.
- Execution environment: separate Windows clean checkouts.
- Method: human-executed commands with ChatGPT-assisted assessment.

## V1 - Build and automated testing

| Check                   | Result       |
| ----------------------- | ------------ |
| Public repository clone | PASS         |
| npm ci                  | PASS         |
| Application build       | PASS         |
| Lint                    | PASS         |
| Prettier on LF checkout | PASS         |
| Vitest                  | 16/16 passed |
| Playwright              | 6/6 passed   |
| Foundry                 | 2/2 passed   |
| Total automated tests   | 24/24 passed |

The initial Windows checkout converted LF to CRLF. Prettier passed with automatic line-ending detection. A separate LF checkout passed the standard formatting command without modification.

Foundry tests were executed locally, not in the frozen Pages CI workflow.

## V2 - Deployment integrity and reproduction

Frozen deployment commit:

    613335b03e1c95b587a67fada29031ed415e17de

Frozen build fingerprint:

    c0384c3b74aa4495e8d221058d85a68db23f2c250e3664c362a7385be28e4fb4

| Asset                    | Live SHA-256 match | LF rebuild match |
| ------------------------ | ------------------ | ---------------- |
| index.html               | PASS               | PASS             |
| app.js                   | PASS               | PASS             |
| app.css                  | PASS               | PASS             |
| verifier.js              | PASS               | PASS             |
| public-vectors.json      | PASS               | PASS             |
| plex-sans.woff2          | PASS               | PASS             |
| plex-sans-semibold.woff2 | PASS               | PASS             |
| plex-mono.woff2          | PASS               | PASS             |

All eight deployed application assets matched the published frozen manifest.

All eight locally rebuilt assets also matched that manifest using an LF checkout.

The initial CRLF checkout matched five of eight assets. The three copied text assets differed. The LF checkout resolved all three mismatches.

This demonstrates application asset reproducibility in the tested environment, not identical timestamp-dependent build metadata.

## V3 - Blockchain verification

Fresh read-only RPC verification returned exit code 0, with five checks passing.

| Observation                | Result                         |
| -------------------------- | ------------------------------ |
| Native network             | qorechain-diana                |
| EVM chain ID               | 9800                           |
| Transaction inclusion      | Confirmed                      |
| Transaction execution code | 0                              |
| Historical account state   | Matched                        |
| Nonce transition           | 6 to 7                         |
| Transfer amount            | 1 uqor                         |
| Transaction fee            | 0.06 QOR                       |
| Hybrid verification event  | Chain-observed verified status |

Transaction hash:

    5216F3E05807BDEBD8E843E831635FE60316D294FE94DE03690F3C5D520D8DDE

No new transaction was signed or broadcast during the audit.

The hybrid transaction signature was not independently cryptographically verified.

## V4 - Security and dependency checks

| Check                     | Result                                | Exit code |
| ------------------------- | ------------------------------------- | --------- |
| Gitleaks Git history scan | 12 commits scanned; no leaks detected | 0         |
| npm audit                 | 0 reported vulnerabilities            | 0         |
| npm audit --omit=dev      | 0 reported vulnerabilities            | 0         |

These results are limited to the configured secret-detection rules and available dependency advisories. They do not establish the absence of all security vulnerabilities.

## Evidence and reproduction

- [Testing instructions](../docs/TESTING.md)
- [Judge walkthrough](../JUDGE_TEST.md)
- [Recorded demo report](video-session.json)
- [Original RPC verification](video-session-rpc-verification.json)
- [Acceptance manifest](acceptance-manifest.json)
- [Frozen CI run](https://github.com/ScapeXYZ/qorelens/actions/runs/45053626379)
- [Published build manifest](https://scapexyz.github.io/qorelens/build.json)

This document summarizes the observed host audit results. It is not a signed third-party attestation.

## Claim boundaries

- Independent cryptographic verification applies to the fixed-message signature.
- Hybrid transaction outcomes remain chain-observed.
- Provider announcement checks do not authenticate wallet extensions cryptographically.
- Report digests establish consistency, not authorship or authenticity.
- Repository notices do not establish complete distribution-license compliance.
- No application source changes, new wallet operations or redeployment were performed during V1 through V4.

This record covers V1 through V4 only. Documentation review, UI assessment, competitor review and final requirements assessment are separate gates.
