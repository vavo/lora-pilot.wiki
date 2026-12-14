_Updated 14 December 2026_

## In development

**On `main`, awaiting release.** Each dataset has its own [Images and Captions page](https://github.com/vavo/lora-pilot/pull/55). Before generating a dataset from a description, ControlPilot now [lists the downloads and estimates disk use, time and RunPod cost](https://github.com/vavo/lora-pilot/pull/57).

**Open pull requests**

| Area | What's changing |
| --- | --- |
| Dataset setup | [Show download progress for each model](https://github.com/vavo/lora-pilot/pull/59) and [limit automatic image checks to the three trial images](https://github.com/vavo/lora-pilot/pull/56). You decide which images to keep. |
| Training | [Pin the active LoRA](https://github.com/vavo/lora-pilot/pull/58) and [show LoRA names in the jobs tray](https://github.com/vavo/lora-pilot/pull/61) so you can follow a run while working elsewhere. |
| Checkpoint selection | [Compare three prompts across saved checkpoints](https://github.com/vavo/lora-pilot/pull/64) in a grid after training. Each column shows one checkpoint. |
| Using a test result | [Save a test image to Gallery or open its workflow in ComfyUI](https://github.com/vavo/lora-pilot/pull/65) with the same model, LoRA, prompt, seed and strength. |
| Generation | [Choose Photo or Illustration when starting a LoRA and browse LoRAs as tiles in Generate](https://github.com/vavo/lora-pilot/pull/62). |

## Planned

No additional features have been announced for a specific release. Follow the [project milestones](https://github.com/vavo/lora-pilot/milestones) for updates.

## Exploring

**[Livepeer integration](https://github.com/vavo/lora-pilot/milestone/1)** would let you package and validate a LoRA for Livepeer AI from ControlPilot. The proposal includes example LoRAs and a reproducible demo. Work depends on grant approval.

Have a workflow in mind? [Describe it in Discussions](https://github.com/vavo/lora-pilot/discussions) and tell us which step takes the most time.

## Recently shipped

- **[v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6)** added guided FLUX.1 dev training, a persistent training queue, checkpoint comparisons, integrated caption editing and optional MCP access.
- **[v2.5.8](https://github.com/vavo/lora-pilot/releases/tag/v2.5.8)** added the Models workflow catalog, a way to review video model downloads before installation and optional ComfyUI access protection.

[All releases](https://github.com/vavo/lora-pilot/releases) · [Full changelog](https://github.com/vavo/lora-pilot/blob/main/CHANGELOG)
