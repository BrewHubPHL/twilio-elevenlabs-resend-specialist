# Anti-patterns — Comms APIs

## CRITICAL

| Anti-pattern | Why | Fix |
|--------------|-----|-----|
| `RESEND_API_KEY` / `ELEVENLABS_API_KEY` in client bundle | Key exfiltration | Server handler or runtime-fetch only |
| Trusting Twilio body without signature | Spoofed inbound SMS | `validateRequest` with auth token + URL |
| Marketing email tagged `transactional` | CAN-SPAM / GDPR risk | `commercial` + opt-out check |
| Unbounded TTS input length | Cost amplification | Hard cap (e.g. 500 chars) server-side |
| ElevenLabs direct from browser without CSP | Blocked or leaked key | Proxy via API; `connect-src` allowlist |

## HIGH

| Anti-pattern | Fix |
|--------------|-----|
| Crash checkout when Resend missing | Fail-soft: `suppressed: true`, log warn |
| No quota before ElevenLabs | `checkQuota` + token bucket |
| Ignoring STOP on inbound SMS | `twilio_stop` RPC before any reply |
| Duplicate email helpers per runtime | One behavioral contract; document triple-copy if unavoidable |
| Streaming TTS without sentence chunking | Buffer stalls; use clause/sentence splits |

## MEDIUM

| Anti-pattern | Fix |
|--------------|-----|
| No idempotency key on receipt email | Resend idempotency header on money paths |
| 15s+ email fetch without timeout | `AbortSignal.timeout(15000)` |
| Logging full phone/email in errors | Hash or truncate PII |
