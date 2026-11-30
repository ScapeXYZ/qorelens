# AI usage and human oversight

QoreLens was developed through an AI-assisted engineering workflow with human-controlled acceptance gates, real testnet execution and evidence-based review.

AI produced most repository code and documentation drafts under human direction. AI assistance accelerated implementation, research and documentation. It did not substitute for actual wallet interactions, blockchain responses or automated test execution.

## Contributor responsibilities

| Contributor                       | Contribution                                                                                                    | Supporting artifact                                                                                       |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Codex                             | Application implementation, cryptographic verification, automated tests, CI and documentation drafts            | [Source](src/), [Tests](test/), [Build script](scripts/build.mjs)                                         |
| Claude                            | Product direction, acceptance gates, competitor research and review of relayed evidence                         | [Acceptance manifest](evidence/acceptance-manifest.json), [Close-out ledger](evidence/closeout-ledger.md) |
| ChatGPT                           | Execution guidance, repository inspection, verification-result assessment and final documentation improvements  | [Testing guide](docs/TESTING.md), [Final audit](evidence/final-audit-20261201.md)                         |
| Grok                              | Competitive research and candidate recommendations during product selection                                     | Contribution disclosed by the human operator; no code contribution claimed                                |
| Human developer and project owner | Product selection, approvals, wallet operations, testnet execution, host verification and publication decisions | [Demo report](evidence/video-session.json), [RPC evidence](evidence/video-session-rpc-verification.json)  |

The artifacts above support the resulting engineering work. They do not independently establish which AI generated every individual line of code.

Claude reviewed evidence relayed by the developer and did not directly operate the repository, wallet or chain during the recorded implementation workflow. Phase 0 evidence is explicitly identified as replayed.

## Engineering workflow

1. The human selected the product and approved its scope.
2. Claude defined product direction and acceptance gates.
3. Codex implemented the approved technical work.
4. The human operated wallets and executed live testnet sessions.
5. ChatGPT assisted with evidence assessment and verification guidance.
6. The human approved publication after reviewing the results.

## Evidence-backed outcomes

| Engineering outcome                        | Evidence                                                                   |
| ------------------------------------------ | -------------------------------------------------------------------------- |
| Independent message signature verification | [Recorded demo](evidence/video-session.json)                               |
| Five modified inputs rejected              | [Verifier source](src/verify/), [Demo report](evidence/video-session.json) |
| Blockchain transaction observation         | [Saved RPC verification](evidence/video-session-rpc-verification.json)     |
| Frozen application release                 | [v1.0.0](https://github.com/ScapeXYZ/qorelens/tree/v1.0.0)                 |
| Automated build and test execution         | [Pages CI](https://github.com/ScapeXYZ/qorelens/actions/runs/45053626379)  |
| Fresh public-repository audit              | [Final audit record](evidence/final-audit-20261201.md)                     |

## Human control and claim boundaries

- AI-generated code and documentation were subject to human review and acceptance gates.
- Live wallet operations were performed by the human operator.
- Fixture tests and historical replays are distinguished from live observations.
- Only the fixed-message signature is independently cryptographically verified.
- Hybrid transaction outcomes remain chain-observed.
- Report digests establish integrity, not authorship or authenticity.
- The rejected UI candidate is excluded from the submitted release.

## Final documentation audit

The final documentation round used ChatGPT-assisted repository review and human-executed PowerShell verification.

No additional application implementation, wallet transactions or redeployment was required for this round.

The frozen release remains the submitted application. Documentation improvements do not change its runtime behavior.

AI assistance is disclosed here to make the development process transparent, not to claim autonomous execution or independently authenticated AI authorship.
