# Florence-2 · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [DownloadAndLoadFlorence2Lora](#node-1) | `DownloadAndLoadFlorence2Lora` | 1 / 0 | `PEFTLORA` |
| [DownloadAndLoadFlorence2Model](#node-2) | `DownloadAndLoadFlorence2Model` | 2 / 2 | `FL2MODEL` |
| [Florence2ModelLoader](#node-3) | `Florence2ModelLoader` | 2 / 2 | `FL2MODEL` |
| [Florence2Run](#node-4) | `Florence2Run` | 5 / 6 | `IMAGE` · `MASK` · `STRING` … |

<a name="node-1"></a>

### DownloadAndLoadFlorence2Lora

Workflow ID `DownloadAndLoadFlorence2Lora` · Menu `Florence2`

![DownloadAndLoadFlorence2Lora · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Output 1 | `lora` | `PEFTLORA` | — |

<a name="node-2"></a>

### DownloadAndLoadFlorence2Model

Workflow ID `DownloadAndLoadFlorence2Model` · Menu `Florence2`

![DownloadAndLoadFlorence2Model · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| Optional | `lora` | `PEFTLORA` | — |
| Optional | `convert_to_safetensors` | `BOOLEAN` | Boolean |
| Output 1 | `florence2_model` | `FL2MODEL` | — |

<a name="node-3"></a>

### Florence2ModelLoader

Workflow ID `Florence2ModelLoader` · Menu `Florence2`

![Florence2ModelLoader · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `COMBO` | Dropdown |
| Required | `precision` | `COMBO` | `fp16` / `bf16` / `fp32` |
| Optional | `lora` | `PEFTLORA` | — |
| Optional | `convert_to_safetensors` | `BOOLEAN` | Boolean |
| Output 1 | `florence2_model` | `FL2MODEL` | — |

<a name="node-4"></a>

### Florence2Run

Workflow ID `Florence2Run` · Menu `Florence2`

![Florence2Run · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `florence2_model` | `FL2MODEL` | — |
| Required | `text_input` | `STRING` | Text |
| Required | `task` | `COMBO` | Dropdown |
| Required | `fill_mask` | `BOOLEAN` | Boolean |
| Optional | `keep_model_loaded` | `BOOLEAN` | Boolean |
| Optional | `max_new_tokens` | `INT` | 1 to 4096 |
| Optional | `num_beams` | `INT` | 1 to 64 |
| Optional | `do_sample` | `BOOLEAN` | Boolean |
| Optional | `output_mask_select` | `STRING` | Text |
| Optional | `seed` | `INT` | Integer |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |
| Output 3 | `caption` | `STRING` | Text |
| Output 4 | `data` | `JSON` | — |

[Node index](nodes.md)
