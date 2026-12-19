# DIDz.io Roadmap

> **Stage:** TestWired (localnet) — preprod in progress (per [`BUILD_STAGES.md`](../DIDzMonolith-docs/standards/BUILD_STAGES.md)).
> **Last updated:** December 19, 2026.

## Active priorities

| Item | Status | Notes |
|---|---|---|
| `DIDzRegistry` (17 circuits) + `TrustedIssuerRegistry` (11 circuits) localnet deploy | `passed` | Deployed & exercised on local Midnight network via `@didz/adapter-midnight-localnet` (chunked deploy for `DIDzRegistry`) |
| Preprod deployment of both registries | `open` | Verify target toolchain against [Midnight support matrix](https://docs.midnight.network/relnotes/support-matrix) (Ledger 9) |
| Ledger 9 re-compilation & re-benchmark | `open` | Contracts were last validated on `compactc 0.31.1`; current workstation has `0.36.1` |
| Apply stage-neutral naming rule to `frontend-demoland/` & `frontend-demoland-portal/` | `open` | Dec 19 house rule: avoid hardcoding `demoland` in graduating app dirs (keep `demoland` only on mock adapters/banners) |
| Clean up stale flat `build/zkir/` (7 Jul 5 `TrustedIssuerRegistry` circuits) | `open` | Canonical artifacts live under `build/didz-registry/zkir/` (17) and `build/trusted-issuer-registry/zkir/` (11) |
| **Review git-tracked `biomertics for KYCz_us_app.pdf`** | `decision` | Tracked inside `DIDz-io` (whereas the root monolith `.gitignore` marks it sensitive/never-commit). Confirm with John before removing |
| Prepare DIDz / TaskFence MIP drafts | `open` | Upstream: `https://github.com/midnightntwrk/midnight-improvement-proposals` |

## ZKIR baseline summary (captured Dec 19, 2026)

Measured with `node ../scripts/zkir-baseline.mjs build` (ZKIR `2.0`, zero `ec_mul`, zero `transient_hash`):

- **`build/didz-registry/zkir/` (17 circuits):** 15–256 instructions.
  - Largest: `attest_to_did.zkir` (256 instr, 2 `persistent_hash`, 9 `constrain_bits`), `prove_attestation.zkir` (200 instr, 2 `persistent_hash`, 8 `constrain_bits`).
  - Smallest: `advance_epoch.zkir` (15 instr, 0 hashes).
- **`build/trusted-issuer-registry/zkir/` (11 circuits):** 89–175 instructions.
  - Largest: `approveIssuer.zkir` (175 instr, 3 `persistent_hash`, 7 `constrain_bits`), `revokeIssuer.zkir` / `updateAssuranceLevel.zkir` (164 instr, 3 `persistent_hash`).
  - Smallest: `addAdmin.zkir` (89 instr, 2 `persistent_hash`).
- **Stale flat `build/zkir/` (7 circuits, Jul 5):** older pre-split `TrustedIssuerRegistry` output — do **not** use for optimization before/after comparisons.

## Related docs

- [`PUNCHLIST.md`](PUNCHLIST.md) — historical punchlist
- [`BUILD_CLUB_COHORT2_DECISION_2026-10-07.md`](BUILD_CLUB_COHORT2_DECISION_2026-10-07.md) — Build Club cohort 2 scope decision
- [`../DIDzMonolith-docs/ROADMAP.md`](../DIDzMonolith-docs/ROADMAP.md) — monolith-wide roadmap
