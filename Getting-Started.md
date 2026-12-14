## Choose your setup

- **Cloud GPU** — follow the [RunPod guide](https://github.com/vavo/lora-pilot/wiki/RunPod) to choose storage and open ControlPilot.
- **Windows** — use the [Windows installation guide](https://github.com/vavo/lora-pilot/blob/v2.6/docs/WINDOWS_INSTALLATION.md) for Docker Desktop. The [Windows installer preview](https://github.com/vavo/lora-pilot/releases/tag/v0.1.0-preview.5) has a separate release history.
- **Linux with an NVIDIA GPU** — use the Compose steps below.

## Local Docker Compose

On a host with Git, Docker Compose and NVIDIA container support, run the following in a directory where you want to keep the project and its data.

```bash
git clone https://github.com/vavo/lora-pilot.git
cd lora-pilot
./docker-compose-helper.sh setup
```

Review `.env` and the image selection before starting. The standard Compose file defaults to `notrius/lora-pilot:latest`. The checkout supplies the Compose files. The selected image supplies the running application.

```bash
./docker-compose-helper.sh start standard
./docker-compose-helper.sh status standard
```

Open ControlPilot at `http://127.0.0.1:7878` on the host. The [current Compose setup](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#reach-the-services-through-their-configured-ports) binds ports to loopback by default. Older Compose files can differ.

## Before the first download

Check that the Dashboard detects your GPU. In the standard setup, files written under `/workspace` in the container should appear under `./workspace` on the host. Confirm both before starting [Your first LoRA](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA).

**No dashboard?** Run `docker compose ps` and `docker compose logs --tail=80 lora-pilot` in the project directory. Check the published port and the first startup error. [Startup checks](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#diagnose-startup-before-changing-more-settings)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
