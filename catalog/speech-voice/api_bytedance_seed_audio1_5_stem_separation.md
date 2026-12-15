# Seed Audio 1.5: Stem Separation

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_audio1_5_stem_separation)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation-1.webp" width="360" alt="Seed Audio 1.5: Stem Separation api_bytedance_seed_audio1_5_stem_separation-1.webp">

> Split a finished track into vocals, sound effects and music with Seed Audio 1.5, so dialogue can be re-mixed, re-dubbed or removed without touching the score.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_stem_separation.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_audio1_5_stem_separation.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_audio1_5_stem_separation` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Seed Audio 1.5 |
| Tags | Audio, API, Audio Editing |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 15 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #2 | audio | seed_audio_1_5_stem_input.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `SaveAudioAdvanced` | 3 |  |
| `ByteDanceSeedAudio15StemSeparation` | 1 |  |
| `LoadAudio` | 1 |  |
| `MarkdownNote` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Seed Audio 1.5: Stem Separation

## Input Asset

- [seed_audio_1_5_stem_input.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/seed_audio_1_5_stem_input.mp3)

A 15-second cafe scene made with Seed Audio 1.5: two speakers, room chatter, a cup and a chair, and an upright bass with brushed drums. Three things to split apart, which is what this node needs.

## What this template does

Splits a finished mix into the tracks it is made of — vocals, effects and music — so dialogue can be re-mixed, re-dubbed or removed without touching the score.

## The model

ByteDance Seed Audio 1.5 separates a mixed recording into three audio outputs and returns each one on its own socket. It works on any length the model accepts, and needs a real mix: a stem that is not present comes back empty.

## Nodes

The node exposes `vocals`, `effects` and `music`; each one is wired to its own Save Audio, so you can keep all three or mute what you do not need. Steady background music separates more cleanly than hard cuts, and feeding a video's audio in here is the usual way to recover clean dialogue.

</details>
