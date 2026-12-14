LoRA Pilot puts dataset preparation, LoRA training and image generation in one Docker container. Open **ControlPilot** to manage the tools. Keep `/workspace` on persistent storage so your models, datasets and outputs survive a container replacement.

## First LoRA

1. [Set up the workspace](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/installation.md) and open [ControlPilot](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/control-pilot.md).
2. [Check trainer compatibility](https://github.com/vavo/lora-pilot/blob/main/docs/reference/supported-models.md) before downloading a base model.
3. [Prepare your images and captions](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/dataset-preparation.md), then [start a training run](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/training-workflows.md).
4. [Compare the result with the base model](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/loRA-training-101/is-my-lora-good.md) using the same prompt and seed.

[Documentation](https://github.com/vavo/lora-pilot/blob/main/docs/README.md) · [Changelog](https://github.com/vavo/lora-pilot/blob/main/CHANGELOG) · [Discussions](https://github.com/vavo/lora-pilot/discussions)