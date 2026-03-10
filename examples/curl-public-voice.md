# Example: Generate audio with a public voice

## 1. List available public voices

```bash
curl -s https://www.sonicker.com/api/v1/public-voices \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  | jq '.voices[:3] | .[] | {voice_id, name, language}'
```

Example output:

```json
{"voice_id": "warm-narrator", "name": "Warm Narrator", "language": "en"}
{"voice_id": "serena-storyteller", "name": "Serena Storyteller", "language": "en"}
{"voice_id": "kai-casual", "name": "Kai Casual", "language": "en"}
```

## 2. Generate audio

```bash
curl -X POST https://www.sonicker.com/api/v1/audio/generate \
  -H "Authorization: Bearer $SONICKER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Good morning. Here is your daily briefing.",
    "voice_id": "warm-narrator",
    "voice_source": "public",
    "language": "en"
  }'
```

Example response:

```json
{
  "success": true,
  "audio_url": "https://media.sonicker.com/tts/user123/1710000000000.mp3",
  "credits_used": 10,
  "credits_remaining": 55
}
```

## 3. Use the audio

The `audio_url` is a permanent link. You can:

- Play it directly in a browser
- Send it as a voice message
- Embed it in a response
