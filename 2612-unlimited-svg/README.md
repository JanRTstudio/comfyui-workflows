# Unlimited-SVG in ComfyUI: a picture back into an editable SVG

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/TTBzUlknlL0)), set up as the video's live demo. It has four nodes: Load Image, Load Unlimited SVG Model, Image to SVG and Save SVG. A how-to note sits above the graph.

| File | What |
|---|---|
| `unlimited_svg_flowchart.json` | The workflow. It needs our node pack (below). |
| `unlimited_svg_flowchart.png` | The input from the video: a flowchart picture, typo included ("Recieve order"). Put it in ComfyUI's `input` folder. |
| `flowchart_result.svg` | The SVG it gives: every label is real `<text>`, the boxes are in named groups. Open it in a browser, Inkscape or a text editor. |
| `unlimited_svg_cad_scan.png` | One more input to try: the crooked CAD scan from the video. All 21 labels came back as text (temperature 0.3, seed 1). |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI.** The workflow was made on ComfyUI 0.46.0 with frontend 1.59.11.
- **Install our node pack:** [ComfyUI-JanRT-UnlimitedSVG](https://github.com/JanRTstudio/ComfyUI-JanRT-UnlimitedSVG) v0.1.0. In `ComfyUI/custom_nodes`, run:

  ```
  git clone --branch v0.1.0 https://github.com/JanRTstudio/ComfyUI-JanRT-UnlimitedSVG
  ```

  No git? On the pack's page, **Releases > v0.1.0 > Source code (zip)**, and unzip it into `ComfyUI/custom_nodes`. Restart ComfyUI. The nodes are under **JanRT/svg**.
- **Get the model:**

| File | Folder | Size |
|---|---|---|
| [`unlimited_svg.safetensors`](https://huggingface.co/jtydhr88/Unlimited-SVG-ComfyUI/blob/653891abd55c4b3b36d2738e04f8f0a4b37d919d/unlimited_svg.safetensors) | `models/text_encoders/` | 6.68 GB |

  This is Baidu's model in one file. The pack's README shows how to build it yourself from [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG), and lists the SHA-256. On first load the node checks the file, which takes about 20s.

## Run

The flowchart takes about 15s on a 16 GB GPU (RTX 4070 Ti SUPER, about 12 GB of VRAM at peak). The result is the same file as in the video, byte for byte. A busy photo takes about 2 minutes.

To fix the typo, open `flowchart_result.svg` in a text editor and replace `Recieve order` with `Receive order` everywhere: the word appears twice, once as the text and once in a `data-ocr` note.

## What to feed it

1. **Diagrams, charts, CAD drawings: temperature 0.** Labels come back as text you can edit, even from a blurry screenshot or a crooked scan. It's a clean redraw, not a measurement (about 1% off on our CAD plate), and it may respell a word (British "fulfilment" came back American).
2. **Illustrations and photos: temperature about 0.6.** Illustrations come back almost exactly. Photos come back as flat illustrations, with small losses.
3. **On a busy picture, run it twice** with a new seed, and keep the better one.
4. **Weak spots:** faces and hands drift, even close up. It guesses text it can't read. For a faithful copy of flat art, a classic tracer (vtracer) is closer and much faster.

## Licences

The workflow is free to use (MIT, like this repo). Unlimited-SVG is Baidu's model, MIT. Our node pack is MIT, a pinned copy of jtydhr88's ComfyUI-UnlimitedSVG (MIT) with our speed fix. The two input pictures were drawn for the video.
