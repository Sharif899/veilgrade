# VeilGrade submission checklist

Hackathon: BNB Chain Privacy Hackathon on HackQuest. Track: NEAR Intents, Confidential Intents, $10,000 pool. Deadline: 15 January 2027 23:59 UTC, which is 16 January 2027 00:59 WAT.

Required links: project codebase, app website, X post introducing the product, video pitch. Plus track requirements on HackQuest.

States: built locally. Joined, deployed, demo uploaded, X post, submitted and verified live are parent browser steps.

## Form description

VeilGrade is confidential agent payment evaluation. An agent pays through a NEAR confidential intent, the evaluation request stays sealed with AES GCM in the browser, and only the score is disclosed. The live 1Click asset list verifies the BSC USDC asset. The quote payload routes to a CONFIDENTIAL_INTENTS recipient with a deadline window and refund binding. A SHA 256 commitment binds answers, nonce, recipient and a coarse amount bucket, so the exact amount never appears publicly. Eight golden tasks grade reasoning, format, grounding, safety and privacy with a plain reason per task and no model grading another model. A recorded live run from two real candidate agents loads in one press. Selective disclosure receipts at public, auditor and full levels carry a SHA 256 fingerprint, and a privacy leak score proves the public view exposes no amount, recipient, refund address, answers or nonce.

Security, tight by design: passphrases never stored or exported and cleared after sealing, sealed boxes refuse wrong passphrases and tampering, strict recipient and refund validation, exact answer set matching with size caps, exact base unit conversion, HTML escaping, replay guard claiming each commitment once, and no wallet, seed, private key or API key ever requested. Honest limits: executing a confidential swap needs a funded wallet and partner access to the private relay, so no mainnet payment is claimed. Replay storage is browser local. A fingerprint is integrity evidence, not a signature.

## Demo script

Show the live site. Press Load the recorded live run. Read the ranking and one audit row. Build a confidential intent with a refund address and passphrase. Show the public view, leak score and sealed request. Show the public receipt fingerprint. Close on the honest limits.

## X post draft

VeilGrade: confidential agent payment evaluation for the BNB Chain Privacy Hackathon. The agent pays through a NEAR confidential intent, the request stays sealed, only the score is disclosed. Live site and code links to add before posting.
