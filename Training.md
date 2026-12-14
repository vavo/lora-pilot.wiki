## Start a guided run

1. In **Datasets**, open the dataset menu and select **Train**. Check the selected dataset and give the LoRA a name.
2. Select the base model and **Quick test**. Review the [model files](https://github.com/vavo/lora-pilot/wiki/Models), dataset warnings and GPU settings before queueing.
3. Open **Training queue & history → View run** to follow progress, read logs and find the saved checkpoints.
4. [Compare the checkpoints](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison) before committing to a longer run. **Copy to LoRA library** keeps the original files in the run directory.

## Choose a trainer

[TrainPilot](https://github.com/vavo/lora-pilot/blob/main/docs/components/trainpilot.md) provides guided Kohya recipes. If you need more control or a different model family, check the [compatibility tables](https://github.com/vavo/lora-pilot/blob/main/docs/reference/supported-models.md) for the supported interface and configuration.

- [Kohya SS](https://github.com/vavo/lora-pilot/blob/main/docs/components/kohya-ss.md)
- [AI Toolkit](https://github.com/vavo/lora-pilot/blob/main/docs/components/ai-toolkit.md)
- [Diffusion Pipe](https://github.com/vavo/lora-pilot/blob/main/docs/components/diffusion-pipe.md)

[Training workflows](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/training-workflows.md) · [Training parameters](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/loRA-training-101/training-parameters-explained.md)
