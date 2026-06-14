# AGENTS.md

Navigation for `twilio-elevenlabs-resend-specialist`.

## Load order

1. `SKILL.md`
2. Provider pattern (`resend-email`, `twilio-sms`, `elevenlabs-tts`)
3. `quota-rate-limits.md` + `webhooks-compliance.md` for production paths
4. `examples/brew-hub-integration.md`

## Pair with

- `nextjs-specialist` — CSP, Route Handler proxies
- `supabase-specialist` — opt-out RPCs, usage counters

## Operating principles

The fleet-wide philosophy (zero-trust the client, fail closed, idempotency on the money
path, etc.) lives in [PRINCIPLES.md](PRINCIPLES.md). Apply it on top of the domain
patterns in this repo.
