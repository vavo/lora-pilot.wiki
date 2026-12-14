## Choose storage before deploying

Open the [LoRA Pilot template](https://get.runpod.io/lorapilot). Check the selected image and GPU. The [project's starting sizes](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/README.md#runpod-volume-guidance) are **30 GB for the container disk** and **at least 100 GB for the workspace**. Add space for model components, checkpoints and recovery states.

| Storage | What happens to your files |
| --- | --- |
| Container disk | Temporary. Stopping the pod clears this disk. |
| Volume disk at `/workspace` | Survives a stop and start on the same pod. Terminating the pod deletes the volume disk. |
| Network volume at `/workspace` | Persists independently of the pod. Attach it to the replacement pod to reuse the workspace. |

A network volume mounted at `/workspace` takes the place of the volume disk there. Check the mount before downloading anything. [RunPod storage options](https://docs.runpod.io/pods/storage/types)

## Open the workspace

1. Review the template's HTTP services and access settings. Use port **7878** for ControlPilot. Enable access protection before putting private data on a publicly reachable service.
2. Deploy the pod. In **Connect → HTTP Services** open the link for **7878**. Use the pod link from RunPod, since `localhost` on your laptop points to your laptop.
3. Check the GPU and available workspace storage on the Dashboard. If the page is unavailable, open the pod's web terminal and run these checks.

```bash
supervisorctl status controlpilot
df -h /workspace
nvidia-smi
```

Look for a running ControlPilot process, the expected mount and an allocated GPU. On shared storage the filesystem size can exceed your allocation. Check the volume size in RunPod. [Connection options](https://docs.runpod.io/pods/connect-to-a-pod) · [Storage reporting](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/runpod.md#read-allocation-and-usage-separately)

## Finish a session

Wait for active jobs to finish, download important checkpoints and check which storage holds the dataset. **Stop** preserves the pod volume disk but storage charges can continue. **Terminate** removes that disk. Keep an independent backup before replacing a pod.

In ControlPilot, review **Dashboard → Scheduled shutdown** before starting the timer. With Auto and no override, a detected network volume can select **Terminate**. Choose the action explicitly if it matters. Changing the default later leaves the active timer unchanged. A ControlPilot restart clears its local timer. Confirm the final pod state in RunPod.

[Shutdown behavior](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/runpod.md#schedule-the-intended-shutdown) · [RunPod lifecycle](https://docs.runpod.io/pods/manage-pods) · [Move to a new pod](https://github.com/vavo/lora-pilot/wiki/Updates-and-Migration#move-to-another-pod)

**After a restart** check the GPU again. If the pod starts but ComfyUI fails, read the [restart FAQ](https://github.com/vavo/lora-pilot/wiki/FAQ#why-did-my-comfyui-fix-disappear-after-a-pod-restart).

---

_Source check · 14 December 2026 · [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
