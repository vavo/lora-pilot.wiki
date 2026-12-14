## Compare a trained LoRA

Open a completed guided run and choose **Try my LoRA**. Select one checkpoint for a quick comparison or all saved checkpoints to see how the result changed during training.

For the sample robot, try a scene outside the training set.

> pilotceramic robot reading a map at a rainy bus stop, wide shot

Compare the base image and each checkpoint with the same prompt, seed, sampler and resolution. Look for the robot's shape and material, then check whether the map, rain and framing still follow the prompt. Repeat with a different scene before picking a checkpoint.

## Generate and review

- Open the prepared graph in [ComfyUI](https://github.com/vavo/lora-pilot/blob/main/docs/components/comfyui.md) to inspect the nodes and adjust the workflow.
- For image variations, open [InvokeAI](https://github.com/vavo/lora-pilot/blob/main/docs/components/invokeai.md) from **Services**.
- Open **Gallery** in ControlPilot to browse and tag saved outputs.

[Evaluating a LoRA](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/loRA-training-101/is-my-lora-good.md) · [Inference guide](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/inference.md) · [Troubleshooting](https://github.com/vavo/lora-pilot/wiki/Troubleshooting)
