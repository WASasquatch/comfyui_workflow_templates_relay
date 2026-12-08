# Seed Audio 1.5: Video Dubbing

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_audio1_5_video_dubbing)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing-1.webp" width="360" alt="Seed Audio 1.5: Video Dubbing api_bytedance_seed_audio1_5_video_dubbing-1.webp">

> Re-voice a clip without moving the picture: write the new lines and Seed Audio 1.5 keeps the original sound effects and music while the speaker keeps their own voice. Outputs the dubbed video, the audio track and an SRT.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_video_dubbing.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_audio1_5_video_dubbing.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_audio1_5_video_dubbing` |
| Category | Foundation › Speech & Voice |
| Output | video |
| Models | Seed Audio 1.5 |
| Tags | Video, Audio, API |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 16 |
| Nodes | 6 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadVideo` #2 | video | seed_audio_1_5_dubbing_input.mp4 |
| output | `SaveVideo` #4 | video | api_bytedance_seed_audio1_5_video_dubbing.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceSeedAudio15VideoToAudio` | 1 |  |
| `LoadVideo` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SaveText` | 1 |  |
| `SaveVideo` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Seed Audio 1.5: Video Dubbing

## Input Asset

- [seed_audio_1_5_dubbing_input.mp4](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/seed_audio_1_5_dubbing_input.mp4)

A 5-second talking-head clip from Seedance 2.5 whose soundtrack — a spoken line plus a music bed and room tone — was made with Seed Audio 1.5. Swap in your own footage.

## What this template does

Replaces what is said in a clip while the picture, its ambience, effects and music stay in place. The model reads the clip for timing and writes the new performance onto it.

## The model

ByteDance Seed Audio 1.5 in video-to-audio mode keeps the original bed and re-performs the dialogue: clips from 4 seconds to 6 minutes, anything above 1920x1080 is scaled down. On a clip where someone talks, that person keeps their own voice.

## Writing the prompt

- Write the new lines in quotes, name the voice and delivery outside them.
- Keep new lines close to the original rhythm; pin them with `[0.0s-4.0s]` when a line has to land on a shot.
- The mouth on screen is not re-animated — this is a soundtrack replacement, not lip sync.

## Nodes

`pitch_rate` shifts the finished voice in semitones. Save Video writes the re-voiced clip, Save Audio the same sound as its own track, Save Text the subtitles.

</details>
