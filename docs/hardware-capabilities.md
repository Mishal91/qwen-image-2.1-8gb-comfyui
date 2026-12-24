# Hardware Capabilities & Starting Configurations (8 GB to RTX 5090 Desktop)

This guide covers conservative **starting configurations** for the custom workflow in **[workflows/qwen21_t2i_8gb.json](../workflows/qwen21_t2i_8gb.json)** (GGUF or `INT8` diffusion + `Qwen3-VL 8B` `INT8` encoder + optional `RealESRGAN_x2plus` upscaler) across **8 GB to 32 GB** GPUs.

> **Important:** The figures below are **starting points to test, not guaranteed hardware maximums**. Actual limits depend on resolution, model precision, text-encoder offloading, active reference images, ComfyUI memory management, and other running GPU processes.

For installation and model download links, see [README.md](../README.md).

---

## 1. File Sizes vs. Total Memory Footprint

Model file sizes are **not** total GPU memory requirements—running a workflow also allocates memory for the text encoder, VAE, KV cache, intermediate tensors, image latents, and background GPU processes.

| Component | File / Variant | Approx. File Size | Notes |
| :--- | :--- | :--- | :--- |
| **Diffusion model** | `Q4_K_M-HQv3` GGUF | Depends on build | Exact size varies by release; lighter than `Q6_K` |
| **Diffusion model** | `Q6_K` GGUF | `~6.00 GB` | Higher-precision GGUF option |
| **Diffusion model** | `qwen_image_2.1_int8_convrot.safetensors` | `~7.26 GB` | Official Comfy-Org `INT8` weights |
| **Diffusion model** | `qwen_image_2.1_bf16.safetensors` | `~14.23 GB` | Official full `BF16` weights |
| **Text encoder** | `qwen3vl_8b_int8_convrot.safetensors` | `~9.35 GB` | Shared across `INT8`/GGUF workflows; offloads to System RAM when VRAM is tight |
| **VAE** | `qwen_image_2.1_vae_bf16.safetensors` | `~0.68 GB` | Decodes final latents; memory spikes at higher resolutions |
| **Upscaler (optional)** | `RealESRGAN_x2plus.pth` | Extra runtime peak | Doubles dimensions (`2048 × 2048` → `4096 × 4096`); depends on tile size & precision |

---

## 2. Recommended Starting Configurations by VRAM Tier

> Note the **desktop vs. laptop** distinctions—for example, RTX 5070 Laptop is `8 GB`, RTX 5070 Ti Laptop is `12 GB`, RTX 5090 Laptop is `24 GB`, and RTX 5090 desktop is `32 GB`.

| VRAM Tier | Example GPUs | Recommended Starting Model | Starting Resolution | Batch Size | Cache (`Qwen Image 2.1 Cache`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **8 GB** *(Tested Baseline)* | RTX 5050 Laptop, RTX 5070 Laptop, RTX 4060 | `INT8` with offloading or smaller GGUF (`Q4_K_M-HQv3` / `Q6_K`) | `768 × 768` (or below `1 MP`) | `1` | `auto` or `cpu` |
| **12 GB** | RTX 5070 desktop, RTX 5070 Ti Laptop, RTX 4070 desktop, RTX 3060 12GB | `INT8` or `Q6_K` GGUF | `1024 × 1024` (`1.05 MP`) | `1` | `auto` |
| **16 GB** | RTX 5060 Ti 16GB, RTX 5070 Ti desktop, RTX 5080, RTX 4080 | `INT8` *(test `BF16` carefully with offloading)* | `1024 × 1024`, then test higher | `1` initially | `auto` |
| **24 GB** | RTX 4090, RTX 3090, RTX PRO 4000 Blackwell, RTX 5090 Laptop | `INT8`; test `BF16` with offloading as needed | Test up to 2K (`2048 × 2048`) | `1` initially | `auto` |
| **32 GB** | RTX 5090 desktop (`32 GB`) | `BF16` or `INT8` | Test up to 2K (`2048 × 2048`) | `1` initially | `auto` |

---

## 3. Resolution Reference (Exact Megapixels)

Qwen-Image 2.1 supports native output up to **`2048 × 2048`** according to ComfyUI's documentation, though native support does not guarantee every GPU can comfortably render at that size:

| Resolution | Exact Megapixels | Typical Role |
| :--- | :--- | :--- |
| `768 × 768` | `0.59 MP` | Conservative 8 GB starting test |
| `1024 × 1024` | `1.05 MP` | Conservative 12–16 GB starting test |
| `1256 × 1672` | `2.10 MP` | 3:4 portrait test target |
| `1776 × 2368` | `4.20 MP` | High-res 3:4 portrait |
| `2048 × 2048` | `4.19 MP` | Native 2K square ceiling |
| `4096 × 4096` | `16.78 MP` | Output size after `2×` upscaling a `2048 × 2048` image |

---

## 4. Cache, Upscaling, Batch Size & Reference Images

* **`Qwen Image 2.1 Cache` modes:**
  * `auto` *(default)*: Uses spare VRAM first, then falls back to System RAM.
  * `gpu`: Keeps cache on GPU.
  * `cpu`: Keeps cache in System RAM (can be prefetched during computation).
  * `off`: Disables caching.
* **Upscaling (`RealESRGAN_x2plus.pth`):** Optional; use tiled upscaling when GPU memory is limited. Unloading the diffusion model before running the upscaler can reduce memory pressure.
* **Batch size:** Start at **`1`** on every tier. Higher batch sizes raise memory usage rapidly depending on resolution, precision, and offloading settings.
* **Reference images:** ComfyUI's `Text Encode Qwen Image 2.1` node supports up to **16** image slots (and the official editing templates wire up to **10**). That is a software capability—actual reference-image capacity depends on available memory and workflow configuration.

---

## 5. Image Types & Practical Quality Notes

More VRAM doesn't change Qwen-Image 2.1's core model—it gives you headroom for higher precision, higher resolutions, reference inputs, and additional nodes without out-of-memory errors.

* **Strongest use cases:** Posters/signage with legible text, infographics, native 4-channel transparent assets (`RGBA`), multi-reference composites, and localized edits.
* **Sampler settings (`CFG`):** Official ComfyUI templates default to `cfg: 1.0`, `euler`, and `simple` (negative prompts have no effect at `cfg: 1.0`). Per ComfyUI's docs, `cfg: 0.5` breaks output and `cfg: 5` degrades quality—test cautiously if increasing `CFG`.
* **2K native limit:** Generating directly well above `2048 × 2048` drops prompt adherence; render at `2K` or below and upscale afterward to reach `4K` (`4096 × 4096`).
* **Full `BF16` stack:** Official `BF16` diffusion + `BF16` text encoder + `VAE` exceed 32 GB before runtime overhead—on 32 GB GPUs, keeping the `Qwen3-VL 8B` encoder in `INT8` lets `BF16` diffusion fit much more comfortably.
* **VAE texture note:** Fine checkerboard texture in detailed renders comes from the stock decoder; switching `Load VAE` to `texture_fix_vae_for_qwen_image_2.1_bf16.safetensors` is an optional fix.
* **References:** [ComfyUI Qwen-Image 2.1 Documentation](https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1) | [Comfy-Org/Qwen-Image-2.1](https://huggingface.co/Comfy-Org/Qwen-Image-2.1) | [realrebelai GGUFs](https://huggingface.co/realrebelai/Qwen-Image-2.1_GGUFs)