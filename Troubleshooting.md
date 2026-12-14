## Find the first failure

| Symptom | Check first |
| --- | --- |
| ControlPilot won't open | Check port `7878`. In the pod or container terminal, run `supervisorctl status controlpilot`. |
| A tool won't start | Open **Services → Log** on its row and find the first error. |
| A download failed | Check free storage, model access and the token in Settings. Retry the missing files in [Models](https://github.com/vavo/lora-pilot/wiki/Models). |
| Training ran out of GPU memory | Check other GPU jobs. If ComfyUI is idle but holding memory, stop it in Services and retry the quick test. |
| Training stopped after a restart | Inspect **Training queue & history** for interrupted runs and saved checkpoints. Pending work may be paused. |
| The LoRA looks wrong | [Compare against the base model](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison) with a fixed seed and check an earlier checkpoint. |

## Ask for help

Open the jobs tray and select **Diagnostics → Copy diagnostics** if available. Include the steps to reproduce the problem, what you expected and the first relevant error. Remove private paths, tokens and credentials from any logs you share.

Use [Discussions](https://github.com/vavo/lora-pilot/discussions) for setup questions and [Issues](https://github.com/vavo/lora-pilot/issues) for reproducible bugs. Follow the [security policy](https://github.com/vavo/lora-pilot/blob/main/SECURITY.md) for private reports.

[Startup troubleshooting](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/troubleshooting.md) · [Training troubleshooting](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/loRA-training-101/troubleshooting-training.md) · [Inference troubleshooting](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/inference-101/troubleshooting-inference.md)
