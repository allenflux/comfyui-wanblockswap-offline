<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Wan BlockSwap · 调整模型块交换数量，控制显存占用"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a></p>

为原生 Wan 模型设置在 CPU 与 GPU 之间交换的模型块数量。显存紧张时可逐步增加交换量，同时观察主机内存占用和每步采样耗时。

## 使用示例

![加载原生视频模型 → 设置交换块数量 → 用同一参数采样 → 比较显存与耗时](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.4**　·　**1** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-wanblockswap-offline@1.0.4 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **WanVideoBlockSwap (Local)**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [WanVideoBlockSwap (Local)](#node-1) | `WanBlockSwapLocal` | 5 / 0 | `MODEL` |

<a name="node-1"></a>

### WanVideoBlockSwap (Local)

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

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
