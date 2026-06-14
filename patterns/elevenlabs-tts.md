# ElevenLabs TTS

**Impact:** HIGH  
**Tags:** elevenlabs, tts, voice, streaming

## Server-only key

Fetch `ELEVENLABS_API_KEY` via runtime secret store or env — never `NEXT_PUBLIC_*`.

## Request guardrails

```javascript
const MAX_TTS_LENGTH = 500;
const safeText = String(text).slice(0, MAX_TTS_LENGTH);
const voiceId = String(CONFIG.voiceId).slice(0, 50); // hardcoded in CONFIG, not client
```

## Quota stack

1. `checkQuota('elevenlabs_public')` — daily budget
2. `persistentTtsLimiter` — token bucket per IP/session
3. Return `429` with friendly message when exhausted

## API call

```
POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
xi-api-key: <key>
Accept: audio/mpeg
```

Return `audio/mpeg` bytes from handler; client plays via `Audio` or MediaSource.

## Streaming / chat voice

For long assistant replies:

- Split on sentence boundaries before TTS
- Queue chunks; cancel on user interrupt
- Sanitize markdown/HTML before speak (no SSML injection from LLM output)

## CSP (Next.js)

Add ElevenLabs host to `connect-src` only if browser calls API directly — **prefer server proxy** so CSP stays tight.

## Errors

503 when key unavailable; 500 on provider error — log status, not full text body (PII).

## References

- [ElevenLabs API](https://elevenlabs.io/docs/api-reference/text-to-speech)
