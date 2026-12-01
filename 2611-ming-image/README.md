# Ming-Image 0.2 Design in ComfyUI: what reads your prompt

Workflows from the JanRT Studio video ([watch on YouTube](https://youtu.be/XQkTcksnm1s)). Both are the official ComfyUI template, set the way the video's live demo leaves it, with a how-to note on the canvas.

| File | What |
|---|---|
| `ming_menu.json` | A short prompt with the prompt enhancer on (mtp off): the Nonna Rosa menu card from the video. Text encoder w4a8, 4 MP, seed 43 |
| `ming_sticker.json` | A transparent PNG: the prompt starts with `RGBA, 4-channel, transparent background.`, enhancer off. The sticker from the video |
| `ming_menu.png`, `ming_sticker.png` | The result of each, straight from our run; the workflow is saved inside the image. The sticker has a real transparent background |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` or the `.png` onto the ComfyUI canvas.

The sticker comes out the same every time. The menu may not: the enhancer writes the menu's text and doesn't write the same text every run, so your dishes and prices can differ from ours.

## Before you run

- **Update ComfyUI** (made on ComfyUI 0.46.0, frontend 1.59.11). Built in: no custom nodes.
- **Get the models** ([Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image), [Comfy-Org/Qwen3.8-27B](https://huggingface.co/Comfy-Org/Qwen3.8-27B)):

| File | Folder | Size | For |
|---|---|---|---|
| [`ming_image_0.2_design_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/diffusion_models/ming_image_0.2_design_int8_convrot.safetensors) | `models/diffusion_models/` | 6.2 GB | the image model |
| [`ming_image_0.2_ling_mini_2.0_w4a8.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/text_encoders/ming_image_0.2_ling_mini_2.0_w4a8.safetensors) | `models/text_encoders/` | 12.8 GB | the text encoder (the template ships the 19.5 GB int8 one; see tips) |
| [`ming_image_vae_bf16.safetensors`](https://huggingface.co/Comfy-Org/Ming-Image/resolve/main/vae/ming_image_vae_bf16.safetensors) | `models/vae/` | 0.25 GB | the VAE |
| [`qwen3.8_27b_w4a8.safetensors`](https://huggingface.co/Comfy-Org/Qwen3.8-27B/resolve/main/text_encoders/qwen3.8_27b_w4a8.safetensors) | `models/text_encoders/` | 17.3 GB | the prompt enhancer. Needed even with the enhancer off: the template checks for it |

- Tested on a 16 GB GPU with 32 GB RAM, at 4 MP: about 25 s a picture with the enhancer off, about 3 min with it on.

## Tips from the video

1. **Short prompt? Turn the enhancer on, with mtp off.** Ming prints only the text it's given; anything you didn't write, it makes up as gibberish. The enhancer writes the missing copy. On mtp auto it wrote gibberish itself and took almost 8 minutes on our card.
2. **Every word already in quotes? Leave the enhancer off** and save a couple of minutes.
3. **Use the w4a8 text encoder.** Same small text as the template's int8, almost 7 GB smaller.
4. **Set the Resolution Selector to 4 MP.** The template ships 1 MP, where small text breaks.
5. **Transparent PNG:** start the prompt with `RGBA, 4-channel, transparent background.`
6. **Use the 0.2 text encoder with the 0.2 model.** The 0.1 one runs and spells, but lost a column of the layout on both seeds we tried.
7. **One honest limit:** tiny body text still slips a letter now and then.

## Licences

The workflows are free to use (MIT, like this repo). Ming-Image 0.2 Design is MIT ([model card](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)); Qwen3.8-27B is Apache 2.0.
