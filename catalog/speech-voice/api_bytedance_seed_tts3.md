# Seed TTS 3.0: Text to Speech

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_tts3)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3-1.webp" width="360" alt="Seed TTS 3.0: Text to Speech api_bytedance_seed_tts3-1.webp">

> Turn a script into finished voice with Seed TTS 3.0: pick one of 538 voices and any of 119 languages and dialects, then direct the delivery with audio tags such as [laughs], [whispering] or [sighs] placed inline. The node returns the MP3 and SRT subtitles, so the result already has timing for your edit.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_tts3.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_tts3.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_tts3` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Seed TTS 3.0 |
| Tags | API, TTS, Text to Speech |
| Type | API |
| Date | 2026-12-09 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.6 |
| Usage | 151 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveAudioAdvanced` #3 | audio | api_bytedance_seed_tts3.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceSeedTTS3` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## About this workflow

**Seed TTS 3.0** reads a script back as finished voice. Pick one of 538 voices and any of 119 languages and dialects — every voice speaks every language — then direct the delivery with audio tags such as `[laughs]`, `[whispering]` or `[excited]` placed where the change should start. Anything inside square brackets is never spoken.

The node also returns SRT subtitles, one cue per sentence, saved next to the MP3.

## Tips

- Up to 10,000 characters per run. For a long script, split it into parts and run each part.
- `language` sets the accent or dialect, it does not translate: write the text in the language you want to hear.
- `markdown_filter` strips `#` and `**` so formatting is not read out loud.
- `subtitles` is empty for languages without timing support, and for very long texts where timings only cover part of the script.

## Report Issue

Note: Please update ComfyUI first ([guide](https://docs.comfy.org/installation/update_comfyui)).

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
