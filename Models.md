## Pick the exact model first

Check the [trainer compatibility tables](https://github.com/vavo/lora-pilot/blob/main/docs/reference/supported-models.md) for the model variant you want to train. A model available for generation may require different weights for training. For example, guided FLUX.1 dev training needs the full FP16 T5 encoder.

## Download the files

1. Open **Models → Add new models** and select a family.
2. Review the base weights, text encoders and VAE required by your recipe. Model weights download separately from the Docker image.
3. If the model is gated, check your access on Hugging Face and save your token in ControlPilot **Settings**.
4. Follow the download in the jobs tray. Check **Models → Installed** for the final paths under `/workspace/models`.

For bundled LTX-2.5 and MiniMax H3 workflows, choose text-to-video or image-to-video before selecting **Review installation**. The required files depend on the graph.

[Model management](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/model-management.md) · [Custom model manifest](https://github.com/vavo/lora-pilot/blob/main/docs/configuration/models-manifest.md) · [Prepare a dataset](https://github.com/vavo/lora-pilot/wiki/Datasets-and-Captions)
