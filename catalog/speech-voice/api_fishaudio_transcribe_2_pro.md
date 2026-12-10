# Fish Audio Transcribe 2 Pro: Speech to Text

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_fishaudio_transcribe_2_pro)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_transcribe_2_pro-1.webp" width="360" alt="Fish Audio Transcribe 2 Pro: Speech to Text api_fishaudio_transcribe_2_pro-1.webp">

> Transcribe audio to text with Fish Audio Transcribe 2 Pro. Language is detected automatically across 80+ languages, precise timestamps return word-level segments for subtitles, and speaker separation is far more reliable than Transcribe 1 Pro. Switch the model widget to transcribe-1-pro when you need the previous generation. Writes the transcript as text and the timed segments as JSON.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_fishaudio_transcribe_2_pro.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_fishaudio_transcribe_2_pro.json)

## Details

| | |
|---|---|
| Name | `api_fishaudio_transcribe_2_pro` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Fish Audio |
| Tags | API, Speech to Text |
| Type | API |
| Date | 2026-12-03 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.2 |
| Usage | 0 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadAudio` #11 | audio | fish_audio_s3_pro_narration.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `SaveText` | 2 |  |
| `FishAudioSpeechToText` | 1 |  |
| `LoadAudio` | 1 |  |
| `MarkdownNote` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Fish Audio Transcribe 2 Pro: Speech to Text

## Input Asset

- [fish_audio_s3_pro_narration.mp3](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/fish_audio_s3_pro_narration.mp3)

Load any clip in **Load Audio**. The sample is a 13 second lighthouse narration generated with Fish Audio S3 Pro, so the template runs as soon as you open it.

## Transcribe 2 Pro or 1 Pro

`model` defaults to `transcribe-2-pro`, which transcribes more accurately and separates overlapping speakers far more reliably, so it is the pick for interviews, podcasts and meeting recordings. `transcribe-1-pro` stays available for comparison.

## Language

Language is detected automatically. `language` is only a hint: leave it empty, or set an ISO 639-1 code such as `en` or `zh` to prime the model when a clip mixes languages. The detected code comes back on `language_code`.

## Timestamps

`precise_timestamps` returns word-level segments. `segments_json` is always emitted but empty while the toggle is off; turn it on and each entry carries `text`, `start` and `end`, ready to drive subtitles.

## Outputs

`text` goes to a **Save Text** node as `.txt`, `segments_json` to a second one as `.json`.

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
