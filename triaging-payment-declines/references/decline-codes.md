# Stripe card decline codes — classification reference

Load this only when a decline code needs interpreting.

`outcome.advice_code`, when present, overrides everything in this table. See Step 2 of
`SKILL.md`.

Columns:

- **Class** — `soft` (a later attempt may succeed), `hard` (this card will not work for
  this transaction), `data` (input must change first), `auth` (run 3DS/SCA), `block`
  (platform or risk block), `terminal` (card-present only), `integration` (your code or
  configuration), `stop` (do not attempt anything until you have checked something else).
- **Retry** — whether a retry of the same request is ever appropriate.
- **Disclose** — `yes` (the reason may be given to the customer), `generic` (present as an
  unspecified decline, never the real reason).

## Card decline codes

| Code | Class | Retry | Disclose | Notes |
| --- | --- | --- | --- | --- |
| `approve_with_id` | soft | yes | yes | Authorization could not be completed; a second attempt often succeeds. |
| `authentication_required` | auth | no | yes | Run 3DS/SCA. A plain retry fails again. |
| `authentication_not_handled` | auth | no | yes | Authentication was required and skipped. Run the flow. |
| `mobile_device_authentication_required` | auth | no | yes | Customer re-taps their device. |
| `call_issuer` | hard | no | yes | Reason withheld. Only the cardholder can obtain it. |
| `card_not_supported` | hard | no | yes | Card cannot be used for this purchase type. |
| `card_velocity_exceeded` | hard | no | yes | Card limit reached. A different method is needed. |
| `currency_not_supported` | hard | no | yes | Card does not support this currency. |
| `do_not_honor` | hard | no | yes | Carries no real information. Check CVC/AVS results before concluding anything. |
| `duplicate_transaction` | **stop** | **no** | yes | An identical recent payment exists. Search for it and confirm its status before any further action. This is the highest-risk code for creating double charges. |
| `expired_card` | data | no | yes | New card or updated expiry required. |
| `fraudulent` | block | no | **generic** | Stripe suspects fraud. Never disclose. |
| `generic_decline` | hard | no | yes | May also indicate a Radar or Adaptive Acceptance block — check `network_status` before assuming an issuer decline. |
| `incorrect_address` | data | after fix | yes | |
| `incorrect_cvc` | data | after fix | yes | |
| `incorrect_number` | data | after fix | yes | |
| `incorrect_zip` | data | after fix | yes | |
| `insufficient_funds` | soft | timing-dependent | yes | Immediate retry is usually wasted. Use a schedule, or Smart Retries for subscriptions. |
| `invalid_account` | hard | no | yes | Card or linked account is invalid. |
| `invalid_amount` | data | after fix | yes | Verify the amount before assuming an issuer limit. |
| `invalid_cvc` | data | after fix | yes | |
| `invalid_expiry_month` | data | after fix | yes | |
| `invalid_expiry_year` | data | after fix | yes | |
| `invalid_number` | data | after fix | yes | |
| `issuer_not_available` | soft | yes | yes | Issuer unreachable. Genuine transient failure. |
| `lost_card` | block | no | **generic** | Never disclose. |
| `merchant_blacklist` | block | no | **generic** | Matched the account's own block list — this is your rule, not the issuer's. Never disclose. |
| `new_account_information_available` | hard | no | yes | Updated card details exist. Card updater or a new card. |
| `no_action_taken` | hard | no | yes | No information. |
| `not_permitted` | hard | no | yes | |
| `pickup_card` | block | no | **generic** | Possibly reported lost or stolen. Never disclose. |
| `processing_error` | soft | yes, delayed | yes | Transient. Retry later rather than immediately. |
| `reenter_transaction` | soft | yes | yes | |
| `restricted_card` | hard | no | **generic** | Possibly reported lost or stolen. Treat conservatively. |
| `revocation_of_authorization` | hard | no | yes | Customer revoked a recurring authorization. Do not re-attempt without new consent. |
| `revocation_of_all_authorizations` | hard | no | yes | As above, across all recurring payments. |
| `security_violation` | hard | no | yes | |
| `service_not_allowed` | hard | no | yes | |
| `stolen_card` | block | no | **generic** | Never disclose. |
| `stop_payment_order` | hard | no | yes | Customer instructed their bank to stop this payment. Do not re-attempt. |
| `testmode_decline` | integration | no | n/a | A test card was used. This is a configuration or environment fault, not a customer problem. Check which mode the request was made in. |
| `transaction_not_allowed` | hard | no | yes | |
| `withdrawal_count_limit_exceeded` | hard | no | yes | Limit reached. Alternative method needed. |

### Card-present only

These apply to card reader payments. If one appears on an online payment, that itself is
the anomaly worth reporting.

| Code | Class | Notes |
| --- | --- | --- |
| `incorrect_pin` | terminal | Re-enter PIN. |
| `invalid_pin` | terminal | Re-enter PIN. |
| `offline_pin_required` | terminal | Insert card and enter PIN. |
| `online_or_offline_pin_required` | terminal | If the reader supports Online PIN, prompt without creating a new transaction. |
| `pin_try_exceeded` | hard | PIN attempts exhausted. Another card or method is required. |

### Deprecated

`do_not_try_again` and `try_again_later` are deprecated as decline codes. If either appears,
treat it as its `advice_code` equivalent and note that the integration may be pinned to an
older API version.

## Local payment methods

LPM declines use a separate set of codes. Several are explicit that retries will never
succeed, which makes them easier to triage than card declines — take the API error message
at its word.

Retries will not succeed: `invalid_billing_agreement`, `currency_not_supported`,
`invalid_amount`, `compliance_violation`, `invalid_authorization`,
`invalid_payment_information`, `partner_action_not_supported`, `card_already_activated`.

Retries may succeed after the customer resolves something on their side:
`invalid_customer_account`, `payment_limit_exceeded`, `expired_card`, `insufficient_funds`,
`expired_payment_information`.

Never disclose: `lost_or_stolen_card` — present as `partner_generic_decline`.

Requires attention rather than a retry: `invalid_business_account` (the platform's own
account is deactivated), `payment_disputed`, `partner_high_risk_customer`.

## Source

Classifications derive from Stripe's published decline code and card decline documentation.
The class, retry and disclosure columns are this skill's own interpretation of the
documented next steps, not published Stripe fields.