# SnapRef Character Reference

A plugin for [Penna](https://github.com/storyAura/Penna) that draws characters and art styles from reference images, using the [SnapRef](https://github.com/ArcAnima/SnapRef) node for ComfyUI.

[简体中文](README.md)

## Features

- Bundles the "SnapRef Moss" workflow, added to Penna's workflow list on installation.
- Takes up to 8 reference images under **Uploads** in the ComfyUI side panel, with a new slot after each one; images attached in the chat fill in automatically. With no image it is plain text-to-image.
- **Character & style reference** in the side panel sets the mode (Character, Style, Character & Style, or Mix with a role per image), whether the images show one character or one person each, and the strength and fidelity. With two or more images, each has its own weight.
- Supports both the v1 and v4 adapters: switch on the SnapRef row under **Models**, and the options change to what that version offers. Your choices return when you switch back.
- The Agent writes prompts to suit the mode, switches it when asked in the chat ("use this art style", "these are two people"), and lowers the fidelity when the outfit changes.
- Recognizes SnapRef workflows you import yourself, including the Anima node (`SnapRefSimple`, character reference).

## v1 and v4

| | v1 | v4 |
|---|---|---|
| Character | ✓ | ✓ |
| Style, Character & Style, Mix | | ✓ |
| One person per image (2–4 people) | | ✓ |
| Separate character and style strength | | ✓ |

## Preparing ComfyUI

1. ComfyUI 0.43.0 or newer.
2. Put [comfyui_nodes/snapref_moss](https://github.com/ArcAnima/SnapRef/tree/main/comfyui_nodes/snapref_moss) (4.1.0 or newer) into `ComfyUI/custom_nodes`. The LoRA node comes from [rgthree-comfy](https://github.com/rgthree/rgthree-comfy).
3. Put an adapter into `ComfyUI/models/snapref_moss`: [v4](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4) (`snapref_moss_v4.safetensors`, 2.91 GB, or `snapref_moss_v4_fp8.safetensors`, 740 MB) or [v1](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-PRE1). The workflow starts with `snapref_moss_v4.safetensors`; choose another file under **Models** in the side panel. Keep the original file names: the plugin recognizes v1 by `v1_` in the name.
4. Get the base model, text encoder and VAE from [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image).
5. Restart ComfyUI.

## Installation

In **Settings → Plugins**, use **Install from GitHub** with this repository's address, or **Install from folder** with a downloaded copy. Requires Penna 1.0.5 or newer; the mode options require 1.0.5-261223-1-dev or newer. The plugin contains content only and runs no program.

## License

MIT. The SnapRef node and adapter are by [ArcAnima](https://github.com/ArcAnima/SnapRef) (Apache-2.0) and are downloaded separately.
