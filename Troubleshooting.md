## Find the first failure

| Symptom | First check | Next step |
| --- | --- | --- |
| ControlPilot won't open | Check port 7878 and `supervisorctl status controlpilot` inside the container. | [RunPod](https://github.com/vavo/lora-pilot/wiki/RunPod#open-the-workspace) or [Compose startup](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#diagnose-startup-before-changing-more-settings) |
| A tool fails at startup | Read its first meaningful error in Services → Log. | [Service names and ports](https://github.com/vavo/lora-pilot/wiki/Services-and-Configuration) |
| Download failed or weights are missing | Check free space, source access and file paths. | [Model checks](https://github.com/vavo/lora-pilot/wiki/Models#a-model-is-still-missing) |
| Runs is locked | Check that the dataset has images and every image has a saved, nonempty caption. | [Save and verify captions](https://github.com/vavo/lora-pilot/wiki/Datasets-and-Captions#review-and-save) |
| Training runs out of GPU memory | Check `nvidia-smi`. Stop idle GPU workloads, then review the batch size and memory settings. | [GPU settings](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/trainpilot.md#fit-a-run-to-your-gpu) |
| A restart interrupted training | Check the selected run's saved recovery state before queueing anything. | [Recover a run](https://github.com/vavo/lora-pilot/wiki/Training#recover-a-run) |
| A comparison appears stuck | Check the ComfyUI queue and logs. Confirm whether the job is still active before retrying. | [CLI checks](https://github.com/vavo/lora-pilot/wiki/CLI-Cheat-Sheet#inspect-the-running-workspace) |
| The LoRA ignores the prompt | Compare an earlier checkpoint and a lower strength with the same seed. | [Evaluation guide](https://github.com/vavo/lora-pilot/blob/v2.6/docs/getting-started/loRA-training-101/is-my-lora-good.md#strength-sweep) |

## Ask for help

Open **Build & diagnostics → Copy diagnostics**. Add the steps to reproduce the problem, expected result, actual result and first relevant error. Include the model variant, trainer and whether you used a pod or local Compose. Remove private paths, tokens, credentials and sensitive dataset details from your excerpts.

[Known issues](https://github.com/vavo/lora-pilot/wiki/Known-Issues) · [Setup questions](https://github.com/vavo/lora-pilot/discussions) · [Bug reports](https://github.com/vavo/lora-pilot/issues) · [Private security reports](https://github.com/vavo/lora-pilot/blob/main/SECURITY.md)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
