# BrewHub Integration (Abstract)

## Comms plane

```
                    ┌─────────────────┐
  User action ─────▶│ API handler     │
                    │ (Worker/Lambda) │
                    └────────┬────────┘
           ┌─────────────────┼─────────────────┐
           ▼                 ▼                 ▼
      Resend email      Twilio SMS      ElevenLabs TTS
      (receipt, PIN)    (alerts, STOP)   (chat voice)
           │                 │                 │
           └─────────────────┴─────────────────┘
                             ▼
                    Postgres quotas + opt-out RPCs
```

## Handler responsibilities

| Surface | Auth | Quota |
|---------|------|-------|
| `send-email` helper | N/A (server) | Commercial opt-out |
| `text-to-speech` | JWT + `withProtection` | `elevenlabs_public` + bucket |
| `twilio-webhook` | Signature | STOP/START RPC |

## Triple-copy email helper

Same behavioral contract in:

- Netlify Functions (CommonJS)
- Next.js server module
- Supabase Edge shared helper

Document divergence — do not silently fork error shapes.

## Client voice session

Browser/React hook calls **your** TTS endpoint, not ElevenLabs directly. Sentence chunking + abort on new user message.

## Marketing crons

Python ADK / Coolify jobs may call Resend for campaigns — must use `commercial` classification and opt-out checker.

## CSP

Next middleware `connect-src` includes TTS proxy origin when streaming from client; prefer same-origin API route.
