## Before replacing anything

1. Record the [current build](https://github.com/vavo/lora-pilot/wiki/ControlPilot#find-your-build), image reference and workspace mount. Save the Compose file and private `.env` separately.
2. Finish active runs, downloads and generation. Pause waiting jobs, stop writes and [back up the workspace](https://github.com/vavo/lora-pilot/wiki/Storage-and-Persistence#protect-the-workspace).
3. Check [release notes](https://github.com/vavo/lora-pilot/releases) and [unreleased changes](https://github.com/vavo/lora-pilot/blob/main/CHANGELOG). Verify that the intended image exists. The `stable` tag is managed separately from GitHub releases.

## Update a standard Compose deployment

Run from the original project directory. Use your existing Compose file throughout. These examples assume `docker-compose.yml` and a running container.

```bash
docker compose ps
old_image=$(docker inspect --format '{{.Image}}' "$(docker compose ps -q lora-pilot)")
printf '%s\n' "$old_image"
docker inspect --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' "$(docker compose ps -q lora-pilot)"
```

Record the image ID and tag it locally before pulling, for example with `docker image tag "$old_image" lora-pilot:before-update` if that local tag is unused. Verify the source mapped to `/workspace`. Keep the old image locally for rollback. If you set `LORA_PILOT_IMAGE`, select the intended tag or digest before pulling.

```bash
docker compose config --quiet
docker compose pull lora-pilot
docker compose up -d lora-pilot
docker compose ps
docker compose logs --tail=80 lora-pilot
```

Check the build in ControlPilot. Open one known dataset, inspect a model path and locate a previous run before starting new work. If the workspace looks empty, stop and check the mount source first.

## Move to another pod

Confirm the [storage type](https://github.com/vavo/lora-pilot/wiki/RunPod#choose-storage-before-deploying). If you use a pod volume disk, copy the data to independent storage and verify the copy before terminating the old pod. For a network volume, stop the old writer and attach the volume at `/workspace` on the new pod. Recheck GPU availability, ports and application access.

## Moving from v2.6 to the development interface

- **Gallery** imports existing MediaPilot likes and folders. Preserve the original files. A custom upscale workflow belongs at `/workspace/config/gallery/upscale-workflow.json`. Back up any file there before transferring your custom workflow.
- **Compose** on main defaults to loopback. Review [LAN access](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#reach-the-services-through-their-configured-ports) if other machines need access.
- **Models** may refresh a previously seeded manifest. Keep a separate copy of any customized catalog. [Manifest handling](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/model-management.md#keep-the-catalog-and-destinations-clear)

## Roll back

Stop new writes and preserve any new outputs separately. Restore the previous Compose settings and point `LORA_PILOT_IMAGE` at the saved image digest or the retained local tag (for example, `lora-pilot:before-update`). Recreate the service with `docker compose up -d --pull never lora-pilot`. If the new build changed stored state, use a separate copy of the pre-upgrade backup with the old image. Verify files and access before resuming jobs.

[Compose persistence](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/docker-compose.md#preserve-the-workspace-when-changing-the-container) · [Release upgrade notes](https://github.com/vavo/lora-pilot/blob/v2.6/docs/releases/v2.6.md#upgrade-notes)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
