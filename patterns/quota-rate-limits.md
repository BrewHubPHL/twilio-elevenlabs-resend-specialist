# Quota & Rate Limits

**Impact:** CRITICAL  
**Tags:** quota, rate-limit, cost

## Layered defense

| Layer | Purpose |
|-------|---------|
| Postgres `check_rate_limit` RPC | Application abuse |
| `increment_api_usage` / daily counters | Budget caps (ElevenLabs, SMS) |
| Token bucket (`persistentTtsLimiter`) | Burst smoothing |
| Input length caps | Cost amplification prevention |

## ElevenLabs

```javascript
const hasQuota = await checkQuota('elevenlabs_public');
if (!hasQuota) return { statusCode: 429, body: JSON.stringify({ error: 'Daily voice quota reached' }) };
```

Reset counters on UTC midnight or rolling window — document which in ops runbook.

## Email

Commercial sends: check opt-out table before Resend call. Transactional (PIN, receipt): no opt-out gate but still rate-limit auth endpoints.

## SMS

Per-user and per-IP limits on outbound; alert on spike (possible compromise).

## Observability

Fire-and-forget `captureException` on quota check failures; `logSystemError` for money-adjacent exhaustion.

## Pair with

`supabase-specialist` — RPC definitions and indexes on usage tables.
