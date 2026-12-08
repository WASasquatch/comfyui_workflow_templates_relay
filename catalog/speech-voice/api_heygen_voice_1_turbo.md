# HeyGen Voice 1.0 Turbo: Voice Clone to Speech

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_heygen_voice_1_turbo)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_heygen_voice_1_turbo-1.webp" width="360" alt="HeyGen Voice 1.0 Turbo: Voice Clone to Speech api_heygen_voice_1_turbo-1.webp">

> Clone a voice from a short recording with HeyGen Voice 1.0 Turbo, then speak any script in that voice. It is the same instant clone as Voice 1.0, run through the turbo model, which renders faster for quick drafts and iteration. Connect one audio clip to Instant Clone and the resulting voice_id feeds straight into text to speech, while SaveText keeps the ID on disk for the next session. Ideal for narration in your own voice, character dialogue, and multilingual voiceover.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_heygen_voice_1_turbo.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_heygen_voice_1_turbo.json)

## Details

| | |
|---|---|
| Name | `api_heygen_voice_1_turbo` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | HeyGen |
| Tags | API, Text to Speech, Voice Cloning |
| Type | API |
| Date | 2026-10-22 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.3 |
| Usage | 66 |
| Nodes | 4 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #2 | audio | long_demo.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `HeyGenVoiceCloneTextToSpeechNode` | 1 |  |
| `LoadAudio` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## HeyGen Voice 1.0 Turbo: Voice Clone to Speech — Workflow Guide

## Input Asset
- [long_demo.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/long_demo.mp3)

## How to Use
1. Sign in with your ComfyUI account before queueing: this API node bills per use.
2. Load one speaker, 10 seconds or more: cloning and speaking happen in one node, with no separate step in between.
3. The model is already `heygen-voice-1-turbo`, the faster engine: write the script in `text`.
4. Queue the prompt; `expressiveness_boost` 0.5 stays near the recording. SaveAudioAdvanced writes the mp3.

## Limits
- First 3 minutes of the recording are used.
- Script: plain prose, 1 to 5000 characters.
- Instant voices ignore seed, speed and pitch.
- Official docs: [HeyGen Voice](https://developers.heygen.com/docs/models/heygen-voice) and [Text to Speech](https://developers.heygen.com/docs/voices/speech).

</details>
