# Webhooks & Compliance

**Impact:** CRITICAL  
**Tags:** webhooks, can-spam, tcpa, gdpr

## Webhook hardening

| Provider | Verify |
|----------|--------|
| Twilio | `X-Twilio-Signature` HMAC-SHA1 over exact URL + sorted params, timing-safe compare |
| Resend (if using) | Svix: verify `svix-id` / `svix-timestamp` / `svix-signature` over the **raw** body with the endpoint's `whsec_` secret (Resend SDK `webhooks.verify` or the Svix libs); dedup on `svix-id` |
| Payment / shipping providers (e.g. Square) | Their own signature scheme + event-ID idempotency — separate skill, don't mix parsers |

Return 403 on bad signature — no partial processing.

## CAN-SPAM (email)

- Physical address in commercial footers
- `List-Unsubscribe` one-click where applicable
- Honest `From` / `Subject`
- `transactional` only for user-initiated flows (receipt, password reset)

## TCPA (SMS)

- Express consent before marketing texts
- Honor STOP immediately — incl. STOPALL, END, QUIT, REVOKE, OPTOUT (see `twilio-sms.md`)
- Keep consent audit trail in Postgres

## GDPR / retention

- Minimize PII in webhook logs
- Retention policy on SMS body storage
- Right-to-erasure includes opt-out + message history tables

## Idempotency

Webhook handlers must tolerate duplicate delivery — use idempotency keys or event ID dedup table.

## References

- [FTC CAN-SPAM](https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business)
- [Twilio Advanced Opt-Out](https://www.twilio.com/docs/messaging/tutorials/advanced-opt-out)
- [Resend: verify webhook requests](https://resend.com/docs/webhooks/verify-webhooks-requests)
