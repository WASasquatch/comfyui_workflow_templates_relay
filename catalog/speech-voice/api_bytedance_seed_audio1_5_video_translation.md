# Seed Audio 1.5: Video Translation

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_audio1_5_video_translation)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation-1.webp" width="360" alt="Seed Audio 1.5: Video Translation api_bytedance_seed_audio1_5_video_translation-1.webp">

> Translate the speech in a clip into 30 languages while the original sound effects, music and timing stay put. The speaker keeps their own voice; you get the translated video, the audio track and both subtitle tracks.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_translation.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_audio1_5_video_translation.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_audio1_5_video_translation` |
| Category | Foundation › Speech & Voice |
| Output | video |
| Models | Seed Audio 1.5 |
| Tags | Video, Audio, API |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 0 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #2 | video | seed_audio_1_5_dubbing_input.mp4 |
| output | `SaveVideo` #4 | video | api_bytedance_seed_audio1_5_video_translation.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceSeedAudio15VideoTranslation` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SaveText` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Seed Audio 1.5: Video Translation

## Input Asset

- [seed_audio_1_5_dubbing_input.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/seed_audio_1_5_dubbing_input.mp4)

5 seconds of English speech with a music bed under it, so you can hear the music survive the translation. Any clip with audible speech works.

## What this template does

Translates what is said in a clip into another language and re-performs it there, keeping the speaker's own voice and leaving the original music, effects and timing untouched.

## The model

ByteDance Seed Audio 1.5 transcribes, translates and re-speaks the dialogue in 30 target languages for clips from 4 seconds to 6 minutes. Long lines are fitted into the slot they came from, so the cut keeps its length.

## Nodes and settings

- `target_language`: the language to speak.
- `translation`: `auto` translates for you, `glossary` pins names (`ComfyUI = ComfyUI`, up to 20 lines), `custom subtitles` takes your own SRT.
- `dialogue_enhancement` lifts the new voice over the music; start at `off`.
- Save Video writes the translated clip, Save Audio the track, Save Text the translated subtitles; `source_subtitles` keeps the original.

## What it does not do

It does not re-animate the mouth. The picture is the original clip with a new soundtrack, so on a talking head the lips still follow the source language; add a lip-sync node afterwards if the mouth has to match.

</details>
