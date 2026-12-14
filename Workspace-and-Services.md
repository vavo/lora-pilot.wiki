## What to keep

Mount persistent storage at `/workspace` and back it up before replacing a volume. The Docker image supplies the software under `/opt/pilot`.

| Path | Contents |
| --- | --- |
| `/workspace/models` | Shared model weights and LoRA library |
| `/workspace/datasets` | Training images, captions and imported archives |
| `/workspace/outputs` | Training results and generated media |
| `/workspace/config` | Settings and credentials |
| `/workspace/logs` | Service logs |

## Manage a tool

Open **Services** in [ControlPilot](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/control-pilot.md). Select a tool to check its state, open its log or change whether it starts at boot. Check for active jobs before restarting a service.

## Configuration and integrations

- [Environment variables](https://github.com/vavo/lora-pilot/blob/main/docs/configuration/environment-variables.md) and [RunPod settings](https://github.com/vavo/lora-pilot/blob/main/docs/configuration/runpod.md)
- [ComfyUI access](https://github.com/vavo/lora-pilot/blob/main/docs/configuration/comfy-access.md) and [MCP connections](https://github.com/vavo/lora-pilot/blob/main/docs/configuration/mcp.md)
- [CLI commands](https://github.com/vavo/lora-pilot/blob/main/docs/reference/cli-commands.md) and [API reference](https://github.com/vavo/lora-pilot/blob/main/docs/development/api-reference.md)
