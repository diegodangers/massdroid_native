# Gemini text-to-speech

For narration, call the Gemini API directly. The T3 Code model picker only controls agent selection.

1. Read the API key at runtime from `Path.home() / ".config" / "atl-film" / "gemini.key"`. Remove surrounding whitespace.
2. Send the key only to `https://generativelanguage.googleapis.com` in the `x-goog-api-key` header. Keep the key out of prompts, command arguments, logs and Git.
3. Check the current catalog with `GET /v1beta/models`. Check that the requested model supports `generateContent`.
4. Use `POST /v1beta/models/{model}:generateContent` with the verified model ID. Set `generationConfig.responseModalities` to `["AUDIO"]`.
5. Put the spoken words in `contents[].parts[].text`. Put delivery instructions in the same part's `speechMetadata.style` field. Use the requested voice throughout the recording.

On 2026-12-14, the authenticated Gemini API returned these model IDs.

| Model ID | Use |
|---|---|
| `gemini-3.8-flash-tts` | Latest standard Flash TTS on the check date |
| `gemini-3.8-flash-lite-tts` | Flash-Lite requests or an approved alternative to Flash |
| `gemini-3.1-flash-tts-preview` | Preview |
| `gemini-2.5-flash-preview-tts` | Preview |
| `gemini-2.5-pro-preview-tts` | Preview |

If a request returns HTTP 429, check the model and quota in the error. Check the project's [active rate limits](https://aistudio.google.com/rate-limit) before retrying. Use another model only with user approval. Report the model ID and voice used for the delivered audio.

See the [Gemini API schema](https://generativelanguage.googleapis.com/$discovery/rest?version=v1beta) for `Part`, `SpeechMetadata` and `SpeechConfig`.
