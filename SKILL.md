---
name: twilio-elevenlabs-resend-specialist
description: Transactional comms APIs — Resend email, Twilio SMS/webhooks, ElevenLabs TTS — with quota guards, signature verification, and server-side-only secrets.
version: "1.0.0"
tags:
  - resend
  - twilio
  - elevenlabs
  - email
  - sms
  - tts
  - webhooks
when_to_use:
  - Sending transactional email via Resend from serverless handlers
  - Outbound SMS or inbound Twilio webhook (STOP/START compliance)
  - ElevenLabs TTS for chat voice — streaming, sanitization, quota
  - Configuring CSP connect-src for ElevenLabs from Next.js
  - Rate limits and daily quotas across comms providers
invocation_examples:
  - "Add shipping receipt email via Resend with fail-soft when key missing"
  - "Verify Twilio webhook signature on inbound SMS"
  - "Stream Franklin TTS with sentence chunking and token bucket"
disable-model-invocation: true
---

# Twilio · ElevenLabs · Resend Specialist

Grouped **comms API** patterns for sovereign stacks: email (Resend), SMS (Twilio), voice (ElevenLabs). All three share: **server-side keys**, **quota/rate limits**, **webhook verification**, **fail-soft when unconfigured**.

## Progressive disclosure map

| Need | Load |
|------|------|
| Resend transactional email | `patterns/resend-email.md` |
| Twilio SMS + inbound webhook | `patterns/twilio-sms.md` |
| ElevenLabs TTS | `patterns/elevenlabs-tts.md` |
| Quotas & token buckets | `patterns/quota-rate-limits.md` |
| Webhooks & compliance | `patterns/webhooks-compliance.md` |
| Mistakes | [anti-patterns.md](anti-patterns.md) |
| Abstract wiring | [examples/brew-hub-integration.md](examples/brew-hub-integration.md) |
| Links | [references/official-docs-links.md](references/official-docs-links.md) |

## Core principles

1. **Never expose API keys to the client** — Resend/Twilio/ElevenLabs keys server-only or runtime-fetch.
2. **Verify webhooks before parsing** — Twilio HMAC-SHA1 signature; treat body as untrusted.
3. **Quota before spend** — `checkQuota` / token bucket before ElevenLabs or bulk email.
4. **Fail-soft email** — missing `RESEND_API_KEY` logs + suppresses, doesn't crash checkout.
5. **SMS opt-out is law** — honor STOP/START; persist via RPC (`twilio_stop` / `twilio_start`).

## Integration

| Skill | Handoff |
|-------|---------|
| `nextjs-specialist` | CSP `connect-src` for ElevenLabs; Route Handler proxy for TTS |
| `supabase-specialist` | SMS opt-out RPCs, `increment_api_usage` |
| `python-ai-agents-specialist` | Marketing crons via Resend from Coolify |
| `netlify-functions` | Handler patterns, `_send-email.js` |

## Book-to-skill

`references/book-summaries/` — run `node scripts/validate-skill.mjs`.
