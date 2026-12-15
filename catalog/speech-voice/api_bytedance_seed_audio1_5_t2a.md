# Seed Audio 1.5: Text to Audio

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_bytedance_seed_audio1_5_t2a)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a-1.webp" width="360" alt="Seed Audio 1.5: Text to Audio api_bytedance_seed_audio1_5_t2a-1.webp">

> Turn one written scene into speech, ambience, sound effects and music in a single audio file with Seed Audio 1.5. Pick a preset voice or clone up to six from clips, and generate up to six minutes in 30 languages.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_bytedance_seed_audio1_5_t2a.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_bytedance_seed_audio1_5_t2a.json)

## Details

| | |
|---|---|
| Name | `api_bytedance_seed_audio1_5_t2a` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Seed Audio 1.5 |
| Tags | Text to Audio, API, Audio |
| Type | API |
| Date | 2026-11-30 |
| Author | ComfyUI |
| Min ComfyUI version | 0.46.5 |
| Usage | 101 |
| Nodes | 4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ByteDanceSeedAudio15` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

Seed Audio 1.5: Text to Audio

## What this template does

Turns one written scene into a finished audio file in a single pass — speech, ambience, effects and music — with no reference asset to load, everything comes from the prompt.

## The model

ByteDance Seed Audio 1.5 performs the lines you write and scores the scene around them: up to 360 seconds per run, prompts up to 10,000 characters, speech in 33 languages. The ByteDance Seed Audio 1.5 node is its text-to-audio mode and returns the mix on AUDIO plus an SRT on `subtitles`.

## Writing the prompt

- Keep every line word for word inside double quotes; text outside quotes is direction, not speech.
- Separate the stable voice from this delivery: `Nova (woman, low, close mic)` and `says, a little tired and slower: "..."`.
- Describe the bed by what is audible — instrument, density, entry and exit — not by taste words: `[Music: sparse upright piano, low dynamic, fades at the end]`.
- For long scenes, one line per event with `[0.0s-6.0s]` ranges and a stated total duration.

## Nodes

`reference_mode` is `preset voice` here; switch to `voice clips` to clone up to 6 clips (@Audio1, @Audio2), or `character image` to let a portrait choose the voice. Save Audio writes the mix, Save Text writes the subtitles.

</details>
