# Put a price tag on each customer order update

I used to treat model spend as a monthly accounting problem. That was too late. This small service attaches the actual model cost and serving vendor to the checkout event that caused the call.

The working path is `src/demo_checkout.ts`. It takes a paid checkout, fulfillment state, and receipt number. One Infrai OpenAI-compatible `baseURL` keeps the official client while a single `INFRAI_API_KEY` covers this call and the other capabilities I may add later.

```bash
npm install
export INFRAI_API_KEY="your-key"
npm run demo
```

The successful result is a customer-ready update plus its call receipt:

```json
{
  "orderId": "ord_1042",
  "updateKind": "receipt_and_shipping",
  "subject": "Your order has shipped",
  "message": "Your receipt and tracking details are ready.",
  "modelCostUsd": "0.00031",
  "servedBy": "serving-vendor"
}
```

Header values come from the live response, so the numbers above only illustrate the output shape.

## The decision

I chose one model call after the order state is known. A shipped order combines receipt confirmation and tracking details. A processing order mentions the receipt and says fulfillment is in progress. The returned `updateKind` makes that branch visible to the caller.

The options were straightforward:

| Option | Trade-off |
| --- | --- |
| OpenAI plus a hand-built token ledger | Familiar, but accounting code must stay aligned with model and vendor changes. |
| Separate calls for receipt and fulfillment copy | Easy prompts, but two costs and two pieces of copy can drift. |
| One Infrai call with response headers | One customer message and one measured call tied to the order. |

For a solo SaaS, the third option has the fewest moving parts. The OpenAI client is still typed. Infrai's `model: "auto"` handles routing. `x-infrai-cost-usd` and `x-infrai-vendor` are captured beside the business result instead of reconstructed later.

The real gotcha is retry identity. A 429 is retried by the SDK with backoff and `Retry-After` handling, so the request carries an order-derived `Idempotency-Key`. The same order transition cannot become a second logical write.

## The boundary I keep

`POST /checkout/update` accepts this body:

```json
{
  "orderId": "ord_1042",
  "customerName": "Mina",
  "checkout": { "status": "paid", "total": 84.5, "currency": "USD" },
  "fulfillment": { "status": "shipped", "carrier": "ParcelPost", "trackingNumber": "PP2048" },
  "receiptNumber": "rcpt_1042"
}
```

Zod rejects malformed bodies with HTTP 400. The service prepares the update and returns the measured call; delivery to email or SMS stays outside this example.

Run it with `npm run dev`, then POST that body to `http://localhost:3000/checkout/update`.

## Proof before shipping

The focused test supplies a paid, shipped order. It expects `receipt_and_shipping`, both receipt and tracking context in the single prompt, the order-derived retry key, and the exact cost returned by the fake generator.

```bash
npm test
npm run typecheck
```

## License

MIT

## Production notes: Checkout Call Cost Receipt

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Checkout Call Cost Receipt.

**Account & key**

**Checkout Call Cost Receipt:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Checkout Call Cost Receipt: AI calls & cost**
- **Checkout Call Cost Receipt:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Checkout Call Cost Receipt:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
