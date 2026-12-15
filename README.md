# VeilGrade

**Confidential agent payment evaluation — BNB Chain Privacy Hackathon · NEAR Intents track**

The agent pays through a confidential intent. The request stays sealed. Only the score is disclosed.

VeilGrade lets an AI agent pay for an evaluation without exposing who paid, what was asked, or the exact underlying grade. A salted SHA-256 commitment is created locally in the browser; a verifier learns only that a public threshold was cleared. Payment is expressed as a NEAR Intent — the user states the desired outcome (asset delivered on BNB Chain to a BSC wallet) and solvers compete to fulfil it cross-chain, avoiding a direct payer-to-recipient trail.

## Links
- Demo video: https://youtu.be/A2s4s75leTE
- Live app: deployed on Vercel from this repository (see HackQuest submission)
- Hackathon: https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon (NEAR Intents track)

## How it works
1. Enter an exact grade / score and a public threshold — hashing happens locally, the exact value never leaves the browser.
2. Share only the commitment and the public claim (score ≥ threshold).
3. Build a NEAR Intent: origin chain → BNB Chain, destination asset (BNB / USDT / USDC), amount and recipient BSC wallet.
4. Connect an EVM wallet (BNB Chain, chainId 56) to use your own recipient address.

## Run locally
Open `index.html` in a browser — no build step. Deployed as a static site on Vercel.

## Team
- Telegram: @Nino891
- BSC wallet: `0xF2EE634847d39161ec7De7879d7d0d241B932Ad4`
