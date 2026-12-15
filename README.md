# Florence-2

简体中文 · [English](README.en.md)

## 简介

用 Florence-2 为图片生成描述、定位对象或识别文字。

**主要功能**

- 生成整图描述或逐区域描述
- 支持文字识别、目标定位与蒙版输出
- 可在多次任务之间保留已加载的模型

<details>
<summary>常用参数的可选值</summary>

- [Florence2ModelLoader](docs-cn/ports-01.md#node-3) · `precision`  
  `fp16` · `bf16` · `fp32`

</details>

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>为图片生成文字描述</summary>

相关节点　[Florence2ModelLoader](docs-cn/ports-01.md#node-3) · [Florence2Run](docs-cn/ports-01.md#node-4)

![为图片生成文字描述](docs-cn/art/workflow.svg)

![Florence2ModelLoader 接线图](docs-cn/art/node-003.svg)

</details>

## ComfyUI 工作流

在画布上添加 [Florence2ModelLoader](docs-cn/ports-01.md#node-3)。

单独加载 Florence-2 模型，再将图片接入任务节点。需要同时生成描述、定位物体和识别文字时，可以让不同任务共用已加载的模型。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-florence2-offline@1.1.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Florence2Run`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-florence2-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-Florence2](https://github.com/kijai/ComfyUI-Florence2) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`4` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `2` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
