# Webhooks & Compliance

**Impact:** CRITICAL  
**Tags:** webhooks, can-spam, tcpa, gdpr

## Webhook hardening

| Provider | Verify |
|----------|--------|
| Twilio | `X-Twilio-Signature` HMAC |
| Resend (if using) | Signing secret per endpoint docs |
| Stripe (shipping) | Separate skill — don't mix parsers |

Return 403 on bad signature — no partial processing.

## CAN-SPAM (email)

- Physical address in commercial footers
- `List-Unsubscribe` one-click where applicable
- Honest `From` / `Subject`
- `transactional` only for user-initiated flows (receipt, password reset)

## TCPA (SMS)

- Express consent before marketing texts
- Honor STOP immediately
- Keep consent audit trail in Postgres

## GDPR / retention

- Minimize PII in webhook logs
- Retention policy on SMS body storage
- Right-to-erasure includes opt-out + message history tables

## Idempotency

Webhook handlers must tolerate duplicate delivery — use idempotency keys or event ID dedup table.

## References

- [FTC CAN-SPAM](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [Twilio opt-out](https://www.twilio.com/docs/messaging/tutorials/how-to-handle-incoming-stop-and-start-messages)
