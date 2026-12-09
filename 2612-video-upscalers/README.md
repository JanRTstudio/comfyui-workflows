# Four video upscalers in ComfyUI: Kandinsky VSR 2.0, ReCaVSR, RelayVSR, SeedVR2

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/ba7CW7z8610)), set up as the video's live demo: one Load Video, four groups, one per model, all x2. A how-to note sits left of the graph.

| File | What |
|---|---|
| `video_upscalers.json` | The workflow. Kandinsky VSR and ReCaVSR need our node pack (below); RelayVSR and SeedVR2 are built into ComfyUI |
| `kandinsky_x2.mp4`, `recavsr_x2.mp4`, `relayvsr_x2.mp4`, `seedvr2_x2.mp4` | The four results from the video's demo run (960x1664). Each has the workflow saved inside: drag it onto ComfyUI |
| `anim_portrait.mp4` | The input: our own Wan 2.2 clip, 480x832, 81 frames. Put it in ComfyUI's `input` folder |

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` or any result `.mp4` onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.46.0 or newer** (made on ComfyUI 0.46.0, frontend 1.59.11). On an older ComfyUI the two ReCaVSR nodes show under "Missing Node Packs" even with our pack installed.
- **Install our node pack** for Kandinsky VSR and ReCaVSR: [ComfyUI-JanRT-Upscalers](https://github.com/JanRTstudio/ComfyUI-JanRT-Upscalers) v0.2.3. In `ComfyUI/custom_nodes`, run:

  ```
  git clone --branch v0.2.3 https://github.com/JanRTstudio/ComfyUI-JanRT-Upscalers
  pip install -r ComfyUI-JanRT-Upscalers/requirements.txt
  ```

  No git? On the pack's page, **Releases > v0.2.3 > Source code (zip)**, unzip it into `ComfyUI/custom_nodes`. The pip line is for Kandinsky VSR only; on the Windows portable build use `python_embeded\python.exe -m pip` (the pack's README has the exact line). Restart ComfyUI: the nodes are under **JanRT/upscale**.

  Already have v0.1.0 or v0.2.x? `git fetch --tags` and `git checkout v0.2.3` in its folder, then the pip line.
- **Get the models:**

| Files | Folder | Size | For |
|---|---|---|---|
| [Kandinsky VSR 2.0](https://huggingface.co/kandinskylab/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers): the whole Diffusers bundle | `models/diffusion_models/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers/` | 17.5 GB | Kandinsky |
| [`transformer_int8_convrot.safetensors`](https://huggingface.co/PedroMarinhoDev/ReCaVSR-ComfyUI) + [`prompt.safetensors`, `flashdecoder.safetensors`](https://huggingface.co/kopper/ReCaVSR) | `models/recavsr/` | 6.3 GB | ReCaVSR |
| [RelayVSR](https://huggingface.co/Comfy-Org/RelayVSR): `relayvsr_x2_lightx2v_int8_convrot`, `relayvsr_flash_vae_x2_fp32` | `models/diffusion_models/`, `models/vae/` | 5.2 GB + 128 MB | RelayVSR |
| [SeedVR2](https://huggingface.co/Comfy-Org/SeedVR2): `seedvr2_7b_int8_convrot`, `seedvr2_ema_vae_fp16` | `models/diffusion_models/`, `models/vae/` | 8.3 GB + 501 MB | SeedVR2 |

  The pack's README has the download commands and the SHA-256 of every file.
- **On Linux or Mac:** pick the three Kandinsky files again in their loaders (the paths were saved on Windows).

## Run

All four, x2, on this clip: about 10 minutes on a 16 GB GPU with 32 GB RAM, about 7 of them Kandinsky. To try one model, select the other groups and bypass them (Ctrl+B).

On a 3s clip from 270p to 1080p (x4): RelayVSR 9s, ReCaVSR 11s, SeedVR2 7B about 2.5 minutes, Kandinsky about 5.5 minutes.

## Which one to use

1. **Need it fast? RelayVSR or ReCaVSR.** Both take seconds. RelayVSR runs the big model on every 15th frame only; watch for a small jolt there.
2. **Closest to the real footage? ReCaVSR, on wavelet** (`color_fix` in its node). The default darkens dark clips.
3. **The crispest look? SeedVR2.** Some of that detail is invented.
4. **Most like the real thing, to the eye? Kandinsky, if you can wait.** Small faces, busy scenes, AI clips.

None of them can bring back what a 270p source threw away.

## Kandinsky on 16 GB

The lab's own ComfyUI node runs out of memory on a 16 GB card. Their Python library already had the fix; we ported it into the node in our pack: decode in strips and short segments, and one model on the GPU at a time. It's on by default (decode strips 4, segment frames 4, staged residency on). Details in the pack's README.

## Licences

The workflow is free to use (MIT, like this repo). Kandinsky VSR 2.0 weights are MIT; ReCaVSR (kopper/ReCaVSR) is Apache-2.0; RelayVSR and SeedVR2 are Apache-2.0. Our node pack is MIT, with the Kandinsky VSR node (Apache-2.0) and the ReCaVSR port (GPL-3.0) under their own licences. The input clip is an AI video made for the video.
