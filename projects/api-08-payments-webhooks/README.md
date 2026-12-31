# Little India Store (Payments & Webhooks)

A small shop integrating Stripe Checkout + webhooks, built to demonstrate idempotency (checkout
requests and webhook redelivery both handled safely) and HMAC webhook signature verification.

**Stack:** ASP.NET Core 10, Angular, Stripe

**Repo:** https://github.com/savyasachibhat/payments-webhooks

![screenshot](screenshot.png)

**Gap in this environment:** no real Stripe test keys or Stripe CLI are configured here, so the
actual checkout → webhook round trip couldn't be exercised live. The shop UI, cart, and backend
all run genuinely (screenshot above is the real app); only the Stripe-side of the flow needs a
funded test account + `stripe listen` running alongside, which this machine doesn't have.
