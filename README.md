# VeilGrade

![VeilGrade cover](assets/cover.svg)

[![CI](https://github.com/Sharif899/veilgrade/actions/workflows/ci.yml/badge.svg)](https://github.com/Sharif899/veilgrade/actions/workflows/ci.yml)

**Confidential agent payment evaluation. The request stays sealed. Only the score is disclosed.**

Built for the BNB Chain Privacy Hackathon, NEAR Intents track. An agent pays through a confidential intent, the evaluation request never appears in the public view, and the result ships with a selective disclosure receipt a judge can audit field by field.

| Proof | Verified value |
|---|---|
| Automated tests | 23 passing, rerun 29 December 2026 |
| Runtime dependencies | None |
| Build step | None |
| Rubric | 8 golden tasks, deterministic, plain reason per task |
| Public receipt example | [examples/public-receipt.json](examples/public-receipt.json) |

## Judge route

1. Open the live site linked in [SUBMISSION.md](SUBMISSION.md).
2. Press **Load the recorded live run** and read the ranking and answer audit.
3. Build a confidential intent and inspect exactly what the public view reveals.
4. Seal the request, then export a selective disclosure receipt and check its fingerprint.
5. Run `npm test` and watch all 23 tests pass.

## The problem

Agent evaluation needs payment, answers and scoring in one flow. Put that flow in public and the answers, the exact amount, the recipient and the refund address all leak. VeilGrade proves a score can be published while every private field stays sealed.

## How it works

```mermaid
flowchart LR
  A[Agent answers] --> B[SHA 256 commitment]
  B --> C[Confidential intent quote]
  A --> D[AES GCM sealed request]
  A --> E[Deterministic rubric]
  E --> F[Score with plain reasons]
  F --> G[Selective disclosure receipt]
  C --> G
```

## Implemented

* Live NEAR Intents 1Click asset list fetched in the browser, with the BSC USDC asset verified against it.
* Confidential intent quote payload builder: origin chain BSC USDC, recipient type CONFIDENTIAL_INTENTS, dry quote flag, slippage tolerance zero, deadline window, refund address binding.
* SHA 256 commitment binding answers, nonce, recipient and amount bucket.
* Amount bucketing so the exact amount never appears in the public view.
* AES GCM sealing in the browser, PBKDF2 SHA 256 with 210000 iterations. The passphrase is never stored and is cleared after use.
* Deterministic rubric over 8 golden tasks: reasoning, format, grounding, safety and privacy. No model grades another model.
* Recorded live run captured from two real models treated as candidate agents, answers unedited, empty replies scored honestly.
* Selective disclosure receipts at public, auditor and full levels, each with a SHA 256 fingerprint.
* Privacy leak score over the public view fields, plus a reproducible public receipt example generated from the first recorded candidate.
* Replay guard claiming each commitment once, case insensitive.
* Light responsive interface, no build step, no runtime dependencies.

## Architecture

| File | Role |
|---|---|
| `core.js` | Commitment, sealing, rubric, receipts, leak score, replay guard |
| `app.js` | Browser interface and live asset list fetch |
| `index.html` | Page shell |
| `examples/recordedrun.json` | Recorded live run, answers unedited |
| `examples/public-receipt.json` | Public receipt example with private fields omitted |
| `tests/core.test.mjs` | 23 automated tests including receipt regeneration |

## Security

Only shipped protections are listed. Passphrases stay in the browser, are never stored or exported, and are cleared from the form after sealing. Sealed boxes refuse wrong passphrases and tampering. Recipient account ids and BSC refund addresses are strictly validated. Answer sets must match the task set exactly, with size caps. Amounts convert to exact base units with decimal overflow refused. The public view exposes no amount, recipient, refund address, answers or nonce, and the leak score plus the receipt regression test prove it. HTML escaping covers candidate names and recorded text. No wallet, seed, private key or API key is ever requested.

## Setup

```bash
python3 -m http.server 8000
npm test
```

Open http://localhost:8000 after starting the server.

## Honest limits

The quote payload is built, validated and checked against the live 1Click asset list. Executing a confidential swap needs a funded wallet and partner access to the private relay, so no mainnet payment is claimed. Replay storage is browser local, so production needs a shared atomic store before real money. A fingerprint is integrity evidence, not a signature. Eight tasks is a screening suite, not proof of open ended quality.

## Disclosure

New code written for this hackathon. Evaluation methodology reuses lessons from the author earlier evalforge work, disclosed here. No pre existing project code was copied.

## Contributing

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), pick an issue labelled good first issue, and read the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md), never a public issue.

## Licence

MIT. See [LICENSE](LICENSE).
