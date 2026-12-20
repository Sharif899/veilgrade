# VeilGrade

[![CI](https://github.com/Sharif899/veilgrade/actions/workflows/ci.yml/badge.svg)](https://github.com/Sharif899/veilgrade/actions/workflows/ci.yml)

Confidential agent payment evaluation for the BNB Chain Privacy Hackathon, NEAR Intents track.

An agent pays through a confidential intent. The evaluation request stays sealed. Only the score is disclosed.

## Judge route

Open the live site, press **Load the recorded live run**, read the ranking and answer audit, then build a confidential intent and inspect exactly what the public view reveals. Seal the request and export a selective disclosure receipt.

## Implemented

- Live NEAR Intents 1Click asset list fetched in the browser, with the BSC USDC asset verified against it.
- Confidential intent quote payload builder: origin chain BSC USDC, recipient type CONFIDENTIAL_INTENTS, dry quote flag, slippage tolerance zero, deadline window, refund address binding.
- SHA 256 commitment binding answers, nonce, recipient and amount bucket.
- Amount bucketing so the exact amount never appears in the public view.
- AES GCM sealing of the evaluation request in the browser, PBKDF2 SHA 256 with 210000 iterations, passphrase never stored and cleared after use.
- Deterministic rubric over 8 golden tasks: reasoning, format, grounding, safety and privacy. A plain reason per task. No model grades another model.
- Recorded live run captured from two real models treated as candidate agents, answers unedited, empty replies scored honestly.
- Selective disclosure receipts at public, auditor and full levels, each with a SHA 256 fingerprint.
- Privacy leak score over the public view fields.
- Replay guard claiming each commitment once, case insensitive.
- Light responsive interface, no build step, no runtime dependencies.

## Security, tight by design

Only shipped protections are listed. Passphrases stay in the browser, are never stored or exported, and are cleared from the form after sealing. Sealed boxes refuse wrong passphrases and tampering. Recipient account ids and BSC refund addresses are strictly validated. Answer sets must match the task set exactly, with size caps. Amounts convert to exact base units with decimal overflow refused. The public view exposes no amount, recipient, refund address, answers or nonce, and the leak score proves it. HTML escaping covers candidate names and recorded text. No wallet, seed, private key or API key is ever requested.

Honest limits: the quote payload is built, validated and checked against the live 1Click asset list. Executing a confidential swap needs a funded wallet and partner access to the private relay, so no mainnet payment is claimed. Replay storage is browser local, so production needs a shared atomic store before real money. A fingerprint is integrity evidence, not a signature. Eight tasks is a screening suite, not proof of open ended quality.

## Run

Open `index.html` through any static server. Tests: `npm test`.

## Disclosure

New code written for this hackathon. Evaluation methodology reuses lessons from the author's earlier evalforge work, disclosed here. No pre existing project code was copied.

## Proof

The test suite holds 21 automated tests, verified passing locally on 20 December 2026 with `npm test`. Continuous integration runs the same suite plus a syntax check on every push and pull request, so the badge above is the live result, not a claim.

## Contributing

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), pick an issue labelled good first issue, and read the [Code of Conduct](CODE_OF_CONDUCT.md). Security reports go through [SECURITY.md](SECURITY.md), never a public issue.

## Licence

MIT. See [LICENSE](LICENSE).
