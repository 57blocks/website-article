---
published: false
title: "Migrating Web3 Projects to Post-Quantum Cryptography: The Current State and the Roadmap Ahead"
author:
  [
    "Diogo Silveira",
    "Wei Wang",
    "Bin Li",
    "Leo Meng",
    "Eva Song",
  ]
createTime: 2026-12-17
categories: ["engineering"]
subCategories: ["Blockchain & Web3"]
tags: ["Post-Quantum Cryptography", "Security", "Web3", "Blockchain", "FinTech"]
landingPages: ["Blockchain"]
thumb: "./thumb.png"
thumb_h: "./thumb_h.png"
intro: "Chains, custodians and regulators accelerated their post-quantum plans in December 2026. Here's where the ecosystem stands, where your project is exposed, and the roadmap we're using to migrate production Web3 systems today."
---

*Last updated: 16 December 2026. Post-quantum news moves weekly, and so does this article.*

## 1. The current state: why December 2026 changed the timeline

Until recently, post-quantum cryptography (PQC) was a 2030s problem: wait for a large quantum computer, then migrate. December 2026 changed that, and the trigger wasn't a quantum computer.

On 2 December, the White House Office of the National Cyber Director, the NSA and CISA stated that American AI companies (the statement calls them "SI companies") had "disclosed discoveries that impact the security of some cryptography currently in use." Their assessment: these advances "do not present an immediate and widespread threat to that cryptography" [[1]](#ref-1). The same day, the NSA published *Immediate Actions to Push Toward Post-Quantum*, setting out immediate steps for organisations to take as part of accelerating their transition to post-quantum cryptography [[2]](#ref-2), and eight of the largest technology companies publicly backed the government's guidance: Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle. Meta added its name shortly afterwards [[3]](#ref-3). Google published its own statement of support the next day [[4]](#ref-4).

On 5 December, Anthropic and OpenAI confirmed that their researchers had "separately found weaknesses" while testing unreleased models. "The weaknesses are in the underlying mathematics and have always existed," and "[t]hese findings do not affect NIST’s post-quantum standards" [[5]](#ref-5). They also said the weaknesses are unrelated to Anthropic's 30 November papers on lattice cryptography [[5]](#ref-5). One of those papers describes a quantum attack on the mathematics behind ML-KEM and ML-DSA, but Anthropic states that the algorithms are "not practical for the parameter sets of ML-KEM and ML-DSA" [[6]](#ref-6), and a group of cryptographers who reviewed the work found that it "requires vastly more computation than the best previously known attacks" [[7]](#ref-7).

None of the government or AI-lab statements we reviewed identify the affected algorithms [[1]](#ref-1), [[5]](#ref-5), [[8]](#ref-8). The available signals point towards elliptic curves. The NSA advisory asks organisations to check their inventories for algorithms not approved in its CNSA suites, among them "elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, … pairing-based cryptography" [[2]](#ref-2), and The Block, relaying a New York Times report based on unnamed sources, describes a "serious mathematical attack" on elliptic-curve cryptography. One of those sources said the weakness affects only a weaker version of the standard [[9]](#ref-9). On 16 December, The Block also reported a separate AI-generated paper that claims a new classical method against elliptic curves; the experts it quotes call the method impractical, and one Bitcoin developer said there was no reason to think it is related to the labs' findings [[10]](#ref-10). NIST said it "remains confident in the security of our post-quantum cryptography standards" and "will soon release a revised and more aggressive deprecation timeline" [[8]](#ref-8); to our knowledge, the revised timeline had not been published as of 16 December.

The ecosystem moved within days:

- **Browsers and platforms set hard dates.**
  - From 15 March 2027, Chrome intends to stop trusting certificate authority (CA) keys using ECDSA P-256 for certificates that chain to its public root store [[11]](#ref-11).
  - Firefox [[12]](#ref-12) and Edge [[13]](#ref-13) set the same date.
  - Apple will bar CAs from using P-256 keys to sign subscriber certificates from 15 January 2027, and block P-256 CA certificates on 15 March 2027 [[14]](#ref-14).
  - Mozilla said it understands "there has been a substantial advance in classical cryptanalysis of at least one widely deployed public-key cryptosystem" [[15]](#ref-15).
  - Google's Android team now recommends ML-DSA for signing keys held in Android Keystore, "keeping RSA 2048+ and ECC P384+ for older devices" [[16]](#ref-16). P-256 is not among them.
- **Infrastructure accelerated.**
  - Cloudflare moved its deadline to be fully post-quantum from 2029 to 2027 [[17]](#ref-17); over 70% of the browser traffic it serves already uses post-quantum encryption [[18]](#ref-18).
  - Microsoft had already brought its goal forward in June: products and services on PQC by 2029 [[19]](#ref-19).
  - Fireblocks will move API keys and other high-risk components first, in Q1 2027, and roll out post-quantum signing through 2027 following each blockchain's own schedule [[20]](#ref-20).
- **Web3 moved quickly.**
  - The Ethereum Foundation declared that "[u]ntil Ethereum is post-quantum on Mainnet, the EF is in war mode" [[21]](#ref-21).
  - Canton moved its ML-DSA activation forward, citing the NSA advisory [[22]](#ref-22), and Stellar brought forward post-quantum signers for regular accounts [[23]](#ref-23).
  - Prominent Bitcoin developers proposed a cryptography upgrade built on the hash-based SHRINCS scheme, with an optional P-521 elliptic-curve path [[24]](#ref-24). Section 3 shows where each chain stands.
  - 83 digital-asset organisations, including Coinbase, PayPal, Ripple and Fireblocks, committed to building on NIST's post-quantum standards where applicable and to publishing roadmaps [[25]](#ref-25).
  - Separately, the Ethereum Foundation warned that BN254 "should now be treated as insecure, including against classical, non-quantum attackers" [[26]](#ref-26). Ethereum added BN-curve precompiles for zkSNARK verification in 2017 [[27]](#ref-27), [[28]](#ref-28); later Ethereum proposals refer to them as "the existing BN254 precompile" [[29]](#ref-29). BN254 is a pairing curve, and so is BLS12-381, which Ethereum supports for BLS signature verification [[29]](#ref-29). Pairing-based cryptography is on the NSA's list [[2]](#ref-2).
- **Standards bodies and regulators.**
  - NIST's final transition guidance, published in October, already deprecates quantum-vulnerable public-key algorithms (RSA, ECDSA, EdDSA, and finite-field and elliptic-curve Diffie-Hellman) after 2030 and disallows them after 2035, at all approved security strengths [[30]](#ref-30).
  - New York's financial regulator encouraged regulated firms to review the NSA advisory, using their asset inventories and considering third-party risk [[31]](#ref-31).

The quantum timeline also keeps shortening, and the newest estimate targets crypto directly. In a preprint published on 8 December, researchers from Google Quantum AI and KTH estimate that "at most 13 quantumly networked machines" could recover a secp256k1 private key in about 21 seconds after seeing the public key [[32]](#ref-32). secp256k1 is the curve used by Bitcoin and Ethereum. The machines are hypothetical, prepared in advance and running on a fast-clock superconducting architecture. These computers don't exist yet; the result shows how quickly the requirements are falling.

Twenty-one seconds is fast enough to attack a Bitcoin transaction while it waits in the public mempool. The authors' model puts the success rate at about 96%, up from about 61% for the previous method [[33]](#ref-33) recalculated under the same assumptions [[32]](#ref-32). On Ethereum the exposure is mainly at rest: "the public key associated with an account is recorded onchain in the first outgoing transaction, so at-rest exposure is essentially unavoidable." The authors are blunt: fast transaction processing, single-use accounts and hashed public keys "cannot substitute for post-quantum digital signatures" [[32]](#ref-32).

What does this mean for Web3? Nearly every major chain signs with 256-bit elliptic curves: secp256k1 for Bitcoin and Ethereum [[34]](#ref-34), [[35]](#ref-35), [[36]](#ref-36), Ed25519 for Solana [[37]](#ref-37). Both fall within the NSA's list: secp256k1 is neither P-384 nor P-521, and Ed25519 is an EdDSA scheme [[2]](#ref-2). No government body or AI lab has named secp256k1 as affected by the December findings. But Tim Ruffing, a cryptographer who has worked on Bitcoin for over a decade, wrote on 12 December that it is "likely" affected, since it belongs to "the class of curves under suspicion", while noting that a new attack "does not by itself mean that anyone can break keys today" [[38]](#ref-38). Standards bodies, browsers, chains and infrastructure providers are not waiting to find out. If your project isn't on a migration path, you'll be migrating on someone else's schedule.

> **Not sure where your project stands?** 57Blocks engineers are migrating production fintech and Web3 systems to post-quantum cryptography right now. In a 30-minute call, we'll walk through your stack and tell you where your biggest exposure is and what to do first. **[Book a post-quantum briefing](https://57blocks.com/contact)**

## 2. Three risks, three clocks

"Migrating to PQC" covers three different risks with different deadlines.

**Encrypted data — the clock is already running.** NIST describes the "harvest now, decrypt later" threat: adversaries "collect encrypted data now with the goal of decrypting it once quantum technology matures" [[30]](#ref-30). In a Web3 business that means API traffic, partner connections, backups and custody communications. The fix is hybrid key exchange, which combines a classical algorithm with ML-KEM. It is mature and already the default in desktop Chrome and Firefox, OpenSSL 3.5 and OpenSSH 10 [[39]](#ref-39), [[40]](#ref-40), [[41]](#ref-41), [[42]](#ref-42). The December findings raise the stakes: if the reported weakness is practical without a quantum computer, as the press report suggests [[9]](#ref-9), traffic protected only by elliptic-curve key exchange could be decrypted much sooner.

**Classical weaknesses — an unknown clock.** The December disclosures concern mathematics, not quantum hardware [[5]](#ref-5). Until the details are public, the prudent assumption is that some widely used public-key systems may weaken sooner than planned. That favours designs that can swap algorithms quickly.

**Quantum forgery — the clock everyone is planning against.** Shor's algorithm breaks factoring and discrete logarithms on a large enough quantum computer [[43]](#ref-43), and it extends to elliptic curves [[44]](#ref-44). Once such a machine exists, exposed public keys can be used to forge signatures. On a blockchain the exposure is permanent. A Bitcoin public key is revealed when its output is spent, or even earlier for some output types such as P2PK [[35]](#ref-35). An Ethereum public key can be recovered from any signature the account has made [[36]](#ref-36). That includes the admin keys that mint, pause or upgrade contracts.

A good plan runs all three tracks in parallel, at different speeds.

Two things keep the scope manageable. Symmetric encryption and hashing are not the problem: the NSA's post-quantum suite keeps AES-256 and SHA-384 or SHA-512 [[2]](#ref-2). And there is no single destination for signatures: CNSA 2.0 requires ML-DSA-87 [[2]](#ref-2), while the chains have picked or proposed ML-DSA, Falcon, SLH-DSA or other hash-based schemes, at different security levels (see section 3). Choosing the algorithm and the security level is part of the work.

## 3. Where vulnerable cryptography hides in a Web3 stack

Most teams underestimate how many places use public-key cryptography. A Web3 project is also a backend, an API and a supply chain:

![Your Web3 stack against the post-quantum calendar: each layer of the stack linked to the deadline that drives it](./pq-exposure-map.png){.d-block .mx-auto .my-3 .mw-100}

*Figure 1. Your Web3 stack against the post-quantum calendar. Status as of 16 December 2026.*

Figure 1 links each layer to what sets its deadline. Network traffic and long-lived keys are exposed today: data protected by classical key exchange can be recorded now and decrypted later [[30]](#ref-30), and browsers plan to stop trusting publicly trusted certificates that chain to a CA with a P-256 key from March 2027 [[11]](#ref-11), [[12]](#ref-12), [[13]](#ref-13). Keys and secrets face both risks, because the same KMS, HSM or MPC setup protects stored data and signs transactions. In identity and APIs, a broken signature scheme means forged tokens and certificates, so an attacker can pass as a user, a service or a partner. The deadline for this layer depends on the December findings, which are still unpublished. In the software supply chain, a forged signature turns a malicious update into one your systems install as genuine. CNSA 2.0 calls this signature use case "more urgent" and puts software and firmware signing first in its timetable [[45]](#ref-45). On-chain, a forged signature moves funds or calls admin functions, and the transaction can't be undone. The timing follows each chain's roadmap, shown in the table below.

Third parties are the layer teams miss most. Much of your exposure sits inside dependencies you don't control, such as RPC providers, custodians, wallets, payment processors and SDKs, so part of the work is mapping *their* readiness, not just yours.

**On-chain: where each chain stands.** Most chains are moving, but they aren't moving to the same place or at the same speed. Status as of 16 December 2026:

| Chain | Signs with today | Post-quantum path | Stage | Target date |
|---|---|---|---|---|
| **Ethereum** | ECDSA (secp256k1) accounts; BLS validators [[21]](#ref-21), [[34]](#ref-34), [[36]](#ref-36) | Hash-based account signatures through native account abstraction; hash-based validator keys in a later 2027 upgrade [[46]](#ref-46), [[47]](#ref-47) | Developer networks [[21]](#ref-21), [[46]](#ref-46) | Quantum-resistant transactions on Mainnet in H1 2027, "a target, not a fixed date"; the Ethereum Foundation favours Q1 2027 for the Hegotá upgrade [[21]](#ref-21), [[48]](#ref-48) |
| **Avalanche** | secp256k1 [[49]](#ref-49) | ML-DSA verification for smart-contract wallets; opt-in native post-quantum signing planned for the P- and X-Chains [[49]](#ref-49) | Proof of concept | None stated |
| **Bitcoin** | ECDSA and Schnorr (secp256k1) [[34]](#ref-34), [[35]](#ref-35), [[50]](#ref-50) | Hash-based signatures, with a P-521 option [[24]](#ref-24), [[51]](#ref-51); a new output type with no key-path spend, so public keys aren't exposed while coins sit unspent [[50]](#ref-50) | Draft proposals [[52]](#ref-52) | None stated |
| **Solana** | Ed25519; BLS12-381 for consensus votes [[37]](#ref-37), [[53]](#ref-53) | Registry linking existing keys to Falcon-512, ML-DSA-44 or SLH-DSA keys; post-quantum transaction signers; hash-based consensus votes [[53]](#ref-53), [[54]](#ref-54), [[55]](#ref-55) | Proposals and prototypes; Squads has a working Falcon-512 signing implementation on mainnet [[56]](#ref-56) | Assets by 31 March 2027; consensus by end of 2027 [[53]](#ref-53), [[54]](#ref-54) |
| **Stellar** | Ed25519 [[57]](#ref-57) | ML-DSA signers for contract accounts; next, post-quantum signers on regular accounts without changing the address; later, retiring Ed25519 for new transactions [[57]](#ref-57) | Live for contract accounts since November 2026 [[58]](#ref-58) | Regular accounts planned for Q1 2027; preparation to retire Ed25519 by Q2 2027, with activation tied to quantum progress [[57]](#ref-57) |
| **Canton** | Ed25519 by default; ECDSA P-256 with cloud KMS [[59]](#ref-59) | Opt-in ML-DSA-65 for node, wallet and party keys (root keys can't be rotated yet); more algorithms later [[22]](#ref-22), [[60]](#ref-60) | Generally available in Canton 3.7.7 (8 December) [[60]](#ref-60); DevNet and TestNet upgrades were scheduled for 14 and 15 December [[61]](#ref-61) | MainNet 19 December 2026; full algorithm support July 2027 [[22]](#ref-22) |
| **Cardano** | Ed25519 [[62]](#ref-62) | ML-DSA and SLH-DSA verification in smart contracts; post-quantum consensus research [[63]](#ref-63), [[64]](#ref-64) | Proposals and research | None stated |
| **Algorand** | Ed25519 [[65]](#ref-65) | Falcon-1024 accounts [[66]](#ref-66); existing accounts can switch without changing address [[67]](#ref-67); Falcon state proofs since 2022 [[68]](#ref-68) | Live accounts since August 2026 [[65]](#ref-65) | Falcon-512 planned for end of 2026 [[65]](#ref-65); not enabled as of 14 December [[67]](#ref-67), [[69]](#ref-69) |
| **Cosmos SDK** | secp256k1 accounts; Ed25519 validators [[70]](#ref-70) | ML-DSA-65 accounts on chains running SDK v0.55, except EVM-based chains; ML-DSA-65 validator keys where the chain allows them, not yet safe on chains that use IBC [[70]](#ref-70), [[71]](#ref-71) | Released July 2026 [[71]](#ref-71); the Cosmos Hub hasn't upgraded [[72]](#ref-72) | None stated |
| **Aptos** | Ed25519 [[73]](#ref-73) | SLH-DSA-SHA2-128s accounts [[74]](#ref-74), [[75]](#ref-75) | Enabled on devnet and testnet, not on mainnet [[76]](#ref-76) | None stated |
| **Sui** | Ed25519 or ECDSA accounts; BLS12-381 validator keys [[77]](#ref-77) | ML-DSA-65 accounts (an existing account is protected only once every classical key is removed) [[77]](#ref-77); ML-DSA-44 for validator consensus and checkpoints [[78]](#ref-78); hash-based vaults [[79]](#ref-79) | Live on mainnet since 9 December 2026 [[78]](#ref-78), [[80]](#ref-80) | Validator consensus and checkpoints in February 2027 [[78]](#ref-78); vaults in H1 2027 [[79]](#ref-79) |
| **Polygon** | Elliptic curves [[81]](#ref-81) | Verification of ML-DSA-65, then SLH-DSA, signatures for smart accounts; validator and checkpoint signatures next [[81]](#ref-81) | Developer network [[81]](#ref-81) | Dated roadmap promised for early 2027 [[81]](#ref-81) |

## 4. How 57Blocks helps

57Blocks engineers are already migrating production Web3 platforms to post-quantum cryptography, working inside our clients' teams. We keep client details confidential, but the work follows the same path: inventory and prioritise, migrate the off-chain systems you control, then move chains, vendors, smart contracts and wallets.

**Why more hands make the difference.** The deadlines are close: browsers in March 2027 [[11]](#ref-11), some chains this month [[22]](#ref-22), NIST after 2030 [[30]](#ref-30). The work touches nearly every service, vendor and chain you use, and mistakes in production or on-chain are expensive. Your engineers are already busy running the business. Adding experienced people is the fastest way to finish on time without stalling your roadmap.

**How we can help:**
- **Post-quantum briefing (30 minutes, no cost).** We review your stack, chains and vendors with you, and identify your biggest exposure and first steps.
- **Readiness Assessment.** It covers:
  - a cryptographic inventory across your off-chain and on-chain systems;
  - a risk matrix;
  - a readiness map of your chains and vendors;
  - a recommended standard, for example NIST security levels or CNSA 2.0 [[45]](#ref-45), with a phased roadmap;
  - a review of your admin keys and emergency controls.
- **Migration engineers.** Our engineers join your team to speed up delivery. Work starts with hybrid key exchange on TLS 1.3 [[82]](#ref-82), [[83]](#ref-83), certificates, token signing and key management, and then moves to your chains, contracts and wallets. We also track standards and chains as they move, so you stay current.

**Start with the briefing.** Tell us what you're building and which chains you run on, and we'll show you where you stand: **[Book a post-quantum briefing](https://57blocks.com/contact)**.

**Build with purpose, scale with us.**

---

## References

All online sources accessed 14–16 December 2026.

<a id="ref-1"></a>[1] Office of the National Cyber Director, National Security Agency, & Cybersecurity and Infrastructure Security Agency. (2026, December 2). *Joint statement on recent advances in cryptographic and cybersecurity capabilities*. The White House. https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf

<a id="ref-2"></a>[2] National Security Agency. (2026, December). *Immediate actions to push toward post-quantum* (Cybersecurity Advisory PP-26-4956, Ver. 1.0). https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF (publication date of 2 December 2026 per [[31]](#ref-31))

<a id="ref-3"></a>[3] Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, & Oracle. (2026, December 2; Meta added as a signatory 3–4 December). *Joint statement on transition to post-quantum cryptography*. Anthropic. https://www.anthropic.com/news/joint-statement-post-quantum-cryptography

<a id="ref-4"></a>[4] Adkins, H. (2026, December 3). *Supporting the U.S. government's guidance on post-quantum cryptography*. Google. https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/

<a id="ref-5"></a>[5] Anthropic, & OpenAI. (2026, December 5). *Joint statement from Anthropic and OpenAI on recent advances in cryptography*. Anthropic. https://www.anthropic.com/news/joint-statement-cryptography

<a id="ref-6"></a>[6] Anthropic. (2026, November 30). *Four papers on lattices: A Lean 4 formalization* [Papers and code repository]. GitHub. https://github.com/anthropics/formal-math/tree/main/lattices

<a id="ref-7"></a>[7] Cryptography Incident Review Group. (2026, November 30). *Initial assessment of Anthropic's findings on lattice cryptography*. https://cirg.org/statements/1/

<a id="ref-8"></a>[8] National Institute of Standards and Technology. (2026, December 3). *NIST statement on implications of recent research on cryptographic security*. https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security

<a id="ref-9"></a>[9] Park, D. (2026, December 8). *Anthropic, OpenAI discover 'serious' weakness in elliptic-curve cryptography: NYT*. The Block. https://theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185

<a id="ref-10"></a>[10] Hunt, J. (2026, December 16). *AI-generated research claims new theoretical advance in breaking cryptography used by Bitcoin, but method remains impractical*. The Block. https://www.theblock.co/news/ecosystems/2026-12-16-ai-generated-research-claims-new-theoretical-advance-in-breaking-cryptography-used-by-bitcoin-but-method-remains-impractical-455792

<a id="ref-11"></a>[11] Chrome Security Team. (2026, December 3; updated December 11). *Keeping HTTPS connections safe in Chrome*. Google. https://blog.google/security/keeping-https-connections-safe-in-chrome/

<a id="ref-12"></a>[12] Wilson, B. (2026, December 10). *Mozilla's PQ transition and intent to distrust P-256 CA certificates for TLS in Firefox on March 15, 2027* [Mailing list post]. dev-security-policy@mozilla.org. https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c

<a id="ref-13"></a>[13] Pflug, K. (2026, December 4). *Post-quantum certificate changes coming to Microsoft Edge*. Microsoft Edge Blog. https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/

<a id="ref-14"></a>[14] Apple Inc. (2026, December 10). *Apple Root Program policy* (Version 2.1, §1.7.1). https://github.com/apple/apple-root-program/blob/main/policy.md

<a id="ref-15"></a>[15] Jackson, D., & Schanck, J. (2026, December 3). *Accelerating our post-quantum transition*. Mozilla. https://blog.mozilla.org/en/mozilla/post-quantum-transition/

<a id="ref-16"></a>[16] Lynch, E., & Bires, M. (2026, December 10). *Post-quantum security on Android: From hardware to applications*. Google. https://blog.google/security/post-quantum-security-on-android/

<a id="ref-17"></a>[17] Aumasson, J.-P., Galicer, M., Goldberg, S., & Graham-Cumming, J. (2026, December 3). *Project Quantum Leap: Cloudflare will be fully post-quantum in 2027*. Cloudflare Blog. https://blog.cloudflare.com/project-quantum-leap/

<a id="ref-18"></a>[18] Goldberg, S., Krivit, A., & Goldsmith, S. (2026, December 11). *Ahead of the deadline: How Cloudflare is upgrading your domain's cryptography*. Cloudflare Blog. https://blog.cloudflare.com/pq-your-domain/

<a id="ref-19"></a>[19] Russinovich, M. (2026, June 30). *Accelerating the quantum-safe timeline*. Microsoft Security Blog. https://www.microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts/

<a id="ref-20"></a>[20] Berengoltz, P. (2026, December 9). *Fireblocks' post-quantum readiness*. Fireblocks. https://www.fireblocks.com/blog/post-quantum-readiness-roadmap

<a id="ref-21"></a>[21] Fredrik (Ethereum Foundation). (2026, December 8). *PQAI #2: Cryptographic war mode*. Ethereum Foundation Blog. https://blog.ethereum.org/2026/12/08/pqai-2

<a id="ref-22"></a>[22] Canton Foundation. (2026, December 8). *Accelerating Canton Network's post-quantum roadmap: ML-DSA activation in December 2026*. https://canton.foundation/accelerating-canton-networks-post-quantum-roadmap-ml-dsa-activation-in-december-2026/

<a id="ref-23"></a>[23] Stellar Development Foundation. (2026, December 4). *Stellar's quantum preparedness update: Where we are and what's next*. Stellar Blog. https://stellar.org/blog/foundation-news/stellars-quantum-preparedness-update

<a id="ref-24"></a>[24] Poinsot, A., et al. (2026, December 7). *Design for a Bitcoin cryptography upgrade*. Delving Bitcoin. https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338

<a id="ref-25"></a>[25] Blockchain Association. (2026, December 9). *Digital asset organizations commit to post-quantum security in joint industry letter*. https://theblockchainassociation.org/posts/digital-asset-organizations-commit-to-post-quantum-security-in-joint-industry-letter

<a id="ref-26"></a>[26] Drake, J., & Sanso, A. (2026, December 6). *A security warning about the BN254 curve*. Ethereum Foundation Blog. https://blog.ethereum.org/2026/12/06/bn254-security-warning

<a id="ref-27"></a>[27] Reitwiessner, C. (2017). *EIP-196: Precompiled contracts for addition and scalar multiplication on the elliptic curve alt_bn128*. Ethereum Improvement Proposals. https://eips.ethereum.org/EIPS/eip-196

<a id="ref-28"></a>[28] Buterin, V., & Reitwiessner, C. (2017). *EIP-197: Precompiled contracts for optimal ate pairing check on the elliptic curve alt_bn128*. Ethereum Improvement Proposals. https://eips.ethereum.org/EIPS/eip-197

<a id="ref-29"></a>[29] Vlasov, A., Olson, K., Stokes, A., & Sanso, A. (2020). *EIP-2537: Precompile for BLS12-381 curve operations*. Ethereum Improvement Proposals. https://eips.ethereum.org/EIPS/eip-2537

<a id="ref-30"></a>[30] Moody, D., Perlner, R., Regenscheid, A., Robinson, A., & Cooper, D. (2026). *Transition to post-quantum cryptography standards* (NIST IR 8547, final, October 2026). National Institute of Standards and Technology. https://doi.org/10.6028/NIST.IR.8547

<a id="ref-31"></a>[31] New York State Department of Financial Services. (2026, December 3). *Industry letter - December 3, 2026: Cybersecurity advisory - Transitioning to post-quantum cryptography*. https://www.dfs.ny.gov/industry-guidance/industry-letters/il20261203-transitioning-to-post-quantum-cryptography

<a id="ref-32"></a>[32] Khattar, T., Zalcman, A., Ekerå, M., Babbush, R., & Gidney, C. (2026). *Quantum attacks on elliptic curve cryptography within the block times of most cryptocurrencies* (arXiv:2612.13694v1) [Preprint]. https://arxiv.org/abs/2612.13694

<a id="ref-33"></a>[33] Babbush, R., Zalcman, A., Gidney, C., Broughton, M., Khattar, T., Neven, H., Bergamaschi, T., Drake, J., & Boneh, D. (2026). *Securing elliptic curve cryptocurrencies against quantum vulnerabilities: Resource estimates and mitigations*. *PRX Quantum, 7*(3), 031001. https://doi.org/10.1103/j3xf-bw18 (preprint: arXiv:2603.28846, https://arxiv.org/abs/2603.28846)

<a id="ref-34"></a>[34] Certicom Research. (2010). *SEC 2: Recommended elliptic curve domain parameters* (Version 2.0). Standards for Efficient Cryptography Group. https://www.secg.org/sec2-v2.pdf

<a id="ref-35"></a>[35] Bitcoin Project. (n.d.). *Transactions*. Bitcoin Developer Guide. https://developer.bitcoin.org/devguide/transactions.html

<a id="ref-36"></a>[36] Wood, G. (2025). *Ethereum: A secure decentralised generalised transaction ledger* (Shanghai version efc5f9a, 2025-02-04, Appendix F). https://ethereum.github.io/yellowpaper/paper.pdf

<a id="ref-37"></a>[37] Anza. (n.d.). *Paper wallet*. Agave documentation. https://docs.anza.xyz/cli/wallets/paper

<a id="ref-38"></a>[38] Ruffing, T. (2026, December 12). *Why Bitcoin needs to move off secp256k1 quickly*. Delving Bitcoin. https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588

<a id="ref-39"></a>[39] Adrian, D., Benjamin, D., Beck, B., & O'Brien, D. (2024, September 13). *A new path for Kyber on the web*. Google Online Security Blog. https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html

<a id="ref-40"></a>[40] Mozilla. (n.d.). *PostQuantumKeyAgreementEnabled*. Firefox administrator reference. https://firefox-admin-docs.mozilla.org/reference/policies/postquantumkeyagreementenabled/

<a id="ref-41"></a>[41] OpenSSL Project. (2025, April 8). *OpenSSL 3.5.0 release notes*. https://github.com/openssl/openssl/releases/tag/openssl-3.5.0

<a id="ref-42"></a>[42] OpenSSH Project. (2025, April 9). *OpenSSH 10.0 release notes*. https://www.openssh.org/txt/release-10.0

<a id="ref-43"></a>[43] Shor, P. W. (1997). Polynomial-time algorithms for prime factorization and discrete logarithms on a quantum computer. *SIAM Journal on Computing, 26*(5), 1484–1509. https://doi.org/10.1137/S0097539795293172

<a id="ref-44"></a>[44] Proos, J., & Zalka, C. (2003). Shor's discrete logarithm quantum algorithm for elliptic curves. *Quantum Information and Computation, 3*(4), 317–344. https://doi.org/10.26421/qic3.4-3 (preprint: https://arxiv.org/abs/quant-ph/0301141)

<a id="ref-45"></a>[45] National Security Agency. (2022, September). *Announcing the Commercial National Security Algorithm Suite 2.0* (Cybersecurity Advisory PP-22-1338, Ver. 1.0). https://media.defense.gov/2025/May/30/2003728741/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS.PDF

<a id="ref-46"></a>[46] Ethereum Foundation Post-Quantum Team. (2026, last updated December 15). *The post-quantum plan*. https://pq.ethereum.org/plan

<a id="ref-47"></a>[47] Buterin, V., lightclient, et al. (2026, January 29). *EIP-8141: Frame transaction* [Draft]. Ethereum Improvement Proposals. https://eips.ethereum.org/EIPS/eip-8141

<a id="ref-48"></a>[48] ethereum.org. (2026, last updated December 10). *Preparing Ethereum for quantum computers*. https://ethereum.org/en/roadmap/security/quantum-resistance/

<a id="ref-49"></a>[49] Ava Labs. (2026, December 7). *Avalanche publishes working proof-of-concept post-quantum signature verification*. Avalanche Blog. https://www.avalanche.com/about/blog/avalanche-publishes-working-proof-of-concept-post-quantum-signature-verification

<a id="ref-50"></a>[50] Beast, H., Heilman, E., & Foxen Duke, I. (2024, December 18, assigned). *BIP 360: Pay-to-Merkle-Root (P2MR)* [Draft]. Bitcoin Improvement Proposals. https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki

<a id="ref-51"></a>[51] conduition. (2026, December 10). *BIP 363: SHRINCS: a hash-based semi-stateful signature scheme* [Pull request #2407, open]. GitHub. https://github.com/bitcoin/bips/pull/2407

<a id="ref-52"></a>[52] Bitcoin Optech. (n.d.). *Quantum resistance* [Topic page]. https://bitcoinops.org/en/topics/quantum-resistance/

<a id="ref-53"></a>[53] Solana Foundation. (2026, December 3). *Solana is going post-quantum: Lands on mainnet by March 2027*. Solana News. https://solana.com/news/solana-is-going-post-quantum

<a id="ref-54"></a>[54] Kim, S. (2026, December 3). *Solana's post-quantum path in the AI era*. Anza Blog. https://www.anza.xyz/blog/solanas-post-quantum-path-in-the-ai-era

<a id="ref-55"></a>[55] Little, D., & Fitzgerald, A. (2026, December 8). *SIMD-0759: Typed transaction signers* [Pull request #759, status: Idea]. GitHub. https://github.com/solana-foundation/solana-improvement-documents/pull/759

<a id="ref-56"></a>[56] Solana Foundation. (2026, December 14). *Post-quantum update: December 14*. Solana News. https://solana.com/news/post-quantum-update-december-14

<a id="ref-57"></a>[57] Stellar Development Foundation. (n.d.). *Quantum readiness*. Stellar Docs. https://developers.stellar.org/docs/build/quantum-readiness

<a id="ref-58"></a>[58] Stellar Development Foundation. (n.d.). *Software versions* (Protocol 30, Mainnet, 23 November 2026; CAP-87). Stellar Docs. https://developers.stellar.org/docs/networks/software-versions

<a id="ref-59"></a>[59] Canton Network. (n.d.). *Supported cryptographic schemes*. Canton Network Documentation. https://docs.canton.network/global-synchronizer/reference/crypto-schemes

<a id="ref-60"></a>[60] Canton Network. (2026, December 8). *Canton 3.7.7* [Release notes]. Canton Network Documentation. https://docs.canton.network/global-synchronizer/release-notes/canton-releases/3-7-7

<a id="ref-61"></a>[61] pedrodneves. (2026, December 8). *Accelerated upgrade schedule to adopt post-quantum cryptography*. Canton Network Forum. https://forum.canton.network/t/accelerated-upgrade-schedule-to-adopt-post-quantum-cryptography/9634

<a id="ref-62"></a>[62] paweljakubas. (2026, August 7). *CIP-0197? | Post-quantum ZK signatures for HD wallets* [Pull request #1242, open]. GitHub. https://github.com/cardano-foundation/CIPs/pull/1242

<a id="ref-63"></a>[63] Quantova Inc. (2026, October 15). *CIP-0206: ML-DSA and SLH-DSA signature verification builtins* [Cardano Improvement Proposal, status: Proposed]. GitHub. https://github.com/cardano-foundation/CIPs/tree/master/CIP-0206

<a id="ref-64"></a>[64] Miller, F. (2026, June 19). *Cardano Vision 2026: The research program securing Cardano's next era*. Input Output. https://www.iog.io/news/cardano-vision-2026-the-research-program-securing-cardano

<a id="ref-65"></a>[65] Algorand Foundation. (2026, June 18; updated September 4). *Algorand post-quantum cryptography roadmap*. https://algorand.co/blog/algorand-post-quantum-cryptography-roadmap

<a id="ref-66"></a>[66] Algorand. (2026, August 12). *go-algorand v5.0.0-stable* [Software release notes]. GitHub. https://github.com/algorand/go-algorand/releases/tag/v5.0.0-stable

<a id="ref-67"></a>[67] Algorand Foundation. (n.d.). *Post-quantum accounts*. Algorand Developer Portal. https://dev.algorand.co/concepts/accounts/post-quantum

<a id="ref-68"></a>[68] Algorand Foundation. (n.d.). *Algorand's post-quantum track record* [Technology page; State Proofs using Falcon, 2022]. https://algorand.co/technology/post-quantum

<a id="ref-69"></a>[69] Algorand. (2026, December 14). *go-algorand v5.1.2-stable* [Software release notes]. GitHub. https://github.com/algorand/go-algorand/releases/tag/v5.1.2-stable

<a id="ref-70"></a>[70] Cosmos SDK. (n.d.). *Post-quantum keys*. Cosmos SDK Documentation. https://docs.cosmos.network/sdk/latest/keys/post-quantum-keys

<a id="ref-71"></a>[71] Cosmos SDK. (2026, July 28). *cosmos-sdk v0.55.0* [Software release notes]. GitHub. https://github.com/cosmos/cosmos-sdk/releases/tag/v0.55.0

<a id="ref-72"></a>[72] Cosmos Hub. (2026). *Gaia go.mod* (pins cosmos-sdk v0.53.9; checked 16 December 2026). GitHub. https://github.com/cosmos/gaia/blob/main/go.mod

<a id="ref-73"></a>[73] Aptos Labs. (n.d.). *Accounts* [Aptos documentation source]. GitHub. https://github.com/aptos-labs/aptos-docs/blob/main/src/content/docs/network/blockchain/accounts.mdx

<a id="ref-74"></a>[74] Tomescu, A. (2025, December 9; accepted April 2026). *AIP-137: Post-quantum Aptos accounts via SLH-DSA-SHA2-128s signatures* [Status: Accepted]. Aptos Improvement Proposals. https://github.com/aptos-foundation/AIPs/blob/main/aips/aip-137-post-quantum-aptos-accounts-via-slh-dsa-sha2-128s.md

<a id="ref-75"></a>[75] Aptos Labs. (2026, last modified December 9). *Cryptography* (section "Post-quantum transaction authentication"). Aptos Developer Documentation. https://aptos.dev/build/smart-contracts/cryptography

<a id="ref-76"></a>[76] Aptos Labs. (2026). *On-chain feature flags, devnet, testnet and mainnet* (flag 107, SLH-DSA: enabled on devnet and testnet, disabled on mainnet; queried 16 December 2026). https://api.testnet.aptoslabs.com/v1/accounts/0x1/resource/0x1::features::Features

<a id="ref-77"></a>[77] Sui. (n.d.). *Post-quantum signatures*. Sui Documentation. https://docs.sui.io/develop/transactions/transaction-auth/post-quantum-signatures

<a id="ref-78"></a>[78] Sui. (2026, last update December 11). *Post-quantum security progress & plan* [Status tracker]. https://www.sui.io/post-quantum

<a id="ref-79"></a>[79] Sui Foundation. (2026, August 6; updated December 3). *Making Sui quantum ready*. Sui Blog. https://www.sui.io/blog/making-sui-quantum-ready

<a id="ref-80"></a>[80] Mysten Labs. (2026, December 7). *mainnet-v1.85.3* [Software release notes: protocol version 145 enables ML-DSA-65 on mainnet]. GitHub. https://github.com/MystenLabs/sui/releases/tag/mainnet-v1.85.3

<a id="ref-81"></a>[81] Polygon Labs. (2026, December 3). *How Polygon is preparing for post-quantum cryptography*. Polygon Blog. https://polygon.technology/blog/polygon-post-quantum-readiness

<a id="ref-82"></a>[82] Stebila, D., Fluhrer, S., & Gueron, S. (2026). *Hybrid key exchange in TLS 1.3* (RFC 9954, Informational, July 2026). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc9954.html

<a id="ref-83"></a>[83] Kwiatkowski, K., Kampanakis, P., Westerbaan, B. E., & Stebila, D. (2026). *Post-quantum traditional (PQ/T) hybrid key agreement mechanisms for TLS 1.3* (RFC 10024, Standards Track, August 2026). Internet Engineering Task Force. https://www.rfc-editor.org/rfc/rfc10024.html
