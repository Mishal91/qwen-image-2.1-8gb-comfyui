# Build the Qwen-Image 2.1 Workflow From Scratch (8 GB VRAM)

Follow these steps to recreate `workflows/qwen21_t2i_8gb.json` node by node on a blank ComfyUI canvas. For app and model download links, see [README.md](../README.md#2-download-required-model-files).

> **Tested:** December 2026 | **Hardware:** RTX 5050 Laptop (8 GB VRAM), 64 GB DDR5 RAM, Windows

## 1. Prerequisites & Model Placement

1. Install **ComfyUI** (Desktop or Portable) and update it so the built-in Qwen-Image 2.1 nodes are available.
2. Open **ComfyUI Manager → Custom Nodes Manager**, install **`ComfyUI-GGUF`** (provides `Unet Loader (GGUF)`), and restart ComfyUI.
3. Place the downloaded model files inside your ComfyUI `models/` folder (`ComfyUI/models/` on Portable, or `ComfyUI-Shared/models/` on ComfyUI Desktop):
   * `diffusion_models/Qwen-Image-2.1-Q4_K_M-HQv3.gguf` *(or a smaller quantization from the linked GGUF repo if memory is tight)*
   * `text_encoders/qwen3vl_8b_int8_convrot.safetensors`
   * `vae/qwen_image_2.1_vae_bf16.safetensors` *(or `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors`)*
   * `upscale_models/RealESRGAN_x2plus.pth` *(optional; bypassed by default)*
4. Press **R** or restart ComfyUI so the dropdown menus detect every file.

## 2. Add and Configure Each Node

Double-click on an empty ComfyUI canvas to search for and add each node below (arrange left to right).

### Left Column — Models & Canvas Size

1. **`Unet Loader (GGUF)`**
   * `unet_name`: `Qwen-Image-2.1-Q4_K_M-HQv3.gguf` *(or `a lighter Qwen-Image 2.1 .gguf` for tighter memory)*
2. **`Load CLIP`**
   * `clip_name`: `qwen3vl_8b_int8_convrot.safetensors`
   * `type`: `qwen_image`
3. **`Load VAE`**
   * `vae_name`: `qwen_image_2.1_vae_bf16.safetensors` *(or `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors`)*
4. **`Resolution Selector`**
   * `aspect_ratio`: `3:4 (Portrait Standard)`
   * `megapixels`: `1.00` for quick tests, `2.00` for native 2K, or `4.00` (`1776 × 2368`) for high-res finals
5. **`Empty Latent Image`**
   * `batch_size`: `1`

### Center — Prompt & Cache

6. **`Text Encode Qwen Image 2.1`**
   * `prompt`: enter your image description
   * `negative_prompt`: leave blank *(ignored while `cfg` is `1.00`)*
   * `resolution`: `1664`
7. **`Qwen Image 2.1 Cache`** *(BETA)*
   * `device`: `auto` *(switch to `cpu` if VRAM runs out)*
   * `dtype`: `default`

### Right Column — Sampling, Decoding, Upscale & Save

8. **`KSampler`**
   * `steps`: `20–25` for quick tests, `40` for final renders
   * `cfg`: `1.00`
   * `sampler_name`: `euler`
   * `scheduler`: `simple`
   * `denoise`: `1.00`
9. **`VAE Decode`**
10. **`Load Upscale Model`**
    * `model_name`: `RealESRGAN_x2plus.pth`
11. **`Upscale Image (using Model)`**
    * Select this node and press **`Ctrl + B`** to **bypass** it (turns purple). Press `Ctrl + B` again only when you want a 2× final upscale.
12. **`Save Image`**
    * `filename_prefix`: `ComfyUI`

## 3. Wire the Connections

Connect each output pin on the left to the matching input pin on the right:

* `Unet Loader (GGUF)` **`MODEL`** → `Qwen Image 2.1 Cache` **`model`**
* `Qwen Image 2.1 Cache` **`MODEL`** → `KSampler` **`model`**
* `Load CLIP` **`CLIP`** → `Text Encode Qwen Image 2.1` **`clip`**
* `Load VAE` **`VAE`** → `Text Encode Qwen Image 2.1` **`vae`** *(split a second wire from the same `VAE` pin to `VAE Decode` **`vae`**)*
* `Resolution Selector` **`width`** → `Empty Latent Image` **`width`**
* `Resolution Selector` **`height`** → `Empty Latent Image` **`height`**
* `Empty Latent Image` **`LATENT`** → `KSampler` **`latent_image`**
* `Text Encode Qwen Image 2.1` **`positive`** → `KSampler` **`positive`**
* `Text Encode Qwen Image 2.1` **`negative`** → `KSampler` **`negative`**
* `KSampler` **`LATENT`** → `VAE Decode` **`samples`**
* `VAE Decode` **`IMAGE`** → `Upscale Image (using Model)` **`image`**
* `Load Upscale Model` **`UPSCALE_MODEL`** → `Upscale Image (using Model)` **`upscale_model`**
* `Upscale Image (using Model)` **`IMAGE`** → `Save Image` **`images`**

## 4. Optional Variations

* **Reference-based image editing:** Add one or more **`Load Image`** nodes and wire their **`IMAGE`** outputs into `Text Encode Qwen Image 2.1` (`image_1`, `image_2`, `image_3`, etc.). To match `image_1`'s aspect ratio automatically, swap `KSampler` **`latent_image`** from `Empty Latent Image` over to `Text Encode Qwen Image 2.1` **`latent`**.
* **Prompt enhancer:** You can optionally add a prompt enhancer model (`qwen3.5_9b_qwen_image_2.1_pe_t2i.int8_convrot.safetensors` inside `models/text_encoders/`) later if you want automated prompt expansion.

## 5. Save & Export Your Workflow

* Press **`Ctrl + S`** to save it inside ComfyUI.
* To share it, open the ComfyUI menu and choose **Export** (standard JSON—**not** *Export (API)*, which strips the visual layout).
