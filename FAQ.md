## Can I train FLUX.2 dev?

Yes. The [v2.6 table](https://github.com/vavo/lora-pilot/blob/v2.6/docs/reference/supported-models.md#image-and-editing-models) and [development inventory](https://github.com/vavo/lora-pilot/wiki/Model-Compatibility#images-and-editing) list AI Toolkit UI and Diffusion Pipe configuration support. Use the matching Mistral encoder. The guided FLUX.1 dev recipe expects a different model. [Question #11](https://github.com/vavo/lora-pilot/issues/11)

## Why does my browser block Kohya on port 6666?

A browser can reject the port before contacting Kohya. On current standard Compose, choose an unused browser-compatible port such as `6767`. Set `KOHYA_PORT=6767` in `.env`, check `docker compose config --quiet` and apply `docker compose up -d lora-pilot` after jobs finish. Check the resulting port with `docker compose ps`. Older files may hard-code the mapping. [Report #6](https://github.com/vavo/lora-pilot/issues/6) · [Current Compose file](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docker-compose.yml)

## Why did my ComfyUI fix disappear after a pod restart?

Edits inside a replaced container can disappear. Keep the custom environment and configuration on persistent storage. Builds with the startup fix read `COMFY_VENV_PATH` and `SUPERVISOR_CONFIG_PATH`. Check that both targets still exist before restarting. [RunPod discussion #26](https://github.com/vavo/lora-pilot/discussions/26) · [Confirmed resolution #27](https://github.com/vavo/lora-pilot/issues/27) · [Version checks](https://github.com/vavo/lora-pilot/wiki/Known-Issues)

## Why does TagPilot reject a Gemini model?

Read the provider error. If the selected model is unavailable to your account, check the provider and model in TagPilot settings. Test one image before restarting a batch. Older images referenced a retired endpoint. [Report #18](https://github.com/vavo/lora-pilot/issues/18) · [TagPilot settings](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/tagpilot.md#set-defaults-once-then-concentrate-on-the-dataset)

## Why is a model installed but missing from Generate?

The catalog also lists training weights and helper files. On main, Generate supports SDXL, SD 1.5 and FLUX.1. Check that the LoRA matches the base family, then review [generation options](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison#generate-an-image).

## Why does the sample use Quick test instead of Fast?

The sample launches the classic training form. **Fast** is the label on the newer LoRA page. [Compare the controls](https://github.com/vavo/lora-pilot/wiki/Training#choose-the-form-you-see)

## Can I close my browser during training?

A queued training run belongs to the running workspace. Reopen training history to follow it. Stopping the pod or restarting ControlPilot can interrupt work. Browser-driven caption batches behave differently, so [save caption edits](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/tagpilot.md#save-a-dataset-you-can-train-with) before leaving.

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
