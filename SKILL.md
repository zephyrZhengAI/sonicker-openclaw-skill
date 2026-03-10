---
name: sonicker
description: Generate voice audio from text using Sonicker. Supports 50+ public voices and user-owned cloned/designed voices.
---

# Sonicker Voice Skill

Turn text into natural voice audio using Sonicker's TTS API.

## Requirements

- Environment variable: `SONICKER_API_KEY`
- Get your key at: https://www.sonicker.com/settings/api-keys

## When to use this skill

Use this skill when the user wants to:

- Convert text to speech or voice audio
- Send a voice message, voice briefing, or audio reply
- Use a specific Sonicker voice for audio generation
- List available voices (public or their own)

## API base URL

```
https://www.sonicker.com
```

## Available actions

### 1. List public voices

When the user wants to browse or pick a voice.

```
GET /api/v1/public-voices
Authorization: Bearer $SONICKER_API_KEY
```

Optional query parameters: `language`, `search`, `page`, `pageSize`

Response contains `voices[]` with `voice_id`, `name`, `description`, `language`.

### 2. List user's own voices

When the user asks about their cloned or designed voices.

```
GET /api/v1/my-voices
Authorization: Bearer $SONICKER_API_KEY
```

Response contains `voices[]` with `voice_id`, `name`, `type`, `language`.

### 3. Generate audio

When the user wants to create speech from text.

```
POST /api/v1/audio/generate
Authorization: Bearer $SONICKER_API_KEY
Content-Type: application/json
```

Request body:

```json
{
  "text": "The text to speak",
  "voice_id": "warm-narrator",
  "voice_source": "public",
  "language": "en"
}
```

Fields:

- `text` (required) — the text to synthesize, max 2000 characters
- `voice_id` (required) — voice identifier from `public-voices` or `my-voices`
- `voice_source` (required) — `"public"` for platform voices, `"my"` for user-owned voices
- `language` (optional) — language code: auto, en, zh, ja, ko, fr, es, de, ru, it, pt

Response:

```json
{
  "success": true,
  "audio_url": "https://media.sonicker.com/tts/...",
  "credits_used": 10,
  "credits_remaining": 55
}
```

## Important rules

1. **Always authenticate** — include `Authorization: Bearer $SONICKER_API_KEY` in every request.
2. **Never invent voice IDs** — always fetch voices from `public-voices` or `my-voices` first, then use the returned `voice_id`.
3. **Default to public voices** — use `voice_source: "public"` unless the user explicitly asks for their own voice.
4. **Handle errors gracefully**:
   - `AUTH_REQUIRED` → tell the user to set up their Sonicker API key at https://www.sonicker.com/settings/api-keys
   - `VOICE_NOT_FOUND` → re-fetch the voice list and try again
   - `INSUFFICIENT_CREDITS` → tell the user to top up credits at https://www.sonicker.com/settings/credits
5. **Do not manage voices in the skill** — for voice cloning, voice design, or account management, direct the user to https://www.sonicker.com

## Health check

To verify the API is reachable:

```
GET /api/v1/health
```

Returns `{"ok": true, "version": "1.0.0", ...}` when healthy.
