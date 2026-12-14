## Find your files

LoRA Pilot installs bundled software under `/opt/pilot`. Keep user data on a persistent mount at `/workspace`. In standard Compose this maps to `./workspace` in the project directory.

| Container path | What to look for |
| --- | --- |
| `/workspace/datasets` | Image folders, captions and imported archives under `ZIPs` |
| `/workspace/models` | Shared weights, encoders, VAEs and the `loras` library |
| `/workspace/outputs` | Trainer outputs and generated media under `comfy` and `invoke` |
| `/workspace/apps` | Workspace-specific application files, including ComfyUI nodes and user data |
| `/workspace/config` | Settings, service state, custom manifests and credentials |
| `/workspace/logs` | Service logs for diagnosing failures |

Use the saved path in the training result for a particular checkpoint. Copying to the library leaves the run files in place and consumes additional disk space.

## Check capacity

Inside the pod or container, start with `df -h /workspace`. To see which folders use the most space, run the following when a large directory scan won't interfere with active work.

```bash
du -sh /workspace/models /workspace/datasets /workspace/outputs /workspace/apps
```

On RunPod, compare the result with your volume allocation. For shared storage, `df` can describe the entire filesystem. [Read the allocation](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/runpod.md#read-allocation-and-usage-separately)

## Protect the workspace

Before replacing an image, stop writes and back up the whole mount, including hidden files and configuration. Include any separate model or output mounts. Keep the backup private and check that you can recover a dataset, its captions and a checkpoint. An experiment export leaves the dataset behind.

If you need space, inspect **Settings → Storage** where available. Review what would be removed, particularly recovery states. Deleting a shared model can affect several workflows.

[Storage cleanup](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/control-pilot.md#make-room-for-the-next-experiment) · [Changes and rollback](https://github.com/vavo/lora-pilot/wiki/Updates-and-Migration)

---

_Source check · 14 December 2026 · [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
