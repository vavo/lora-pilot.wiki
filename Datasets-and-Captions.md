## Pick a starting point

**v2.6** — open **Datasets → Upload ZIP** for a prepared collection. To try the bundled example first, use [Your first LoRA](https://github.com/vavo/lora-pilot/wiki/Your-First-LoRA).

**Development build** — **New dataset** opens a page with **Images** and **Captions**. You can also open an existing dataset by selecting its row.

![Development build Datasets toolbar with search, Upload ZIP and New dataset](https://raw.githubusercontent.com/wiki/vavo/lora-pilot/images/dev-datasets.png)

| What you have | What to choose on main |
| --- | --- |
| Individual images | **My photos**. Drop images into the grid and inspect them before captioning. |
| An archive | **Upload ZIP**. Use a distinct name for each revision to avoid replacing an earlier dataset. |
| A character description | **Generate from a description**. Review the model downloads and estimates, choose a reference and inspect the three trial images before generating the rest. Save the images you want to keep. |
| A captioned collection | **Use in a new LoRA** from the dataset page, or **An existing dataset** in New LoRA. |

## Prepare a ZIP

Place matching pairs at the top level. For example, `robot_v1.zip` could contain these four files.

```text
front.jpg
front.txt
side.jpg
side.txt
```

ControlPilot uses folders such as `1_robot_v1` under `/workspace/datasets`. Keep the full folder name when comparing revisions. A separate backup protects both the images and your captions.

## Review and save

1. Choose **Check quality** to locate unreadable files, duplicate images and empty captions.
2. Open **Captions** or **Review captions** in TagPilot. Review the subject, trigger and details that vary. A side view might read `pilotceramic robot on a wooden desk, side view`.
3. Save to the workspace. Reopen the dataset and check the caption count. Full coverage means every image has text. Read a few captions to check accuracy.
4. On the development LoRA page, **Runs** waits for complete caption coverage. If a dataset belongs to multiple LoRAs, duplicate it before making changes you want to keep separate.

[TagPilot saving and recovery](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/components/tagpilot.md#save-a-dataset-you-can-train-with) · [Image generation and review](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/dataset-preparation.md#create-images-from-a-description-or-photo) · [Start training](https://github.com/vavo/lora-pilot/wiki/Training)

---

_Source check · 14 December 2026 · [v2.6](https://github.com/vavo/lora-pilot/releases/tag/v2.6) and [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
