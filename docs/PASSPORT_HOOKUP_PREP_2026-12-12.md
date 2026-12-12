# DIDz — Preparing to Hook into Midnight Passport & Midnight Identity 1.0.0 (2026-12-12)

> **Status:** Architecture preparation note for Build Club cohort 2 and post-cohort roadmap (verified Dec 12, 2026 against live `midnightntwrk` repos: `passport` `d17902e`, `midnight-passport-sdk` `30cde39`, `midnight-did@1.0.0`, `midnight-verifiable-credentials@1.0.0`, `midnight-trust-registry@1.0.0`). **Keep DIDz's core Build Club demo (one issuer / one credential / one verifier) unblocked** — build clean seams now, plug in Passport SDK when it reaches beta release.

## 1. The Dec 2026 Midnight Identity Landscape (Don't Rebuild Official 1.0.0 Bricks)

In early December 2026, `midnightntwrk` promoted three base identity packages to **`1.0.0` on Ledger 9**:
- **`midnight-did@1.0.0`** (pushed Dec 12): `@midnightntwrk/midnight-did-contract`, `jubjub-schnorr`, `domain`, `did`, `api` + companion `midnight-did-resolver`.
- **`midnight-verifiable-credentials@1.0.0`** (published Dec 3): protocol-independent VC/VP Compact primitives, conformance vectors, generic claim metadata, and a bounded `did:midnight` binding extension.
- **`midnight-trust-registry@1.0.0`** (Ledger 9 promoted Dec 10): issuer, verifier, and schema authorization governance.

Crucially, `midnight-verifiable-credentials`'s own README states:
> *"It does **not** contain concrete credential schemas, general adapter frameworks, product use cases, applications, exchange protocols, or deployment environments. Those belong in independently versioned consumer repositories."*

And **`midnightntwrk/passport`** (`spec_version = 6`, 67 circuits, pre-production) owns the **user's smart-account wallet & custody layer** (passkeys, `.night` names, multi-device auth, MIP-0033 scoped grants, MIP-0022 recovery, now evaluating `ML-DSA-65` post-quantum custody in `#239`–`#249`).

**What this means for DIDz:**
- **Adopt/interop with `midnight-did@1.0.0`, `midnight-verifiable-credentials@1.0.0`, and `midnight-trust-registry@1.0.0`** instead of maintaining redundant low-level DID/VC base plumbing.
- **Own the open product lane:** turnkey issuer → holder → verifier flows, credential exchange protocols, selective-disclosure UX, KYCz real-world onboarding, AgenticDID delegation, and vertical customer integrations (CryptoSure, 4Defi, SafeHealthData, RWAz).

## 2. How DIDz Prepares to Hook into Passport Cleanly

### A. Store `(network, owner ACC address)` as the Holder Account Reference
Per Passport's [`contract/GRANT-AUTHENTICATION.md`](../../midnight-Passport-johns_copy/contract/GRANT-AUTHENTICATION.md), applications must bind ownership to **the CAIP-2 network and the holder's ACC contract address**, never to a device key.
- Device replacement, grantee key rotation, and recovery epochs preserve the ACC address.
- **DIDz action:** Add an explicit `AccountSubjectRef` seam (`{ network: Caip2Id, type: "passport_acc" | "did_midnight" | "wallet_key", id: string }`) in `didz-api` / `didz-kernel` so existing Lace/browser wallet flows work today and Passport ACC plugs into the same interface later.

### B. Wire Registry/Issuer/Verifier Actions for MIP-0033 Scoped Authentication Grants
Passport schema 6 (`#231`, `#233`) introduced `issue_auth_grant_with_<device_arm>` and `authenticate_with_grant_<arm>(id, operation, args_hash)`.
- An ACC owner can grant a scoped, time-bounded (`expires_at`), caller-pinned (`callers: [didzRegistryAddress]`) permission for one specific operation (e.g., updating a DIDz credential binding, consenting to a selective-disclosure presentation, or delegating a bounded action to an `AgenticDID` agent) — settling atomically with the DIDz contract call in one transaction.
- **DIDz action:**
  1. Expose deterministic pure-circuit `operation()` identifiers on DIDz contracts (matching Passport's `probe-grant-authentication.compact` pattern) so Passport wallets can bind grants to exact DIDz operations.
  2. Never assume a Passport account is trusted until discovery verifies `authenticationGrantCapabilities({ network, observeNetwork })` and confirms **retired maintenance authority** (empty committee, threshold 1).
  3. Handle grant revocation and recovery-epoch resets cleanly (prompt for a fresh grant when `issued_at`/epoch advances).

### C. Keep Wallet Connector Behind a Swappable Provider Interface
Passport's `passport-demo` frames apps by URL and uses WebAuthn-PRF passkeys (`midnight-passport-sdk` is still beta-v1 spec). Meanwhile, `didz-ui` needs to work today with standard Midnight DApp Connector wallets (Lace / 1AM).
- **DIDz action:** Keep `SIGN_IN_SELECTIONS.md` and `didz-ui`'s wallet layer behind a small `WalletSessionAdapter` interface (`connect`, `getSubjectRef`, `proveAndSubmit`, `requestScopedGrant?`) so Passport becomes a second adapter alongside Lace rather than a rewrite.

### D. Adopt Evidence & Verification Discipline (from Selûne + Passport)
- Pin every DIDz conformance/deployment report to exact commit SHA, Compact compiler version (`0.36.1`, `pragma language_version 0.28;`), and Ledger version (`9`). Never upgrade simulator passes to deployed-network claims.
- Use 3-way verification outcomes (`Valid` / `InvalidSignature` / `MalformedInput`) instead of bare booleans in DIDz verifier APIs.
- Track one MARS-style obligation ledger (EARS requirement → pinned `.compact` SHA-256) for `DIDzRegistry` before drafting any future MIP in `midnightntwrk/midnight-improvement-proposals`.

## 3. Near-Term Checklist (Sequenced for Build Club Cohort 2)
- [ ] Keep Build Club cohort 2 demo (one issuer / one credential / one verifier) focused and shippable on Ledger 9 / Compact `0.36.1`.
- [ ] Audit `midnight-did@1.0.0` and `midnight-verifiable-credentials@1.0.0` package APIs for direct reuse vs. thin adapter in `didz-api`.
- [ ] Add `AccountSubjectRef` (`passport_acc` | `did_midnight`) + deterministic `operation()` tags so MIP-0033 grant hookup is additive later.
- [ ] Track `midnight-passport-sdk` beta v1 release and Passport `#241` (PQ custody decision) + `#236` (removed-device witness delivery) before shipping a live Passport integration.
