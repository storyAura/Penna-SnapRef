# SnapRef Character Reference

A plugin for [Penna](https://github.com/storyAura/Penna) that draws a character from reference images, using the [SnapRef](https://github.com/ArcAnima/SnapRef) node for ComfyUI.

[简体中文](README.md)

## Features

- Bundles the "SnapRef Moss" workflow, added to Penna's workflow list on installation.
- Lists up to 4 character images under **Uploads** in the ComfyUI side panel; images attached in the chat fill in automatically. With no image it is plain text-to-image.
- Adjusts strength and fidelity under **Character reference**, and the weight of each image when two or more are set.
- The Agent writes prompts to suit the references (scene, pose and camera only) and lowers the fidelity when the outfit changes.
- Recognizes SnapRef workflows you import yourself, including the Anima node (`SnapRefSimple`).

## Preparing ComfyUI

1. ComfyUI 0.43.0 or newer.
2. Put [comfyui_nodes/snapref_moss](https://github.com/ArcAnima/SnapRef/tree/main/comfyui_nodes/snapref_moss) into `ComfyUI/custom_nodes`. The LoRA node comes from [rgthree-comfy](https://github.com/rgthree/rgthree-comfy).
3. Put the adapter [snapref_moss_v1_pre1.safetensors](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-PRE1) into `ComfyUI/models/snapref_moss`.
4. Get the base model, text encoder and VAE from [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image).
5. Restart ComfyUI.

## Installation

Switch on **Plugins** in **Settings → Experimental**, then use **Install from GitHub** with this repository's address, or **Install from folder** with a downloaded copy. Requires Penna 1.0.5 or newer. The plugin contains content only and runs no program.

## License

MIT. The SnapRef node and adapter are by [ArcAnima](https://github.com/ArcAnima/SnapRef) (Apache-2.0) and are downloaded separately.
