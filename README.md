# Sonicker for OpenClaw

Give your OpenClaw a branded AI voice — turn text into natural speech with 50+ voices, voice cloning, and multilingual support.

## What it does

- **Generate voice replies** from any text using Sonicker's TTS engine
- **Use public voices** — 50+ ready-to-use AI voices across 10+ languages
- **Use your own voices** — clone your voice or design a new one in Sonicker
- **Credits and billing stay in Sonicker** — no separate billing in the skill

## Quick start

### 1. Create a Sonicker account

Sign up at [sonicker.com/openclaw](https://www.sonicker.com/openclaw). New accounts include free credits.

### 2. Generate an API key

Go to [Settings → API Keys](https://www.sonicker.com/settings/api-keys) and create a key.

### 3. Configure your environment

```bash
export SONICKER_API_KEY=sk_your_key_here
```

### 4. Install the skill

Copy `SKILL.md` into your OpenClaw skills directory, or point your OpenClaw config to this repository.

### 5. Try it

Ask your OpenClaw:

> "Use Sonicker to say 'Good morning, here is your daily briefing'"

## API endpoints used

| Endpoint | Purpose |
|----------|---------|
| `GET /api/v1/public-voices` | List platform voices |
| `GET /api/v1/my-voices` | List your own voices |
| `POST /api/v1/audio/generate` | Generate speech audio |
| `GET /api/v1/health` | Health check |

Base URL: `https://www.sonicker.com`

Full API reference: [docs/api](https://github.com/zephyrZhengAI/sonicker/tree/main/docs/api)

## Voice selection

**Public voices** are platform-provided voices available to everyone. Use them with `voice_source: "public"` and the voice slug as `voice_id` (e.g. `warm-narrator`).

**My voices** are voices you've cloned or designed in Sonicker. Use them with `voice_source: "my"` and your voice ID.

To browse and manage voices, visit [sonicker.com/voices](https://www.sonicker.com/voices).

## Advanced features

These features are managed in Sonicker, not in the skill:

- **Voice cloning** — clone your own voice at [sonicker.com](https://www.sonicker.com)
- **Voice design** — design a new voice with natural language descriptions
- **Credits & subscriptions** — manage billing at [Settings → Billing](https://www.sonicker.com/settings/billing)

## Error handling

| Error code | Meaning | Action |
|------------|---------|--------|
| `AUTH_REQUIRED` | Missing or invalid API key | Get a key at [sonicker.com/settings/api-keys](https://www.sonicker.com/settings/api-keys) |
| `VOICE_NOT_FOUND` | Invalid voice_id | Re-fetch voices using `public-voices` or `my-voices` |
| `INSUFFICIENT_CREDITS` | Not enough credits | Top up at [sonicker.com/settings/credits](https://www.sonicker.com/settings/credits) |

## Links

- [Sonicker OpenClaw landing page](https://www.sonicker.com/openclaw)
- [API key management](https://www.sonicker.com/settings/api-keys)
- [Voice library](https://www.sonicker.com/voices)
- [Pricing](https://www.sonicker.com/pricing)

## License

MIT
