# Wan BlockSwap

简体中文 · [English](README.en.md)

## 简介

为原生 Wan 模型设置在 CPU 与 GPU 之间交换的模型块数量。

**主要功能**

- 用 `blocks_to_swap` 指定换出显存的模型块数量
- 独立控制图像和文本嵌入的卸载
- 可通过 `use_non_blocking` 启用非阻塞传输

<a name="catalog"></a>

[查看参数与接线图](#ports)

## 示例

<details>
<summary>调整模型块交换量以节省显存</summary>

相关节点　[WanVideoBlockSwap (Local)](#node-1)

![调整模型块交换量以节省显存](docs-cn/art/workflow.svg)

![WanVideoBlockSwap (Local) 接线图](docs-cn/art/node-001.svg)

</details>

<details>
<summary>为 Wan 图生视频设置换出层数</summary>

![为 Wan 图生视频设置换出层数](samples/comfy_usage.png)

</details>

## ComfyUI 工作流

在画布上添加 [WanVideoBlockSwap (Local)](#node-1)。

按需要在显卡和主机内存之间调度 Wan 模型块。显存紧张时逐步增加交换的模块数量，同时记录主机内存占用和每步采样时间。

[为 Wan 图生视频设置换出层数 · JSON](samples/example_workflow.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-wanblockswap-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `WanVideoBlockSwap (Local)`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

<a name="ports"></a>

## 参数与接线图

<a name="node-1"></a>

<details>
<summary>WanVideoBlockSwap (Local)</summary>

工作流标识 `WanBlockSwapLocal`　·　菜单 `ComfyUI-wanBlockswap`

![WanVideoBlockSwap (Local) · 接线图](docs-cn/art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `blocks_to_swap` | `INT` | 0 ～ 40 |
| 必填 | `offload_img_emb` | `BOOLEAN` | 布尔值 |
| 必填 | `offload_txt_emb` | `BOOLEAN` | 布尔值 |
| 必填 | `use_non_blocking` | `BOOLEAN` | 布尔值 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

</details>

---

[打包说明](PACKAGING.md)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-wanblockswap-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-wanBlockswap](https://github.com/orssorbit/ComfyUI-wanBlockswap) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
