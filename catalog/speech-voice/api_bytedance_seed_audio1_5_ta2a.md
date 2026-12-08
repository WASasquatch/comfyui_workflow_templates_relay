# Seed Audio 1.5: Text + Audio to Audio

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_audio1_5_ta2a)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a-1.webp" width="360" alt="Seed Audio 1.5: Text + Audio to Audio api_bytedance_seed_audio1_5_ta2a-1.webp">

> Clone the voices in the clips you load and write the scene they should play. Seed Audio 1.5 takes up to six voice references, called as @Audio1, @Audio2 in the prompt, and returns speech, ambience and music in one file.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_ta2a.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_audio1_5_ta2a.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_audio1_5_ta2a` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Seed Audio 1.5 |
| Tags | API, Audio, Audio Editing |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 29 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #2 | audio | seed_audio_1_5_voice_ref_woman.mp3 |
| input | `LoadAudio` #3 | audio | seed_audio_1_5_voice_ref_man.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `LoadAudio` | 2 |  |
| `ByteDanceSeedAudio15` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Seed Audio 1.5: Text + Audio to Audio

## Input Assets

- [seed_audio_1_5_voice_ref_woman.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/seed_audio_1_5_voice_ref_woman.mp3)
- [seed_audio_1_5_voice_ref_man.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/seed_audio_1_5_voice_ref_man.mp3)

Two clean single voices made with Seed Audio 1.5; load your own clips in their place.

## What this template does

Clones the voices you load and performs a new scene with them — the model keeps each voice's timbre and follows the delivery you describe for each line.

## The model

ByteDance Seed Audio 1.5 clones a voice from a short clip and scores the whole scene around it: up to 6 reference clips, the first 30 seconds of each, 360 seconds of output, prompts up to 10,000 characters.

## Writing the prompt

- Bind each voice once, by socket: `@Audio1 says`, `@Audio2 replies`.
- Keep lines word for word in quotes; put timbre in parentheses and this utterance's tone outside them.
- One clean speaker per clip beats two noisy ones; keep the clips in the same order between runs.

## Nodes

The ByteDance Seed Audio 1.5 node runs in `voice clips` mode. Save Audio writes the mix, Save Text writes the SRT from `subtitles`.

</details>
