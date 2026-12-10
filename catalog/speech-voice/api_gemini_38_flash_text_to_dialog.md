# Gemini 3.8 Flash: Text to Dialog

[← Speech & Voice](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_gemini_38_flash_text_to_dialog)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_38_flash_text_to_dialog-1.webp" width="360" alt="Gemini 3.8 Flash: Text to Dialog api_gemini_38_flash_text_to_dialog-1.webp">

> Turn a two-person script into a single dialogue track with Gemini 3.8 Flash TTS. Write one line per turn as Name: text, give each speaker their own language and voice, and add per-line direction in brackets. The turns are spoken in order and mixed into one audio file. Suits interviews, scenes and podcast dialogue.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_gemini_38_flash_text_to_dialog.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_gemini_38_flash_text_to_dialog.json)

## Details

| | |
|---|---|
| Name | `api_gemini_38_flash_text_to_dialog` |
| Category | Foundation › Speech & Voice |
| Output | audio |
| Models | Google Gemini |
| Tags | Text to Speech, Audio, API |
| Type | API |
| Date | 2026-12-05 |
| Author | ComfyUI |
| Min ComfyUI version | 0.47.3 |
| Usage | 32 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveAudioAdvanced` #2 | audio | api_gemini_38_flash_text_to_dialog.mp3 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `GeminiTextToDialog` | 1 |  |
| `MarkdownNote` | 1 |  |
| `SaveAudioAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# Google Gemini 3.8 · Text to Dialog

Two speakers, one audio track. Every line in `text` is a turn, and both voices are mixed in order.

## How to use this template

- `text` holds one line per turn, written `Name: line`. The names must match `speaker_1_name` and `speaker_2_name`.
- `Name (whispering): line` gives that one line its own delivery; `speaker_1_style` / `speaker_2_style` set the default for all of that speaker's lines.
- A line without a name continues the turn above it, so a paragraph can sit under one speaker.
- `speaker_1_language` / `speaker_2_language` pick each voice independently — two different languages in one dialog is allowed.
- The whole script is capped at 5,000 characters. `model` switches between **Flash TTS** and **Flash-Lite TTS**.
- `seed` only decides whether the node re-runs; the same seed is not the same take.
- `Save Audio (Advanced)` writes mp3 at V0 by default — change `format` to wav or flac to keep the untouched file.

## Writing the lines

- Interruptions: end one line with a dash and open the next turn with a dash.
- Put direction in the parenthesised style, not in the line: `Mara (dry, almost bored): ...`.
- Keep each turn to one breath; prosody restarts on every speaker change.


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
