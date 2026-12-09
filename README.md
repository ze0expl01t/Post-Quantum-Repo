# PQC Infrastructure Readiness Assessment Template

A practical **Post-Quantum Cryptography (PQC) Readiness Assessment & CBOM Worksheet** template for auditing cryptographic inventory, TLS/VPN/PKI configurations, and quantum exposure across enterprise or organizational IT infrastructure (ERP, databases, web/proxy servers, virtualization, identity/PKI, network/VPN, and backup systems).

## What’s Inside
- **Readiness Scoring Guide (Level 0 – 3):** Classify assets from legacy/unsupported (`Level 0`) to quantum-safe/hybrid active (`Level 3`) aligned with **NIST IR 8547 (Pre-2030)** planning.
- **CBOM Assessment Worksheet:** Structured table covering application, network, runtime, virtualization, identity/CA, and backup domains with risk ratings and mitigation actions.
- **Field Technical Verification Checklist:** Practical commands and checks (e.g., `openssl version`, `openssl s_client`, SSH hybrid key exchange, CA/keystore checks, and VPN/backup verification).
- **Sign-Off Block:** Standard summary and approval section for IT audit documentation.

## Usage
1. Download or copy the `.docx` template from this repository.
2. Customize the header, audit scope, and asset rows to match your environment.
3. Record actual versions, cryptographic mechanisms, readiness scores, and mitigation status during your audit.
