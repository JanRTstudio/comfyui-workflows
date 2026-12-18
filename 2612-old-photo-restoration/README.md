# Old photo restoration in ComfyUI: Fibo 2.0 Dev (+ Ideogram 4.6, optional)

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/7O7Zn1R1E6A)), set up as the video's live demo: the official Fibo 2.0 Dev edit template with the enhancer off, about 2 MP and 20 steps, and a how-to note at the top left. Below it, an optional Ideogram 4.6 group, off by default.

| File | What |
|---|---|
| `old_photo_restoration.json` | The workflow. |
| `portrait_1914.png` | The 1914 portrait from the video, crack and all. Put it in ComfyUI's `input` folder to try the workflow as it is. |
| `old_photo_restored.png` | Its restore by Fibo 2.0 Dev, the same picture as in the video, pixel for pixel. The workflow is saved inside: drag it onto ComfyUI to open it. |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` (or the `.png`) onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.49.0 or newer.** Made on ComfyUI v0.49.0 with frontend 1.61.21. Core nodes only, nothing to install.
- **Get the models.** For Fibo (the main graph):

| File | Folder | Size |
|---|---|---|
| [`fibo2_dev_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Fibo-2.0/resolve/main/diffusion_models/fibo2_dev_int8_convrot.safetensors) | `models/diffusion_models/` | 8.4 GB |
| [`qwen3vl_4b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Fibo-2.0/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) | `models/text_encoders/` | 4.9 GB |
| [`flux2-vae.safetensors`](https://huggingface.co/Comfy-Org/Fibo-2.0/resolve/main/vae/flux2-vae.safetensors) | `models/vae/` | 0.3 GB |

The template's prompt enhancer also lists `qwen3vl_8b_int8_convrot.safetensors`. With the enhancer off, as here, it is never loaded, but ComfyUI may still ask for it. Get it only if you want to try the enhancer.

For the optional Ideogram 4.6 group (only if you switch it on):

| File | Folder | Size |
|---|---|---|
| [`ideogram_4.6_int8_convrot.safetensors`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) | `models/diffusion_models/` | 9.6 GB |
| [`qwen3vl_8b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | `models/text_encoders/` | 9.4 GB |
| [`qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors) | `models/loras/` | 0.8 GB |
| `flux2-vae.safetensors` (the same file as above) | `models/vae/` | |

## Run

1. **Load Image:** your old photo (or `portrait_1914.png`).
2. **Width and height** (on TextEncodeFibo2): about 2 MP in your photo's shape. Portrait 1232 x 1664, landscape 1664 x 1232, square 1440 x 1440. The node scales your photo to this size. In our tests two megapixels gave sharper eyes and a closer face than one; three spilled over a 16 GB card and were no cleaner.
3. **Run.** Fibo 2.0 Dev at 20 steps took about 90s a photo on our 16 GB GPU (RTX 4070 Ti SUPER, 32 GB RAM). Fifty steps looked the same and took four to five minutes.
4. **Dots or dust left?** Try another seed first.

Keep the prompt enhancer off (the If/Else switch at the bottom of the graph): in our tests it rewrote the scene, a sweater changed color and a field became a wall. Don't upscale the old photo first, and don't run a second pass: both kept the damage or changed the face.

For a quick look, the official Fibo 2.0 Edit **Turbo** template takes about 12s, with the same face, but it can leave cracks and dots that Dev clears.

## The prompt

Already in the workflow's User Prompt node, the same for every photo:

```
Restore and colorize this old photograph in the image as a clean, sharp color photo. Remove every scratch, white line, dust spot, crease and stain, and bring back the faded detail in the faces. Color it with natural, true-to-life colors: warm natural skin tones. Keep the people, their faces, their expressions, their poses and the framing exactly unchanged. Fix the tears and creases in the image. Fill in the missing areas.
```

## Optional: Ideogram 4.6

The group below the main graph is muted. To use it, select its nodes (drag a box around them) and press **Ctrl+M**; mute Fibo's Save Image the same way if you only want this one. It uses the same Load Image and prompt.

- **Colors:** cooler and more modern than Fibo's warm, old-film look. In our test Fibo came out warmer on all eight photos.
- **Faces:** clean and close, but it can restyle people: it gave the 1914 portrait a modern bob.
- **Speed:** about 27s a photo on the same card, magic prompt on (the template default), seed 1. It keeps your photo's own size and saves the raw result (Snapback did not help on old photos).

## Licences

The workflow is free to use (MIT, like this repo). The models have their own licences: **Fibo 2.0 is non-commercial** (CC BY-NC 4.0; commercial use needs an agreement with BRIA). Restoring your own family photos is personal use. **Ideogram 4.6** is under the [Ideogram 4.6 Non-Commercial Model Agreement](https://ideogram.ai/legal/ideogram-4-6-non-commercial-model-agreement/) (read it before using the model or its outputs commercially).

`portrait_1914.png` is a photo of Ada Stoddard from *The Arizona Republican*, 15 February 1914, public domain in the US ([Wikimedia Commons](https://commons.wikimedia.org/wiki/File:AdaStoddard.1914.jpg)).
