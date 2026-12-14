# ACE Music V1 Flash: Text to Music

[← Music & SFX](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=audio_ace_music_flash)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash-1.webp" width="360" alt="ACE Music V1 Flash: Text to Music audio_ace_music_flash-1.webp">

> Generate a complete song with vocals from one description. The model writes a musical score and a plan first, then sings it — up to 10 minutes of 48 kHz stereo, in 30 languages, or instrumental when the lyrics box is left empty.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/audio_ace_music_flash.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash.json)

## Details

| | |
|---|---|
| Name | `audio_ace_music_flash` |
| Category | Foundation › Music & SFX |
| Output | audio |
| Models | ACE Music |
| Tags | Music, Text to Music |
| Type | open source |
| Date | 2026-12-11 |
| Author | ComfyUI |
| Download size | 6.4 GB |
| Min ComfyUI version | 0.49.0 |
| Usage | 7000 |
| Nodes | 15 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveAudioAdvanced` #13 | audio | audio_ace_music_flash.mp3 |

## Model files

| File | Folder (`ComfyUI/models/…`) | Download |
|---|---|---|
| `ace_music_v1_flash_int8_convrot.safetensors` | `checkpoints` | [link](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 3 |  |
| `PrimitiveStringMultiline` | 2 |  |
| `AceMusicFlashGenerateABC` | 1 |  |
| `CheckpointLoaderSimple` | 1 |  |
| `ConditioningZeroOut` | 1 |  |
| `EmptyAceMusicFlashLatentAudio` | 1 |  |
| `KSampler` | 1 |  |
| `PrimitiveFloat` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |
| `SeedNode` | 1 |  |
| `TextEncodeAceMusicFlash` | 1 |  |
| `VAEDecodeAudio` | 1 |  |

## Notes embedded in the workflow

<details><summary>ACE Music Flash v1 — how to use this graph</summary>

# ACE Music Flash v1 — how to use this graph
One song from one prompt: **≤600 s**, 48 kHz stereo, 30 languages or instrumental. Cost ≈ 15 s of compute per 31 s of audio.

**Fill these four** (group 2 · User Inputs)
- **Caption** — the sound, not the words; must not be empty. Name the language if the lyrics aren't English.
- **Lyrics** — `[Verse]` / `[Chorus]` tags on their own lines; **empty = instrumental**.
- **Maximum duration** — a ceiling, max 600 s. The real length comes back on the encoder's `seconds`.
- **Seed** — plan + score + tokens (KSampler has its own seed for the waveform).

Caption + lyrics ≤ 4096 characters. Output (group 6) → `output/audio/<prefix>_00001.flac`, flac / mp3 / opus.

Each big node has its own note: **Generate ABC** writes the score, **Generate Music** turns text into audio.

**Not possible here:** reference audio or timbre cover, prefix retake, section repaint, streaming, transcript, stems, voice clone.

</details>

<details><summary>The two big nodes — what they do, how to use them</summary>

# ACE Music Flash Generate ABC — writes the score
caption + lyrics → an ABC score (two voices + chord symbols) and a YAML plan (bpm / key / metre / language). **No audio.**

Its `abc` and `plan` outputs are already wired into Generate Music, so score and plan stay in sync. `seed` changes the tune; `plan_mode = use supplied plan` is the only way to pin an exact bpm or `language: ja`. To skip this node, disconnect its `abc` and `plan` outputs: **Ctrl+B** would feed the caption into `plan`, where Generate Music expects a YAML mapping.

# ACE Music Flash Generate Music — turns text into audio
caption + lyrics + the wired score → audio codes: `CONDITIONING` for KSampler and `seconds` for the empty latent. **`seconds` is the real length**; your duration only caps it.

How to run it: score wired (default, best structure) · `abc` and `plan` disconnected + `plan_mode = generate` + `use_abc = true` (Generate Music writes its own score) · the same with `use_abc = false` (no score, fastest). Empty lyrics = instrumental.

Keep `plan_mode = use supplied plan` while the plan wire is connected; `generate` would invent a plan and ignore that wire.

</details>

<details><summary>Model download — ACE Music Flash</summary>

## Model Links

- [Hugging Face:Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash)

### Alternative Repos

- [ModelScope:Comfy-Org/ACE-Music-V1-Flash](https://modelscope.cn/models/Comfy-Org/ACE-Music-V1-Flash)

**checkpoints**

- [ace_music_v1_flash_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) (6.92 GB)

## Model Storage Location

```
📂 ComfyUI/
├── 📂 models/
│   ├── 📂 checkpoints/
│   │   └── ace_music_v1_flash_int8_convrot.safetensors
```

</details>
