## Find a saved image

On **v2.6**, the Gallery entry opens MediaPilot. Browse the output folders and use likes, tags and folders to organize results.

On **main**, **Gallery** indexes ComfyUI and InvokeAI outputs. Use **Save to Gallery** on a Generate result, then open Gallery and sort by newest. Try one search at a time.

| Search | Matches |
| --- | --- |
| `prompt:robot` | Prompt text containing robot |
| `lora:OrangeRobot` | A recorded LoRA name |
| `model:sdxl` | A recorded base model name |
| `steps>20` | Images with more than 20 recorded steps |
| `seed=31337` | The exact seed used for the first-LoRA example |

Clear filters if an image seems missing. Files without embedded generation settings may only be searchable by name. Mark favourites or group images into collections.

## Reuse an image on main

Open the image. **Generate again** loads saved settings into Generate when available. Confirm the model and LoRA files before submitting. **Open in ComfyUI** or **Download workflow** requires a saved workflow.

**After an upgrade** the new Gallery imports MediaPilot likes as favourites and folders as collections. The media files stay in place. If an earlier MediaPilot password was configured, the Gallery may still prompt for it. [Migration notes](https://github.com/vavo/lora-pilot/wiki/Updates-and-Migration) · [Output locations](https://github.com/vavo/lora-pilot/wiki/Storage-and-Persistence)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
