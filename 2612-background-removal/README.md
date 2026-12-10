# Background removal in ComfyUI: 3 ways, one workflow

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/8Q5jwv_iUNQ)), set up as the video's live demo. It is three of ComfyUI's own templates side by side, one group each, with a how-to note above them. Core nodes only: no custom nodes.

| File | What |
|---|---|
| `background_removal_3ways.json` | The workflow. |
| `bgremoval_cat.png`, `bgremoval_coffee.jpg`, `bgremoval_glass.png` | The three inputs from the video. Put them in ComfyUI's `input` folder. |
| `cat_birefnet.png` | The BiRefNet cutout (blue group), the same file as in the video. |
| `glass_qwen.png` | The Qwen Image 2.1 cutout (amber group): the café is gone from inside the glass. The same file as in the video. |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` (or either result `.png`) onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI.** The workflow was made on ComfyUI v0.48.0 with frontend 1.61.13. The background-removal nodes and these templates are new.
- **Get the models.** You only need the ones for the groups you run:

| Group | File | Folder |
|---|---|---|
| Remove Background (blue) | [`birefnet.safetensors`](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors) | `models/background_removal/` |
| | optional: [`birefnet_v2_dis5k_bf16.safetensors`](https://huggingface.co/Comfy-Org/BiRefNet-v2/resolve/main/background_removal/birefnet_v2_dis5k_bf16.safetensors) (V2, [more V2 files](https://huggingface.co/Comfy-Org/BiRefNet-v2)), [`lucida.safetensors`](https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/lucida.safetensors) | `models/background_removal/` |
| WeVisOne-VL (green) | [`wevisone_vl_2b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/WeVisOne-VL/resolve/main/text_encoders/wevisone_vl_2b_int8_convrot.safetensors) | `models/text_encoders/` |
| Qwen Image 2.1 (amber) | [`qwen_image_2.1_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) | `models/diffusion_models/` |
| | [`qwen3vl_8b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | `models/text_encoders/` |
| | [`qwen_image_2.1_vae_bf16.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) | `models/vae/` |

## Run

Run one group at a time: click its Save or Preview node, then the play button on the selection toolbar. On a 16 GB GPU (RTX 4070 Ti SUPER):

1. **Remove Background (blue):** one node. Open it (Enter subgraph) to pick the model: BiRefNet, BiRefNet V2 or Lucida all load there. Under a second per photo. The cutout is saved as a PNG with transparency.
2. **WeVisOne-VL (green):** type what to cut in `query`. Name everything you want kept, joined with "and": "hand and coffee bag" keeps both, but "hand holding a coffee bag" gave the hand only. A few seconds per photo.
3. **Qwen Image 2.1 (amber):** for glass and veils. It redraws the picture without the background, see-through parts included. About 25s here at 1088 x 1440. Keep a resolution set: at a big photo's full size (3.8 MP) it took three minutes.

## Which one to use

From our tests on real photos and generated pictures:

- **Hair:** RMBG 3.0 (its own template, **Remove Background: RMBG 3.0**) gives the softest, most natural strands. WeVisOne is close behind.
- **Glass and veils:** Qwen Image 2.1. Every mask model keeps what you see through the glass: a mask can only keep or drop a pixel, and Join Image with Alpha keeps the original colors. Qwen paints new see-through pixels. Faces stay the same, but it's a new picture, not your pixels.
- **Choosing the subject yourself:** WeVisOne-VL.
- **Lots of photos, fast:** BiRefNet, or BEN3 with [our small node](https://github.com/JanRTstudio/ComfyUI-JanRT-BEN3). Under a second each.
- **BiRefNet V2** is crisper than V1, but leaves color fringes from the background on hair and spokes. Its own page says to keep V1 for applications. `V2 COD` is not a background remover: it finds hidden animals.

## Licences

The workflow is free to use (MIT, like this repo). The models have their own licences: BiRefNet and Lucida are MIT; BiRefNet V2 is MIT, and its weights also follow Meta's DINOv3 License; WeVisOne-VL is Apache-2.0. **Qwen Image 2.1 and RMBG 3.0 are non-commercial** (Qwen Research licence; CC BY-NC 4.0, with a commercial licence from Bria). The cat and the glass were made with Z-Image Turbo for the video. The coffee photo is by Lex Sirikiat on [Unsplash](https://unsplash.com/photos/QouiCn7u6kw) (Unsplash License).
