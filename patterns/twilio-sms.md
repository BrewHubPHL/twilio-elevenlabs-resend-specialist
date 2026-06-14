# Twilio SMS

**Impact:** HIGH  
**Tags:** twilio, sms, webhook

## Outbound

```javascript
const client = twilio(accountSid, authToken);
await client.messages.create({
  body: sanitizedBody,
  from: process.env.TWILIO_FROM_NUMBER,
  to: e164Phone,
});
```

- Normalize to E.164 server-side
- Rate-limit per IP / per user before send
- Never expose Auth Token to client

## Inbound webhook

Verify **before** parsing:

```javascript
const valid = twilio.validateRequest(
  authToken,
  event.headers['x-twilio-signature'],
  fullUrl, // exact URL Twilio posted to
  parsedBody
);
if (!valid) return { statusCode: 403, body: 'Invalid signature' };
```

## STOP / START compliance

| Body (case-insensitive) | Action |
|-------------------------|--------|
| STOP, UNSUBSCRIBE, CANCEL | `twilio_stop` RPC — no further SMS |
| START, YES | `twilio_start` RPC — re-opt-in |

Persist opt-out in Postgres; check before every outbound marketing SMS.

## Status callbacks

Log delivery failures; do not retry blindly on `undelivered` without backoff policy.

## References

- [Twilio Security](https://www.twilio.com/docs/usage/security)
- [Messaging webhooks](https://www.twilio.com/docs/messaging/guides/webhook-request)
