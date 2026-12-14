## Test a checkpoint

**Classic TrainPilot** — open a completed run, then **Try my LoRA**. Select one checkpoint or all checkpoints. **Generate comparison** makes a baseline first, then images with the saved LoRA weights. [Walkthrough with screenshots](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA#4-compare-the-result)

**Development LoRA page** — choose **Runs → Test this checkpoint**. In **Test**, enter the prompt and choose **Generate: same seed, with and without**. Inspect the pair before choosing **Use this checkpoint** in Runs.

For the sample robot, try a scene outside the training set.

> pilotceramic robot reading a map at a rainy bus stop, wide shot

Look at the eyes and antenna, then the map, rain and framing. Repeat with a new scene. Keep the seed, base model, sampler and resolution fixed within each comparison. [How to judge a LoRA](https://github.com/vavo/lora-pilot/blob/v2.6/docs/getting-started/loRA-training-101/is-my-lora-good.md#compare-against-the-base-model)

## Generate an image

On **main**, open **Generate** for SDXL, SD 1.5 or FLUX.1. Start ComfyUI if prompted. Choose a compatible base, enter a prompt with the trigger and add one matching LoRA. Under Advanced, set a seed for a repeatable comparison. Choose **Generate**.

**History** offers **Reuse settings** and **Save to Gallery**. Check the [Gallery](https://github.com/vavo/lora-pilot/wiki/Gallery) after saving. Generate accepts up to four compatible LoRAs. Test each alone before combining them.

On **v2.6**, open [ComfyUI](https://github.com/vavo/lora-pilot/blob/v2.6/docs/components/comfyui.md) or [InvokeAI](https://github.com/vavo/lora-pilot/blob/v2.6/docs/components/invokeai.md) from Services. For other model families, check the requirements of the exact graph, weights and nodes.

**Missing LoRA?** Check that the checkpoint is in the library and matches the selected base family. If ComfyUI is unavailable, check [Services](https://github.com/vavo/lora-pilot/wiki/Services-and-Configuration) before submitting another job.

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
