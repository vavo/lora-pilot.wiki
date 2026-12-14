Use **Ctrl+F** or **⌘F** to find a checkpoint. The tables cover **62 training model groups on main**. For the release, use the [v2.6 inventory](https://github.com/vavo/lora-pilot/blob/v2.6/docs/reference/supported-models.md#read-the-compatibility-tables).

[Images](#images-and-editing) · [Video](#video) · [Audio](#audio) · [Advanced](#advanced-configuration) · [Choosing a trainer](https://github.com/vavo/lora-pilot/wiki/Choosing-a-Trainer)

## Guided training and generation

| Guided base | Required components to check | Guided training | Native Generate on main |
| --- | --- | --- | --- |
| SDXL | Configured SDXL checkpoint and VAE setting | v2.6 and main | Yes |
| FLUX.1 dev | Diffusion weights, autoencoder, CLIP-L, full FP16 T5 | v2.6 and main | Yes |
| SD 1.5 | SD 1.5 checkpoint with encoder and VAE, or a matching external VAE when needed | v2.6 and main | Yes |
| SD 3.5 Medium / Large | Full checkpoint, CLIP-L, CLIP-G and FP16 T5 | v2.6 and main | Use a matching graph |
| Anima Base v1.0 | Base weights, Qwen3-0.6B encoder and Qwen-Image VAE | main | Use a matching graph |
| Lumina-Image 2.0 | BF16 weights, Gemma 2 encoder and tokenizer access, FLUX autoencoder | main | Use a matching graph |
| HunyuanImage 2.1 | Image weights, Qwen2.5-VL, byT5 and image VAE | main | Use a matching graph |

ControlPilot's guided **checkpoint tests** are separate from the **Generate** page. For other families, verify the inference graph, nodes and weights separately. The bundled video workflow reviews cover **LTX-2.5** and **MiniMax H3**. [Review required model files](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/model-management.md#choose-a-family-and-review-its-requirements)

## Read the trainer tables

**UI** means a preset. **Config** means a documented configuration or script. **—** means support was unconfirmed in the trainer audit. Named variants limit that cell to those versions. The inventory records trainer capabilities. GPU fit and completed runs depend on your hardware and settings.

[Trainer versions and sources](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/reference/supported-models.md#source-versions-and-compatibility-notes) · [Guided weights](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/trainpilot.md#choose-the-model-you-want-to-teach) · [Catalog components](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/reference/supported-models.md#new-catalog-components-and-loading)

## Images and editing

| Model and variants | AI Toolkit | Kohya SS | Diffusion Pipe | Setup and limits |
| --- | --- | --- | --- | --- |
| Anima Base v1.0 | UI | Config | Config | Use the trainer’s expected Diffusers or ComfyUI checkpoint format. |
| Boogu-Image 0.1 Base / Edit | UI | — | — | Separate base and editing architecture options. |
| Chroma1 Base | UI | — | Config | Use the base checkpoint for Chroma LoRA training. |
| Cosmos-Predict2 2B / 14B | — | — | Config | Text-to-image training only. This does not establish Predict2.5 or Video2World support. |
| ERNIE-Image | UI | — | Config | Dedicated image-training implementation. |
| Fibo 2.0 Dev | UI | — | — | Generation/editing with Qwen3-VL-4B and FLUX.2 VAE. Match the model’s null-caption guidance. |
| Flex.1 alpha | UI | — | Config | Diffusion Pipe uses its Flux path with guidance embedding bypassed. |
| Flex.2 preview | UI | — | — | Separate AI Toolkit extension and preview checkpoint. |
| FLUX.1 dev / schnell | UI / Config | Config | dev | dev is in the AI Toolkit UI. Schnell uses its LoRA configuration and training adapter. Diffusion Pipe documents dev. |
| FLUX.1 Kontext dev | UI | — | Config | Image editing uses paired reference and target images. |
| FLUX.2 dev | UI | — | Config | Image and edit training. Use the matching Mistral text encoder. |
| FLUX.2 Klein base 4B / base 9B | UI | — | Config | Train the base checkpoints, not the step-distilled Klein variants. Each size needs its own text encoder. |
| FLUX.3 Image Klein Base | UI | — | — | Base checkpoint only. Distilled FLUX.3 is not a training substitute. The catalog’s published DiT filenames require an explicit local model path in AI Toolkit. |
| HiDream E1-1 | UI | — | — | Image editing model. |
| HiDream I1 Full | UI | — | Config | Full checkpoint only in this inventory. Diffusion Pipe explicitly warns against Dev and Fast. |
| HiDream O1 Image | UI | — | — | Separate O1 image architecture. |
| HunyuanImage 2.1 | — | Config | Config | Image model. Separate from HunyuanVideo. |
| Ideogram 4 | UI | — | Config | Open checkpoint path with trainer-specific component loading. |
| Iris-3B | UI | — | — | Pixel-space base model with Qwen3-VL-4B. No VAE. Keep config.yaml alongside the checkpoint. |
| Krea 2 Raw / Turbo | UI | — | Raw | AI Toolkit offers image and edit modes for both. Turbo uses a training adapter. Diffusion Pipe documents Raw. |
| Lumina-Image 2.0 | UI | Config | Config | Dedicated Lumina training path in all three stacks. |
| Mage-Flow Base / Edit-Base | UI | — | — | Separate generation and editing models. |
| Ming-Image 0.1 Design | UI | — | — | Ling Mini 2.0 encoder, RGBA VAE and a training adapter. The pinned UI exposes generation. Editing needs configuration. |
| MiniMax H3 Image | UI | — | — | Six-step image model. Shares H3’s text encoder but uses a dedicated image VAE and training adapter. |
| MOSS-Image Base / SFT | UI | — | — | Qwen3.5-9B and small FLUX.2 VAE. Edit training is experimental. Inference with edit LoRAs needs the separate ComfyUI-MOSS-Image-Ostris-Edit extension. |
| Nucleus-Image | UI | — | — | Dedicated image-training implementation. |
| OmniGen2 | UI | — | Config | AI Toolkit supports reference-image training. Diffusion Pipe documents text-to-image only. |
| Pruna P-H3-Image | UI | — | — | Image generation/editing with its own text encoder, image VAE and training adapter. Not the H3 video stack. |
| PRX Pixel T2I | UI | — | — | Photoroom’s pixel-space text-to-image model. |
| Qwen-Image / Qwen-Image-2512 | UI | — | Original base | Both versions appear in AI Toolkit. Diffusion Pipe documents the original Qwen-Image. |
| Qwen-Image 2.1 / Turbo | UI | — | — | Generation and editing share the architecture. Turbo uses its training adapter and fixed eight-step sampling. Uses a dedicated Qwen3-VL-8B encoder and RGBA VAE. |
| Qwen-Image-Edit / Edit-2509 / Edit-2511 | UI | — | Original Edit | AI Toolkit includes all three edit versions. 2509 and 2511 use the Edit Plus architecture. |
| SDXL 1.0 | UI | Config | Config | SDXL base and compatible derivatives. Inpainting training is also documented in Kohya’s bundled sd-scripts. |
| Stable Diffusion 1.4 / 1.5 | UI / Config | Config | — | AI Toolkit exposes 1.5 in its UI. Older 1.x checkpoints use the SD1 configuration path. |
| Stable Diffusion 2.0 / 2.1 | Config | Config | — | Legacy SD2 path. Match checkpoint resolution and prediction settings. |
| Stable Diffusion 3 / 3.5 Medium / 3.5 Large | Config | Config | Config | AI Toolkit’s SD3.5 Large LoRA example is marked experimental. Kohya and Diffusion Pipe document SD3/3.5 training. |
| Z-Image / Z-Image-Turbo / De-Turbo | UI | — | Base / Turbo | Turbo needs the trainer-specific training-adapter setup. De-Turbo is an AI Toolkit option. |
| Z-Image L2P | UI | — | — | Uses the L2P merge checkpoint and a separate architecture option. |
| Zeta-Chroma | UI | — | — | Pixel-space base checkpoint with its own architecture. |

## Video

| Model and variants | AI Toolkit | Kohya SS | Diffusion Pipe | Setup and limits |
| --- | --- | --- | --- | --- |
| Cosmos 1.0 Diffusion Text2World 7B / 14B | — | — | Extra setup | Experimental support requires a separate TransformerEngine installation. |
| FastH3 8-Step V2 | UI | — | — | Eight-step text-to-video/audio only. No first-frame or reference conditioning. Requires its matching training adapter. |
| FastH3 Omni | UI | — | — | Eight-step reference-to-video/audio. Uses its own distilled checkpoint and training adapter, with shared H3 encoders/VAEs. |
| FastH3 Preview v0.2 | Config | — | — | FastVideo’s distilled MiniMax H3 variant. Requires converted weights and the minimax_h3_vsa architecture. |
| HunyuanVideo | — | — | Config | Original text-to-video model. Use the dedicated 1.5 path for that newer family. |
| HunyuanVideo 1.5 | — | — | Config | Text-to-image/video training. I2V training is not documented by this pinned trainer. |
| LTX-2 / LTX-2.3 / LTX-2.5 | UI | — | 2.3 only | AI Toolkit has all three architecture options. Diffusion Pipe’s LTX-2.3 path trains images/video without audio. |
| LTX-Video 0.9.x · latest 0.9.8 | — | — | Config | Legacy LTX-Video family, separate from LTX-2. Newer checkpoints use single_file_path. Only text-to-image/video training is documented. |
| MiniMax H3 | UI | — | Config | Text-to-video/audio training. Follow the trainer’s quantization and distillation guidance. |
| MiniMax H3 Ref2VA | UI | — | — | Dedicated reference-to-video/audio training path. |
| Wan 2.1 I2V 14B · 480p / 720p | UI | — | Config | Use the I2V checkpoint and first-frame conditioning. |
| Wan 2.1 T2V 1.3B / 14B | UI | — | Config | Text-to-video LoRA training. |
| Wan 2.2 T2V / I2V A14B | UI | — | Config | Mixture-of-experts models. Configure high- and low-noise expert training as the trainer requires. |
| Wan 2.2 TI2V 5B | UI | — | Config | Diffusion Pipe documents text-to-image/video training only for this checkpoint. |

## Audio

| Model and variants | AI Toolkit | Kohya SS | Diffusion Pipe | Setup and limits |
| --- | --- | --- | --- | --- |
| ACE-Step 1.5 Base | UI | — | — | Audio LoRA training. Requires an audio dataset and the matching base checkpoint. |
| ACE-Step 1.5 XL Base | UI | — | — | Separate XL audio architecture and checkpoint. |
| YuE2 3B | UI | — | — | Comfy repack with embedded text tokenizer/VAE. Audio datasets use a community semantic tokenizer and MERT. SheetSage adds score conditioning. Use audio training data. |

## Advanced configuration

| Model and variants | AI Toolkit | Kohya SS | Diffusion Pipe | Setup and limits |
| --- | --- | --- | --- | --- |
| AuraFlow 0.3 | Config | — | Config | Dedicated AuraFlow architecture. Use the 0.3 checkpoint. |
| Chroma1-Radiance (x0) | Config | — | — | Separate pixel-space backend. Not interchangeable with Chroma1 Base. |
| CogView4-6B | Config | — | — | Registered backend with LoRA target modules. Use a configuration file. |
| F-Lite Standard / Texture | Config | — | — | F-Lite backend and matching model components. Use a configuration file. |
| PixArt-α XL-2 / PixArt-Σ XL-2 | Config | — | — | Legacy PixArt and PixArt Sigma paths. Match checkpoint, text encoder and VAE. |
| Segmind SSD-1B / Vega | Config | — | — | Legacy distilled SDXL architectures with their own configuration flags. |

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
