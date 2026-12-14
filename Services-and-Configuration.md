## Find the service

In **Services**, check the state before starting a tool. On main, expand **Log** to see recent output. **Start after reboot** controls future starts. **Open full tool** opens a running interface where available.

| Interface | Supervisor name | Default port |
| --- | --- | --- |
| ControlPilot | `controlpilot` | 7878 |
| ComfyUI | `comfy` | 5555 |
| InvokeAI | `invoke` | 9090 |
| Kohya SS | `kohya` | 6666 |
| AI Toolkit | `ai-toolkit` | 8675 |
| TensorBoard via Diffusion Pipe | `diffpipe` | 4444 |
| JupyterLab | `jupyter` | 8888 |
| VS Code Server, optional install | `code-server` | 8443 |

These are defaults. On RunPod, use the service link for the pod. Use the address printed by Compose on a local host. If the browser refuses Kohya's default port, see [port 6666](https://github.com/vavo/lora-pilot/wiki/FAQ#why-does-my-browser-block-kohya-on-port-6666).

## Change a setting

- **Model access** — open Settings to save the Hugging Face token. Check source approval separately on the model's page.
- **ComfyUI access** — review the [ControlPilot gateway](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/comfy-access.md#move-browser-access-to-the-gateway). Enabling protection changes how clients connect and restarts ComfyUI. Finish jobs first.
- **Service ports** — keep the runtime setting, container mapping and provider's HTTP service in sync. [Compose networking](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#reach-the-services-through-their-configured-ports)
- **TensorBoard** — check which run wrote the event files. The Diffusion Pipe service can start training when `DIFFPIPE_CONFIG` is set. Check it before using that service just to view logs.

If ControlPilot itself is down, use the [terminal checks](https://github.com/vavo/lora-pilot/wiki/CLI-Cheat-Sheet#inspect-the-running-workspace). Restarting ControlPilot disconnects the browser and can interrupt managed work.

[Environment variables](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/environment-variables.md) · [Supervisor](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/supervisor.md) · [MCP](https://github.com/vavo/lora-pilot/wiki/MCP-Integration)

---

_Source check · 14 December 2026 · [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
