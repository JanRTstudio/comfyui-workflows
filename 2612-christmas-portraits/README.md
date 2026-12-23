# Christmas portraits in ComfyUI: three workflows + all the prompts

The workflows from the JanRT Studio video ([watch on YouTube](https://youtu.be/u6euii08yGA)): three ways to put her in a Christmas portrait, one workflow each. Core ComfyUI nodes only, with a how-to note on each canvas.

| Way | Workflow | Model | You give it |
|---|---|---|---|
| A scene in words | `scene_in_words.json` | Ideogram 4.6 | Three photos of her + the scene as text |
| The fitting room (the video's live demo) | `fitting_room.json` | FLUX 3 Klein | Three photos of her + a photo of a dress + the scene as text |
| A photo you love | `photo_you_love.json` | Qwen-Image 2.1 | One photo of her + the photo you love |

<img src="scene_in_words.png" height="380" alt="A scene in words: the woman in a night-train dining car"> <img src="fitting_room.png" height="380" alt="The fitting room: the same woman in the red velvet dress in a snowy birch forest"> <img src="photo_you_love.png" height="380" alt="A photo you love: the same woman in a green velvet gown on a gold chair">

| File | What |
|---|---|
| `scene_in_words.png`, `fitting_room.png`, `photo_you_love.png` | The results, each with its workflow saved inside. |
| `PROMPTS.md` | Every prompt behind the pictures in the video, for all three ways. |
| `her_front.png`, `her_three_quarter.png`, `her_full_body.png` | The woman from the demo (AI-generated). |
| `dress_red_velvet.png`, `dress_tartan.png` | The two dress photos for the fitting room (AI-generated). |
| `favorite_photo.png` | The photo you love (AI-generated). |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.49.0 or newer.** Made on ComfyUI v0.49.0 with frontend 1.59.11. Core nodes only, nothing to install.
- **Get the models** for the way you want. Ideogram 4.6 and FLUX 3 Klein are gated: sign in to Hugging Face and accept the license on the [Ideogram](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) or [Klein](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) page first.

**A scene in words** (about 20 GB)

| File | Folder | Size |
|---|---|---|
| [`ideogram_4.6_int8_convrot.safetensors`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/diffusion_models/ideogram_4.6_int8_convrot.safetensors) | `models/diffusion_models/` | 9.6 GB |
| [`qwen3vl_8b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | `models/text_encoders/` | 9.4 GB |
| [`qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors`](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy/resolve/main/loras/qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors) | `models/loras/` | 0.8 GB |
| [`flux2-vae.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Dev/resolve/main/split_files/vae/flux2-vae.safetensors) | `models/vae/` | 0.3 GB |

**The fitting room** (about 11 GB)

| File | Folder | Size |
|---|---|---|
| [`flux3-image-klein-int8-convrot.safetensors`](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/diffusion_models/flux3-image-klein-int8-convrot.safetensors) | `models/diffusion_models/` | 5.8 GB |
| [`qwen3vl_4b_int8_convrot.safetensors`](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/resolve/main/text_encoders/qwen3vl_4b_int8_convrot.safetensors) | `models/text_encoders/` | 4.9 GB |
| [`flux2-vae.safetensors`](https://huggingface.co/Comfy-Org/Flux-2-Dev/resolve/main/split_files/vae/flux2-vae.safetensors) | `models/vae/` | 0.3 GB |

**A photo you love** (about 17 GB; the text encoder is the same file as in the first way)

| File | Folder | Size |
|---|---|---|
| [`qwen_image_2.1_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors) | `models/diffusion_models/` | 7.3 GB |
| [`qwen3vl_8b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | `models/text_encoders/` | 9.4 GB |
| [`qwen_image_2.1_vae_bf16.safetensors`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors) | `models/vae/` | 0.7 GB |

- To try them as they are, put the six input pictures (`her_*.png`, `dress_*.png`, `favorite_photo.png`) in ComfyUI's `input` folder.

## A scene in words

1. **Images 1-3: her.** Front, three-quarter and full body. Window light, plain shirt, plain wall. Image 1 also sets the shape of the result, so use a portrait photo.
2. **Prompt box 1 is the scene.** Rewrite this one: what she wears, what she holds, where the light comes from. Five more scenes are in `PROMPTS.md`.
3. **Prompt box 2** keeps her face. It works as it is.
4. **Run.** About 45s on our 16 GB GPU (RTX 4070 Ti SUPER, 32 GB RAM), loading included.

Stay waist up with one prop, and ask for closed lips. This workflow also shrinks big phone photos first, so its picture differs a little from the night train in the video.

## The fitting room

1. **Images 1-3: her.** Front, three-quarter and full body. Window light, plain shirt, plain wall.
2. **Image 4: the dress.** A shop photo is fine, with or without a model in it.
3. **Prompt boxes 1 and 2** say who she is and what to take from the dress photo. They work as they are.
4. **Prompt box 3 is the scene.** Rewrite this one: where she is, what she does, where the light comes from.
5. **Run.** About 85s on our 16 GB GPU (RTX 4070 Ti SUPER, 32 GB RAM). Seed 1 gives the picture above.

For the second look in the video, put `dress_tartan.png` in image 4 and paste the candle scene from `PROMPTS.md` into box 3.

If her own shirt shows under the dress, keep this line in box 2: "Her own clothes from image 1, image 2 and image 3 are gone". Without it, the white T-shirt stayed on in our tests.

## A photo you love

1. **Image 1: the photo you love.** Its pose, gown and light stay.
2. **Image 2: her, front.**
3. **The prompt** works as it is. It asks for her skin too (neck, shoulders, arms, hands). Without that line, her own T-shirt came along. Keep the `<image1>` and `<image2>` tags.
4. **Run.** About 140s on our 16 GB GPU, loading included. Seed 1 gives the picture above.

It blends easiest when the skin tone in the photo is already close to hers.

## Licenses

The workflows and the prompts are free to use (MIT, like this repo). The models have their own licenses, so read them before any paid work:

- **FLUX 3 Klein:** [FLUX Kommunity License](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/blob/main/LICENSE.md).
- **Ideogram 4.6:** [Ideogram 4.6 Non-Commercial Model Agreement](https://ideogram.ai/legal/ideogram-4-6-non-commercial-model-agreement/). Its model page allows commercial use under US$1M a year in revenue.
- **Qwen-Image 2.1:** [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), **non-commercial only**.

The women, the dress photos and the favorite photo were generated by us for this video (Juggernaut MOSS and Ideogram 4.6). Making a portrait of somebody you know? Use photos they're happy to share, and tell them it's AI.
