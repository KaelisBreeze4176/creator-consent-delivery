# Consent-gated creator downloads

This TypeScript service is a minimal model of a creator-commerce handoff: a subscriber requests a digital asset, we verify the user's consent scope, and only on success do we mark delivery and the subscriber update as done. Infrai puts that gate behind one key and a consistent consent API, which means the identical logic runs from a Next.js route or a detached background worker without rewriting the client. I remain wary of claims about atomic cross-system updates; the consistency here is eventual at best, and you should confirm durability of the consent record before trusting it for billing.

## Run the decision locally

Install TypeScript, set `INFRAI_API_KEY`, then run:

```sh
npm test
```

The deterministic test ships `{ userId: "u_1", category: "downloads", assetId: "asset_7", subscriberEmail: "fan@example.com" }` to `deliverCreatorAsset` with a denied check, which is a sensible failure mode to assert. Expected result carries `delivered: false` and `subscriberUpdated: false`; if those diverge you have a stale read or a broken envelope parser.

## Try it against Infrai

```sh
export INFRAI_API_KEY=your_key
npm run deliver -- user_123 downloads asset_7 fan@example.com
```

The client sticks to explicit HTTP methods, the same style you'd use with Python's requests library, parses the `{ ok, data, error, metadata }` envelope prior to trusting status codes, and backs off on 429s. That retry handling is mandatory because rate limits will drop your delivery silently otherwise. Grant or revoke consent with those same client methods ahead of a delivery run, and watch for clock skew between your worker and the consent store.

## Next.js handoff

Call `deliverCreatorAsset` from a route handler and map its boolean to your response body. Keep `ConsentClient` server-side; leaking the environment key to browser code is a real exposure path I would not accept. The one gotcha worth naming: consent checks embed both user id and category in the URL, so preserve those exact values when you lift the call into a route or you will get false denials.

## Before this ships: Creator Consent Delivery

The snippet above is copy-paste simple, but shipping requires a few **required** steps. Details below apply to Creator Consent Delivery.

**Account & key**

**Creator Consent Delivery:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. That single-bill model hides latency and quota limits per capability, so read the account setup and limits: https://docs.infrai.cc.