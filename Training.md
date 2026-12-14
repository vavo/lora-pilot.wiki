## Choose the form you see

| Classic TrainPilot (v2.6 and sample guide) | LoRA page on the development build |
| --- | --- |
| Datasets → Train a LoRA | Datasets → Use in a new LoRA, or LoRAs → New LoRA |
| Quick test / Balanced / Extended | Fast / Balanced / Best |
| Add to training queue | Runs → Start Fast run, or the corresponding preset |
| Training queue & history → View run | Open the LoRA and choose Runs |
| Try my LoRA | Test this checkpoint |

The preset names map to the same three profile IDs. The [orange robot guide](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA) still opens the classic form.

## Run your first experiment

1. Pick a [supported trainer and base model](https://github.com/vavo/lora-pilot/wiki/Choosing-a-Trainer). Check that the [dataset](https://github.com/vavo/lora-pilot/wiki/Datasets-and-Captions) and trigger match your plan.
2. On **main**, create a named LoRA and follow **Dataset → Captions → Runs → Test**. In classic TrainPilot, select the dataset, family and output name in the setup form.
3. Choose the short profile. Review missing models, available disk and GPU settings. Check whether another job is using GPU memory before increasing batch size.
4. Start once. In the selected run, check the stage, logs and checkpoint list. Cache preparation can take time before a step estimate appears.
5. [Compare a saved checkpoint](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison). Keep the prompt and seed constant when comparing runs. Change one training setting at a time.

## Recover a run

In classic training history, inspect the interrupted run before choosing an action. Keep the original dataset unchanged for recovery.

| Control | What happens |
| --- | --- |
| **Resume queue** | Waiting jobs can start again. The interrupted process stays stopped. |
| **Resume training** | A new run restores the latest complete training state. Steps after the save need repeating. |
| **Continue from checkpoint** | A new run starts from LoRA weights with a fresh optimizer and learning-rate schedule. |
| **Repeat run** | A new experiment starts from the base model. |

Available actions depend on saved files. If the process stopped before the first save, there may be nothing to recover.

[Recovery details](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/trainpilot.md#recovering-a-stopped-run) · [Fit a run to your GPU](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/trainpilot.md#fit-a-run-to-your-gpu) · [Compare checkpoints](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
