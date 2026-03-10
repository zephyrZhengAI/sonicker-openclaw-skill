# OpenClaw Configuration Example

## Environment variable

Add your Sonicker API key to your OpenClaw environment:

```bash
export SONICKER_API_KEY=sk_your_api_key_here
```

Or add it to your `.env` file:

```env
SONICKER_API_KEY=sk_your_api_key_here
```

## Get your API key

1. Go to [sonicker.com/openclaw](https://www.sonicker.com/openclaw)
2. Sign up for a free account
3. Navigate to [Settings → API Keys](https://www.sonicker.com/settings/api-keys)
4. Click "Create API Key"
5. Copy the key (it's only shown once)

## Skill installation

Copy the `SKILL.md` file from this repository into your OpenClaw skills directory.

## Verify setup

Test that your key works:

```bash
curl -s https://www.sonicker.com/api/v1/health
# Should return: {"ok": true, "version": "1.0.0", ...}

curl -s https://www.sonicker.com/api/v1/public-voices \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  | jq '.voices | length'
# Should return a number > 0
```

## Try your first generation

Ask your OpenClaw:

> "Use Sonicker to say 'Hello, this is a test'"

Or call the API directly:

```bash
curl -X POST https://www.sonicker.com/api/v1/audio/generate \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, this is a test", "voice_id": "warm-narrator", "voice_source": "public"}'
```
