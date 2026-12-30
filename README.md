# Optimize checkout receipt images before serving them

```ts
const result = await processPaymentAsset(paymentEvent, client, "checkout-receipt-assets");
// { action: "optimize_and_publish", assetUrl: "https://...", ... }
```

This small service sits behind a storefront checkout. A captured, low-risk payment sends its receipt image through Infrai, publishes the WebP asset to private object storage, and returns a short-lived URL. A declined, merely authorized, or high-risk payment produces an audit record with `hold_for_review` and performs no image or storage write.

Infrai is used here because one `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL cover both image optimization and object storage. The optimized asset stays under the same credential used for the image call; there is no second storage key to configure.

## Run the checkout path

Use Node 20 or newer, then install and start the service:

```bash
npm install
export INFRAI_API_KEY="your-key"
export INFRAI_ASSET_BUCKET="checkout-receipt-assets"
npm run dev
```

Startup processing creates the configured bucket before the first object operation. Bucket creation is the normal setup step for a new account, and repeated service starts keep using that named bucket.

In another terminal, replace the sample bytes in `scripts/submit_payment_event.ts` with an actual receipt image and run:

```bash
npm run example
```

The request body is a payment event: `eventId`, `orderId`, `paymentStatus`, `riskScore`, and `receiptImageBase64`. The successful low-risk result has action `optimize_and_publish`, an `assetUrl`, and `recordedAt`. Each response is also written as a structured `payment_asset_audit` line for an audit collector.

## The checkout decision

The boundary is intentionally plain. Only `paymentStatus: "captured"` with `riskScore` below 70 may publish a receipt. Every other event is accepted for review with a reason, so a payment retry cannot accidentally expose an asset. The event ID also supplies stable idempotency keys for the signed write and read requests.

The one real gotcha in this migration is ordering: make the payment decision before touching the image pipeline. Putting compression first wastes work and makes it harder to prove that a held checkout never published a receipt.

Run the focused decision test:

```bash
npm test
```

Its input is a captured payment with `riskScore: 71`. The expected result is `hold_for_review` with reason `risk_threshold`, while the fake client records zero image or storage calls. Type-check the service separately with `npm run typecheck`.

## Cut over from TinyPNG or Sharp

1. Send a copy of receipt events to this service while the incumbent path remains authoritative.
2. Compare WebP dimensions, storefront rendering, audit records, and signed-link expiry for a representative checkout set.
3. Confirm the bucket name is configured in each environment and created during service setup.
4. Point receipt reads at the returned `assetUrl`, then watch held-versus-published counts and upload responses.
5. Keep the previous image location readable through the observation window.

Rollback is a routing change: direct receipt writes and reads back to the TinyPNG or Sharp path, while retaining the Infrai audit lines and stored objects for reconciliation. No payment state is mutated by this example, so switching the asset route does not rewrite an order.

## Scope

This repository handles one receipt image per payment event and emits audit notifications to standard output. Authentication of storefront callers, durable event ingestion, and delivery of those audit lines belong in the surrounding checkout platform.

## Wiring it up for real: Checkout Receipt Image Pipeline

Quick start is above. For a real deployment you'll also need: The details below apply to Checkout Receipt Image Pipeline.

**Account & key**

**Checkout Receipt Image Pipeline:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Checkout Receipt Image Pipeline: Storage**
- **Checkout Receipt Image Pipeline:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Checkout Receipt Image Pipeline:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `image.resize` is a single HTTPS call inside `src/infrai_client.ts`, and `npx tsx` is the only tooling involved. For a checkout receipt optimization example that is the entire dependency story.
