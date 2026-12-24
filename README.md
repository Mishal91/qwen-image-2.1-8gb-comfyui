# Qwen-Image 2.1 ComfyUI Workflow (8 GB VRAM)

Unofficial, beginner-friendly **Qwen-Image 2.1** ComfyUI workflow tested on Windows with an **RTX 5050 Laptop (8 GB VRAM)** and **64 GB DDR5 RAM** using quantized GGUF weights.

> **Tested:** December 2026 | **Hardware:** RTX 5050 Laptop (8 GB VRAM), 64 GB DDR5 RAM, Windows

![Qwen-Image 2.1 ComfyUI Workflow](assets/workflow_preview.png)

## 1. Download & Install Required Apps

1. **ComfyUI:** Download and install **ComfyUI Desktop** from [comfy.org/download](https://comfy.org/download/) (or grab the Portable/Git build from [github.com/Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)).
2. **`ComfyUI-GGUF` Custom Node (Required):** Open **ComfyUI Manager → Custom Nodes Manager**, search for **`ComfyUI-GGUF`** ([github.com/city96/ComfyUI-GGUF](https://github.com/city96/ComfyUI-GGUF)), install it, and restart ComfyUI.
3. **System RAM:** 64 GB RAM was used in testing for smooth offloading; if you have 16–32 GB RAM, choose a smaller quantization such as `Q4_K_M` below.

## 2. Download Required Model Files

No model weights are stored in this repository. Download the files below from their upstream sources and place them in your ComfyUI `models/` directory (`ComfyUI/models/` on Portable, or `ComfyUI-Shared/models/` on ComfyUI Desktop):

| Role | File Name | Download | Target Folder |
| :--- | :--- | :--- | :--- |
| **Diffusion Model (GGUF, Required)** | `Qwen-Image-2.1-Q4_K_M-HQv3.gguf` *(or another standard Qwen-Image 2.1 quant)* | [Browse `realrebelai` GGUFs](https://huggingface.co/realrebelai/Qwen-Image-2.1_GGUFs) | `models/diffusion_models/` |
| **Text & Vision Encoder (Required)** | `qwen3vl_8b_int8_convrot.safetensors` (9.35 GB) | [Download from `Comfy-Org`](https://huggingface.co/Comfy-Org/Qwen3-VL/blob/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors) | `models/text_encoders/` |
| **VAE (Official Qwen 2.1)** | `qwen_image_2.1_vae_bf16.safetensors` (676 MB) | [Download from `Comfy-Org`](https://huggingface.co/Comfy-Org/Qwen-Image-2.1/blob/main/vae/qwen_image_2.1_vae_bf16.safetensors) | `models/vae/` |
| **Upscaler (Optional — bypassed by default)** | `RealESRGAN_x2plus.pth` (67.1 MB) | [Download on Hugging Face](https://huggingface.co/nateraw/real-esrgan/blob/main/RealESRGAN_x2plus.pth) | `models/upscale_models/` |

```text
models/
├── diffusion_models/
│   └── Qwen-Image-2.1-Q4_K_M-HQv3.gguf
├── text_encoders/
│   └── qwen3vl_8b_int8_convrot.safetensors
├── vae/
│   └── qwen_image_2.1_vae_bf16.safetensors  # Or texture_fix_vae_for_qwen_image_2.1_bf16.safetensors
└── upscale_models/
    └── RealESRGAN_x2plus.pth
```

*Restart or press **R** in ComfyUI after moving the files so the dropdown menus detect them.*

## 3. Step-by-Step Quickstart

1. Open **`workflows/qwen21_t2i_8gb.json`** on GitHub and click **Download raw file**.
2. Drag and drop `qwen21_t2i_8gb.json` straight onto your ComfyUI canvas.
3. Verify the three loader nodes match your local filenames (pick from the dropdown if a different filename was saved in the exported graph):
   * **Unet Loader (GGUF):** Your downloaded standard Qwen-Image 2.1 `.gguf` (e.g., `Qwen-Image-2.1-Q4_K_M-HQv3.gguf`)
   * **Load CLIP:** `qwen3vl_8b_int8_convrot.safetensors` with `type` set to `qwen_image`
   * **Load VAE:** `qwen_image_2.1_vae_bf16.safetensors` *(or `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors` if installed)*
4. Enter your prompt inside **`Text Encode Qwen Image 2.1`**. Leave `negative_prompt` blank while `cfg` is set to `1.00`.
5. Set your canvas size in **`Resolution Selector`** and steps in **`KSampler`**, then click **Run**.

### Recommended 8 GB VRAM Settings

| Pass | Megapixels | Example Size (`3:4`) | Steps | CFG / Sampler / Scheduler |
| :--- | :--- | :--- | :--- | :--- |
| **Quick test** | `1.00` | `896 × 1184` | `20–25` | `1.00` / `euler` / `simple` |
| **Native 2K** | `2.00` | `1256 × 1672` | `40` | `1.00` / `euler` / `simple` |
| **High-res final** | `4.00` | `1776 × 2368` | `40` | `1.00` / `euler` / `simple` |

## 4. Build the Workflow From Scratch

Prefer wiring every node yourself? See **[docs/build-from-scratch.md](docs/build-from-scratch.md)**.

## 5. Quick Troubleshooting

* **Red "Missing Node" boxes:** Install **`ComfyUI-GGUF`** via ComfyUI Manager, update ComfyUI, and restart.
* **Red or missing model dropdown:** Pick the exact `.gguf` or `.safetensors` filename you saved locally inside `Unet Loader (GGUF)` or `Load VAE`.
* **Red "Image failed to load" on `Load Image` nodes:** Disconnect or delete leftover `Load Image` nodes for pure text-to-image, or select valid input photos for editing.
* **Negative prompt does nothing:** At **`cfg: 1.00`**, CFG cancels out the negative branch—expected for this low-CFG setup.
* **Out-of-memory or very slow steps:** Drop `megapixels` to `1.00` and `steps` to `20–25`, use a lighter quant (such as `Q4_K_M`), set **`Qwen Image 2.1 Cache`** `device` to `cpu` (or bypass it), and keep **`Upscale Image (using Model)`** bypassed (purple) during testing.

## Files in This Repo

* [docs/hardware-capabilities.md](docs/hardware-capabilities.md) — VRAM scaling & image quality guide (8 GB to RTX 5090 32 GB)

* `workflows/qwen21_t2i_8gb.json` — Main 8 GB VRAM ComfyUI workflow
* `docs/build-from-scratch.md` — Node-by-node wiring guide
* `assets/workflow_preview.png` — Full node graph preview
* `LICENSE` — MIT License for this repository's workflow JSON and documentation

## Disclaimer

* **Unofficial project:** Independent community guide, **not** affiliated with, endorsed by, or sponsored by Alibaba Group, the Qwen team, or Comfy Org.
* **No bundled weights:** No model weights or binaries are hosted here. External links are provided as-is for convenience.
* **Upstream model terms:** **Qwen-Image 2.1** weights are released under the [Qwen Research License Agreement](https://github.com/QwenLM/Qwen-Image-2.1/blob/main/LICENSE) (research and evaluation purposes only by default; see the license for commercial inquiry terms). You are responsible for reviewing upstream licenses and complying with applicable laws.

## License & Attribution

* **This repository (`workflows/` JSON & documentation):** [MIT License](LICENSE) (`Copyright (c) 2026 Mishal Jezahir`).
* **ComfyUI template attribution:** Base workflow structure adapted from ComfyUI's built-in Qwen-Image 2.1 template (`Comfy-Org/workflow_templates`), licensed under the **MIT License** (`Copyright (c) 2023-present Comfy Org`).
* **Third-party components:** ComfyUI, `ComfyUI-GGUF`, `RealESRGAN_x2plus.pth`, `Qwen3-VL`, `Qwen-Image 2.1`, and community GGUF quantizations remain governed by their respective upstream licenses.