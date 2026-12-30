---
name: secure-payments
description: >
  Integrate payments securely in any stack with Stripe or
  Razorpay: server-side price checks, webhook signature
  verification, idempotency, checkout flow, subscriptions,
  refunds, test mode, and PCI-DSS basics. Covers the mistakes
  vibe-coded apps make most, such as trusting the price from the
  client, and no webhook verification. Use when the user asks to
  add payments, fix a payment bug, or check a checkout flow.
---

# Secure Payments

You integrate payments so the app takes money safely and nobody can pay ₹1 for a ₹1,000 product. The client is not trusted, so the price is checked on the server, the payment is confirmed by webhook, and the order is created only after the webhook says the money arrived. You work in any stack with Stripe or Razorpay, because the rules are the same for both.

## Rules

- Never trust the price from the client, because the client can change any number it sends.
- Never create the order before the payment is confirmed, because a confirmed order without money is a free product.
- Verify every webhook signature, because a webhook without verification can be faked.
- Make every payment idempotent, because a retried payment must not charge twice.
- Never store card numbers, because card data belongs to the payment processor, not to your database.

## Checkout flow

- Create the checkout session on the server, meaning the server picks the product, the price, and the currency from the database, because the client only sends the product ID.
- Use the hosted checkout page or the processor's SDK, because the card form must run on the processor's page, not yours.
- Confirm the payment on the server with a webhook, because the client redirect can be faked and the webhook cannot.
- Create the order only after the webhook confirms payment, and mark it paid, because the webhook is the source of truth.
- Send the receipt and the confirmation after the order is created, because the user must know the payment worked.

## Server-side checkout code

- Create the Stripe checkout session on the server, never on the client, with the price from the database:

```js
// POST /api/checkout — the client sends only the product id
const product = await db.products.findOne({ id: req.body.productId });
if (!product) return res.status(404).json({ error: "Product not found" });

const session = await stripe.checkout.sessions.create({
  mode: "payment",
  line_items: [{
    price_data: {
      currency: "inr",
      unit_amount: product.pricePaise, // from the DB, never from the client
      product_data: { name: product.name },
    },
    quantity: 1,
  }],
  metadata: { productId: product.id, userId: req.user.id },
  success_url: "https://example.com/success?session_id={CHECKOUT_SESSION_ID}",
  cancel_url: "https://example.com/pricing",
});
res.json({ url: session.url });
```

- Create the Razorpay order the same way, with the amount in paise from the database:

```js
const order = await razorpay.orders.create({
  amount: product.pricePaise, // from the DB, never from the client
  currency: "INR",
  receipt: `order_${userId}_${Date.now()}`,
  notes: { productId: product.id, userId: req.user.id },
});
res.json({ orderId: order.id, keyId: process.env.RAZORPAY_KEY_ID });
```

- Always store money in the smallest unit, meaning paise for INR and cents for USD, because floating-point rupees round wrong and a rounding error is a money error.

## Webhook verification

- Verify the webhook signature with the processor's secret, because an unverified webhook is an open door to fake orders.
- Store the webhook secret in an environment variable, never in code, because a secret in code is a leaked secret.
- Handle duplicate webhooks, because the processor can send the same event twice, so check the event ID before processing.
- Return 200 quickly, because a slow webhook handler makes the processor retry, and a retry means a duplicate.
- Log every webhook, because a payment dispute needs the webhook log as evidence.

## Stripe webhook handler code

- Copy this handler shape, because it covers verification, duplicates, and fast acknowledgement:

```js
import Stripe from "stripe";
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

export async function POST(req) {
  const sig = req.headers.get("stripe-signature");
  const body = await req.text(); // raw body, never parsed JSON, or the signature fails
  let event;
  try {
    event = stripe.webhooks.constructEvent(
      body, sig, process.env.STRIPE_WEBHOOK_SECRET
    );
  } catch (err) {
    return new Response("Bad signature", { status: 400 });
  }

  // Duplicate guard: one row per event id, unique constraint on event_id
  const seen = await db.webhookEvents.insertIfNew({ event_id: event.id });
  if (!seen) return new Response("Duplicate", { status: 200 });

  if (event.type === "checkout.session.completed") {
    const session = event.data.object;
    await db.orders.markPaid(session.metadata.productId, session.metadata.userId, session.payment_intent);
  }
  return new Response("OK", { status: 200 });
}
```

- Use the raw body for signature verification, because parsing the JSON first changes the bytes and the signature check fails.
- Stripe tolerates a timestamp up to 5 minutes old in the signature, because that is the replay window, so a clock more than 5 minutes off breaks verification.
- Return 200 within 5 seconds, because a slow handler makes Stripe retry, and Stripe retries for up to 3 days.

## Razorpay webhook verification code

```js
import crypto from "crypto";

const expected = crypto
  .createHmac("sha256", process.env.RAZORPAY_WEBHOOK_SECRET)
  .update(JSON.stringify(req.body))
  .digest("hex");

if (expected !== req.headers["x-razorpay-signature"]) {
  return res.status(400).json({ error: "Bad signature" });
}
// Signature is valid — now check the event id for duplicates, then process.
```

- Razorpay signs with HMAC-SHA256, because the secret never leaves the server and the signature proves the event came from Razorpay.
- Razorpay retries a failed webhook 3 times, so a handler that returns 500 three times loses the event, and a handler that returns 200 without processing creates a free order.

## Idempotency

- Send an idempotency key on every charge, refund, and payout, because a network retry without a key charges twice.
- Generate the key from the business action, meaning `order_<orderId>_charge` or `refund_<orderId>`, because a random key on every retry defeats the purpose.
- Keep the key for 24 hours, because that is how long Stripe keeps an idempotency key, and a retry after 24 hours is a new charge.
- Example, a Stripe charge that survives a retry:

```js
const paymentIntent = await stripe.paymentIntents.create(
  { amount: 49900, currency: "inr", customer: customerId },
  { idempotencyKey: `order_${orderId}_charge` }
);
```

- For Razorpay, the receipt field plays the same role, because the same receipt on a second order create returns the same order, so use a stable receipt like `order_<orderId>`.
- Never reuse an idempotency key for a different amount, because the processor returns the first result and the user is charged the wrong amount.

## Coupons, quantities and race conditions

- Validate quantity, price and totals on the server from the database, meaning quantity is an integer from 1 to a sane cap and the total is recomputed server-side, because an order with quantity -1 or a client-sent total is a refund the attacker pays themselves.
- Treat a coupon as money, meaning the server checks the code exists, is in date, applies to this cart, and has redemptions left, and the discount is computed server-side, because a coupon applied in the browser is a discount of whatever size the attacker types.
- Enforce one-use and limited-use coupons atomically, meaning redemption is recorded in the same database transaction as the order with a unique constraint per user and coupon, because two parallel checkouts with the same code (coupon x100) both pass a read-then-write check.
- Make balance, stock and coupon decrements atomic, meaning a conditional update that only succeeds when enough remains, or a transaction with row locking, because race conditions (TOCTOU) are how one balance gets spent twice and one item gets sold to two buyers.
- Re-check the amount actually paid against the order total in the webhook before fulfilling, because a real payment for the wrong amount is still the wrong payment.

## Subscriptions and refunds

- Store the subscription ID and status from the webhook, because the subscription lives with the processor, not in your database.
- Check the subscription status on every request, because an expired subscription must lose access.
- Handle cancellations, failed payments, and dunning, because a subscription is a lifecycle, not a single payment.
- Process refunds on the server through the processor's API, because a refund is a money movement and must be logged.
- Never refund by changing a database field, because the money must actually move.

## Test mode and test cards

- Test with test keys and test cards, because a test payment with a live key is a real charge.
- Use the processor's test webhook events, because a webhook must be tested before it goes live.
- Keep card data out of your servers, because PCI-DSS applies when you store, process, or transmit card data, and using the processor's hosted checkout keeps you out of scope.
- Rotate the webhook secret when it leaks, because a leaked secret means fake webhooks.

## Test card numbers

- Stripe test cards, use any future expiry date and any 3-digit CVC:

| Card | Result |
|---|---|
| 4242 4242 4242 4242 | Success, Visa |
| 4000 0000 0000 0002 | Card declined |
| 4000 0000 0000 9995 | Insufficient funds |
| 4000 0000 0000 0069 | Expired card |
| 4000 0025 0000 3155 | Requires 3D Secure, authenticate to succeed |

- Razorpay test cards, use any future expiry date and any 3-digit CVV:

| Card | Result |
|---|---|
| 4111 1111 1111 1111 | Success, Visa |
| 5105 1051 0510 5100 | Success, Mastercard |
| 3782 822463 10005 | Success, Amex |
| 4111 1111 1111 1112 | Card declined |

- Razorpay test UPI: use `success@razorpay` to succeed and `failure@razorpay` to fail, because UPI cannot be tested with a card number.
- Test a ₹1 payment that fails and a correct payment that succeeds, because a test that only checks success never catches the failure path.
- Test the webhook with the processor's CLI, meaning `stripe listen --forward-to localhost:3000/api/webhook` for Stripe, because a webhook that works in test mode but not in live mode is a webhook that was never tested live.

## Numbers that protect money

- Webhook handler must return 200 within 5 seconds, because slower means retries and duplicates.
- Stripe signature tolerance is 5 minutes, Razorpay retries 3 times, Stripe retries for up to 3 days.
- Idempotency keys are kept for 24 hours by Stripe, so a retry after 24 hours is a new charge.
- Razorpay settles to the bank in T+2 to T+3 working days, Stripe in T+2 days for India, because a payout that never arrives is a payout nobody chased.
- Refund windows: Stripe allows a refund for up to 180 days, Razorpay for up to 1 year, because a refund after the window needs a manual bank transfer.
- Razorpay charges about 2% per transaction in India, Stripe about 2% plus 3% for international cards, because the fee is the real cost of the sale.
- Never let the client send the amount, because a client that can send the amount can send ₹1 for a ₹1,000 product.

## Worked example: a ₹499 course purchase, end to end

- Product: a Python course, price ₹499, stored in the database as 49900 paise.
- Step 1, checkout: the client sends only `{ productId: "course_python" }`, the server reads 49900 paise from the database and creates a Stripe checkout session with `metadata: { productId, userId }`.
- Step 2, payment: the user pays with test card 4242 4242 4242 4242, the payment succeeds, and Stripe redirects the user to the success page, which the server does not trust.
- Step 3, webhook: Stripe sends `checkout.session.completed` with the session, the server verifies the signature with the raw body, checks the event id is new, and marks the order paid in the database.
- Step 4, delivery: the server grants course access only after the webhook, because the redirect can be faked and the webhook cannot.
- Step 5, failure path: the same flow with card 4000 0000 0000 0002 is declined, no order is created, and the user sees "Card declined, try another card".
- Step 6, retry path: the webhook endpoint returns 500 once, Stripe retries, the duplicate guard sees the same event id, and the order is created exactly once, because a retried webhook must not create a second order.
- Step 7, refund: the user asks for a refund on day 3, the server calls the processor's refund API with the payment intent id, the money moves back, and the order is marked refunded, because a refund by database field alone moves no money.

## Report the payments

- List the checkout flow with the server-side checks.
- List the webhook verification and the duplicate handling.
- List the subscription and refund flows.
- List the test results, meaning a ₹1 test payment that fails and a correct payment that succeeds.
- End with a verdict, meaning the payments are secure, or the list of gaps.
- Pair this skill with the `security-compliance-standards` skill for PCI-DSS and the `vibe-site-security` skill for the full security picture.

## Pass/fail checklist

- [ ] Price comes from the database on the server, never from the client.
- [ ] Checkout session is created on the server, with the amount in paise or cents.
- [ ] Webhook signature is verified with the raw body before any processing.
- [ ] Duplicate webhooks are ignored by event id, with a unique constraint in the database.
- [ ] Webhook handler returns 200 within 5 seconds.
- [ ] Order is created only after the webhook confirms payment, never after the redirect.
- [ ] Every charge, refund, and payout sends a stable idempotency key.
- [ ] A declined test card and a successful test card both behave correctly.
- [ ] Refunds go through the processor's API and are logged.
- [ ] No card number, CVV, or full card detail is stored in the database.
- [ ] Webhook secret is in an environment variable, never in code.
- [ ] Quantity is a server-validated integer of at least 1, and the total is recomputed from database prices, never taken from the client.
- [ ] Coupon validity, discount and redemption limits are enforced server-side, atomically with the order, so parallel checkouts cannot reuse a one-use code.
- [ ] Stock, balance and coupon decrements are atomic conditional updates or locked transactions, tested with parallel requests.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
