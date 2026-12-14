## Before downloading

Look up the **exact variant** in [Model compatibility](https://github.com/vavo/lora-pilot/wiki/Model-Compatibility). For FLUX.1 dev training, for example, the guided recipe expects the diffusion model, autoencoder, CLIP-L and a full FP16 T5 encoder. A smaller inference encoder can leave training blocked.

## Install a model

1. In **Models**, open the catalog. On the development build, choose **Add new models**, filter by family and select the model.
2. Read the required files. Check the disk estimate against your [workspace storage](https://github.com/vavo/lora-pilot/wiki/Storage-and-Persistence). For gated files, request access on the model's Hugging Face page and save a token from the same account in Settings.
3. Download the required components. In **Installed**, follow progress and check the paths under `/workspace/models`. A queued download is still pending.
4. Return to [Training](https://github.com/vavo/lora-pilot/wiki/Training) or [Generate](https://github.com/vavo/lora-pilot/wiki/Generation-and-Comparison) and check that the selected workflow sees the model.

For the bundled **LTX-2.5** and **MiniMax H3** graphs, pick text-to-video or image-to-video first. **Review installation → Download missing files** reuses shared components. An imported graph can require different files or custom nodes.

## A model is still missing

Run these in the container. Check the active catalog before downloading another copy.

```bash
models where
df -h /workspace/models
```

- **Access denied** — check account approval as well as the token.
- **Download interrupted** — inspect Installed and retry missing files. A ControlPilot restart can clear the download queue.
- **File already exists** — compare the expected destination and size with the installed file. Check that the trainer expects that format.

[Installation checks](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/model-management.md#understand-what-the-file-checks-establish) · [Custom manifests](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/model-management.md#keep-the-catalog-and-destinations-clear) · [Failed downloads](https://github.com/vavo/lora-pilot/blob/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63/docs/user-guide/model-management.md#diagnose-a-failed-download-or-catalog-load)

---

_Source check · 14 December 2026 · [main at 730c1ea](https://github.com/vavo/lora-pilot/commit/730c1eac2e10c1f2fc25960f0bcc4b94988c4d63)_
