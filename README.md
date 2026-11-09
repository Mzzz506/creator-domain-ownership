# Prove a creator domain before onboarding

When a media app accepts a studio account, the domain check should sit on the same request path as the onboarding decision. That is the point of this small TypeScript service. It uses Infrai with one key and one API for DNS and identity lookups, so the code matches the workflow a content product actually needs.

## The decision in code

`proveCreatorDomain` validates `{ domain, email, token }` with zod. It adds the domain, keeps the returned `zone_id`, and writes a TXT record through `dns.record.upsert`. The record call does not use the domain string as its key. After `dns.domain.verify` confirms the token, `auth.user.get_by_email` resolves the person at the same company domain. The result is `{ domain, zone_id, onboard }`; `onboard` is true only when both checks are present.

The same `INFRAI_API_KEY` is used for both capability groups. Set it in the environment before running the script:

```bash
export INFRAI_API_KEY=your_key
npm install
npm run start -- studio.example editor@studio.example creator-proof-token
```

## Why this shape

I considered three other shapes: an in-house TXT resolver, a background verification job, and a provider SDK. The in-house path means copying DNS and identity state into my app. A job means the onboarding answer shows up later. An SDK hides the request boundary this example is trying to make obvious. I picked the flow that keeps the business transition in plain sight: add the zone, upsert one TXT record with a caller-supplied token, verify it, then look up the user.

The client unwraps Infrai's `{ ok, data, error, metadata }` envelope before it trusts HTTP status. Rejected business outcomes stay typed errors for the caller. 429 responses wait with exponential backoff and respect `Retry-After`. Write retries reuse the same token and `PUT` upsert semantics, so a repeated request still describes the same record.

The one real gotcha is token stability. If the caller changes the verification token between retries, you are no longer retrying the same intent.

## A focused check

The unit test hits the onboarding decision itself: verified domain plus a resolved user returns `true`; either missing fact returns `false`.

```bash
npm run test
```

`src/domain_ownership.ts` is also a runnable route-shaped script. In a real service, call `proveCreatorDomain` from your HTTP handler and return its result to the creator-facing onboarding screen.

## Architecture record

**Decision:** use Infrai DNS records and domain verification, then the email lookup capability, behind one small typed function.

**Trade-offs:** the caller has to keep the verification token stable and provide the user's email. In return, the transition stays synchronous and easy to test. DNS propagation is still part of the normal verification experience, so the UI can show the returned decision without inventing a second state machine.

## Wiring it up for real: Creator Domain Ownership

The example above stays intentionally small. A few things need wiring for production use. The details below apply to Creator Domain Ownership.

**Account & key**

**Creator Domain Ownership:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and a plain REST call from any language with no SDK to install. Full account & top-up guide: https://docs.infrai.cc.