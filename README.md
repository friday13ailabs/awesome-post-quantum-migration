# Post-Quantum Now

**The NSA says US national security systems should move to post-quantum cryptography *immediately*. This is the list of what to read, what to check, and what already supports it.**

On 2 December 2026 the NSA told owners of US national security systems to "immediately accelerate" the move to post-quantum cryptography (PQC). The same day, a joint ONCD/NSA/CISA statement said AI companies had disclosed discoveries that "impact the security of some cryptography currently in use", while assessing that they do **not** present "an immediate and widespread threat". This repository collects the primary sources, standards, tools and vendor announcements in one place. It is only a collection of information already available online, gathered to help people better understand post-quantum migration.

> **What this list is:** links to primary sources, with one line each.
> **What it is not:** advice for your particular system, or a claim that any specific algorithm is broken.
> Interpretation is labelled as interpretation.
>
> Links last tested: **16 December 2026**. Descriptions last checked against their pages: **3 December 2026** (NSA press release, joint statement and OpenSSH page re-read on 16 December).

## Contents

- [Start here](#start-here)
- [Where to start, by role](#where-to-start-by-role)
- [Quick self-checks](#quick-self-checks)
- [Common questions](#common-questions)
- [The December 2026 advisory](#the-december-2026-advisory)
- [Reading the advisory: expert commentary](#reading-the-advisory-expert-commentary)
- [Standards](#standards)
- [Government migration guidance](#government-migration-guidance)
- [What already supports PQC](#what-already-supports-pqc)
- [Find your own cryptography: inventory and scanning](#find-your-own-cryptography-inventory-and-scanning)
- [Libraries](#libraries)
- [For everyone: basics that still matter](#for-everyone-basics-that-still-matter)
- [Books](#books)
- [Glossary](#glossary)
- [Contributing](#contributing)

## Start here

**What happened.** See the paragraph at the top: an NSA advisory for US national security systems, and a joint government statement, both on 2 December 2026.

**How serious officials say it is.** The joint statement's assessment is that this is not "an immediate and widespread threat". Neither it nor the NSA press release says what was found or names an affected algorithm.

**Does it affect me?**

- You run or supply a US national security system: the advisory is addressed to you. Read [the advisory](#the-december-2026-advisory).
- You run other servers, software or a company: the advisory is not addressed to you. The NSA press release notes that nearly all modern technology depends on cryptography. Other governments publish their own timelines; see [Government migration guidance](#government-migration-guidance).
- You just use a phone and a browser: several widely used products already turn on post-quantum key exchange by default; see [What already supports PQC](#what-already-supports-pqc) and [For everyone](#for-everyone-basics-that-still-matter).

**What to look at first.** The NSA press release ends with three steps: inventory your cryptographic dependencies, assess risk, then triage and implement. The six actions are summarised under [The December 2026 advisory](#the-december-2026-advisory); tools for the first step are under [Find your own cryptography](#find-your-own-cryptography-inventory-and-scanning).

## Where to start, by role

Pointers into this list, not a plan for your system.

- **Developer** - Find what your code and dependencies use with the [inventory tools](#find-your-own-cryptography-inventory-and-scanning), then see what your language or library already ships under [Libraries](#libraries) and [What already supports PQC](#what-already-supports-pqc). The algorithms and TLS hybrids are defined under [Standards](#standards).
- **Ops / sysadmin** - Run the [quick self-checks](#quick-self-checks) against your own servers, then read actions 2 and 5 of [the advisory](#the-december-2026-advisory) (TLS 1.3, hybrid key exchange, updates). The OpenSSL and OpenSSH entries are under [What already supports PQC](#what-already-supports-pqc).
- **Security lead / CISO** - Read the six actions in [the advisory](#the-december-2026-advisory) and NIST IR 8547 under [Standards](#standards). National timelines are under [Government migration guidance](#government-migration-guidance); the vendor questions checklist is under [Find your own cryptography](#find-your-own-cryptography-inventory-and-scanning).
- **Everyone else** - [Start here](#start-here), [Common questions](#common-questions) and [For everyone](#for-everyone-basics-that-still-matter).

## Quick self-checks

These show what a connection negotiates today, nothing more. Only scan servers you run or are allowed to test.

- **Your browser** - Open [Cloudflare Research: Post-Quantum Key Agreement](https://pq.cloudflareresearch.com/). The page reports the key agreement your browser negotiated with it (for example X25519MLKEM768). It tests that one connection only.
- **Your SSH client** - `ssh -Q kex | grep -E 'mlkem|sntrup'` lists the post-quantum key exchanges your client supports. From OpenSSH 10.1 the client also warns when a server does not offer one; the [OpenSSH page](https://www.openssh.org/pq.html) explains the warning and what to update.
- **Your TLS server** - The forward-secrecy check of [testssl.sh](https://github.com/testssl/testssl.sh) (`testssl.sh --fs your.host`) lists the key-exchange groups a server offers. Since version 3.2 it prints a line for the KEMs offered, such as X25519MLKEM768.

## Common questions

Answers use only the joint statement and the NSA press release linked below. Where they are silent, this says so.

- **Is RSA or elliptic-curve cryptography broken?** Neither the joint statement nor the NSA press release says that. The joint statement says the discoveries "impact the security of some cryptography currently in use" and are not "an immediate and widespread threat"; neither document names an affected algorithm. Views on which algorithms might be meant are commentary; see [Reading the advisory](#reading-the-advisory-expert-commentary).
- **Is this about quantum computers?** Not only. The NSA press release names two concerns: the newly disclosed discoveries, and the existing concern about quantum computing. The joint statement does not mention quantum computing; it describes discoveries disclosed by AI companies.
- **Who is the advisory for?** Owners, operators and vendors of US national security systems. The joint statement speaks more broadly of industry and government upgrading together, without listing steps. For guidance aimed at other organisations, see [Government migration guidance](#government-migration-guidance).
- **Why move now if the threat is not immediate?** The NSA press release gives two reasons: adversaries already collect encrypted data to decrypt later, and firmware signatures and hardware roots of trust are hard to change once equipment is bought.
- **What does the NSA ask national security system owners to do?** The six actions in the advisory PDF, summarised under [The December 2026 advisory](#the-december-2026-advisory), starting with an inventory of where cryptography is used.
- **What is not public?** Neither document describes the discoveries. Anything more specific is interpretation.

## The December 2026 advisory

- [NSA press release: NSA Advises Immediate Transition to Post-Quantum Cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) - 2 Dec 2026. Addressed to national security system owners, operators and vendors. Lists six priority actions: inventory, quantum-resistant firmware signatures, CNSA 2.0 in acquisitions, transition plans, crypto agility, tracking vulnerable systems.
- [NSA advisory: Immediate Actions to Push Toward Post-Quantum (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) - The advisory itself (PP-26-4956, 7 pages). Six actions, quick wins first:
  1. Inventory where cryptography is used, flagging algorithms not approved in CNSA 2.0 or 1.0 (for example elliptic curves other than P-384 or P-521, EdDSA, deprecated Diffie-Hellman groups).
  2. Move TLS services to TLS 1.3 with approved profiles; use hybrid key exchange per RFC 10024 where needed.
  3. Stand up post-quantum certificate authorities and roots of trust.
  4. Replace or reconfigure certificates, PKI and code signing.
  5. Update software and firmware to turn on PQC.
  6. Isolate systems that cannot be upgraded and monitor live traffic for weak cryptography.

  Its appendix lists the CNSA 2.0 algorithms (ML-KEM-1024, ML-DSA-87, AES-256, SHA-384/512, LMS/XMSS) and, as an interim fallback, CNSA 1.0 (P-384, RSA and Diffie-Hellman with at least 3072 bits).
- [Joint Statement from ONCD, NSA and CISA on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/) - 2 Dec 2026. AI ("SI") companies disclosed findings affecting some cryptography; current assessment is no immediate and widespread threat; refers to Executive Order 14412.
- [NSA Post-Quantum Cryptography Resource Hub](https://www.nsa.gov/Cybersecurity/Post-Quantum-Cryptography-Resource-Hub/) - NSA's PQC guidance, including the CNSA 2.0 FAQ (Oct 2026 update). States that new commercial national security systems must support quantum-resistant algorithms by 2027.

## Reading the advisory: expert commentary

Commentary and interpretation, not official text.

- [Filippo Valsorda: What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) - A cryptographer's reading of why the advisory flags curves other than P-384 and P-521. His conclusion that 256-bit curves (P-256, X25519, Ed25519) may be weakened is his interpretation; the NSA has not said so.
- [Cloud Security Alliance research note on the advisory](https://labs.cloudsecurityalliance.org/research/csa-research-note-nsa-immediate-pqc-directive-private-disclo/) - What the advisory asks for, and the problem of acting on undisclosed findings.
- [Council on Foreign Relations: What the NSA's Post-Quantum Encryption Warning Really Means](https://www.cfr.org/articles/what-the-nsas-post-quantum-encryption-warning-really-means) - Policy view.
- [Bitsight: The Post-Quantum Push: What the NSA Advisory Means, and What It Doesn't](https://www.bitsight.com/blog/what-the-nsa-post-quantum-pqc-advisory-means-for-security-teams) - Argues the core guidance is unchanged; practical steps such as hybrid key exchange, TLS 1.3 and crypto agility.
- [VentureBeat: NSA cites AI discoveries in encryption warning](https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers) - News coverage with expert quotes.

## Standards

- [FIPS 203: ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) - NIST's post-quantum key-encapsulation standard (from CRYSTALS-Kyber).
- [FIPS 204: ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) - NIST's main post-quantum signature standard (from CRYSTALS-Dilithium).
- [FIPS 205: SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final) - Stateless hash-based signatures (from SPHINCS+).
- [NIST Post-Quantum Cryptography project](https://csrc.nist.gov/projects/post-quantum-cryptography) - The standardisation process, including HQC (selected 2025) and FN-DSA (Falcon), both still being standardised.
- [NIST IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final) - NIST's final report (Oct 2026) on moving from quantum-vulnerable algorithms to the PQC standards.
- [NIST SP 800-208: Stateful hash-based signatures (LMS, XMSS)](https://csrc.nist.gov/pubs/sp/800/208/final) - Specifies the LMS and XMSS stateful hash-based signature schemes.
- [RFC 9954: Hybrid Key Exchange in TLS 1.3](https://datatracker.ietf.org/doc/rfc9954/) - How classical and post-quantum key exchange are combined.
- [RFC 10024: PQ/T Hybrid Key Agreement for TLS 1.3](https://datatracker.ietf.org/doc/rfc10024/) - Defines the hybrid groups such as X25519MLKEM768 that browsers and CDNs use.

## Government migration guidance

- [CISA: Post-Quantum Cryptography Initiative](https://www.cisa.gov/topics/risk-management/quantum) - US civilian guidance and resources.
- [CISA and G7: Preparing for the Post-Quantum Era: A Call to Action](https://www.cisa.gov/resources-tools/resources/preparing-post-quantum-era-call-action) - Sep 2026 call to action from CISA and the G7 Cyber Security Working Group.
- [NCSC (UK): Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) - Milestones for 2028, 2031 and 2035.
- [NCSC (UK): Next steps in preparing for post-quantum cryptography](https://www.ncsc.gov.uk/whitepaper/next-steps-preparing-for-post-quantum-cryptography) - Planning guidance.
- [BSI (Germany): Quantum-safe cryptography](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Informationen-und-Empfehlungen/Quantentechnologien-und-Post-Quanten-Kryptografie/quantentechnologien-und-post-quanten-kryptografie_node.html) - German federal guidance and recommendations.
- [EU: Coordinated Implementation Roadmap for the transition to PQC](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) - EU member-state roadmap.
- [ENISA: Post-Quantum Cryptography: Current state and quantum mitigation](https://www.enisa.europa.eu/publications/post-quantum-cryptography-current-state-and-quantum-mitigation) - EU agency report from 2021; useful background on hybrid schemes, but it predates the FIPS standards.
- [Canadian Centre for Cyber Security: Roadmap for the migration to PQC](https://www.cyber.gc.ca/en/guidance/roadmap-migration-post-quantum-cryptography-government-canada-itsm40001) - Canada's federal roadmap.

## What already supports PQC

Vendor and project announcements. Check the linked page for the current state; support changes quickly.

**Messaging**

- [Signal: PQXDH](https://signal.org/blog/pqxdh/) - Post-quantum key agreement in Signal.
- [Signal: SPQR, the Triple Ratchet](https://signal.org/blog/spqr/) - Post-quantum protection added to Signal's ongoing ratchet.
- [Apple: iMessage with PQ3](https://security.apple.com/blog/imessage-pq3/) - Apple's post-quantum iMessage protocol.

**Web and TLS**

- [Google: A new path for Kyber on the web](https://security.googleblog.com/2024/09/a-new-path-for-kyber-on-web.html) - Chrome's switch from Kyber to ML-KEM for TLS key exchange.
- [Cloudflare: State of the post-quantum Internet in 2025](https://blog.cloudflare.com/pq-2025/) - Over half of human web traffic to Cloudflare already uses post-quantum key agreement.
- [Cloudflare targets 2029 for full post-quantum security](https://blog.cloudflare.com/post-quantum-roadmap/) - Cloudflare's milestones, centred on post-quantum authentication.
- [OpenSSL 3.5 release](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/) - OpenSSL 3.5 LTS, adding ML-KEM, ML-DSA and SLH-DSA.

**SSH**

- [OpenSSH: post-quantum key agreement](https://www.openssh.org/pq.html) - Post-quantum key exchange by default since 9.0 (2022), hybrid mlkem768x25519 as the default since 10.0; explains the warning that 10.1 and later show when a connection is not post-quantum.

**Cloud**

- [AWS: post-quantum cryptography](https://aws.amazon.com/security/post-quantum-cryptography/) - AWS migration plan and supported services.
- [Google Cloud: post-quantum cryptography](https://cloud.google.com/security/resources/post-quantum-cryptography) - Google's hub: 2029 migration target, threat model, post-quantum signatures and KEMs in Cloud KMS, post-quantum key exchange on load balancers, Android and Chrome plans.
- [Microsoft: Quantum-safe security progress](https://www.microsoft.com/en-us/security/blog/2025/08/20/quantum-safe-security-progress-towards-next-generation-cryptography/) - Microsoft's Quantum Safe Program: early adoption by 2029, full transition by 2033.

**Operating systems and languages**

- [Go: crypto/mlkem package](https://pkg.go.dev/crypto/mlkem) - ML-KEM in the Go standard library.
- [Java: JEP 496, ML-KEM](https://openjdk.org/jeps/496) and [JEP 497, ML-DSA](https://openjdk.org/jeps/497) - Post-quantum algorithms in the JDK since JDK 24.

## Find your own cryptography: inventory and scanning

Every guide starts with the same step: find out where you use RSA and elliptic-curve cryptography.

- [CBOMkit](https://github.com/cbomkit/cbomkit) - Builds a Cryptography Bill of Materials (CBOM) from source code.
- [sonar-cryptography](https://github.com/cbomkit/sonar-cryptography) - SonarQube plugin that finds cryptographic assets in code.
- [CycloneDX: Cryptography Bill of Materials](https://cyclonedx.org/capabilities/cbom/) - The standard format for crypto inventories.
- [testssl.sh](https://github.com/testssl/testssl.sh) - Checks a server's TLS configuration from the command line, including which key-exchange groups it offers.
- [SSLyze](https://github.com/nabla-c0d3/sslyze) - Fast TLS configuration scanner.
- [voidly-verify](https://github.com/EmperorMew/voidly-verify) - One-file Node script that opens a TLS 1.3 handshake to each host and reports whether the peer negotiated a hybrid KEM key exchange instead of a named classical ECDH group; zero dependencies.
- [Post-quantum questions to ask your vendors (PDF)](https://media.defense.gov/2026/Nov/04/2004022835/-1/-1/0/POST_QUANTUM_QUESTIONS_TO_ASK_YOUR_VENDORS.PDF) - NSA, ASD's ACSC and CISA checklist for third-party readiness, Nov 2026. A [quick-reference version (PDF)](https://media.defense.gov/2026/Nov/04/2004022978/-1/-1/0/POST_QUANTUM_QUESTIONS_QUICK_REFERENCE_LIST.PDF) is also available.

## Libraries

- [Open Quantum Safe: liboqs](https://github.com/open-quantum-safe/liboqs) - C library of post-quantum algorithms, with bindings for many languages.
- [Open Quantum Safe: oqs-provider](https://github.com/open-quantum-safe/oqs-provider) - Adds post-quantum algorithms to OpenSSL 3; for research and prototyping.
- [PQClean](https://github.com/PQClean/PQClean) - Retired and archived in Aug 2026; its README points to the successor projects (mlkem-native, mldsa-native, slhdsa-c, liboqs).
- [Cloudflare CIRCL](https://github.com/cloudflare/circl) - Go cryptography library including post-quantum schemes.
- [Bouncy Castle](https://www.bouncycastle.org/) - Java and C# libraries with post-quantum algorithms.
- [PyCryptodome](https://github.com/Legrandin/pycryptodome) - Self-contained Python library; since late 2026 it adds ML-KEM, ML-DSA, SLH-DSA and the hybrid X-Wing KEM (ML-KEM-768 + X25519) for HPKE. No TLS of its own.
- [rustls](https://github.com/rustls/rustls) - Rust TLS library; X25519MLKEM768 hybrid key exchange is available with the aws-lc-rs provider.
- [AWS-LC](https://github.com/aws/aws-lc) - AWS's general-purpose crypto library with ML-KEM and ML-DSA.

## For everyone: basics that still matter

Post-quantum key exchange protects traffic; it does not replace ordinary security hygiene.

- [NCSC (UK): Cyber Aware](https://www.ncsc.gov.uk/cyberaware/home) - Five essential actions for individuals and families.
- [BSI: Digital consumer protection](https://www.bsi.bund.de/EN/Themen/Verbraucherinnen-und-Verbraucher/verbraucherinnen-und-verbraucher_node.html) - German federal advice for consumers.
- [FIDO Alliance: Passkeys](https://fidoalliance.org/passkeys/) - Phishing-resistant sign-in.
- [CISA: Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - What attackers are using now; patch these first.

## Books

Free legal copies are marked **free**. Editions checked against the publisher's or author's page, or the publisher's listing in search results.

**Start here**

- [Serious Cryptography, 2nd edition](https://nostarch.com/serious-cryptography-2nd-edition) - Jean-Philippe Aumasson, No Starch Press, 2024. Practical and rigorous first book.
- [Real-World Cryptography](https://www.manning.com/books/real-world-cryptography) - David Wong, Manning, 2021. For people with no cryptography background; includes a post-quantum chapter.
- [Understanding Cryptography, 2nd edition](https://link.springer.com/978-3-662-69006-2) - Christof Paar, Jan Pelzl, Tim Güneysu, Springer, 2024. Textbook that now covers post-quantum algorithms.
- [Crypto Dictionary](https://nostarch.com/crypto-dictionary) - Jean-Philippe Aumasson, No Starch Press, 2021. Short reference for the vocabulary.

**Practitioners**

- [Security Engineering, 3rd edition](https://www.cl.cam.ac.uk/archive/rja14/book.html) - Ross Anderson, Wiley, 2020. The standard book on building secure systems. Chapters **free** on the author's page.
- [Becoming Quantum Safe](https://www.wiley.com/en-us/Becoming+Quantum+Safe%3A+Protect+Your+Business+and+Mitigate+Risks+with+Post-Quantum+Cryptography+and+Crypto-Agility-p-9781394374328) - Jai Singh Arun, Ray Harishankar, Walid Rjaibi, Wiley, 2025. PQC migration and crypto agility for security leaders.
- [Bulletproof TLS and PKI, 2nd edition](https://www.feistyduck.com/books/bulletproof-tls-and-pki/) - Ivan Ristić, Feisty Duck, 2022. TLS deployment reference; predates hybrid post-quantum TLS.
- [Threat Modeling: Designing for Security](https://www.wiley.com/en-us/Threat+Modeling%3A+Designing+for+Security-p-9781118809990) - Adam Shostack, Wiley, 2014. How to find what can go wrong before attackers do.
- [Cryptography Engineering](https://www.schneier.com/books/cryptography-engineering/) - Niels Ferguson, Bruce Schneier, Tadayoshi Kohno, Wiley, 2010. Still good on mindset; specifics are dated.

**Deeper theory**

- [Introduction to Modern Cryptography, Revised 3rd edition](https://www.routledge.com/Introduction-to-Modern-Cryptography-Revised-Third-Edition/Katz-Lindell/p/book/9781032496795) - Jonathan Katz, Yehuda Lindell, CRC Press, 2025. The standard provable-security text; the revised printing adds quantum computing.
- [A Graduate Course in Applied Cryptography](https://toc.cryptobook.us/) - Dan Boneh, Victor Shoup. **Free** draft from the authors; covers lattices and post-quantum signatures.
- [Introduction to Mathematical Cryptography, 2nd edition](https://www.math.brown.edu/johsilve/MathCryptoHome.html) - Hoffstein, Pipher, Silverman, Springer, 2014. Maths-first, including lattice cryptography.

**Post-quantum specific**

- [Post-Quantum Cryptography](https://link.springer.com/10.1007/978-3-540-88702-7) - Daniel J. Bernstein, Johannes Buchmann, Erik Dahmen (eds.), Springer, 2009. Foundational survey; predates the 2024 NIST standards.
- [A Decade of Lattice Cryptography](https://eprint.iacr.org/2015/939) - Chris Peikert, 2016. **Free** survey of the maths behind ML-KEM and ML-DSA.
- [Quantum Computation and Quantum Information](https://www.cambridge.org/highereducation/books/quantum-computation-and-quantum-information/01E10196D0A682A6AEFFEA52D53BE9AE) - Michael Nielsen, Isaac Chuang, Cambridge, 2010. The standard quantum-computing text, including Shor's algorithm.

## Glossary

- **PQC** - Post-quantum cryptography: algorithms designed to resist attacks by quantum computers.
- **ML-KEM** - The NIST standard for post-quantum key exchange (FIPS 203).
- **ML-DSA / SLH-DSA** - NIST standards for post-quantum signatures (FIPS 204 / 205).
- **Hybrid** - Combining a classical algorithm (for example X25519) with a post-quantum one, so the connection stays safe if either holds.
- **Harvest now, decrypt later** - Recording encrypted traffic today to decrypt it once the means exist.
- **CNSA 2.0** - The NSA's algorithm suite for US national security systems.
- **CBOM** - Cryptography Bill of Materials: an inventory of where and how a system uses cryptography.
- **Crypto agility** - Being able to swap algorithms without rebuilding the system.

## Contributing

Pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first: primary sources only, one line per entry, no product marketing.

## Disclaimer

This is a reading list, not security advice. The maintainers are not affiliated with the NSA, CISA, NIST or any vendor listed. Check the original source before acting on anything here.

## Legal notice

Maintained by Friday13 AI Labs. Legal notice (Impressum): [friday13ailabs.com/impressum](https://friday13ailabs.com/impressum). For corrections or takedown requests, open an issue or use the contact details there.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the authors have waived all copyright and related rights to this list. This covers only this list's own descriptions and compilation, not the linked pages, which remain under their own terms.
