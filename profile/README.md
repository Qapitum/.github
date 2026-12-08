# Qapitum

**Non-Custodial Post-Quantum USDG Yield Infrastructure for Robinhood Chain**

[qapitum.tech](https://qapitum.tech) · [Protocol Specification](https://qapitum.tech/protocol/) · [Security Model](https://qapitum.tech/security/) · [Transparency](https://qapitum.tech/transparency/) · [X (@qapitum)](https://x.com/qapitum)

Qapitum deploys deterministic, non-upgradeable personal smart-contract vaults (`QapitumVault`) that supply Global Dollar (`USDG`) into verified ERC-4626 Morpho markets on Robinhood Chain (`4663`) while requiring onchain **NIST FIPS 204 ML-DSA-44** lattice signature verification on every asset withdrawal, share redemption, and key rotation.

## Core Principles

- **Post-Quantum Exit Authorization:** Every exit verifies a `2,420`-byte ML-DSA-44 signature onchain against the vault's pinned `20,545`-byte NTT public-key blob (`EXTCODEHASH`) via `PQVerifierAdapter`.
- **True Self Custody:** Zero administrative keys, zero proxy upgrade hooks, zero transferable wrapper tokens, and zero ECDSA withdrawal bypasses.
- **Independent Recovery CLI:** Generate Argon2id + AES-256-GCM backups locally, verify restore decryption, and exit from any gas-paying EVM account via `pnpm cli withdraw` with zero website or backend dependency.
- **Explicit Risk & Audit Boundaries:** Pre-audit open-source software (`MIT`). Robinhood Chain Mainnet (`4663`) market data is read live while financial writes remain hard-gated (`evaluateReleaseGates`) pending external smart-contract and cryptographic audits.

## Repository

- **[Qapitum/qapitum](https://github.com/Qapitum/qapitum):** Monorepo containing the Cancun EVM Solidity suite (`contracts/`), `@qapitum/crypto`, `@qapitum/sdk` + standalone CLI, `@qapitum/config`, `@qapitum/ui`, Supabase RLS schema (`supabase/`), interoperability tests, and the Next.js 15 web application (`apps/web/`).
