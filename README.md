# Payments agent skills

Agent skills for the operational side of running payments — diagnosing failures, and
executing money-moving operations safely.

Written against public documentation. Unofficial, and not affiliated with any payment
provider.

## Why this exists

Stripe publishes an official skills collection. At the time of writing it consists of
`stripe-best-practices`, `stripe-directory`, `stripe-projects` and `upgrade-stripe`.

All four are build-time skills. They help an agent write a correct integration: which API
to choose, how to structure Connect, how to handle keys, how to migrate off a deprecated
version. That is the right first problem to solve, and they solve it well.

None of them cover run-time. Nothing tells an agent how to work out why a live payment
failed, whether that failure may be retried, what may be said to the cardholder about it,
or what has to be true before an agent moves money on someone's behalf.

That gap is where the expensive mistakes live. A wrong answer about which API to use costs
an afternoon. A wrong answer about whether to retry a declined charge costs real money, and
a wrong answer about whether an operation already succeeded costs it twice.

## Skills

### `triaging-payment-declines`

Diagnoses a failed card payment and determines the correct next action.

The design decision at its centre: read `outcome.advice_code` before interpreting the
decline code. Most decline-handling logic in the wild builds its own soft/hard taxonomy out
of decline codes, when the network already publishes its instruction for that specific
attempt in a field most integrations ignore.

It is strictly diagnostic. It recommends; it does not retry.

Its guardrails are the point of it:

- `duplicate_transaction` is treated as a stop condition, not a decline. That code means an
  identical payment was submitted moments ago, and retrying it is how double charges are
  created.
- Authentication failures are separated from declines. `authentication_required` needs a
  3DS/SCA flow, not a retry, and retrying it off-session simply fails again.
- Blocked payments are separated from issuer declines. If `network_status` is
  `not_sent_to_network`, no issuer ever saw the payment, and advice about contacting the
  bank is wrong.
- Certain reasons are never disclosed to the cardholder — `fraudulent`, `lost_card`,
  `stolen_card`, `merchant_blacklist`, `pickup_card`. These are presented as generic
  declines. Fraud signals are frequently wrong, and repeating them to a customer is both a
  tip-off to genuine fraudsters and an accusation against a legitimate one.
- Where the data does not support a conclusion, the skill requires the agent to say which
  field would settle it rather than choose between plausible causes. Most issuers return
  `generic_decline` regardless of the real reason, so "not determinable" is frequently the
  only honest answer.

### `executing-money-movements` (in progress)

A house rule rather than a workflow, inherited by any skill that performs an irreversible
operation. Live-versus-test confirmation before any write, preview and confirmation of
amount and counterparty, idempotency keys reused rather than regenerated on retry, and
state queries rather than retries after an ambiguous failure.

## Design notes

A skill that restates the documentation adds nothing — the model can already read the docs.
The useful content is what documentation leaves out: preconditions, ordering, what an API
returns when it succeeded technically but the business outcome is wrong, and when the
correct move is to stop and ask a human.

Two structural choices follow from that.

Read-only and irreversible operations are treated as separate classes with different rules,
rather than one uniform library. The cost of being wrong differs by orders of magnitude
between them, and a single set of rules will be either too loose for one or too heavy for
the other.

Descriptions are written with as much care as bodies. An agent loads only the name and
description at startup and matches against them, so a well-written skill that never
triggers and one that triggers on everything fail in the same way.

## Licence

MIT.