# Video background removal in ComfyUI: frame by frame, and MatAnyone 2

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/g8_SOPXHTng)), set up as the video's live demo: two groups, with a how-to note above them.

- **BiRefNet, frame by frame (top):** core Remove Background on every frame. Best for hair on a plain background. Core nodes only.
- **SAM 3.1 + MatAnyone 2 (bottom):** for dark rooms, busy walls and products. SAM 3.1 finds what you type, and MatAnyone 2 carries its mask through the clip as a soft, steady matte. Needs [our MatAnyone 2 node](https://github.com/JanRTstudio/ComfyUI-JanRT-MatAnyone2).

| File | What |
|---|---|
| `video_background_removal.json` | The workflow. |
| `wind120.mp4`, `curls120.mp4` | The two input clips from the video (5s of 1080p each). Put them in ComfyUI's `input` folder. |
| `birefnet_wind.webm` | The BiRefNet cutout of `wind120.mp4` (top group), the same file as in the video. |
| `matanyone2_curls.webm` | The MatAnyone 2 cutout of `curls120.mp4` (bottom group), the same file as in the video. |

Both cutouts are WEBM (VP9) with transparency, and both have the workflow saved inside: drag one onto ComfyUI to open it.

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` (or either `.webm`) onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.48.0 or newer.** Made on ComfyUI v0.48.0 with frontend 1.61.13.
- **Install our MatAnyone 2 node** for the bottom group: [ComfyUI-JanRT-MatAnyone2](https://github.com/JanRTstudio/ComfyUI-JanRT-MatAnyone2) v0.1.0. In `ComfyUI/custom_nodes`, run:

  ```
  git clone --branch v0.1.0 https://github.com/JanRTstudio/ComfyUI-JanRT-MatAnyone2
  ```

  No git? On the pack's page, **Releases > v0.1.0 > Source code (zip)**, unzip it into `ComfyUI/custom_nodes`. Restart ComfyUI: the nodes are under **JanRT/background removal**. The pack's README has the rest (its few pip packages, if your console asks).
- **Get the models.** You only need the ones for the group you run:

| Group | File | Folder | Size |
|---|---|---|---|
| BiRefNet (top) | [`birefnet.safetensors`](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors) | `models/background_removal/` | 444 MB |
| SAM 3.1 + MatAnyone 2 (bottom) | [`sam3.1_multiplex_fp16.safetensors`](https://huggingface.co/Comfy-Org/sam3.1/resolve/main/checkpoints/sam3.1_multiplex_fp16.safetensors) | `models/checkpoints/` | 1.7 GB |
| | [`matanyone2.pth`](https://github.com/pq-yang/MatAnyone2/releases/download/v1.0.0/matanyone2.pth) (the authors' release file; our node checks its SHA-256) | `models/matanyone2/` | 141 MB |

## Run

Run one group at a time: click its Save WEBM node, then the play button on the selection toolbar. On a 16 GB GPU (RTX 4070 Ti SUPER), for 5s of 1080p (120 frames):

1. **BiRefNet (top):** about 35s, 11 GB of VRAM. Keep Remove Background's resolution at 1024 for video: 2048 filled our 16 GB card and crawled.
2. **SAM 3.1 + MatAnyone 2 (bottom):** about 45s, 10 GB of VRAM. Type what to keep into SAM 3.1's prompt ("person", "bouquet"). On MatAnyone 2, set `mask_frame` to the frame where the subject shows the most: it runs forward and backward from there, so parts that turn into view later aren't lost. The demo keeps frame 0.

## Which one to use

From our tests on seven routes, the same 5s clips for each:

- **Hair on a plain background:** BiRefNet, frame by frame. On hair against a cloudy sky it had the fewest jumps of all seven, and it keeps the flyaways. Nothing extra to install.
- **Dark rooms and busy walls:** a video matting model. Every frame-by-frame model jumps there, because each frame is a fresh guess. **VRMBG-3.0** (BRIA) had the fewest jumps, with the cleanest curls, no mask or prompt needed. It is gated and non-commercial: we tested it for the video only, and it is not in this workflow. To try it, request access on [BRIA's page](https://huggingface.co/briaai/VRMBG-3.0).
- **Products, or choosing the subject yourself:** SAM 3.1 + MatAnyone 2 (this workflow's bottom group). The smoothest edges on a turning bouquet and a wine glass, and it keeps a rose that turns into view halfway through.
- **Glass:** Lucida (core Remove Background, `lucida.safetensors`). The only one that made an empty glass see-through.
- **Watch for:** both video models can drop very thin bits past the outline, like far lashes and flyaway strands. On a plain background, BiRefNet keeps them.

## Licences

The workflow is free to use (MIT, like this repo). The models have their own licences: BiRefNet is MIT; SAM 3.1 is under Meta's SAM License; **MatAnyone 2 (code and weights) is non-commercial** (NTU S-Lab License 1.0). Our MatAnyone 2 node's own code is MIT, but it can't change the model's terms. The clips are from Pexels (Pexels License): `wind120.mp4` from [video 5518470](https://www.pexels.com/video/5518470/) by Anna Shvets, `curls120.mp4` from [video 4733736](https://www.pexels.com/video/4733736/), each cut to 5s at 1080p.
