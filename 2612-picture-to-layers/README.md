# One picture into layers in ComfyUI: Ming 0.2 Layer + Create Layered Image

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/U0OD_4u-27U)), set up as the video's live demo: you write a rough part list, Qwen 3.5 9B turns it into Ming's layer plan, Ming-Image 0.2 Design-Layer splits the picture in one run, and Create Layered Image lets you drag the parts and download a PSD. Core ComfyUI nodes only, with a how-to note at the top right.

![The beach dancer and her four layers](layers_preview.jpg)

| File | What |
|---|---|
| `layers_from_one_picture.json` | The workflow. |
| `beach_dancer.png` | The beach dancer from the video. Put it in ComfyUI's `input` folder to try the workflow as it is. |
| `layers_preview.jpg` | What this run gives: hair, dancer, gulls, and the background with everything behind them painted in. |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.49.0 or newer.** Made on ComfyUI v0.49.0 with frontend 1.61.21. Core nodes only, nothing to install.
- **Get the models** (about 27 GB in all; ComfyUI's missing-models dialog offers the same links):

| File | Folder | Size |
|---|---|---|
| [`ming_image_0.2_design_layer_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/diffusion_models/ming_image_0.2_design_layer_int8_convrot.safetensors) | `models/diffusion_models/` | 6.2 GB |
| [`ming_image_0.2_ling_mini_2.0_layer_w4a8.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/text_encoders/ming_image_0.2_ling_mini_2.0_layer_w4a8.safetensors) | `models/text_encoders/` | 12.8 GB |
| [`ming_image_vae_bf16.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/vae/ming_image_vae_bf16.safetensors) | `models/vae/` | 0.3 GB |
| [`qwen3.5_9b_w4a8_gptq.safetensors`](https://huggingface.co/Comfy-Org/Qwen3.5/resolve/main/text_encoders/qwen3.5_9b_w4a8_gptq.safetensors) (the planner) | `models/text_encoders/` | 7.3 GB |

Use the **Design-Layer** files (`..._design_layer_...`, `..._layer_w4a8`), not the plain Ming-Image 0.2 ones: those make whole pictures, not layers.

## Run

1. **Load Image:** your picture (or `beach_dancer.png`).
2. **Your part list:** front to back, one part per line, the background last. Five to eight parts work best on people and characters. Past about twelve parts, a real photo breaks into fragments.
3. **Say where the face goes.** "her flying hair" took her face with it; "her flying hair only, without the face" and "the dancer: head with face, body and dress" gave clean parts.
4. **Run.** The planner reads the picture and writes the plan (see the *The plan* node); the layer count goes straight to Ming's latent. The whole run took about 100s on our 16 GB GPU (RTX 4070 Ti SUPER, 32 GB RAM), at 1 MP and 12 steps.
5. **Create Layered Image:** click **Open Compositor**, drag any layer, and **Download PSD** saves every layer for Photoshop, GIMP or a 2D rigging tool like Inochi2D.

If a part comes out wrong, change the seed on the KSampler. The size is set on the *Size: 1 MP* node (megapixels).

## How it works, briefly

In ComfyUI the layers are frames: frame 0 is the whole picture, every frame after it is one layer, and your picture rides along at the end as a clean reference. All of them are made in the same pass, which is why the parts fit back together. *Drop the composite frame* and *One frame per layer* turn the frames into one image per layer, front first.

## Licences

The workflow is free to use (MIT, like this repo). Ming-Image 0.2 Design-Layer and its ComfyUI files are MIT ([inclusionAI](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer), [Comfy-Org](https://huggingface.co/Comfy-Org/Ming-Image)). Qwen 3.5 is Apache 2.0 ([Comfy-Org/Qwen3.5](https://huggingface.co/Comfy-Org/Qwen3.5)).

`beach_dancer.png` was made by us with Z-Image Turbo for this video; use it freely to try the workflow.
