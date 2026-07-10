# RFC-0002: EtherBranch Integration

| Field | Value |
|-------|-------|
| **Status** | Accepted |
| **Author(s)** | @oldwest/core-team |
| **Created** | 2026-07-01 |
| **Updated** | 2026-07-09 |

## Summary

Delegate all wallet and payment functionality to EtherBranch. OldWest stores wallet IDs and addresses only — never private keys.

## Motivation

Managing cryptocurrency wallets introduces security, compliance, and operational burden. EtherBranch provides battle-tested wallet infrastructure purpose-built for open-source contributor rewards.

## Detailed Design

See [oldwest-funding/architecture/etherbranch-integration.md](https://github.com/oldwest/oldwest-funding/blob/main/architecture/etherbranch-integration.md).

Key decisions:
- OAuth-based wallet linking
- Signature verification for wallet ownership
- Multi-sig treasury via EtherBranch
- Payment queue with EtherBranch execution
- Public receipts for all disbursements

## Drawbacks

- Dependency on external service
- Requires EtherBranch availability for payouts

## Alternatives

- **Self-hosted wallets** — Rejected: security risk
- **Direct MetaMask integration only** — Rejected: limits payment automation

## Implementation Plan

1. v0.1: Wallet linking prototype
2. v0.5: Testnet reward payouts
3. v1.0: Mainnet treasury and production payouts
