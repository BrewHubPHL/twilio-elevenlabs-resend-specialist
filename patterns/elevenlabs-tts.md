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

Order matters — a rejected request must not burn paid budget:

1. **Rate limit** per IP (or session) — e.g. a Postgres `check_rate_limit` RPC; `429` when hit
2. **Parse + validate** the body (type check, non-empty, length cap)
3. **`checkQuota('elevenlabs_public')`** — daily budget; it *increments*, so call it last,
   only once you are committed to the upstream request. Fail closed on DB error.
4. Return `429` with a friendly message when either gate is exhausted

## API call

Use the streaming endpoint and pipe the body straight through, so generation and download
overlap (no buffering, no base64):

```
POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}/stream?output_format=mp3_44100_64
xi-api-key: <key>
Accept: audio/mpeg
Content-Type: application/json

{ "text": "...", "model_id": "<model>", "voice_settings": { ... } }
```

```javascript
const upstream = await fetch(url, { method: 'POST', headers, body, signal });
if (!upstream.ok || !upstream.body) return jsonError(500, 'TTS failed');
return new Response(upstream.body, { headers: { 'Content-Type': 'audio/mpeg', 'Cache-Control': 'no-cache' } });
```

- **Compact `output_format`** (e.g. `mp3_44100_64`) halves bytes vs the 128 kbps default;
  lower bitrates can add audible codec artifacts — listen-test before going lower.
- **Upstream timeout** bounds time-to-headers only (e.g. 12 s, inside the client's own cap);
  clear it once the stream is flowing so a slow-but-healthy stream is not cut.
- **Model and voice IDs** come from the secret store / config with a code default — never
  from the client. Rotating the model must not take the route down.
- **`optimize_streaming_latency`** is marked deprecated in the ElevenLabs reference, and some
  model families reject it with a `400`. If you send it at all, gate it per model.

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
- [Stream speech](https://elevenlabs.io/docs/api-reference/text-to-speech/stream)
