# ACE Music Flash in ComfyUI: write a song, see its score, move a note

The workflow from the JanRT Studio video ([watch on YouTube](https://youtu.be/xPbPoHCXkuM)), set up as the video's live demo ended: ComfyUI's own ACE Music Flash template with our two nodes in it, and a how-to note above.

- **Songwriter (local LLM):** one idea in, the caption and lyrics out, written into the node's own boxes so you can edit them. Optional: with its switch off, it is just two text boxes. [ComfyUI-JanRT-Songwriter](https://github.com/JanRTstudio/ComfyUI-JanRT-Songwriter)
- **Score Roll:** the score ACE Music writes before it sings, as a piano roll. Play it, drag a note, change the key or tempo, then Run. After the run, **Song** plays the finished song in time with the roll. [ComfyUI-JanRT-ScoreRoll](https://github.com/JanRTstudio/ComfyUI-JanRT-ScoreRoll)

| File | What |
|---|---|
| `ace_music_songwriter_scoreroll.json` | The workflow. |
| `kitchen_soul.mp3` | The song from the video's demo (121s), made by this workflow as it opens. The workflow is saved inside: drag it onto ComfyUI to open it. |
| `ace_music_yue2_render.json` | **New (Dec 18):** the same workflow, with **YuE2** playing ACE's music codes. Less fizz on the voice. See [Cleaner voice: YuE2 render](#cleaner-voice-yue2-render). |
| `kitchen_soul_yue2.mp3` | The same song, played by YuE2: made by `ace_music_yue2_render.json` as it opens (workflow saved inside). |

**Don't want to install our nodes?** Use ComfyUI's own ACE Music Flash template: in ComfyUI, **Templates**, search "ACE Music Flash", or download [audio_ace_music_flash.json](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/audio_ace_music_flash.json) from Comfy-Org. Type your caption and lyrics into its boxes and Run; the model and the tips below are the same.

**Download:** open a file and click **Download raw file** (no GitHub account needed), or use **Code > Download ZIP** for everything. Drag the `.json` (or the `.mp3`) onto the ComfyUI canvas.

## Before you run

- **Update ComfyUI to v0.49.0 or newer** (ACE Music Flash landed in core in v0.49.0). Made on ComfyUI master of Dec 12 with frontend 1.61.17.
- **Install our two nodes.** In `ComfyUI/custom_nodes`, run:

  ```
  git clone --branch v0.2.0 https://github.com/JanRTstudio/ComfyUI-JanRT-ScoreRoll
  git clone --branch v0.2.1 https://github.com/JanRTstudio/ComfyUI-JanRT-Songwriter
  ```

  No git? On each pack's page, **Releases**, the version above, **Source code (zip)**, and unzip it into `ComfyUI/custom_nodes`. Restart ComfyUI: both nodes are under **JanRT/audio**. Neither needs extra Python packages.

  Already installed? In each node's folder, `git fetch --tags`, then `git checkout v0.2.0` (Score Roll; v0.2.0 adds Render with YuE2) or `git checkout v0.2.1` (Songwriter).
- **Get the model:**

| File | Folder | Size |
|---|---|---|
| [`ace_music_v1_flash_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash) | `models/checkpoints/` | 6.92 GB |

That is all you need to run the workflow as it opens: the words are already written, so no LLM is used.

**Only if you want the LLM to write the words** (write_with_llm on **yes**): [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) and a GGUF chat model in `models/llm/`. We used Qwen4-35B-A3B ([Unsloth's UD-IQ4_XS](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/3260a77d6f04ad2a5b227b1915b6a1d148140fad/UD-IQ4_XS), 2 parts, 32 GB; it needs about 32 GB of free system RAM next to a 16 GB card). The Songwriter's README has the steps, including where to tell it the path of `llama-server`.

## Run

It opens where the video's demo ended: the Songwriter's switch is off with its words written ("A soul song about dancing in the kitchen at midnight"), and one note is moved on the Score Roll ("best" in the first chorus, up 3). Press **Run**: with the same seeds you get the song in `kitchen_soul.mp3`.

On a 16 GB GPU (RTX 4070 Ti SUPER):

1. **Music only** (switch off): about 30-40s for this 2-minute song, under 10 GB of VRAM at its peak (a 100s song took about 25s warm).
2. **With the Songwriter** (switch on **yes**): the LLM adds about 40-60s, then unloads, so ACE Music gets the whole card.
3. **Score Roll:** press **Play** to hear the score on a piano. Drag a note up or down (you hear each step; double-click it to put it back), or use the key, tempo and minor/major buttons. Then Run. When the song is done, **Sound: Song** plays it with the roll.

## Cleaner voice: YuE2 render

ACE Music Flash makes a song in two steps: it writes the song as music codes (the words, the tune and the performance), then its sound model turns the codes into audio. That sound model puts a fizz on sung vowels, in the 8-12 kHz band. YuE2 uses the same audio codec, so YuE2's sound model can play ACE's codes instead (idea: Reddit u/alwaysbeblepping).

`ace_music_yue2_render.json` is the workflow above with that swap, done by **Render with YuE2** (in Score Roll v0.2.0). Everything before the sound is the same: Songwriter, Generate ABC, Score Roll, Generate Music.

- **Same song:** on two ACE songs, YuE2 sang 98-100% of the lyric words and kept ACE's notes (chroma match 0.98). Compare `kitchen_soul.mp3` and `kitchen_soul_yue2.mp3`: same codes, two sound models.
- **Less fizz:** energy above 10 kHz 0.19-0.20% / 0.87-0.91% for YuE2, against 0.30% / 2.8% for ACE.
- **Speed:** about 38s for this 2-minute song on a 16 GB card, under 11 GB at its peak.
- **Score Roll** works the same: after a Run, **Song** plays the YuE2 song in time with the roll.

**One more model:**

| File | Folder | Size |
|---|---|---|
| [`yue2_3b_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) | `models/checkpoints/` | 3.96 GB |

**YuE2's licence is non-commercial** ([CC-BY-NC-4.0](https://huggingface.co/Comfy-Org/YuE2)): read it before you use the model or its songs commercially. The first workflow, with ACE's own sound, stays under ACE's licence.

## Tips

- Describe the singer like a person: voice, texture, how close to the mic. There is no voice reference input in the open weights.
- Put arrangement ideas in the caption, not in the section tags. The model ignores them in the tags.
- The song follows the score, not the plan. Any edit to the score makes a whole new arrangement, not a patch on the old song.
- Set `seconds` with room to spare: ACE Music always fills it. Two verses and two choruses need about 120s.

## Licences

The workflows are free to use (MIT, like this repo), and so are our two nodes (MIT). ACE Music V1 Flash has its own licence: the [ACE Music V1 Flash Community Licence](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) (commercial use allowed under USD 500K; read it before you use the model or its songs commercially). YuE2 (only in `ace_music_yue2_render.json`) is [CC-BY-NC-4.0](https://huggingface.co/Comfy-Org/YuE2), non-commercial. Qwen4-35B-A3B is Apache-2.0; llama.cpp is MIT. The song in this folder was made with this workflow; its words were written by Qwen4-35B-A3B through our Songwriter node.
