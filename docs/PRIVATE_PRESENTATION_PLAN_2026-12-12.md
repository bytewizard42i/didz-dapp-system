# DIDz | One private presentation with a replaceable wallet

Engineering proposal, 12 December 2026. Local source baseline `d0724e8bba4d`. The [cohort decision](../BUILD_CLUB_COHORT2_DECISION_2026-10-07.md) calls for one issuer, one holder credential and one verifier. Keep that target. Start with the question “Does the presenter currently satisfy this membership rule?”

## Three actions with different meaning

- [Registering a subject](../contracts/DIDzRegistry.compact) creates a durable identity record with lifecycle and control rules. A wallet change may require a new authorization or credential. It need not create another person.
- **Issuing** signs a statement that binds claims to the intended holder. Authenticate the issuer's authority for that schema. A signature from an arbitrary key establishes no such authority.
- **Presenting** proves a requested fact for a specific verifier and operation. Merely transferring a shielded token proves neither the holder binding nor the current status of the credential.

## Minimal demonstration

1. Configure one authorized issuer and a single schema version. Issue a synthetic membership credential to a holder-controlled key with an expiry and revocable status. Commit only to high-entropy or independently blinded material. Keep source claims and opening material private.
2. A verifier creates a one-use challenge for an audience, network, operation, policy version and deadline. Sign or authenticate the request. Display what will be shared and ask the holder to approve.
3. The holder proves issuer authorization, current validity, required attributes and control of the bound key. Bind the presentation to the complete request. Use a pairwise subject or omit a persistent identifier when possible.
4. The verifier independently obtains accepted keys and fresh status, checks the proof against the intended request and atomically consumes the challenge with its effect. A timeout or unknown status blocks acceptance. A changed device, recovered account or issuer key triggers a fresh authorization check.
5. Show an accepted presentation, then a revoked one. Repeat with a different verifier to test correlation. Inspect the public state and logs for stable identifiers. Do not market the result as unlinkable without that evidence.

[The teaching sketch](../contracts/sketches/AttestationCheck_cohort2_sketch.compact) compiled locally with Compact 0.37.0 and `--skip-zk`. Its credential lookup key is public. Checking that a submitted nullifier has never appeared is only one part of replay control. For one-use-per-scope policy, bind the nullifier derivation to a credential secret and the intended scope inside the proof. For an ordinary repeatable presentation, enforce a fresh request without publishing a reusable credential handle.

## Wallet integration

Keep the [Passport preparation](PASSPORT_HOOKUP_PREP_2026-12-12.md) adapter boundary. Use the [official connector](https://docs.midnight.network/api-reference/dapp-connector) for browser consent. Discover providers, validate version and network, explicitly select the account and discard cached session state on change. Test 1AM first, then a second compatible wallet. A wallet approval is separate from a credential presentation. [Wallet signing](https://1am.xyz/sign-message) uses an unshielded key. Establish any link to a different credential key explicitly and privately.

For [Passport](https://github.com/midnightntwrk/midnight-passport-sdk), keep a future network-qualified account binding and require a fresh grant after recovery. Its developer kit describes a planned beta. Keep it optional.

## Version and release gates

- At this baseline both the registry and [trusted issuer registry](../contracts/TrustedIssuerRegistry.compact) stopped at the old language declarations. Both compiled with `--skip-zk` on isolated copies changed only to language 0.29. Run regenerated tests and review disclosure and issuer authority before promoting either.
- [Midnight credential core](https://github.com/midnightntwrk/midnight-verifiable-credentials/releases/tag/v1.0.0) supplies reusable primitives. The [proof contract](https://github.com/midnightntwrk/midnight-verifiable-credentials/blob/937827f6d7bb3fa928a70ed81805bdecb77907b9/spec/proof-semantics.md) leaves time, verifier context and replay policy to the application. Test substitution of issuer, holder, network, audience, action and status root, plus a simultaneous retry.
- Use the [current matrix](https://docs.midnight.network/relnotes/support-matrix). The December application compiler pairing differs from the compiler that produced the released credential library. Prove the selected combination in a composed example before depending on it. These notes do not claim a deployment.
