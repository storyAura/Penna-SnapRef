# SnapRef 角色参考

[Penna 羽毛笔](https://github.com/storyAura/Penna)的插件:照参考图画角色和画风。配合 ComfyUI 节点 [SnapRef](https://github.com/ArcAnima/SnapRef) 使用。

[English](README.en.md)

## 功能

- 附带「SnapRef Moss」工作流,安装后出现在 Penna 的工作流列表里。
- ComfyUI 侧栏「上传素材」里放参考图,最多 8 张,放一张多出一格;对话里附上的图自动填进去。一张都不放时是普通文生图。
- 侧栏「角色 / 画风参考」选参考模式(角色、画风、角色+画风、每张图单独定),选几张图是同一个角色还是一张图一个人,调参考强度和保真度;放了两张以上时可以调每张图的权重和用途。
- 自动认 v1 和 v4 适配器:在侧栏「模型」的 SnapRef 一行切换,选项换成那一版能用的,换回来时原来选的还在。
- Agent 按参考模式写提示词,在对话里说「照这个画风」「这是两个人」即可切换,换衣服时自动调低保真度。
- 自己导入的 SnapRef 工作流同样认得,包括 Anima 版(`SnapRefSimple`,角色参考)。

## v1 和 v4

| | v1 | v4 |
|---|---|---|
| 参考角色 | ✓ | ✓ |
| 参考画风、角色+画风、每张图单独定 | | ✓ |
| 一张图一个人(2–4 人) | | ✓ |
| 角色强度、画风强度分开调 | | ✓ |

## 准备 ComfyUI

1. ComfyUI 0.43.0 以上。
2. 把 [comfyui_nodes/snapref_moss](https://github.com/ArcAnima/SnapRef/tree/main/comfyui_nodes/snapref_moss) 文件夹(4.1.0 以上)放进 `ComfyUI/custom_nodes`。LoRA 节点来自 [rgthree-comfy](https://github.com/rgthree/rgthree-comfy)。
3. 适配器放进 `ComfyUI/models/snapref_moss`:[v4](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4)(`snapref_moss_v4.safetensors` 2.91 GB,或 `snapref_moss_v4_fp8.safetensors` 740 MB),或 [v1](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-PRE1)。工作流默认用 `snapref_moss_v4.safetensors`,用别的文件时在侧栏「模型」里换。文件名保留原样,插件按名字里的 `v1_` 认 v1。
4. 底模、文本编码器、VAE 来自 [Comfy-Org/MOSS-Image](https://huggingface.co/Comfy-Org/MOSS-Image)。
5. 重启 ComfyUI。

## 安装

在「设置 → 插件」选「从 GitHub 安装」填本仓库地址,或「从文件夹安装」选下载好的文件夹。需要 Penna 1.0.5 以上;参考模式这些选项需要 1.0.5-261223-1-dev 以上。插件只带内容,不运行程序。

## 参数

| 参数 | 范围 | 说明 |
|---|---|---|
| 参考模式 | 四种 | 角色、画风、角色+画风、每张图单独定(v4) |
| 人物 | 两种 | 同一个角色,或一张图一个人(v4) |
| 参考强度 | 0–2 | 1 是标准,0 是不参考 |
| 保真度 | 0–1 | 1 保留参考图的全部细节;0.5–0.75 可以换衣服。CFG 为 1 时不起作用 |
| 角色强度、画风强度 | 0–2 | 参考模式是角色+画风、每张图单独定时有(v4) |
| 图 N 用途 | 三种 | 角色、画风、角色+画风;参考模式是每张图单独定时有(v4) |
| 图 N 权重 | 0–2 | 几张图之间各占多少 |

默认采样是 28 步、CFG 4、euler / simple。加了 8 步加速 LoRA 时改成 8 步、CFG 1。角色图带透明背景效果最好。

## 许可

本插件 MIT。SnapRef 节点和适配器是 [ArcAnima](https://github.com/ArcAnima/SnapRef) 的作品(Apache-2.0),需另行下载。
