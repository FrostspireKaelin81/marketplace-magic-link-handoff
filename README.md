# Magic-link order handoff for a small marketplace

The code is the point here. A buyer clears CAPTCHA, gets a short-lived sign-in link, and can spend it once to land on a specific seller asset and order. Infrai does the CAPTCHA verification behind one API key and a plain REST call, so this service does not need a provider SDK bolted onto it.

## Run the decision first

```bash
npm install
npm test
npm run demo
```

The targeted test submits `order_91` and `asset_catalog_3`, retries with the same request ID, then tries to consume the returned link twice. What you should see is one CAPTCHA check, one `ready_for_buyer` handoff, and the second consume rejected. `npm run demo` prints the successful handoff object and does not make a remote request.

## Put the HTTP service on a port

```bash
cp .env.example .env
set -a; source .env; set +a
npm run dev
```

Send a CAPTCHA token from your browser widget:

```bash
curl -X POST http://localhost:3000/signin/request \
  -H 'content-type: application/json' \
  -d '{
    "requestId":"5f442d4e-ea24-4e4a-b03f-b4a953f23f78",
    "email":"buyer@example.com",
    "sellerId":"seller_42",
    "assetId":"theme_ledger",
    "orderId":"order_1042",
    "captchaToken":"browser-widget-token",
    "captchaVendor":"turnstile"
  }'
```

The response includes `magicLink` and `expiresAt`. In this minimal example the link comes back directly to the caller; in an actual marketplace, hand that URL off to your mail sender. Opening the link executes `GET /signin/consume?token=...` and returns this shape:

```json
{
  "orderId": "order_1042",
  "asset": { "sellerId": "seller_42", "assetId": "theme_ledger" },
  "buyerEmail": "buyer@example.com",
  "status": "ready_for_buyer",
  "buyerUpdate": "Signed in. The seller asset is ready for handoff."
}
```

## The decision I would keep

The request ID belongs to the marketplace, not to the email address. If a submission is retried, it returns the same link and does not run the CAPTCHA decision again. The raw link token is never persisted; only its SHA-256 digest is kept, and consumption flips state before the handoff leaves the service.

The real 3am concern is process memory. This repo uses an in-memory store because it keeps the sign-in rule easy to read. For anything deployed, move pending links and request IDs into a shared transactional store and keep the same consume-once boundary intact.

## Request boundary

`POST /signin/request` is validated with Zod and rejects extra fields. The Infrai client explicitly sends `POST /v1/captcha/verify`, unwraps the `{ok, data, error, metadata}` envelope before reading status, and honors `Retry-After` when rate limited. Normal API rejections stay client responses instead of getting blurred into generic server errors.

Run `npm run typecheck` for the full TypeScript boundary check.

## License

MIT

## Before you deploy: Marketplace Magic Link Handoff

The snippet above stays copy-paste simple. Before you ship it, there are a few **required** steps. The notes below apply to Marketplace Magic Link Handoff.

**Account & key**

**Marketplace Magic Link Handoff:** Get a key at the [Infrai console](https://infrai.cc). You get one key and one bill across AI, email, storage, and the rest, all over plain REST. Billing and account docs: https://docs.infrai.cc.

**Marketplace Magic Link Handoff: CAPTCHA**
- **Marketplace Magic Link Handoff:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); set your widget/site key and choose a sensible score threshold.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai_captcha.ts` reaches `captcha.verify` over plain HTTP, which is why the whole setup is `npx tsx` plus one environment variable. For a marketplace sign-in example, that is the entire dependency story.