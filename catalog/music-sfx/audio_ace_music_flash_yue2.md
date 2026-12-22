# ACE Music V1 Flash + YuE2: Text to Music

[← Music & SFX](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=audio_ace_music_flash_yue2)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash_yue2-1.webp" width="360" alt="ACE Music V1 Flash + YuE2: Text to Music audio_ace_music_flash_yue2-1.webp">

> Write a song with ACE Music V1 Flash and render the audio with YuE2. ACE composes the score, plan and audio codes from your caption and lyrics; YuE2 turns those codes into higher-quality 48 kHz stereo audio.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash_yue2.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash_yue2.json)

## Details

| | |
|---|---|
| Name | `audio_ace_music_flash_yue2` |
| Category | Foundation › Music & SFX |
| Output | audio |
| Models | ACE Music, YuE2 |
| Tags | Music, Text to Music, Int8 |
| Type | open source |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Download size | 10.1 GB |
| Min ComfyUI version | 0.50.0 |
| Distributions | desktop, local |
| Usage | 0 |
| Nodes | 16 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveAudioAdvanced` #28 | audio | audio_ace_music_flash_yue2.flac |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `ace_music_v1_flash_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) |
| `yue2_3b_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CheckpointLoaderSimple` | 2 |  |
| `MarkdownNote` | 2 |  |
| `PrimitiveStringMultiline` | 2 |  |
| `AceMusicFlashGenerateABC` | 1 |  |
| `ConditioningZeroOut` | 1 |  |
| `EmptyYuE2LatentAudio` | 1 |  |
| `KSampler` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SeedNode` | 1 |  |
| `TextEncodeAceMusicFlash` | 1 |  |
| `VAEDecodeAudio` | 1 |  |
| `YuE2EncodeAceMusicFlashAudioCodes` | 1 |  |

## Notes embedded in the workflow

<details><summary>How to use this graph</summary>

# ACE Music V1 Flash + YuE2: Text to Music

Write a song with **ACE Music V1 Flash**, then render the audio with **YuE2**. ACE creates the score, plan and audio codes that YuE2 uses to perform the song.

## About this workflow

1. Describe the sound in **Caption** (genre, vocal, BPM, key, instruments, mood) and write the words in **Lyrics** with `[Verse]` / `[Chorus]` tags on their own lines. Empty lyrics = instrumental.
2. Set **Maximum duration (seconds)** (a ceiling, max 600 s) and **Seed**.
3. Run the workflow. The song saves to `output/audio/<prefix>_00001.flac`.

</details>

<details><summary>Model download</summary>

## Model Links

- [Hugging Face:Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash)
- [Hugging Face:Comfy-Org/YuE2](https://huggingface.co/Comfy-Org/YuE2)

### Alternative Repos

- [ModelScope:Comfy-Org/ACE-Music-V1-Flash](https://modelscope.cn/models/Comfy-Org/ACE-Music-V1-Flash)
- [ModelScope:Comfy-Org/YuE2](https://modelscope.cn/models/Comfy-Org/YuE2)

**checkpoints**

- [ace_music_v1_flash_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) (6.92 GB)
- [yue2_3b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) (3.69 GB)

### Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 checkpoints/
│   │   ├── ace_music_v1_flash_int8_convrot.safetensors
│   │   └── yue2_3b_int8_convrot.safetensors
```

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
