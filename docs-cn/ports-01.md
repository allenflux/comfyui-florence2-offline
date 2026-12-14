# ComfyUI-Florence2 · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [DownloadAndLoadFlorence2Lora](#node-1) | `DownloadAndLoadFlorence2Lora` | 1 / 0 | `PEFTLORA` |
| [DownloadAndLoadFlorence2Model](#node-2) | `DownloadAndLoadFlorence2Model` | 2 / 2 | `FL2MODEL` |
| [Florence2ModelLoader](#node-3) | `Florence2ModelLoader` | 2 / 2 | `FL2MODEL` |
| [Florence2Run](#node-4) | `Florence2Run` | 5 / 6 | `IMAGE` · `MASK` · `STRING` … |

<a name="node-1"></a>

### DownloadAndLoadFlorence2Lora

工作流标识 `DownloadAndLoadFlorence2Lora`　·　菜单 `Florence2`

```mermaid
flowchart LR
    N["DownloadAndLoadFlorence2Lora"]
    A["model · COMBO"] -->|必填| N
    N -->|输出| Z["lora · PEFTLORA"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 输出 1 | `lora` | `PEFTLORA` | — |

<a name="node-2"></a>

### DownloadAndLoadFlorence2Model

工作流标识 `DownloadAndLoadFlorence2Model`　·　菜单 `Florence2`

```mermaid
flowchart LR
    N["DownloadAndLoadFlorence2Model"]
    A["model · COMBO<br/>precision · COMBO"] -->|必填| N
    B["lora · PEFTLORA<br/>convert_to_safetensors · BOOLEAN"] -->|可选| N
    N -->|输出| Z["florence2_model · FL2MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| 可选 | `lora` | `PEFTLORA` | — |
| 可选 | `convert_to_safetensors` | `BOOLEAN` | 布尔值 |
| 输出 1 | `florence2_model` | `FL2MODEL` | — |

<a name="node-3"></a>

### Florence2ModelLoader

工作流标识 `Florence2ModelLoader`　·　菜单 `Florence2`

```mermaid
flowchart LR
    N["Florence2ModelLoader"]
    A["model · COMBO<br/>precision · COMBO"] -->|必填| N
    B["lora · PEFTLORA<br/>convert_to_safetensors · BOOLEAN"] -->|可选| N
    N -->|输出| Z["florence2_model · FL2MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `COMBO` | 下拉选项 |
| 必填 | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| 可选 | `lora` | `PEFTLORA` | — |
| 可选 | `convert_to_safetensors` | `BOOLEAN` | 布尔值 |
| 输出 1 | `florence2_model` | `FL2MODEL` | — |

<a name="node-4"></a>

### Florence2Run

工作流标识 `Florence2Run`　·　菜单 `Florence2`

```mermaid
flowchart LR
    N["Florence2Run"]
    A["image · IMAGE<br/>florence2_model · FL2MODEL<br/>text_input · STRING<br/>task · COMBO<br/>另有 1 项"] -->|必填| N
    B["keep_model_loaded · BOOLEAN<br/>max_new_tokens · INT<br/>num_beams · INT<br/>do_sample · BOOLEAN<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>mask · MASK<br/>caption · STRING<br/>data · JSON"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `florence2_model` | `FL2MODEL` | — |
| 必填 | `text_input` | `STRING` | 文本 |
| 必填 | `task` | `COMBO` | 下拉选项 |
| 必填 | `fill_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `keep_model_loaded` | `BOOLEAN` | 布尔值 |
| 可选 | `max_new_tokens` | `INT` | 1 ～ 4096 |
| 可选 | `num_beams` | `INT` | 1 ～ 64 |
| 可选 | `do_sample` | `BOOLEAN` | 布尔值 |
| 可选 | `output_mask_select` | `STRING` | 文本 |
| 可选 | `seed` | `INT` | 整数 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |
| 输出 3 | `caption` | `STRING` | 文本 |
| 输出 4 | `data` | `JSON` | — |

[返回节点索引](../README.md#catalog)
