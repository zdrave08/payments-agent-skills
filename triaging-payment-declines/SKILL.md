---
name: triaging-payment-declines
description: Diagnose why a Stripe card payment failed and determine the correct next action. Classifies a failure as an issuer decline, a Radar/platform block, an authentication requirement, or an integration error, then decides whether a retry is permitted, whether the card data must be corrected, or whether the payment must not be attempted again. Use when investigating a failed charge or PaymentIntent, interpreting a decline_code or advice_code, deciding whether to retry a failed payment or subscription invoice, or drafting what to tell a customer about a declined payment.
license: MIT
metadata:
  author: zdrave08
  version: "0.1"
  status: unofficial
---

# Triaging payment declines

Unofficial. Written against Stripe's public documentation. Not affiliated with Stripe.

## Scope

This skill is diagnostic. It reads payment state and produces a classification, a cause,
and a recommended action.

**It never executes a retry, a refund, or any other write.** Recommending an action and
performing it are separate steps, and the second one requires explicit human confirmation.
If the user asks you to retry a payment, produce the recommendation and stop.

## Before you diagnose anything

Do not classify a failure from an error message alone. Error strings are ambiguous and
several distinct failure modes render almost identically. Retrieve the actual object first.

For a PaymentIntent, read:

- `status`
- `last_payment_error.decline_code`
- `last_payment_error.code`
- `last_payment_error.type`

For the underlying Charge, read `outcome`:

- `outcome.type`
- `outcome.reason`
- `outcome.network_status`
- `outcome.advice_code`
- `outcome.network_advice_code`
- `outcome.network_decline_code`
- `outcome.risk_level`

Also read `payment_method_details.card.brand` — network codes mean different things on
different networks and cannot be interpreted without it.

If any of these are unavailable, say which one is missing and what it would have settled.
Do not fill the gap with an assumption.

## Step 1 — Did the payment reach the issuer at all?

This fork matters more than the decline code, and it is the step most often skipped.
A payment blocked before it left the platform has no issuer opinion attached to it, so
advice about contacting the bank is wrong.

Check `outcome.network_status`:

- `not_sent_to_network` — the payment never reached the issuer. It was blocked by Radar,
  by Adaptive Acceptance, or by a rule on the account. `outcome.type` will be `blocked`
  or `invalid`. The issuer has no opinion here. Retrying an identical payment will produce
  an identical block.
- Any other value — the request reached the network and the decline is the issuer's.

If it was blocked, the resolution path is the account's own rules, allow/block lists or
risk settings, not the cardholder's bank. Report it as such.

Also separate out validation errors that never became a charge. If
`last_payment_error.type` is `invalid_request_error` or `card_error` with `code` but no
`decline_code`, this is an integration or input problem, not a decline. Diagnose it as one.

## Step 2 — Read `advice_code` before interpreting the decline code

`outcome.advice_code` is the network's own instruction on what to do next. It takes
precedence over any classification you would derive from the decline code, because it
reflects what the issuer actually signalled about this attempt.

| `advice_code` | Meaning | Action |
| --- | --- | --- |
| `do_not_try_again` | Do not reuse this card for this transaction. | Request a different payment method. Never schedule a retry. |
| `try_again_later` | A later attempt may succeed. | A retry is permitted, subject to the limits in Step 4. |
| `confirm_card_data` | Some supplied card information is wrong. | Have the customer correct the data. Retrying unchanged data will fail again. |

If `advice_code` is absent or null, fall back to the decline code classification in
`references/decline-codes.md`.

Where `advice_code` and the decline code disagree, `advice_code` wins. Say so explicitly
in your output rather than silently choosing one.

## Step 3 — Interpret the decline code for cause

Use `references/decline-codes.md` for the per-code classification, retry position and
disclosure rule.

Two cautions:

Most issuers return `generic_decline` or `do_not_honor` regardless of the real reason.
These codes carry almost no information. Do not invent a cause for them. Instead, look at
the associated CVC and AVS check results on the payment method — a failed CVC or postal
code check alongside a generic decline is the closest thing to a real signal available.
If those checks passed too, state plainly that the reason is not determinable from the
data and that only the cardholder can obtain it from their issuer.

`network_advice_code` and `network_decline_code` are 2–4 digit codes whose meaning varies
by card network. Mastercard calls advice codes Merchant Advice Codes. Never interpret
either without reading the card brand first, and if the brand is unknown, say the code
cannot be safely interpreted.

## Step 4 — Retry rules

These are hard constraints. Violating them costs money and degrades authorization rates on
legitimate payments.

- Never retry when `advice_code` is `do_not_try_again`.
- Never retry a `duplicate_transaction` decline. That code means a payment with identical
  amount and card details was submitted very recently. The required action is to search
  for the existing payment and confirm whether it succeeded. Retrying here is how double
  charges get created.
- Never retry unchanged data on `confirm_card_data`, `incorrect_number`, `incorrect_cvc`,
  `incorrect_zip`, `invalid_expiry_month`, `invalid_expiry_year` or their siblings. The
  input must change first.
- Never retry a blocked payment (`network_status: not_sent_to_network`) without changing
  what caused the block.
- Card networks limit reattempts on a single charge. Stripe recommends a maximum of eight
  retries where retries are permitted at all. Beyond that, issuers may read the pattern as
  fraud, which raises decline rates on that account's legitimate payments. If a user asks
  for an automated retry loop, surface this before writing one.
- Retry timing matters more than retry count for `insufficient_funds`. An immediate retry
  is almost always wasted; a retry aligned to a likely payday is not. For subscription
  billing, Stripe Billing's Smart Retries already does this — recommend it rather than a
  hand-rolled schedule.

## Step 5 — Authentication failures are not declines

`authentication_required`, `authentication_not_handled` and
`mobile_device_authentication_required` mean the payment needs 3D Secure or SCA. The
remedy is to run the authentication flow, not to retry the charge.

A plain retry of an off-session payment that failed with `authentication_required` will
fail again. The correct path is to bring the customer on-session and authenticate. If the
customer already authenticated successfully and the issuer still returned this code, that
is an issuer-side problem and only the cardholder can pursue it.

## What may be said to the customer

Some decline reasons must never be disclosed. Telling a cardholder their card was reported
stolen, or that a fraud system flagged them, tips off actual fraudsters and can expose a
legitimate customer to accusations based on a signal that is frequently wrong.

Present all of these to the customer exactly as you would a generic decline:

- `fraudulent`
- `lost_card`
- `stolen_card`
- `merchant_blacklist`
- `pickup_card`
- any failure with `outcome.type` of `blocked`

Internally, report the real classification. The disclosure rule governs customer-facing
wording only — never your diagnosis to the operator.

Never include a full card number, CVC, PIN, or any authentication data in output, at any
point, in any context.

## Output

Produce, in this order:

1. **Classification** — issuer decline, platform block, authentication required, data
   error, or integration error.
2. **Cause** — the specific reason, or an explicit statement that it is not determinable.
3. **Retry position** — permitted, permitted after a change (name the change), or not
   permitted. Cite whether this came from `advice_code` or the decline code.
4. **Next action** — for the operator.
5. **Customer-facing wording** — only if asked for, and only within the disclosure rules
   above.
6. **Unknowns** — what you could not determine and which field or log would settle it.

Never present a guess as a finding. If two causes remain plausible, name both and say what
would distinguish them. "The reason is not available from this data" is a correct and
useful answer; a confident wrong cause sends someone to argue with their bank for nothing.

## Escalate rather than answer

Stop and hand to a human when:

- The same card shows repeated blocks and the user wants the block rules changed.
- A decline pattern suggests card testing (many small attempts across many cards).
- The user asks you to disable a fraud control to make a payment succeed.

The first two are risk decisions. The third is a request you should decline to fulfil and
explain.