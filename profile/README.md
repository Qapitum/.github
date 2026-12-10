# Qapitum

CA: 0xee41c3b103842cA5B6578e4f029967DBee357372

**Non-Custodial Post-Quantum USDG Yield Infrastructure for Robinhood Chain**

[qapitum.tech](https://qapitum.tech) · [Protocol Specification](https://qapitum.tech/protocol/) · [Security Model](https://qapitum.tech/security/) · [Transparency](https://qapitum.tech/transparency/) · [X (@qapitum)](https://x.com/qapitum)

Qapitum deploys deterministic, non-upgradeable personal smart-contract vaults (`QapitumVault`) that supply Global Dollar (`USDG`) into verified ERC-4626 Morpho markets on Robinhood Chain (`4663`) while requiring onchain **NIST FIPS 204 ML-DSA-44** lattice signature verification on every asset withdrawal, share redemption, and key rotation.

## Core Principles

- **Post-Quantum Exit Authorization:** Every exit verifies a `2,420`-byte ML-DSA-44 signature onchain against the vault's pinned `20,545`-byte NTT public-key blob (`EXTCODEHASH`) via `PQVerifierAdapter`.
- **True Self Custody:** Zero administrative keys, zero proxy upgrade hooks, zero transferable wrapper tokens, and zero ECDSA withdrawal bypasses.
- **Independent Recovery CLI:** Generate Argon2id + AES-256-GCM backups locally, verify restore decryption, and exit from any gas-paying EVM account via `pnpm cli withdraw` with zero website or backend dependency.
- **Live Robinhood Chain Mainnet Suite:** Direct non-custodial USDG yield staking (`Steakhouse USDG`, `0xBeEff033F34C046626B8D0A041844C5d1A5409dd`) and personal post-quantum vaults (`QapitumVaultFactory`, [`0x1C6A7ABb4CfD08304823fa3A4cBC350fe773e0D7`](https://robinhoodchain.blockscout.com/address/0x1C6A7ABb4CfD08304823fa3A4cBC350fe773e0D7), `3.00%` realized-yield burn to `0x000000000000000000000000000000000000dEaD`) run live on Robinhood Chain Mainnet (`4663`).

## Repository

- **[Qapitum/qapitum](https://github.com/Qapitum/qapitum):** Monorepo containing the Cancun EVM Solidity suite (`contracts/`), `@qapitum/crypto`, `@qapitum/sdk` + standalone CLI, `@qapitum/config`, `@qapitum/ui`, Supabase RLS schema (`supabase/`), interoperability tests, and the Next.js 15 web application (`apps/web/`).
