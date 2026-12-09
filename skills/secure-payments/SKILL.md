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

## Webhook verification

- Verify the webhook signature with the processor's secret, because an unverified webhook is an open door to fake orders.
- Store the webhook secret in an environment variable, never in code, because a secret in code is a leaked secret.
- Handle duplicate webhooks, because the processor can send the same event twice, so check the event ID before processing.
- Return 200 quickly, because a slow webhook handler makes the processor retry, and a retry means a duplicate.
- Log every webhook, because a payment dispute needs the webhook log as evidence.

## Subscriptions and refunds

- Store the subscription ID and status from the webhook, because the subscription lives with the processor, not in your database.
- Check the subscription status on every request, because an expired subscription must lose access.
- Handle cancellations, failed payments, and dunning, because a subscription is a lifecycle, not a single payment.
- Process refunds on the server through the processor's API, because a refund is a money movement and must be logged.
- Never refund by changing a database field, because the money must actually move.

## Test mode and PCI

- Test with test keys and test cards, because a test payment with a live key is a real charge.
- Use the processor's test webhook events, because a webhook must be tested before it goes live.
- Keep card data out of your servers, because PCI-DSS applies when you store, process, or transmit card data, and using the processor's hosted checkout keeps you out of scope.
- Rotate the webhook secret when it leaks, because a leaked secret means fake webhooks.

## Report the payments

- List the checkout flow with the server-side checks.
- List the webhook verification and the duplicate handling.
- List the subscription and refund flows.
- List the test results, meaning a ₹1 test payment that fails and a correct payment that succeeds.
- End with a verdict, meaning the payments are secure, or the list of gaps.
- Pair this skill with the `security-compliance-standards` skill for PCI-DSS and the `vibe-site-security` skill for the full security picture.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
