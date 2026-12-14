## Open ControlPilot

| Where you're running | Setup | Open |
| --- | --- | --- |
| RunPod | [LoRA Pilot template](https://get.runpod.io/lorapilot) | HTTP service on port `7878` |
| Local Docker | [Docker Compose guide](https://github.com/vavo/lora-pilot/blob/main/DOCKER_COMPOSE.md) | `http://localhost:7878` |
| Windows | [Windows setup](https://github.com/vavo/lora-pilot/blob/main/docs/WINDOWS_INSTALLATION.md) | `http://localhost:7878` |

Mount persistent storage at `/workspace` so you can replace the container without losing your work. Check the GPU and free storage on the Dashboard before downloading weights.

## Try the sample project

1. Open **Datasets → Your first LoRA** and install the eight orange robot images.
2. Review the captions. Look for the trigger word `pilotceramic`.
3. Select **SDXL** and **Quick test**. Check the [required model files](https://github.com/vavo/lora-pilot/wiki/Models) and queue the run when you're ready to use the GPU.
4. When a checkpoint is ready, use [Try my LoRA](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison) to see what changed.

If your build doesn't show the sample project, follow the [dataset import guide](https://github.com/vavo/lora-pilot/wiki/Datasets-and-Captions). The **Docs** section in ControlPilot contains the guides bundled with your image.
