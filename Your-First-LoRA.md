Train an SDXL LoRA on eight images of a small orange robot, then compare a generated image with and without the LoRA. The sample includes the images and captions. Training and comparison use your GPU.

## 1. Install the sample

Open **Datasets**. On v2.6 expand **Your first LoRA · meet the orange robot**. Choose **Use orange robot dataset**.

![v2.6 sample guide with the Use orange robot dataset button](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/release-guide.png)

On the development build, look below the dataset list for **Your first dataset**. The button does the same thing.

![Development build showing the sample below the dataset list](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/dev-guide.png)

**Check** that Images shows *done*. The sample lives in `/workspace/datasets/1_orange_robot_demo`. If the installer reports a name collision, preserve the existing dataset under another name before retrying.

## 2. Review the captions

Choose **Review captions**. In TagPilot, open two different views and find `pilotceramic` in the text. The trigger identifies the robot. Look at how the captions describe the setting and lighting in each image.

![The guide after installation, with Review captions and I reviewed the captions](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/release-review.png)

Return to the guide and choose **I reviewed the captions**. The next action should be **Set up quick training**. Editing the dataset can reset the review step.

## 3. Queue a short run

Choose **Set up quick training**. The guide fills the classic TrainPilot form on both builds. Check the sample dataset, **SDXL**, **OrangeRobot** and **Quick test**.

![Quick test selected alongside Balanced and Extended in TrainPilot](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/release-profile.png)

Review **Before you start**. Resolve any [missing model files](https://github.com/vavo/lora-pilot/wiki/Models) and confirm the selected checkpoint and VAE. Choose **Add to training queue** once. Open **View training run** from the guide to check progress.

**Check** for a successful run with at least one saved `.safetensors` file. A queued run may still be waiting. If it stopped, inspect [recovery options](https://github.com/vavo/lora-pilot/wiki/Training#recover-a-run) before starting another one.

## 4. Compare the result

Choose **Compare checkpoints** in the guide. Under **Try my LoRA**, select a single checkpoint for a short test or **All checkpoints · baseline first**. Keep the seed fixed. Start with the sample prompt.

> A product photograph of pilotceramic, a small orange robot figurine on a blue tabletop, soft studio lighting

![Try my LoRA showing the sample prompt, seed 31337 and strength 1](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/release-compare.png)

Choose **Generate comparison** with ComfyUI running. The first image is the base model. Compare the body shape, eyes and antenna in each subsequent image. Then change the prompt and repeat the same comparison.

> pilotceramic reading a map at a rainy bus stop, wide shot

**Check** whether the robot stays recognizable and the scene changes. A checkpoint that reproduces the studio background every time may be less useful than an earlier one. [Five-prompt evaluation](https://github.com/vavo/lora-pilot/blob/v2.6/docs/getting-started/loRA-training-101/is-my-lora-good.md#the-five-prompt-test)

## 5. Keep the checkpoint

**Download** saves a local copy. **Copy to LoRA library** keeps the original run files. To share the settings, a checkpoint and selected comparisons, use [Export experiment](https://github.com/vavo/lora-pilot/blob/v2.6/docs/components/trainpilot.md#take-an-experiment-with-you). Back up the dataset separately.

_Screenshots show local ControlPilot components with the bundled sample data. The comparison form shows the inputs for your run._

[Sample guide](https://github.com/vavo/lora-pilot/blob/v2.6/docs/components/trainpilot.md#meet-the-orange-robot) · [Use your own images](https://github.com/vavo/lora-pilot/wiki/Datasets-and-Captions)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
