# Fish Audio S3 Pro: Text to Speech

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_fishaudio_s3_pro_text_to_speech)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_s3_pro_text_to_speech-1.webp" width="360" alt="Fish Audio S3 Pro: Text to Speech api_fishaudio_s3_pro_text_to_speech-1.webp">

> Generate speech with Fish Audio S3 Pro, the flagship text-to-speech model, in ComfyUI on day one. This graph clones a voice from a short clip and speaks with it: Load Audio feeds Instant Voice Clone, the Voice Selector in custom mode passes that voice ID to the model, and the script is shaped with plain-language [directions] and <whisper> word tags. Bypass the clone branch to use a preset voice instead. Speed, volume and text normalization are exposed; sampling controls live on the Drama 3 and s2.1-pro options of the same node. This template ships a single speaker — connect one Voice Selector per speaker and mark lines @Voice1 / @Voice2 to stage a scene, as described in the note.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_s3_pro_text_to_speech.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_fishaudio_s3_pro_text_to_speech.json)

## Details

| | |
|---|---|
| Name | `api_fishaudio_s3_pro_text_to_speech` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Fish Audio |
| Tags | API, TTS |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 102 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #13 | audio | fish_audio_s3_pro_narration.mp3 |
| output | `SaveAudioAdvanced` #5 | audio | api_fishaudio_s3_pro_text_to_speech.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 2 |  |
| `FishAudioInstantVoiceClone` | 1 |  |
| `FishAudioTextToSpeech` | 1 |  |
| `FishAudioVoiceSelector` | 1 |  |
| `LoadAudio` | 1 |  |
| `PreviewAny` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Guide</summary>

## Fish Audio S3 Pro: Text to Speech

S3 Pro is Fish Audio's flagship text-to-speech model, in ComfyUI on day one: type a script, queue, get one finished clip. No voice recording is needed.

## Input Asset

- [fish_audio_s3_pro_narration.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/fish_audio_s3_pro_narration.mp3)

## How to use

Two ways to get a voice, both feed the same model: pick a **preset voice**, or **clone your own** from a short recording.

1. Sign in with your ComfyUI account. API nodes are pay-per-use.

2. **Preset voice, fastest:** bypass the clone branch by selecting Load Audio, Instant Voice Clone and Preview as Text, then pressing Ctrl+B. Switch **Fish Audio Voice Selector** from `custom` to any preset voice. Nothing is cloned and no extra call is billed.

3. **Your own clone:** keep the branch and drop a 10 to 20 second recording of the voice you want into **Load Audio**. **Fish Audio Instant Voice Clone** returns a voice ID, **Preview as Text** shows that ID, and **Fish Audio Voice Selector** in `custom` mode feeds it to `voices`.

4. Type the script in **Fish Audio Text to Speech**. Directions such as `[warm, unhurried]` and word tags such as `<whisper>...</whisper>` shape the delivery.

5. Queue the prompt. The finished clip is written by **Save Audio** to `output/audio/Fish_audio_s3_pro_t2s.mp3`.

## Direction tags

- `[warm, unhurried]` is a plain-language direction, at the start of a line or mid-sentence; it holds to the end of that sentence.
- `<whisper>I kept two seats.</whisper>` wraps only the words inside the tag, then the voice returns.

## Multi-speaker

Connect one Voice Selector per speaker (up to 5), then open each line with `@Voice1`, `@Voice2`. With two or more voices every speaker must be tagged.

## Controls

`speed` 0.5 to 2.0 (1.0 normal); `volume` in dB, -10 to +10, 0 leaves the level as is; `normalize` rewrites numbers and dates into spoken words for steadier English and Chinese.

S3 Pro has no `temperature` or `top_p`; switch `model` to Drama 3 or s2.1-pro for sampling control.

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

<details><summary>MarkdownNote</summary>

## Pick a voice

**Fish Audio Voice Selector** provides `voices`.

1. Keep the current pipeline to clone a voice from a short clip
2. Or disconnect the `voice_id` input and pick a preset voice

</details>
