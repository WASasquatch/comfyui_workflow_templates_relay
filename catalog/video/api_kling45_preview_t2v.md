# Kling 4.5 Preview: Text to Video

[← Video](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_kling45_preview_t2v)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling45_preview_t2v-1.webp" width="360" alt="Kling 4.5 Preview: Text to Video api_kling45_preview_t2v-1.webp">

> Generate a multi-shot video from a text prompt with Kling 4.5 Preview Text to Video. One prompt drives the shots, camera moves, action and native audio over clips from 3 to 45 seconds, with aspect ratios from 16:9 and 9:16 to 21:9 and 3:4. Run at 480p as a draft, then render the same video at 1080p with Draft to Final.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_kling45_preview_t2v.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_kling45_preview_t2v.json)

## Details

| | |
|---|---|
| Name | `api_kling45_preview_t2v` |
| Category | Foundation › Video |
| Output | video |
| Models | Kling 4.5 Preview |
| Tags | API, Text to Video |
| Type | API |
| Date | 2026-12-14 |
| Author | ComfyUI |
| Min ComfyUI version | 0.49.0 |
| Usage | 207 |
| Nodes | 8 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveVideo` #3 | video | api_kling45_preview_t2v.mp4 |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 3 |  |
| `SaveVideo` | 2 |  |
| `Kling45DraftToFinalNode` | 1 |  |
| `Kling45TextToVideoNode` | 1 |  |
| `SaveText` | 1 |  |

## Notes embedded in the workflow

<details><summary>Note: Prompt tips</summary>

## About this prompt

The default prompt runs a 12-second, five-shot silent story: a streetlamp at night, a man setting up a very tall ladder, climbing into the sky, touching a dark unlit moon, and the whole night city lighting up with moonlight. Edit it to swap the story; keep the shot timings if you want the same pacing.

A 480p result is a draft: Kling 4.5 Draft to Final renders the same video at 1080p.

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

<details><summary>Note: draft_id</summary>

`draft_id` is only available when `resolution` is set to `480p`.

Test at 480p, then refine it to 1080p for the final output.

</details>

<details><summary>Guide: How to use draft to final</summary>

1. Copy the `draft_id` from the `Save Text` node
1. Select the `Draft to Final` node and press `Ctrl-B` to enable it
1. Paste the `draft_id` you copied into the `Kling 4.5 Draft to Final` node
1. Use the [Partial Execution](https://docs.comfy.org/interface/features/partial-execution) feature to run only the `Kling 4.5 Draft to Final` node

</details>
