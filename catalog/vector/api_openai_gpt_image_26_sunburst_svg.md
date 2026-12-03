# GPT Image 2.6 Sunburst: Vector SVG

[← Vector](README.md) · [All categories](../README.md) · [All templates](../all.md) · [Open in browser](https://wasasquatch.github.io/comfyui_workflow_templates_relay/#t=api_openai_gpt_image_26_sunburst_svg)

<img src="https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_sunburst_svg-1.webp" width="360" alt="GPT Image 2.6 Sunburst: Vector SVG api_openai_gpt_image_26_sunburst_svg-1.webp">

> Returns a real SVG document instead of pixels. GPT Image 2.6 Sunburst plans a detailed reference render and then authors it as paths, so the result stays crisp at any size and opens in any vector editor. Best for flat graphics — icons, emblems and editorial illustration — where the edges have to hold up when scaled.

## Get the workflow

- **[Download JSON](https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/api_openai_gpt_image_26_sunburst_svg.json)** — save it, then drag it onto the ComfyUI canvas (or *Workflow → Open*).
- [View on GitHub](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/api_openai_gpt_image_26_sunburst_svg.json)

## Details

| | |
|---|---|
| Name | `api_openai_gpt_image_26_sunburst_svg` |
| Category | Foundation › Vector |
| Output | image |
| Models | GPT Image 2.6 |
| Tags | API, Vector |
| Type | API |
| Date | 2026-11-29 |
| Author | ComfyUI |
| Min ComfyUI version | 0.45.0 |
| Usage | 0 |
| Nodes | 3 |

## Inputs & outputs

| Direction | Node | Media | File |
|---|---|---|---|
| output | `SaveSVGNode` #2 | image | api_openai_gpt_image_26_sunburst_svg.svg |

## Nodes used

| Node | Count | Pack |
|---|---|---|
| `MarkdownNote` | 1 |  |
| `OpenAIGPTImageSVGNode` | 1 |  |
| `SaveSVGNode` | 1 |  |

## Notes embedded in the workflow

<details><summary>MarkdownNote</summary>

# GPT Image 2.6 Sunburst · vector output
The node returns one SVG per call: it plans a detailed reference render, then authors the drawing as paths.
Ask for flat graphics - icons, emblems, posters, illustration. Photographic subjects come back as heavy traces.
**quality** sets the reference render, not the path count, so more detail is not guaranteed at higher settings.
The prompt in this graph names an explicit hex palette and one fixed, bold stroke weight, because thin strokes come back as hairlines and shapes collapse into flat fills: bold shapes with one even outline reproduce far better.
The node asks the image model for a reference render and then has a language model write the SVG code, so plain shape work is reliable while lettered artwork is not, and this graph therefore asks for no text at all.
The SVG carries the prompt and the workflow in its metadata, but the canvas cannot open an .svg file, so this graph is reopened from the template JSON or the queue.

</details>
