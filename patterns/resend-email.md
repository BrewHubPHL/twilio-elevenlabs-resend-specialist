# Resend Email

**Impact:** HIGH  
**Tags:** resend, transactional, email

## Single helper contract

One `sendTransactionalEmail` shape shared across runtimes (Next.js server, Lambda-shape API handlers, Deno / Supabase Edge). Parameters:

| Field | Notes |
|-------|-------|
| `from` | Verified domain in Resend |
| `to` | string or array |
| `subject`, `html` / `text` | At least one body |
| `classification` | `transactional` \| `commercial` |
| `idempotencyKey` | Money-adjacent sends |
| `callerTag` | Structured log prefix |
| `timeoutMs` | Default 15_000 |

## Fail-soft missing key

```javascript
if (!apiKey) {
  console.warn('[email] RESEND_API_KEY not set — suppressed');
  return { ok: true, suppressed: true, suppressionReason: 'missing_api_key' };
}
```

Checkout must not fail because email is unconfigured in dev.

## Commercial vs transactional

| Type | Opt-out check | Unsubscribe header |
|------|---------------|-------------------|
| transactional | No | No |
| commercial | Yes (`optOutChecker`) | `List-Unsubscribe` when URL provided |

Misclassifying marketing as transactional is a compliance risk — when in doubt, use `commercial`.

## Resend API

```
POST https://api.resend.com/emails
Authorization: Bearer <RESEND_API_KEY>
```

Optional header: `Idempotency-Key`.

## References

- [Resend API](https://resend.com/docs/api-reference/emails/send-email)
