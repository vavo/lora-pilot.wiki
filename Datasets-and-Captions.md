## Import a ZIP

Keep each image beside a text file with the same base name. For example, the top level of `robot_v1.zip` could contain these files.

```text
front.jpg
front.txt
side.jpg
side.txt
```

Choose **Datasets → Upload ZIP**. Give each revision a new archive name if you want to keep the previous dataset. Uploading the same name can replace it.

## Review before training

1. Select **Check quality** to find unreadable images, duplicates and missing captions.
2. Open **Captions** to edit the dataset in TagPilot. For the sample robot, a caption might read `pilotceramic robot on a wooden desk, side view`.
3. Check that captions describe what changes between images. A full caption count only tells you that each image has a nonempty text file.
4. Save the edits to the workspace, then open [Training](https://github.com/vavo/lora-pilot/wiki/Training).

[Dataset preparation](https://github.com/vavo/lora-pilot/blob/main/docs/user-guide/dataset-preparation.md) · [TagPilot](https://github.com/vavo/lora-pilot/blob/main/docs/components/tagpilot.md) · [Datasets 101](https://github.com/vavo/lora-pilot/blob/main/docs/getting-started/datasets-101/README.md)
