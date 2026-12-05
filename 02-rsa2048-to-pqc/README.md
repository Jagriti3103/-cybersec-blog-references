# RSA-2048 to Post-Quantum Cryptography (PQC): Official Standards & Advisories

Companion reference hub for my Medium article: **[RSA-2048 Is on Death Row: The Real Tension Behind Post-Quantum Cryptography](YOUR_MEDIUM_LINK_HERE)**.

All official NIST standards, transition timelines, and December 2026 industry advisories referenced in the blog are collated here.

---

## Official NIST Standards & Transition Deadlines

| Document | Title / Scope | Key Takeaway |
| :--- | :--- | :--- |
| **NIST IR 8547 (Final – Oct 27, 2026)** | [Transition to Post-Quantum Cryptography Standards (PDF)](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf) | Deprecates RSA-2048, RSA-3072, P-256, and Ed25519 after **2030**; disallows after **2035**. |
| **NIST Announcement (Oct 27, 2026)** | [NIST Report Provides Guidelines for Transition to PQC Standards](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography) | Official overview of the finalized migration roadmap. |
| **NIST Urgent Statement (Dec 3, 2026)** | [Statement on Implications of Recent Research on Cryptographic Security](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) | Urges accelerated migration timelines following late-2026 cryptographic research. |
| **FIPS 203** | **ML-KEM** (Module-Lattice-Based Key-Encapsulation Mechanism) | Replaces RSA/DH key establishment (`ML-KEM-768` recommended default). |
| **FIPS 204** | **ML-DSA** (Module-Lattice-Based Digital Signature Algorithm) | Primary replacement for RSA/ECDSA digital signatures. |
| **FIPS 205** | **SLH-DSA** (Stateless Hash-Based Digital Signature Algorithm) | Hash-based backup standard for digital signatures. |

---

## Industry Statements & News Coverage (December 2026)

* **Joint Big Tech Statement (Dec 3, 2026):** [Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle endorse accelerated PQC migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
* **CyberScoop (Dec 4, 2026):** [NIST mulls more 'aggressive' timeline on PQC migration](https://cyberscoop.com/nist-post-quantum-encryption-standards-deprecation-timeline/)
* **Hive Systems (Dec 4, 2026):** [AI Encryption Warning: Why the NSA Wants Post-Quantum Cryptography Now](https://www.hivesystems.com/blog/ai-has-moved-the-post-quantum-deadline)
* **Sysdig (Dec 5, 2026):** [Step one of post-quantum cryptography migration is knowing what you're running](https://www.sysdig.com/blog/step-one-of-post-quantum-migration-is-knowing-what-youre-running)
* **PostQuantum (Dec 3, 2026):** [NSA Post-Quantum Advisory: Accelerate, Don't Panic](https://postquantum.com/security-pqc/nsa-post-quantum-advisory/)
* **Global Deadlines Tracker:** [PQC Deadlines By Country – 13 Critical Government Timelines](https://quantumzeitgeist.com/pqc-deadlines-by-country/)

---
*Curated by [Jagriti Gupta](https://linkedin.com/in/jagriti-gpt) | [Medium](https://medium.com/@jagriti0815)*
