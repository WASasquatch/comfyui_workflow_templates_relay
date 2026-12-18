# Gemini 3.8 Flash: Text to Speech

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_gemini_38_flash_text_to_speech)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_38_flash_text_to_speech-1.webp" width="360" alt="Gemini 3.8 Flash: Text to Speech api_gemini_38_flash_text_to_speech-1.webp">

> Speak any script with Gemini 3.8 Flash TTS, Google's high-fidelity text-to-speech model. Voices are grouped by native language and accent, delivery goes in a style field, and inline tags such as <laugh> or <short pause> are performed instead of read aloud. One audio file is output. Suits narration, audiobooks and character voiceover.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_38_flash_text_to_speech.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_gemini_38_flash_text_to_speech.json)

## Details

| | |
|---|---|
| Name | `api_gemini_38_flash_text_to_speech` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Google Gemini |
| Tags | Text to Speech, Audio, API |
| Type | API |
| Date | 2026-12-05 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.3 |
| Usage | 403 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveAudioAdvanced` #2 | audio | api_gemini_38_flash_text_to_speech.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiTextToSpeech` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Google Gemini 3.8 · Text to Speech

Type a script, choose a voice by language and accent, and run. The finished audio is written to `output/audio/`.

## How to use this template

- `text` is spoken word for word, up to 5,000 characters. Inline tags such as `<laugh>`, `<sigh>` and `<short pause>` are performed as sound; everything else in the box is read aloud.
- `style` is the delivery channel: `warm and calm`, `whispering`, `unhurried documentary narration`. Put direction here — inside `text` it becomes part of the sentence.
- `language` groups the voices by native accent and `voice` picks one. Any voice can read other languages, so an English (US) voice speaking Chinese is fine; it keeps the accent.
- `model` switches between **Flash TTS** (higher fidelity) and **Flash-Lite TTS** (faster and cheaper). Flash-Lite can drop the end of long Chinese or Japanese text and misreads long lists of numbers.
- `seed` only decides whether the node re-runs; the same seed is not the same take.
- `Save Audio (Advanced)` writes mp3 at V0 by default — change `format` to wav or flac to keep the untouched file.

## Prompting tips

- Write the script the way an actor would speak it: short sentences, punctuation for pauses, a dash to cut a line short.
- Keep one idea per paragraph; prosody resets naturally at blank lines.
- Spell out numbers and abbreviations that must be read a specific way.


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
