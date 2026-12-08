# Chapter 27 · Self-custody in the post-quantum debate

The December sell-off was driven by fear that future quantum computers, perhaps helped by AI, could break the signatures that protect crypto wallets. The threat is real in the long run and the response is a slow migration, not a panic. This chapter covers what a holder can sensibly do. It is general guidance, not security advice for a specific setup.

## 27.1 What is actually at risk

- Bitcoin and Ethereum wallets sign with elliptic-curve cryptography. A large enough quantum computer could, in principle, work out a private key from a public key. No such machine is known to exist today.
- A public key is exposed once it appears on-chain. For many address types that happens when you first spend from the address; some older and some newer formats expose it from the start. On Ethereum, an account's public key can be recovered from any transaction it has sent.
- So the coins most exposed in such a scenario are those in addresses whose public keys are already visible.

## 27.2 Sensible habits now

- **Avoid address reuse** for long-term holdings: receive to a fresh address and move change to fresh addresses.
- **Follow the migration plans** of the chains you hold. When post-quantum address types arrive, moving long-term holdings to them will be the main step.
- **Keep today's real risks first.** Phishing, malware, fake support and seed-phrase theft are far more likely than a quantum attack. A hardware wallet and a seed phrase kept offline protect against those now.
- **Expect scams to use the fear.** 'Move your coins to this quantum-safe wallet now' messages are a predictable attack. Genuine migrations are announced by the chain's own developers and wallets, never by urgent DMs.
- **Keep it in the thesis checklist.** A practical attack on unmigrated cryptography would be a 'wrong if' signal (Chapters 19 and 21); a headline is not.

> **In one line.** Do not reuse addresses, follow the chain's own migration plans, and treat urgent 'quantum' messages as scams until proven otherwise.
