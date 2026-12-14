## Open a shell

On RunPod, open the pod terminal directly. On a Compose host, run this from the directory containing the standard Compose file.

```bash
docker compose exec lora-pilot bash
```

## Inspect the running workspace

Run these **inside** the container. Use the service identifiers exactly as shown.

```bash
pilot status
pilot status comfy invoke
supervisorctl status controlpilot
tail -n 80 /workspace/logs/comfy.err.log
df -h /workspace
nvidia-smi
```

**Common names** include `controlpilot`, `comfy`, `invoke`, `kohya`, `diffpipe`, `ai-toolkit`, `jupyter` and `code-server`. The [service table](https://github.com/vavo/lora-pilot/wiki/Services-and-Configuration) maps names to ports.

## Start or restart a tool

Start a stopped ComfyUI instance with `pilot start comfy`. To restart after a configuration change, finish active jobs first and run `supervisorctl restart comfy`. An unqualified `pilot stop` affects every supervised service.

## Find model files

```bash
models where
models list
```

To download SDXL Base after checking available space, run `models pull sdxl-base`. Use the catalog name shown by `models list`. [Download troubleshooting](https://github.com/vavo/lora-pilot/wiki/Models#a-model-is-still-missing)

## Train from the terminal

`trainpilot` opens the interactive Kohya SDXL workflow and may fetch tokenizer files. Use the [training page](https://github.com/vavo/lora-pilot/wiki/Training) for the ControlPilot queue.

Keep `pilot urls` output private because it can include credentials. [CLI command details](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/reference/cli-commands.md#inspect-a-service-before-changing-it)

---

_Source check · 14 December 2026 · [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
