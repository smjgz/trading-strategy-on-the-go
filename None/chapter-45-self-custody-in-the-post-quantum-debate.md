# Chapter 45 · Self-custody in the post-quantum debate

The December sell-off was driven by fear that future quantum computers, perhaps helped by AI, could break the signatures that protect crypto wallets. The threat is real in the long run and the response is a slow migration, not a panic. This chapter explains why today's wallet cryptography is vulnerable, how lattice-based and hash-based signatures avoid the weakness, what the switch costs, and why the sensible middle stage is to run old and new signatures side by side. It is general guidance, not security advice for a specific setup.

## 45.1 What is actually at risk

Bitcoin and Ethereum wallets sign with elliptic-curve cryptography on the secp256k1 curve. A private key is a large secret number; the public key is a point on the curve obtained by "multiplying" a fixed starting point by that number. Going forward is easy; going back, from the public key to the private key, is the elliptic-curve discrete logarithm problem. For an ordinary computer it takes about 2^128 steps, far beyond any machine that will ever be built. That one-way property is the whole security of a wallet.

- **A quantum computer changes the arithmetic, not the curve.** Shor's algorithm solves the discrete logarithm in a number of steps that grows only polynomially with the key size. In March 2026 Google researchers, with co-authors from the Ethereum Foundation and Stanford, estimated that breaking a secp256k1 key needs at most about 1,200–1,450 error-corrected (logical) qubits and 70–90 million Toffoli gates, which on superconducting hardware could run in minutes with fewer than half a million physical qubits. An IonQ paper put a slower trapped-ion design at about 20,000 physical qubits and roughly 26 days per key.
- **No such machine is known to exist.** Today's largest machines are far from these error-corrected sizes, and expert timelines range from about five years to decades. The estimates have fallen roughly twentyfold in a few years, which is why the migration has started now.
- **Long exposure.** A public key that is already visible on-chain can be attacked at leisure. For many address types it appears when you first spend from the address; Taproot outputs and very old pay-to-public-key outputs show it from the start; on Ethereum it can be recovered from any transaction the account has sent. About a third of all bitcoin sat in addresses with exposed public keys in late 2026, according to Glassnode data.
- **Short exposure, or on-spend attacks.** Even an unused address reveals its public key the moment its owner spends. A fast enough quantum computer could derive the key while the transaction waits for a block and broadcast a competing one. Hiding the public key until spending therefore buys time, but only post-quantum signatures close this gap.

## 45.2 Why elliptic curves fall and lattices do not

Shor's algorithm works because the elliptic-curve problem hides a perfectly regular, repeating pattern: adding the starting point to itself over and over cycles through the curve with a fixed period. A quantum computer can measure that period directly, with a quantum Fourier transform, and the period gives away the private key. RSA falls for the same reason. Post-quantum signatures are built on problems with no such pattern.

| Family | Example standards | Hard problem, in plain words | Best known quantum attack |
|---|---|---|---|
| Elliptic curves (today) | ECDSA, Schnorr on secp256k1 | Find the number that produced a given curve point | Shor's algorithm: breaks it outright |
| Lattices | ML-DSA (FIPS 204, formerly Dilithium); FN-DSA (Falcon) | Solve a large system of linear equations that has small random errors added; or find a very short vector in a huge grid | Only modest speed-ups; covered by choosing larger parameters |
| Hashes | SLH-DSA (FIPS 205, formerly SPHINCS+); XMSS | Reverse a cryptographic hash function | Grover's search: a square-root speed-up, covered by longer hashes |

- **The noise is the defence.** In a lattice scheme the public key is built from equations of the form "matrix times secret plus a small error". Without the errors, ordinary algebra would recover the secret; with them, the best known classical and quantum attacks have to search an enormous space of nearby grid points. The errors destroy the clean periodic structure that Shor's algorithm needs, and decades of research have found no quantum shortcut beyond small constant-factor gains.
- **Hash-based signatures rely on even less.** They assume only that the hash function cannot be reversed, which is the same assumption the blockchains already make for mining and addresses. That makes them the most conservative choice, at the price of large signatures. Ethereum's research favours hash-based schemes for its validators and accounts for this reason.
- **Newer maths carries its own risk.** Lattice schemes have had about a decade of intensive public review, not the four decades behind elliptic curves. Some earlier post-quantum candidates were broken by ordinary computers during the NIST competition, and the December 2026 scare was partly about claimed theoretical weaknesses in post-quantum maths. This is the main reason for running both kinds of signature in parallel (45.4).

## 45.3 What the switch costs

| Signature scheme | Public key | Signature | Signature vs today |
|---|---|---|---|
| Schnorr / ECDSA on secp256k1 (today) | 32–33 bytes | 64–72 bytes | 1× |
| FN-DSA-512 (Falcon, lattice) | 897 bytes | about 666 bytes | about 10× |
| ML-DSA-44 (lattice, NIST level 2) | 1,312 bytes | 2,420 bytes | about 38× |
| ML-DSA-65 (lattice, NIST level 3) | 1,952 bytes | 3,309 bytes | about 52× |
| SLH-DSA-128s (hash-based) | 32 bytes | 7,856 bytes | about 120× |
| Hybrid: ECDSA + ML-DSA-44 | about 1,345 bytes | about 2,490 bytes | about 39× |

- **Block space and fees.** Signatures are most of the data in a typical transaction input, so a lattice signature makes a simple payment tens of times larger. On a fee market that means higher fees per transaction or fewer transactions per block, unless signatures are aggregated or compressed.
- **Verification cost.** ML-DSA verification is fast on ordinary processors, but inside a smart-contract virtual machine it is expensive: Vitalik Buterin put ECDSA verification at about 3,000 gas against roughly 200,000 for quantum-resistant checks, and Ethereum's plan relies on aggregating many signatures into one STARK proof to keep costs down.
- **Wallets and signers.** Keys and signatures tens of times larger need more memory on hardware wallets, slower signing on small chips, and several QR frames instead of one for air-gapped signers. Exchanges, custodians and banks must re-issue keys and change backup procedures, which is where most of the real-world time goes.
- **The coordination cost.** Every holder must move coins to new addresses, and coins whose owners never do, including lost coins, raise a hard political question about whether they should eventually be frozen. That debate, not the maths, is why Bitcoin moves slowly.

## 45.4 The mid-term goal: both signatures in parallel

![Figure 45.1. The migration in phases. The middle stage, where a spend needs both an elliptic-curve and a post-quantum signature, protects against a quantum computer and against a flaw in the new maths at the same time.](../images/pq_migration.png)

*Figure 45.1. The migration in phases. The middle stage, where a spend needs both an elliptic-curve and a post-quantum signature, protects against a quantum computer and against a flaw in the new maths at the same time.*

The safest path is not to jump from old cryptography to new, but to require both for a while. A hybrid account or output is spent only with a valid elliptic-curve signature **and** a valid post-quantum signature over the same transaction. An attacker then has to break both: a quantum computer defeats the first but not the second, and an unexpected flaw in the lattice maths defeats the second but not the first. Banks and internet standards are taking the same route with "composite" certificates and hybrid key exchange.

- **Phase 1, opt-in post-quantum types.** Bitcoin's BIP-360 (draft) proposes a Pay-to-Merkle-Root output that removes Taproot's exposed key path and leaves room for post-quantum signature scripts in a later soft fork. Ethereum's Foundation backs its Hegotá upgrade for the first quarter of 2027, with opt-in post-quantum accounts and a new transaction format; smart-contract wallets can already experiment through account abstraction.
- **Phase 2, both in parallel.** Script paths (Bitcoin) and smart accounts (Ethereum) can require two signatures. The cost is the sum of both, which is a small premium over the post-quantum signature alone. The design has to bind the two signatures together so that neither can be stripped off and reused, a subtlety covered by the internet standards on hybrid signatures.
- **Phase 3, legacy sunset.** Bitcoin's BIP-361 (draft) sketches a pre-announced end to spending with old signatures, pushing holders to move. Outside crypto, the US standards body NIST finalised its plan in October 2026: quantum-vulnerable public-key algorithms are deprecated after 2030 and disallowed after 2035, with US federal systems moving signatures by the end of 2031.
- **Phase 4, post-quantum only.** Once the new schemes have years of public scrutiny and the old ones are retired, the elliptic-curve half can be dropped to save space.

## 45.5 Sensible habits now

- **Avoid address reuse** for long-term holdings: receive to a fresh address and move change to fresh addresses. It keeps public keys hidden until you spend.
- **Follow the migration plans** of the chains you hold. When post-quantum or hybrid address types reach mainnet and your wallet supports them, moving long-term holdings to them will be the main step; prefer hybrid types while they exist.
- **Do not jump to unaudited "quantum-safe" coins or wallets.** New signature code is where early bugs live. Wait for the chain's own release and for established wallet and hardware vendors to support it.
- **Keep today's real risks first.** Phishing, malware, fake support and seed-phrase theft are far more likely than a quantum attack. A hardware wallet and a seed phrase kept offline protect against those now.
- **Expect scams to use the fear.** 'Move your coins to this quantum-safe wallet now' messages are a predictable attack. Genuine migrations are announced by the chain's own developers and wallets, never by urgent DMs.
- **Keep it in the thesis checklist.** Milestones such as Hegotá shipping or a Bitcoin post-quantum signature proposal reaching consensus remove an overhang; a practical attack on unmigrated cryptography would be a 'wrong if' signal (Chapters 43 and 14). A headline is neither.

> **In one line.** Elliptic curves fall to Shor's algorithm because their hidden pattern is regular; lattice and hash-based signatures avoid it at a cost of signatures tens of times larger. Until the new maths has aged, the safe middle stage is to require both, and a holder's job is to avoid address reuse, follow the chain's own migration, and ignore urgent 'quantum-safe' offers.

Sources: Babbush et al. (Google, EF, Stanford), March 2026 · Häner et al. (IonQ), ePrint 2026/1916 · BIP-360 explainer (Glassnode exposure data) · Bitcoin Magazine, BIP-360 · The Block, BIP-361 · PostQuantum, Hegotá Q1 2027 · KuCoin, Buterin roadmap · FIPS 203–205 size reference · NIST IR 8547 final · RFC 9955, hybrid signatures
