# ACE Music V1 Flash + YuE2: Music Cover

[← Music & SFX](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=audio_ace_music_flash_cover)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash_cover-1.webp" width="360" alt="ACE Music V1 Flash + YuE2: Music Cover audio_ace_music_flash_cover-1.webp">

> Create a new version of an existing song. SheetSage2 transcribes the reference audio's melody into an ABC score, ACE Music V1 Flash writes the new arrangement from that score, and YuE2 renders the audio.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash_cover.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash_cover.json)

## Details

| | |
|---|---|
| Name | `audio_ace_music_flash_cover` |
| Category | Foundation › Music & SFX |
| Output | audio |
| Models | ACE Music, YuE2 |
| Tags | Music, Music Cover, Int8 |
| Type | open source |
| Date | 2026-12-22 |
| Author | ComfyUI |
| Download size | 11.4 GB |
| Min ComfyUI version | 0.50.0 |
| Distributions | desktop, local |
| Usage | 0 |
| Nodes | 18 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #45 | audio | morning_ferry_original.flac |
| output | `SaveAudioAdvanced` #28 | audio | audio_ace_music_flash_cover.flac |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `sheetsage2_bf16.safetensors` | `audio_encoders` | [link](https://huggingface.co/Comfy-Org/YuE2/resolve/main/audio_encoders/sheetsage2_bf16.safetensors) |
| `ace_music_v1_flash_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) |
| `yue2_3b_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `CheckpointLoaderSimple` | 2 |  |
| `MarkdownNote` | 2 |  |
| `PrimitiveStringMultiline` | 2 |  |
| `AudioEncoderLoader` | 1 |  |
| `ConditioningZeroOut` | 1 |  |
| `EmptyYuE2LatentAudio` | 1 |  |
| `KSampler` | 1 |  |
| `LoadAudio` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SeedNode` | 1 |  |
| `SheetSage2AudioToABC` | 1 |  |
| `TextEncodeAceMusicFlash` | 1 |  |
| `VAEDecodeAudio` | 1 |  |
| `YuE2EncodeAceMusicFlashAudioCodes` | 1 |  |

## Notes embedded in the workflow

<details><summary>How to use this graph</summary>

# ACE Music V1 Flash + YuE2: Music Cover

## Input Asset

- [morning_ferry_original.flac](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/morning_ferry_original.flac)

## About this workflow

SheetSage2 transcribes the melody from **Load Audio**. ACE Music writes a new arrangement around that score, and YuE2 renders a new performance. The original recording supplies the tune. This workflow cannot clone a singer or swap a voice in place.

1. In **Caption**, describe the new singer and arrangement. The demo turns a female folk vocal into a male jazz ballad. Try a different vocal range or band.
2. The new **Lyrics** answer the original song from the other side of the crossing. Match the phrase lengths to the tune. Lyrics are not transcribed automatically.
3. Set **Maximum duration** and **Seed**, then run. Find the FLAC in `output/audio/`.

Use `melody` for the tune alone or `full` to transcribe chords as well.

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

**audio_encoders**

- [sheetsage2_bf16.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/main/audio_encoders/sheetsage2_bf16.safetensors) (1.29 GB)

### Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 checkpoints/
│   │   ├── ace_music_v1_flash_int8_convrot.safetensors
│   │   └── yue2_3b_int8_convrot.safetensors
│   └── 📂 audio_encoders/
│       └── sheetsage2_bf16.safetensors
```

## Report Issue

[Report a template issue](https://github.com/Comfy-Org/workflow_templates/issues/new/choose)

</details>
