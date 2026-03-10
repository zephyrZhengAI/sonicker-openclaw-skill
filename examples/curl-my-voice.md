# Example: Generate audio with your own voice

## 1. List your voices

```bash
curl -s https://www.sonicker.com/api/v1/my-voices \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  | jq '.voices[:3] | .[] | {voice_id, name, type}'
```

Example output:

```json
{"voice_id": "a1b2c3d4-...", "name": "Cloned Voice", "type": "clone"}
{"voice_id": "e5f6g7h8-...", "name": "Designed Voice", "type": "design"}
```

> Don't have any voices yet? Clone or design one at [sonicker.com](https://www.sonicker.com)

## 2. Generate audio

```bash
curl -X POST https://www.sonicker.com/api/v1/audio/generate \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "This is your founder update for today.",
    "voice_id": "a1b2c3d4-...",
    "voice_source": "my"
  }'
```

Example response:

```json
{
  "success": true,
  "audio_url": "https://media.sonicker.com/tts/user123/1710000000001.mp3",
  "credits_used": 10,
  "credits_remaining": 45
}
```
