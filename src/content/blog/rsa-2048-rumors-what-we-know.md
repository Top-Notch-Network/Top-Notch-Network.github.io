---
title: "RSA-2048 Rumors: What's Confirmed, What Isn't, and What to Do Now"
date: 2026-12-04
summary: "Top-Notch Network separates fact from speculation on the claim that RSA-2048 has been cracked: what's confirmed as of Dec 3, what isn't, what would break if it ever fell, and calm, practical steps toward quantum-safe encryption for leaders and IT teams."
tags: ["Security", "Governance", "Leadership"]
cover: ./images/tnn-rsa-hero.png
coverAlt: "Black graphic with bold white text reading Facts first. Inventory next. Migrate calmly., with the word Facts in crimson"
draft: false
author: "Top-Notch Network"
seoTitle: "RSA-2048 Rumors: What's Confirmed, What Isn't, and What to Do Now"
seoDescription: "No public break of RSA-2048 has been shown. What's confirmed, what isn't, and calm steps toward post-quantum encryption for leaders and IT teams."
---

Top-Notch Network has been following this week's headlines about RSA-2048, the kind of encryption behind many website certificates, VPNs, and digital signatures. Rumors said an AI lab had cracked it. Here is what we can confirm as of Dec 3, 2026: we found no public, verified break of RSA-2048. We also found something real and separate: government agencies and major technology companies are now urging organizations to speed up their move to "post-quantum" encryption.

Both things can be true, and neither calls for panic. Below is a plain-language look at what is known, what isn't, what would break if RSA ever fell, and the steps that make sense either way. This story is moving quickly, so check the linked sources for updates.

## // 01 What we know, and what we don't

**Confirmed**

- **No public break of RSA-2048.** The rumor spread on social media in late November; one widely cited post is dated Nov 28 and named no lab and offered no evidence. Elon Musk wrote on X that he had "heard this from a few people," but [Reuters reported](https://www.channelnewsasia.com/business/german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked-6593351) that no AI lab has made the claim publicly and cybersecurity experts were skeptical. Bitkom, a German industry association, said a real break could be shown by solving one of the public RSA challenges, and [no such proof has emerged](https://securityaffairs.com/204348/hacking/bsi-reviews-unproven-rsa-2048-cracking-claim.html). The largest public RSA challenge number reported factored is RSA-896 (896 bits, reported solved in September), far smaller than 2,048 bits and not a threat to RSA-2048 keys. Germany's cyber agency, the BSI, said on Nov 30 that its experts were reviewing the claims. On Dec 3, the BSI [advised](https://www.bsi.bund.de/DE/Service-Navi/Presse/Pressemitteilungen/Presse2026/261203_Umstieg_quantensichere_Kryptografie.html) organizations to move quickly to quantum-safe cryptography and said its current assessment is that there is no immediate, widespread threat to the cryptography in standard use today, while noting it cannot rule out future risk. We found no BSI statement that confirms an RSA-2048 break.
- **A separate research result concerns post-quantum encryption, not RSA.** On Nov 30, Anthropic published four papers on lattice cryptography, including the structured-lattice math behind ML-KEM and ML-DSA, the new US standards for quantum-resistant encryption. The main result is a theoretical quantum algorithm. The independent [Cryptography Incident Review Group](https://cirg.org/statements/1/) (CIRG), a panel of 21 cryptographers, said that applied to the NIST standards the attack's scale is "galactic" and that it "falls far short of compromising the current NIST standards," while expecting the attack to be improved. In a statement, the UK's NCSC [called it](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) "significant theoretical work" but said it does not represent a threat to the deployed standards. Anthropic itself said the results have no practical real-world consequences today but [lower its long-term confidence](https://www.nature.com/articles/d41586-026-03913-3) in structured lattices.
- **Government warnings followed.** On Dec 2, the NSA [advised](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) owners of national security systems to "immediately accelerate" the move to post-quantum cryptography, saying "frontier" AI companies had disclosed discoveries that "impact the security of some cryptographic systems currently in use." In a joint statement, the NSA, CISA, and the White House cyber office said their current assessment is that recent advances ["do not present an immediate and widespread threat"](https://breakingdefense.com/2026/12/nsa-urges-immediate-shift-to-post-quantum-encryption-for-national-security-systems/) to that cryptography. On Dec 3, [NIST said](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) it remains confident in its post-quantum standards, urged organizations to "aggressively accelerate" their transition, and said it will release a revised, more aggressive deprecation timeline.

**Not confirmed**

- **What the NSA's "discoveries" are.** They have not been officially disclosed, and [Reuters reported](https://www.reuters.com/5f374b32b07b/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/) that confusion lingers over what is at risk. Reuters added that some cyber experts read the NSA's wording as a sign of other, more consequential discoveries beyond Anthropic's lattice papers; that is interpretation, not confirmation. The Financial Times, citing two unnamed people, reported that the findings did not break RSA-2048 ([via Decrypt](https://decrypt.co/384540/your-coins-are-fine-openai-anthropic-havent-broken-encryption)). Decrypt also relayed the FT quoting the UK NCSC's chief technology officer, who reportedly said the discovery is valid, involves "other algorithms currently in use," and poses "no immediate threat." Those are news reports, not official statements, and the algorithms involved remain unnamed.
- **Whether other systems, such as elliptic curve encryption, are affected.** Voices differ. Cloudflare CEO Matthew Prince wrote on X to "assume anything that uses RSA or Elliptic Curve cryptography" could be affected, while saying he could not yet share details (Reuters reported he later deleted at least one of his posts). Rob Joyce, a former senior NSA official, wrote on LinkedIn that "there is no break of RSA" and called the moment ["a strategic call to arms," not "a tactical emergency."](https://breakingdefense.com/2026/12/nsa-urges-immediate-shift-to-post-quantum-encryption-for-national-security-systems/) Neither is an official finding.

![Two-column graphic titled Facts vs. speculation as of Dec 3, 2026. Confirmed: no public evidence of an RSA-2048 break, Anthropic's papers concern lattice math used in post-quantum standards, NIST, the NCSC and the review group see no practical threat to those standards, and the NSA urges faster migration. Unconfirmed: the rumor that an AI lab cracked RSA-2048, what the NSA's discoveries are, and any link to elliptic curve encryption.](./images/tnn-rsa-facts.png)

**The quantum side is a different, slower story.** For years, experts have expected that a large enough quantum computer could break RSA. In 2025, Google researcher Craig Gidney [estimated](https://arxiv.org/abs/2505.15917) that RSA-2048 could be factored in under a week with fewer than a million noisy qubits, down from 20 million in 2019. Newer estimates go lower: an [Alice & Bob preprint](https://arxiv.org/abs/2610.37839) puts it at about 23,000 specialized qubits (a 2026 preprint, not independently verified) under its stated assumptions, and a quantum startup, Iceberg Quantum, [claims](https://quantumobserver.com/iceberg-quantum-pinnacle-rsa-estimate/) 72,000 physical qubits, though it hasn't published a paper and outside researchers can't yet reproduce it. These are estimates, not machines. [Google noted](https://blog.google/security/tracking-cost-of-quantum-factori/) in 2025 that quantum computers with relevant error rates had on the order of only 100 to 1,000 qubits, and the largest logical-qubit counts published so far, [48 to 96](https://quantumstate.news/data/logical-qubit-milestones), come from experiments that rely partly on error detection and discarded runs. Planning for the future, rather than reacting to rumors, is the sensible response.

## // 02 What would break if RSA-2048 fell

RSA does two jobs: it helps keep data secret, and it helps prove who is who. If it were broken, security experts [have warned](https://www.channelnewsasia.com/business/german-cybersecurity-agency-examines-claim-rsa-2048-encryption-was-cracked-6593351) that attackers could impersonate trusted services, forge digital signatures, and decrypt sensitive communications. In practice, that touches a lot:

- **Website and app connections (TLS).** Connections that depend on RSA for identity or key exchange would no longer be trustworthy.
- **Certificates and the trust system behind them.** Forged certificates could let an attacker pose as a bank, a vendor, or your own login page.
- **Software signing and updates.** Forged signatures could make malicious software look legitimate. The NSA notes that the algorithms behind device signatures and built-in hardware roots of trust may be [difficult to update](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) throughout a device's operational lifetime.
- **VPNs, remote access, and SSH.** Any login or tunnel that relies on RSA keys or certificates.
- **Email and documents.** S/MIME and PGP email encryption, plus digital signatures on contracts and records.
- **Stored and recorded data.** The NSA says adversaries are already collecting encrypted information to decrypt later. Data that has to stay private for many years is the most exposed.

Two things help keep this in proportion. First, [Cloudflare notes](https://blog.cloudflare.com/project-quantum-leap) that a future break of authentication doesn't expose conversations that already happened. Recorded encrypted data is the longer-term worry. Second, symmetric encryption is largely fine. [Google says](https://blog.google/security/tracking-cost-of-quantum-factori/) it is not affected by this threat, and the NSA's own quantum-resistant suite still uses AES with 256-bit keys and SHA-384 or SHA-512 hashing. One caution: [using larger RSA or elliptic curve keys is not a fix](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF) for the quantum threat, according to the NSA. The real answer is to move to different math.

## // 03 What to do now

These steps help whether or not RSA-2048 is ever broken, and they line up with the NSA's Dec 2 ["Immediate Actions to Push Toward Post-Quantum"](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf) advisory. Move with urgency, but with care. [RSA Security](https://www.rsa.com/resources/blog/products-and-solutions/rsa-security-lattice-cryptography-and-rsa-2048/) cautions that rushed changes to encryption settings can cause problems of their own, and NCSC chief executive Richard Horne [said](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory/) that for most users and systems, a measured approach to migration remains important.

1. **Inventory where cryptography is used.** List the systems that use TLS, VPNs, SSH, certificates, code signing, email encryption, and Wi-Fi, which algorithms each one uses, and who owns it. This is the NSA's first step, and it helps every step after it.
2. **Rank by shelf life and difficulty to replace.** Start with data that must stay secret for many years, internet-facing systems, and devices with signing keys built in that can't easily be changed.
3. **Ask vendors and cloud providers for dates.** Request their post-quantum plans in writing, and add post-quantum support to what you require in new purchases. The NSA's guidance includes contacting vendors to assess their post-quantum readiness.
4. **Turn on what's already available.** Use TLS 1.3 and apply vendor updates that enable hybrid post-quantum key exchange. A hybrid called X25519MLKEM768 is [already on by default](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) in Chrome 131 and later, Firefox 132 and later, and Safari 26 and later, and Cloudflare reports that [73% of human connections](https://blog.cloudflare.com/project-quantum-leap) to its network use post-quantum encryption. Keep using AES-256 for stored data.
5. **Build crypto-agility.** Make sure you can swap an algorithm, certificate, or key without rebuilding a system. The NSA, the NCSC, and the independent review group all stress crypto-agility.
6. **Write an "if it breaks" playbook.** Decide who verifies news against official sources (NIST, CISA, the NCSC) before anyone acts, and which keys and certificates you would replace first: internet-facing certificates, signing keys, and remote access. For systems that can't be fixed yet, the NSA suggests isolating and monitoring them.

![Checklist titled Your quantum-safe checklist: inventory your cryptography, rank by shelf life, ask vendors for dates, turn on what's available, build crypto-agility, and write an if-it-breaks playbook, with a timeline strip from 2024 to 2035](./images/tnn-rsa-roadmap.png)

## // 04 The road to quantum-safe

**The standards exist.** On Aug 13, 2024, NIST [finalized](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards) its first post-quantum standards: FIPS 203 (ML-KEM) for encryption, FIPS 204 (ML-DSA) for digital signatures, and FIPS 205 (SLH-DSA), a second signature standard built on different math. On Mar 11, 2025, NIST [selected HQC](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) as a backup for ML-KEM, based on error-correcting codes instead of lattices, with a final standard expected in 2027.

**The dates are tightening.**

- NIST's final transition report, [IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (Oct 2026), says RSA and elliptic curve cryptography will be deprecated after 2030 and disallowed after 2035. Because NIST said on Dec 3 that a more aggressive timeline is coming, treat those dates as a ceiling, not a target.
- For the US government's most sensitive systems, [NIST's report](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) cites an executive order and an OMB memo requiring post-quantum key establishment by Dec 31, 2030, and post-quantum signatures by Dec 31, 2031.
- The NSA's [CNSA 2.0 guidance](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF) requires quantum-resistant algorithms in new national security purchases from Jan 1, 2027.
- The UK NCSC's focus is [2031](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) for high-priority systems. [Google](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/) set 2029 for its own migration, and [Cloudflare](https://blog.cloudflare.com/project-quantum-leap) moved its goal from 2029 to 2027.

**"Quantum-safe" is not "quantum encryption."** Post-quantum cryptography is new math that runs on the computers you already own. Quantum key distribution (QKD) is a different idea that needs specialized hardware, and the NSA says it [does not generally consider QKD a practical solution](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0_FAQ_.PDF) for protecting national security systems. For most organizations, the path is post-quantum cryptography.

**Don't bet on one algorithm.** This week's lattice research is a reminder that no standard is guaranteed forever. The review group recommends choosing the highest security level each system supports, using hybrids that combine different kinds of math, and designing systems so that any one piece can be replaced quickly.

> The goal isn't to guess which algorithm falls next. It's to be able to swap one out without a scramble.

## How Top-Notch Network helps

Top-Notch Network exists to elevate those who elevate the world. When headlines move faster than the facts, that means helping service-driven leaders and organizations get clear on what's true and prepare calmly:

- **Cybersecurity Auditing:** a cryptography inventory showing where RSA and similar encryption live across your websites, VPNs, devices, and vendors, and which items carry the most risk
- **IT & Cloud Consulting:** post-quantum roadmaps, TLS upgrades, certificate and key-rotation plans, and the right questions to put to your vendors and cloud providers
- **AI & Automation:** tools that discover certificates and keys, track expiration dates, and flag legacy encryption before it becomes a problem
- **Executive Leadership Coaching:** supporting leaders as they make steady, well-informed decisions when the news is loud and the facts are still settling

## Let's talk

If this week's news has you wondering where your organization relies on RSA or what a post-quantum plan should look like, we'd be glad to talk it through. We offer a trusted outside perspective to help your impact reach the next level.

Reach out anytime at [contact@top-notchnetwork.com](mailto:contact@top-notchnetwork.com).
