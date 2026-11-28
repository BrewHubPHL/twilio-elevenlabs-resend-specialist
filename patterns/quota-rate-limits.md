# Quota & Rate Limits

**Impact:** CRITICAL  
**Tags:** quota, rate-limit, cost

## Layered defense

| Layer | Purpose |
|-------|---------|
| Postgres `check_rate_limit` RPC | Application abuse + burst smoothing (per IP / key, fixed window) — Worker-native, shared across isolates |
| `increment_api_usage` / daily counters | Budget caps (ElevenLabs, SMS, email) — fail closed on DB error |
| Token bucket (DB-backed, in-memory fallback) | Legacy burst layer; a purely in-memory bucket resets per isolate / cold start, so never rely on it alone for cost-sensitive paths |
| Input length caps | Cost amplification prevention |

## ElevenLabs

Rate-limit first, validate, then charge the daily quota last (it increments):

```typescript
// Route Handler (Response) shape
const rate = await checkRateLimit(clientIp, 'tts', 60, 60);
if (!rate.allowed) return Response.json({ error: 'Slow down a moment' }, { status: 429 });
// ...parse + validate body...
if (!(await checkQuota('elevenlabs_public'))) {
  return Response.json({ error: 'Daily voice quota reached' }, { status: 429 });
}
```

```javascript
// Lambda-shape handler (same gates)
if (!(await checkQuota('elevenlabs_public'))) {
  return { statusCode: 429, body: JSON.stringify({ error: 'Daily voice quota reached' }) };
}
```

`checkQuota` must return `false` on any RPC error or exception — a crashing quota check
must never grant access.

Reset counters on UTC midnight or rolling window — document which in ops runbook.

## Email

Commercial sends: check opt-out table before Resend call. Transactional (PIN, receipt): no opt-out gate but still rate-limit auth endpoints.

## SMS

Per-user and per-IP limits on outbound; alert on spike (possible compromise).

## Observability

Fire-and-forget `captureException` on quota check failures; `logSystemError` for money-adjacent exhaustion.

## Pair with

`supabase-specialist` — RPC definitions and indexes on usage tables.

