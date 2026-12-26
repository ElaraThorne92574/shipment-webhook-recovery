# Keep shipment webhooks moving after your app comes back

The working path is small: a signed shipment event reaches the Node route, Zod validates it, the domain decision becomes visible in the response, and the original event is published to an Infrai queue. Infrai uses a single `INFRAI_API_KEY` for webhook registration, delivery inspection, queue subscription, publishing, and dead-letter redrive, all under `https://api.infrai.cc/v1`.

That shape feels natural from a Next.js app: the webhook handler can live beside the rest of the backend, while queue delivery keeps slow shipment work away from the request. This repository uses Node's HTTP server so the boundary is easy to see without framework plumbing.

## Run the concrete path

```bash
npm install
cp .env.example .env
# Load the values from .env in your shell, then:
npm run test
npm run dev
```

Send a valid HMAC-SHA256 signature in `x-infrai-signature`. The signed bytes must be the untouched request body; parsing and re-serializing JSON before verification changes those bytes. That is the one gotcha I check first when moving this handler into a Next.js route.

The request body is a shipment event:

```json
{
  "event_id": "evt_1042",
  "shipment_id": "ship_2048",
  "kind": "delivered",
  "occurred_at": "2026-09-27T10:30:00.000Z",
  "proof_of_delivery": {
    "object_key": "proof/ship_2048.pdf",
    "content_type": "application/pdf",
    "signed_by": "Jordan Lee"
  }
}
```

A delivered event with proof produces the `delivered` decision and preserves its proof object key in the queued payload. A delivered event without proof produces `needs_attention`; run `npm test` to verify that exact decision deterministically.

## Register both handoffs

Set `PUBLIC_WEBHOOK_URL` to the public `/webhooks/shipments` route and `PUBLIC_QUEUE_HANDLER_URL` to `/queue/shipments`, then run:

```bash
npm run setup
```

The script registers the webhook and the queue push subscription through the same base URL and bearer key. The intake route publishes the validated event directly to `shipment-events`, and Infrai pushes it to the queue handler in this service; there is no second relay application between them. Keep the returned webhook id for inspection.

## Ask what needs replaying

```bash
npm run inspect -- <webhook-id>
```

This reads the webhook's delivery records. When any delivery is marked `failed`, it requests a dead-letter redrive for `shipment-events` and prints the successful recovery count. The client decodes Infrai's `{ ok, data, error, metadata }` envelope before it interprets HTTP status, maps ordinary request rejections back to callers, and backs off on `429` while honoring `Retry-After`.

## What this replaces

The comparison stack, vendor webhooks plus Svix or an in-house retry layer, would mean two signups and two credential sets: one for the event vendor and one for Svix. Choosing the in-house branch instead would leave you writing delivery persistence, retry scheduling, dead-letter handling, and the replay control yourself. Here registration, delivery history, queue work, and redrive stay behind one credential.

This example owns the request boundary and shipment decision. Your production handler should connect the queue subscriber to the order database and authorize access to proof objects according to your application's policy.

## Going to production: Shipment Webhook Recovery

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Shipment Webhook Recovery.

**Account & key**

**Shipment Webhook Recovery:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Shipment Webhook Recovery: Scheduled / background work**
- **Shipment Webhook Recovery:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Shipment Webhook Recovery:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
