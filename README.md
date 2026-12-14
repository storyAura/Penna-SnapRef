# SnapRef 角色参考

[Penna 羽毛笔](https://github.com/storyAura/Penna)的插件:照参考图画角色。配合 ComfyUI 节点 [SnapRef](https://github.com/ArcAnima/SnapRef) 使用。

[English](README.en.md)

## 功能

- 附带「SnapRef Moss」工作流,安装后出现在 Penna 的工作流列表里。
- ComfyUI 侧栏「上传素材」里列出角色参考图,最多 4 张;对话里附上的图自动填进去。一张都不放时是普通文生图。
- 侧栏「角色参考」调参考强度和保真度;放了两张以上时可以调每张图的权重。
- Agent 按参考图的写法写提示词(只写场景、姿势和镜头),换衣服时自动调低保真度。
- 自己导入的 SnapRef 工作流同样认得,包括 Anima 版(`SnapRefSimple`)。

## 准备 ComfyUI

1. ComfyUI 0.43.0 以上。
2. 把 [comfyui_nodes/snapref_moss](https://github.com/ArcAnima/SnapRef/tree/main/comfyui_nodes/snapref_moss) 文件夹放进 `ComfyUI/custom_nodes`。LoRA 节点来自 [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)。
3. 适配器 [snapref_moss_v1_pre1.safetensors](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-PRE1) 放进 `ComfyUI/models/snapref_moss`。
4. 底模、文本编码器、VAE 来自 [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image)。
5. 重启 ComfyUI。

## 安装

「设置 → 实验性功能 → 插件」打开插件,选「从 GitHub 安装」填本仓库地址,或「从文件夹安装」选下载好的文件夹。需要 Penna 1.0.5 以上。插件只带内容,不运行程序。

## 参数

| 参数 | 范围 | 说明 |
|---|---|---|
| 参考强度 | 0–2 | 1 是标准,0 是不参考 |
| 保真度 | 0–1 | 1 保留参考图的全部细节;0.5–0.75 可以换衣服。CFG 为 1 时不起作用 |
| 图 N 权重 | 0–2 | 几张图之间各占多少 |

默认采样是 28 步、CFG 4、euler / simple。加了 8 步加速 LoRA 时改成 8 步、CFG 1。参考图带透明背景效果最好。

## 许可

本插件 MIT。SnapRef 节点和适配器是 [ArcAnima](https://github.com/ArcAnima/SnapRef) 的作品(Apache-2.0),需另行下载。
