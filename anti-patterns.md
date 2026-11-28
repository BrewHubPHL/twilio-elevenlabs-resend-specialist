# Anti-patterns — Comms APIs

## CRITICAL

| Anti-pattern | Why | Fix |
|--------------|-----|-----|
| `RESEND_API_KEY` / `ELEVENLABS_API_KEY` in client bundle | Key exfiltration | Server handler or runtime-fetch only |
| Trusting Twilio body without signature | Spoofed inbound SMS | HMAC-SHA1 over exact URL + sorted params, timing-safe compare (SDK `validateRequest` on Node only) |
| Marketing email tagged `transactional` | CAN-SPAM / GDPR risk | `commercial` + opt-out check |
| Unbounded TTS input length | Cost amplification | Hard cap (e.g. 500 chars) server-side |
| ElevenLabs direct from browser without CSP | Blocked or leaked key | Proxy via API; `connect-src` allowlist |

## HIGH

| Anti-pattern | Fix |
|--------------|-----|
| Crash checkout when Resend missing | Fail-soft: `suppressed: true`, log warn |
| No quota before ElevenLabs | Per-IP `check_rate_limit` first, then fail-closed `checkQuota` last |
| Ignoring STOP on inbound SMS | Record the opt-out in your DB (an RPC or transaction) before any reply |
| Duplicate email helpers per runtime | One behavioral contract; document triple-copy if unavoidable |
| Streaming TTS without sentence chunking | Buffer stalls; use clause/sentence splits |
| `twilio` Node SDK on Cloudflare Workers | Raw REST `fetch` to `/2010-04-01/Accounts/{sid}/Messages.json`, Basic auth |
| Hard-coded `From` number for outbound SMS | `MessagingServiceSid` — sender pool + opt-out live on the service |
| Opt-out check only on marketing SMS, or fail-open on check error | Check before every send; block if the check fails |

## MEDIUM

| Anti-pattern | Fix |
|--------------|-----|
| No idempotency key on receipt email | Resend idempotency header on money paths |
| 15s+ email fetch without timeout | `AbortSignal.timeout(15000)` |
| Logging full phone/email in errors | Hash or truncate PII |
