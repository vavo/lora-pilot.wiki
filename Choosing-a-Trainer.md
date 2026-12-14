Start with the [exact checkpoint variant](https://github.com/vavo/lora-pilot/wiki/Model-Compatibility). Find a supported trainer, then decide how much configuration you need.

| What you want to do | Where to start | Check first |
| --- | --- | --- |
| Train the sample or a supported image family | [Guided training](https://github.com/vavo/lora-pilot/wiki/Training) | The guided recipe must match the base. ControlPilot uses Kohya underneath. |
| Adjust Kohya-specific training options | [Kohya SS](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/training-workflows.md#choose-kohya-when-you-need-its-full-controls) | Some paths require scripts even when Kohya has a web UI. |
| Train FLUX.2 dev, Qwen-Image or a supported audio model | [AI Toolkit](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/training-workflows.md#choose-ai-toolkit-for-its-training-workflow) | Check whether the variant has a UI preset or needs a config file. |
| Configure a Wan training run or a model-specific DeepSpeed workflow | [Diffusion Pipe](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/training-workflows.md#choose-diffusion-pipe-for-the-advanced-path) | Match T2V or I2V weights to the training data and review the generated config. |

## Three choices that look similar

- **FLUX.1 dev vs FLUX.2 dev** — the former has a guided recipe. For the latter, use AI Toolkit or the documented Diffusion Pipe configuration.
- **LTX-2.5 vs LTX-2.3** — both have AI Toolkit entries on main. The documented Diffusion Pipe route here covers 2.3 without audio.
- **SDXL base vs a video workflow** — an SDXL image dataset is a good fit for [the first tutorial](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA). Video training requires the specific trainer's clip and conditioning format. [Video datasets](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/getting-started/datasets-101/video-lora-datasets.md)

**No matching option?** Check the [v2.6 inventory](https://github.com/vavo/lora-pilot/blob/v2.6/docs/reference/supported-models.md#read-the-compatibility-tables) against your build. Downloading weights cannot add a trainer architecture.

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
