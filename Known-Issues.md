## Current limitations

| Affected setup | Symptom | What to do |
| --- | --- | --- |
| v2.6 and main, browser access to Kohya on 6666 | The browser reports an unsafe port while Supervisor says RUNNING. | [Change the published and application port together](https://github.com/vavo/lora-pilot/wiki/FAQ#why-does-my-browser-block-kohya-on-port-6666). |
| ControlPilot on shared RunPod storage | Free space can be unavailable or misleading when allocation data is missing. | [Compare workspace usage with the provider allocation](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/configuration/runpod.md#read-allocation-and-usage-separately). |
| ControlPilot scheduled shutdown | Restarting the process clears the countdown. A new default leaves an existing countdown unchanged. | [Review the active timer and verify pod state](https://github.com/vavo/lora-pilot/wiki/RunPod#finish-a-session). |
| Main, FLUX.3 Image Klein Base in AI Toolkit | The trainer can look for a different filename than the downloaded weights. | Set `model.name_or_path` to the actual Base checkpoint. [File details](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/reference/supported-models.md#new-catalog-components-and-loading) |
| Main, LTX-2.3 in Diffusion Pipe | The documented path trains image and video without audio. | [Check the exact audio or video workflow](https://github.com/vavo/lora-pilot/wiki/Model-Compatibility#video) before training. |

## Reports resolved in earlier builds

- **RunPod startup overrides** — [issue #27](https://github.com/vavo/lora-pilot/issues/27) was confirmed fixed. v2.6 and main include the startup changes. Compare your image against the [startup script](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/scripts/start.sh) and [ComfyUI launcher](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/scripts/comfy.sh) if it recurs.
- **Older Gemini endpoint** — [issue #18](https://github.com/vavo/lora-pilot/issues/18) records the provider update. A new provider rejection still needs the exact model and error checked.

[Check the current issue tracker](https://github.com/vavo/lora-pilot/issues) before filing a report. Include the [build and reproduction steps](https://github.com/vavo/lora-pilot/wiki/Troubleshooting#ask-for-help).

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
