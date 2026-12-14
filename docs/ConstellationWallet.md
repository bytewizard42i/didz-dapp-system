# ConstellationWallet: holder presentations

Design proposal | 2026-12-13 | No runtime or deployment claim

Extend the [one-presentation plan](PRIVATE_PRESENTATION_PLAN_2026-12-12.md).
The holder can see a collection of rights. An application requests one
decision, not permission to enumerate that collection.

## What the holder sees

> Maintenance provider A asks: are you qualified and authorized to approve
> work order 48319 on this property before Friday at 17:00 UTC?
> This approval is for one work order. It does not transfer title or funds.

Show the authenticated requester, object, action, requested disclosures,
deadline and any persistent reference before consent. Declining must not
send a presentation. Distinguish a proof of eligibility from a signature
authorizing an actual change.

## First synthetic checks

- Start with one membership credential. Bind the proof to the verifier,
  network, target, operation, policy, fresh challenge and deadline. Check
  current issuer authority and status. Unknown status blocks acceptance.
- Consume the challenge with the effect. Two concurrent submissions may
  produce at most one effect. Test revocation with a fresh challenge.
- For a combined request, show that a qualified Alice and an authorized Bob
  cannot pool unrelated evidence. Require a verified same-holder relationship
  within the request, not a permanent public identifier across applications.
- Compare two verifiers' records for unintended common identifiers. Document
  what remains visible. Expiration cannot erase an earlier disclosure.

Keep the [wallet adapter](PASSPORT_HOOKUP_PREP_2026-12-12.md) replaceable.
Changing a payment account is not a change of credential subject. Start with
synthetic fixtures; this proposal does not introduce key custody.
