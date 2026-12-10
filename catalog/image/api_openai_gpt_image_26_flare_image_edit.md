# GPT Image 2.6 Flare: Image Edit

[← Image](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_openai_gpt_image_26_flare_image_edit)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_image_edit-1.webp" width="360" alt="GPT Image 2.6 Flare: Image Edit api_openai_gpt_image_26_flare_image_edit-1.webp">

> Edit one detail of a photo and leave the rest alone: keep the face, pose, framing and lighting, then change the outfit, hair or a single object. Built on GPT Image 2.6 Flare, so drafts come back in seconds and the identity holds well enough to iterate on.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_flare_image_edit.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_openai_gpt_image_26_flare_image_edit.json)

## Details

| | |
|---|---|
| Name | `api_openai_gpt_image_26_flare_image_edit` |
| Category | Foundation › Image |
| Output | image |
| Models | GPT Image 2.6 |
| Tags | API, Image Edit |
| Type | API |
| Date | 2026-11-05 |
| Author | ComfyUI |
| Min ComfyUI version | 0.44.1 |
| Usage | 554 |
| Nodes | 5 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| input | `LoadImage` #360 | image | young_man_windblown.png |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `ImageCompare` | 1 |  |
| `LoadImage` | 1 |  |
| `MarkdownNote` | 1 |  |
| `OpenAIGPTImageNodeV2` | 1 |  |
| `SaveImageAdvanced` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

## Input Asset

- [young_man_windblown.png](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/refs/heads/main/input/young_man_windblown.png)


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
