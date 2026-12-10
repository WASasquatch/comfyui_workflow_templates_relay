# YuE2: Text to Music

[← Music & SFX](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=audio_yue2_text2music)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_yue2_text2music-1.webp" width="360" alt="YuE2: Text to Music audio_yue2_text2music-1.webp">

> Generate complete songs from a music style and lyrics with YuE2. Use symbolic music planning to create structured melodies and harmonies, then turn them into full songs with vocals and instrumental accompaniment.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_yue2_text2music.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_yue2_text2music.json)

## Details

| | |
|---|---|
| Name | `audio_yue2_text2music` |
| Category | Foundation › Music & SFX |
| Output | audio |
| Models | YuE2 |
| Tags | Text to Music, Int8 |
| Type | open source |
| Date | 2026-09-14 |
| Author | ComfyUI |
| Download size | 3.7 GB |
| Min ComfyUI version | 0.36.0 |
| Distributions | local |
| Usage | 0 |
| Nodes | 17 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `yue2_3b_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) |

## Subgraphs

- **Text to Music (YuE2)** (15 nodes)

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `PreviewAny` | 2 |  |
| `PrimitiveStringMultiline` | 2 |  |
| `CheckpointLoaderSimple` | 1 |  |
| `ComfySwitchNode` | 1 |  |
| `ConditioningZeroOut` | 1 |  |
| `EmptyYuE2LatentAudio` | 1 |  |
| `KSampler` | 1 |  |
| `MarkdownNote` | 1 |  |
| `PrimitiveBoolean` | 1 |  |
| `PrimitiveString` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SeedNode` | 1 |  |
| `VAEDecodeAudio` | 1 |  |
| `YuE2GenerateABC` | 1 |  |
| `YuE2GenerateMusic` | 1 |  |

## Notes embedded in the workflow

<details><summary>About: YuE2</summary>

# YuE2: Text to Music

YuE2 is a music generation model that creates complete songs with vocals and instrumental accompaniment from a **music style** and **lyrics**.

With ABC Planning enabled, YuE2 first creates an editable symbolic music plan (melody and optionally chords), then generates the final audio from that plan.

## Model Links

- [Hugging Face:Comfy-Org/YuE2](https://huggingface.co/Comfy-Org/YuE2)

### Alternative Repos

- [ModelScope:Comfy-Org/YuE2](https://modelscope.cn/models/Comfy-Org/YuE2)

**checkpoints**

- [yue2_3b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) (3.69 GB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   └── 📂 checkpoints/
│       └── yue2_3b_int8_convrot.safetensors
```

## How to Use

1. Write a description of the music you want in **Style**.
2. Enter your song lyrics in **Lyrics** using section tags such as `[Verse]` and `[Chorus]`.
3. Choose a planning **Mode**.
4. Set the **Max Duration**.
5. Run the workflow to generate the song.

## Writing the Style

Describe the main musical characteristics, such as:

- **Genre:** pop, jazz, rock, electronic, folk
- **Vocals:** warm female vocal, expressive male vocal, soft vocals
- **Language:** English, Chinese, Japanese, etc.
- **Tempo:** 90 BPM, slow, upbeat
- **Instruments:** piano, electric guitar, bass, drums, synths

Example:

> English, warm female vocal, contemporary pop, 96 BPM, piano, rounded electric bass, restrained drums, clear diction

Keep musical instructions in **Style** rather than in the lyrics.

## Writing Lyrics

Use section tags to describe the song structure:

    [Verse]
    Morning light across the window
    City waking down below

    [Chorus]
    Run with me into the sunlight
    Leave the shadows far behind

You can structure the song with sections such as:

`[Verse]` · `[Chorus]` · `[Bridge]` · `[Outro]`

Put only the words intended to be sung in the lyrics field.

## ABC Planning

**Full**
Creates a symbolic plan with **melody and chords** before generating the song. Recommended for general text-to-music generation.

**Melody**
Creates a **melody-only** plan and allows the accompaniment to be generated more freely.

Disable **ABC Planning** to generate music directly from Style and Lyrics without creating a symbolic plan.

## Max Duration

Sets the **maximum** duration of the generated song in seconds.

The song may finish earlier depending on the generated musical structure and lyrics.

## Prompt Guide

For better results, describe the musical intent clearly and keep Style and Lyrics separate:

**Style**
`Language + Genre + Vocal Character + Tempo + Instruments + Musical Characteristics`

**Lyrics**
Use section tags and provide only the words that should be sung.

## Learn More

- [YuE2 Generation Guide](https://github.com/multimodal-art-projection/YuE/blob/main/docs/generation.md)
- [YuE2 Music Skill](https://github.com/multimodal-art-projection/YuE/blob/main/skills/yue2-music/SKILL.md)
- [Generation & Covers Reference](https://github.com/multimodal-art-projection/YuE/blob/main/skills/yue2-music/references/generation-and-covers.md)

## Report Issue

Note: if this workflow does not run, first make sure ComfyUI is up to date and its models are prepared ([update guide](https://docs.comfy.org/installation/update_comfyui)).

1. **Desktop**: on the build's Overview tab click **Update**; if a node or feature is still missing, switch the update channel there to **Latest on GitHub** and update again (Stable is the default).
2. **Portable**: run `update/update_comfyui.bat`.
3. **Manual install**: `git checkout master && git pull` in the ComfyUI folder.
4. **Comfy Cloud**: follows stable releases only, so this template may not be available there yet.

- Cannot run / runtime errors: [ComfyUI/issues](https://github.com/comfyanonymous/ComfyUI/issues)
- UI / frontend issues: [ComfyUI_frontend/issues](https://github.com/Comfy-Org/ComfyUI_frontend/issues)
- Workflow issues: [workflow_templates/issues](https://github.com/Comfy-Org/workflow_templates/issues)

</details>
