## Find your build

In **v2.6**, open the build information in the workspace status bar. On **main**, open the jobs tray and choose **Diagnostics**. In **Build & diagnostics**, look for the source commit and build date. Use **Copy diagnostics** when reporting a problem.

| Task | v2.6 | Development build |
| --- | --- | --- |
| Start with your own files | Datasets → Upload ZIP | Datasets → New dataset, or Upload ZIP |
| Train | Guided training | LoRAs → New LoRA |
| Compare | Try my LoRA | Runs → Test this checkpoint |
| Generate | ComfyUI or InvokeAI | Generate, ComfyUI or InvokeAI |
| Review outputs | Gallery (MediaPilot) | Gallery (ControlPilot) |

The [sample guide](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA) opens classic training on either build. On the development build, use **Advanced training → Open classic guided training** to reach the older form and its history.

## Check a job

The Dashboard shows GPU and storage information. On the development build, select the job summary in the top bar. **Running now** lists managed work. **Notifications** includes completed jobs and dataset reviews. Open an item to inspect its own status.

An independently launched trainer may be absent from the tray. Check [Services](https://github.com/vavo/lora-pilot/wiki/Services-and-Configuration) and GPU use before starting another job.

**Build unknown?** Use the menu labels above and the **Docs** section bundled with your image. [Build information and diagnostics](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/control-pilot.md#know-what-is-running)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
