# Twilio SMS

**Impact:** HIGH  
**Tags:** twilio, sms, webhook

## Outbound

On Cloudflare Workers, **do not use the `twilio` Node SDK**. Its HTTP client passes a
`fetch` cache mode that workerd rejects ("Unsupported cache mode"), so every call fails.
Call the REST API directly instead: form-encoded `POST` with Basic auth.

```javascript
const url = `https://api.twilio.com/2010-04-01/Accounts/${accountSid}/Messages.json`;
const res = await fetch(url, {
  method: 'POST',
  headers: {
    Authorization: `Basic ${btoa(`${accountSid}:${authToken}`)}`,
    'Content-Type': 'application/x-www-form-urlencoded',
  },
  body: new URLSearchParams({
    MessagingServiceSid: messagingServiceSid, // prefer over a raw From number
    To: e164Phone,
    Body: sanitizedBody,
  }).toString(),
  signal: AbortSignal.timeout(20_000), // a hung call must not wedge a queue run
});
const data = await res.json(); // data.sid on success; data.code on error (21610 = carrier-level opt-out)
```

- **Prefer `MessagingServiceSid` over `From`.** The Messaging Service owns the sender pool,
  Advanced Opt-Out and compliance settings; a hard-coded from-number bypasses them.
- Normalize to E.164 server-side
- Rate-limit before send (per recipient / per caller, plus a daily budget)
- Never expose Auth Token to client
- Off-Workers (plain Node), the SDK's `client.messages.create({ messagingServiceSid, to, body })`
  is fine; the REST shape above works everywhere.

## Inbound webhook

Verify **before** acting on the body. Twilio signs `HMAC-SHA1(authToken, url + sorted key/value pairs)`,
base64, in `X-Twilio-Signature`. On Workers, compute it yourself and compare in constant time:

```javascript
import crypto from 'node:crypto'; // nodejs_compat; or Web Crypto HMAC on plain workerd

function validTwilioSignature(authToken, fullUrl, params, signature) {
  if (!authToken || !signature) return false;
  let data = fullUrl; // exact URL Twilio posted to (scheme, host, path, query)
  for (const key of Object.keys(params).sort()) data += key + (params[key] ?? '');
  const expected = crypto.createHmac('sha1', authToken).update(data, 'utf-8').digest('base64');
  const a = Buffer.from(expected), b = Buffer.from(signature);
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
if (!validTwilioSignature(authToken, fullUrl, params, sig)) {
  return new Response('Invalid signature', { status: 403 });
}
```

- `params` = the form-decoded POST body. Rebuild `fullUrl` exactly as Twilio saw it (behind a
  proxy, use the forwarded proto/host).
- Node-only alternative: the SDK's `twilio.validateRequest(authToken, signature, fullUrl, params)`.

## STOP / START compliance

Twilio's default keywords (case-insensitive) on long codes:

| Body | Action |
|------|--------|
| STOP, STOPALL, UNSUBSCRIBE, CANCEL, END, QUIT, REVOKE, OPTOUT | Record opt-out — no further SMS |
| START, YES, UNSTOP | Record re-opt-in |
| HELP, INFO | Reply with help text |

REVOKE and OPTOUT were added to Twilio's defaults on 2025-05-13 (FCC revocation-of-consent
ruling). Twilio's Advanced Opt-Out blocks at the carrier level too; persist the opt-out in your
own DB anyway so the pre-send check catches it.

Persist opt-out in Postgres; check it before **every** outbound SMS (transactional and
marketing alike), failing closed if the check errors. Marketing texts additionally need
recorded express consent.

## Status callbacks

Log delivery failures; do not retry blindly on `undelivered` without backoff policy.

## References

- [Twilio Security](https://www.twilio.com/docs/usage/security)
- [Messaging webhooks](https://www.twilio.com/docs/messaging/guides/webhook-request)
- [Advanced Opt-Out](https://www.twilio.com/docs/messaging/tutorials/advanced-opt-out)
- [Opt-out keywords added per FCC ruling](https://www.twilio.com/en-us/changelog/opt-out-additional-keywords-added-per-fcc-ruling)
