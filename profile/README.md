<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/quickagent-lab/.github/main/profile/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/quickagent-lab/.github/main/profile/banner-light.svg">
    <img alt="QuickAgent Lab — Pure-Rust AI-Native Infrastructure" src="https://raw.githubusercontent.com/quickagent-lab/.github/main/profile/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/quickagent-lab/quickagent"><img alt="QuickAgent" src="https://img.shields.io/badge/Flagship-QuickAgent%20Desktop-10b981?style=for-the-badge"></a>
  <a href="https://github.com/quickagent-lab/hermitCrab"><img alt="HermitCrab" src="https://img.shields.io/badge/Brain-HermitCrab%207MB-0284c7?style=for-the-badge"></a>
  <a href="https://github.com/quickagent-lab/quick3d"><img alt="Quick3D" src="https://img.shields.io/badge/3D-Quick3D%20WGSL-6366f1?style=for-the-badge"></a>
  <a href="https://github.com/quickagent-lab/quickoffice"><img alt="QuickOffice" src="https://img.shields.io/badge/Office-QuickOffice%20Pure--Rust-d97706?style=for-the-badge"></a>
  <a href="https://github.com/quickagent-lab/quickdicom"><img alt="QuickDICOM" src="https://img.shields.io/badge/Medical-QuickDICOM%203D-0891b2?style=for-the-badge"></a>
</p>

---

### What We Build · 我们正在重新定义本地 AI 基础设施

Most AI tools today are thin Electron wrappers around chat boxes, burning 30 turns of fragile JSON tool calls and stuffing dumb Top-K vector chunks into an LLM prompt.

**QuickAgent Lab** builds the entire stack from first principles in **100% Pure Rust**:

- **CodeAct Execution (`QuickAgent`)** — Agents orchestrate tools, loops, verification, and multi-document pipelines inside a **resumable embedded JS-VM** (`Context-as-Code`), guarded by an **Autonomous Observer** that prevents infinite loops and drives long-horizon tasks.
- **Reasoning-Native Memory (`HermitCrab`)** — Beyond static vector RAG: a **780 KB non-Transformer operator reasoning brain** (zero Softmax, zero wide FFN, ~7 MB total, ~2.8 ms pure CPU) paired with external SQLite WAL memory to infer missing premises (`q_gap`), recompose multi-hop relations, and verify contradictions before the LLM spends a single token.
- **Zero-Dependency Native Engines (`Quick3D` & `QuickOffice`)** — Pure-Rust 3D modeling + WGSL GPU path tracing (zero Blender) and native Word/Excel/SVG-to-PPTX/PDF engines (zero LibreOffice / zero Python), shipped both inside QuickAgent Desktop and as **standalone MCP + CLI + JS-VM binaries** for Claude Code, Cursor, Codex, and Trae.

> **用代码编排任务，用算子小脑做主动推理记忆，用纯 Rust 原生引擎赋能一切创作。**

---

### Open-Source Ecosystem · 开源矩阵

| Project | Role | Highlights | License |
| --- | --- | --- | --- |
| [**QuickAgent**](https://github.com/quickagent-lab/quickagent) | **Flagship Local AI Agent & Desktop Workbench** | Zero-Electron Rust (`Iced` + `WGPU`), CodeAct JS-VM, Context-as-Code event-tree rewind, Blueprint + Autonomous Observer, built-in 3D / Office / Design / DB / SSH / Medical / Retro studios | AGPL-3.0 |
| [**HermitCrab (寄居蟹)**](https://github.com/quickagent-lab/hermitCrab) | **Non-Transformer Tiny Reasoning Brain** | `780 KB` `8×8` non-commutative operator brain (`HCOM1`), no Softmax / no wide FFN, decoupled perception + SQLite WAL continual memory, readable `nested_q_expr`, `~7 MB` / `~2.8 ms` pure CPU Rust | AGPL-3.0 / Commercial |
| [**Quick3D**](https://github.com/quickagent-lab/quick3d) | **Zero-Blender AI 3D & GPU Path Tracer** | Single native binary (MCP + CLI + JS-VM), 13 deterministic semantic selectors, exact BVH geometry & contact linter, WGSL GPU path tracer + AOV denoiser, `.glb` / `.obj` / `.q3d` | Apache-2.0 |
| [**QuickOffice**](https://github.com/quickagent-lab/quickoffice) | **Zero-Office Pure-Rust Document Engine** | Single native binary (MCP + CLI + JS-VM) for **Word (`.docx`)**, **Excel (`.xlsx` live formulas)**, **PowerPoint (`.pptx` + SVG-to-Native-PPTX compiler)**, and **PDF (`.pdf`)** | Apache-2.0 |
| [**QuickDICOM**](https://github.com/quickagent-lab/quickdicom) | **Zero-VTK/ITK DICOM & WGPU 3D Volume Engine** | 16-bit HU DICOM, 2×2 MPR/MIP, **WGPU 3D-texture real-time ray marching**, **Surface Nets STL/GLB export bridged to Quick3D**, Anatomical `A/P/L/R/S/I` cube (`qa-3d-iced`), PHI anonymization & MCP Server | Apache-2.0 |

---

### How the Stack Fits Together · 生态咬合架构

```mermaid
flowchart TB
  subgraph Clients["Any AI Agent · 任意 AI 客户端"]
    CC["Claude Code / Cursor / Codex / Trae"]
    QA["QuickAgent Desktop (Zero-Electron Rust · Iced + WGPU)"]
  end

  subgraph Core["Next-Gen Agent Paradigm · 下一代 Agent 范式"]
    VM["CodeAct Resumable JS-VM & Context-as-Code"]
    OBS["Blueprint Graph & Autonomous Observer"]
    HC["HermitCrab (7MB Pure-CPU Non-Transformer Reasoning Memory)"]
  end

  subgraph Engines["Standalone Pure-Rust MCP / CLI / JS-VM Engines · 独立引擎"]
    Q3D["Quick3D (Parametric 3D · BVH Lint · WGSL Path Tracer)"]
    QOF["QuickOffice (Word · Excel · SVG→PPTX · PDF)"]
    QDM["QuickDICOM (DICOM · WGPU 3D Volume · Surface Nets STL/GLB)"]
  end

  QA --> VM
  QA --> OBS
  QA --> HC
  VM --> Q3D
  VM --> QOF
  VM --> QDM
  QDM -- "MeshData / Camera3D / qa-3d-iced" --> Q3D
  CC -- "MCP / CLI / JS-VM" --> Q3D
  CC -- "MCP / CLI / JS-VM" --> QOF
  CC -- "MCP / CLI" --> QDM
```

---

### Live Visual Showcase · 实拍界面与渲染成图

#### QuickAgent Desktop — CodeAct Agent, Blueprint & Interactive Studio 3D
| QuickAgent Native Workspace | Blueprint & Autonomous Observer | Studio 3D (`Quick3D` Engine Live UI) |
| :---: | :---: | :---: |
| ![QuickAgent Workspace](https://raw.githubusercontent.com/quickagent-lab/quickagent/feat/context-as-code-v2/docs/assets/showcase/hero-overview.png) | ![Blueprint Observer](https://raw.githubusercontent.com/quickagent-lab/quickagent/feat/context-as-code-v2/docs/assets/showcase/workbench-blueprint.png) | ![Studio 3D UI](https://raw.githubusercontent.com/quickagent-lab/quick3d/main/assets/showcase/studio_ui.png) |

#### Quick3D — 1-Turn JS-VM Parametric Modeling → WGSL GPU Path Tracing
| Nordic Brass Desk Lamp | Celadon Tea Set & Glass Pitcher | Minimalist Pavilion |
| :---: | :---: | :---: |
| ![Desk Lamp](https://raw.githubusercontent.com/quickagent-lab/quick3d/main/assets/showcase/desk_lamp.png) | ![Tea Set](https://raw.githubusercontent.com/quickagent-lab/quick3d/main/assets/showcase/tea_set.png) | ![Pavilion](https://raw.githubusercontent.com/quickagent-lab/quick3d/main/assets/showcase/pavilion.png) |

#### QuickOffice — Pure-Rust Word, Excel, PowerPoint & PDF Studios
| Word Studio (`.docx`) | Excel Studio (`.xlsx`) |
| :---: | :---: |
| ![Word Studio](https://raw.githubusercontent.com/quickagent-lab/quickoffice/main/assets/showcase/word_studio.png) | ![Excel Studio](https://raw.githubusercontent.com/quickagent-lab/quickoffice/main/assets/showcase/excel_studio.png) |
| **PowerPoint Studio (`.pptx` + SVG Compiler)** | **PDF Studio (`.pdf`)** |
| ![PPT Studio](https://raw.githubusercontent.com/quickagent-lab/quickoffice/main/assets/showcase/ppt_studio.png) | ![PDF Studio](https://raw.githubusercontent.com/quickagent-lab/quickoffice/main/assets/showcase/pdf_studio.png) |

#### QuickDICOM — Real `LIDC-IDRI-0068` (`512×512×261`) Pure-Rust 4× MSAA Clinical Studio & Mini QuickAgent
| Desktop Clinical Studio + Mini QuickAgent | Clinical Coral 4× MSAA + 3D Callouts | Exploded Anatomy + Emerald CT Slice Plane |
| :---: | :---: | :---: |
| ![QuickDICOM UI](https://raw.githubusercontent.com/quickagent-lab/quickdicom/main/assets/showcase/ui_mini_agent.png) | ![Thorax X-Ray](https://raw.githubusercontent.com/quickagent-lab/quickdicom/main/assets/showcase/thorax_xray_annotated.png) | ![Thorax Exploded](https://raw.githubusercontent.com/quickagent-lab/quickdicom/main/assets/showcase/thorax_exploded_layers.png) |

---

<p align="center">
  <strong>Built in Rust · Local-First · Open Source</strong><br/>
  Explore our flagship <a href="https://github.com/quickagent-lab/quickagent">QuickAgent</a> or plug <a href="https://github.com/quickagent-lab/quick3d">Quick3D</a> &amp; <a href="https://github.com/quickagent-lab/quickoffice">QuickOffice</a> into your favorite AI agent today.
</p>
