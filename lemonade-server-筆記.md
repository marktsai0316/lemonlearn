# Lemonade Server 筆記

整理日期：2026-12-26。標有「†」的內容是經驗估計或既有知識，沒有查證來源。

## 目錄

1. [Lemonade Server 是什麼](#1-lemonade-server-是什麼)
2. [Windows 安裝步驟](#2-windows-安裝步驟)
3. [Linux 安裝與支援](#3-linux-安裝與支援)
4. [硬體需求](#4-硬體需求)
5. [與 Ollama、LM Studio 比較](#5-與-ollamalm-studio-比較)
6. [生圖與生影片](#6-生圖與生影片)
7. [Project Zenith](#7-project-zenith)
8. [尚未確認的事項](#8-尚未確認的事項)
9. [來源](#9-來源)

## 1. Lemonade Server 是什麼

由 AMD 支援的開源本機 AI 伺服器，可用 GPU、NPU 或 CPU 執行模型，並提供與 OpenAI 相容的 API。許多現有程式只要改 base URL 就能串接。

- GitHub：<https://github.com/lemonade-sdk/lemonade>
- 查詢時的最新版本：v2026.52.0
- 預設連接埠：13305

## 2. Windows 安裝步驟

> **注意**：官方支援表只列 Windows 11。Windows 10 可能裝得起來，但不保證能正常使用。

1. 下載並執行 [lemonade.msi](https://github.com/lemonade-sdk/lemonade/releases/latest/download/lemonade.msi)。
2. 開新的 PowerShell 視窗，確認伺服器狀態：

   ```powershell
   lemonade status
   ```

3. 查看這台電腦支援的後端：

   ```powershell
   lemonade backends
   ```

4. 如果清單中有 `llamacpp:vulkan`，可安裝它來使用 GPU 加速：

   ```powershell
   lemonade backends install llamacpp:vulkan
   ```

5. 用小模型測試，會在瀏覽器開啟聊天介面：

   ```powershell
   lemonade run Qwen3-0.6B-GGUF
   ```

### 常用指令

| 指令 | 用途 |
|---|---|
| `lemonade list` | 列出模型 |
| `lemonade list --downloaded` | 只列出已下載的模型 |
| `lemonade pull <模型>` | 下載模型 |
| `lemonade run <模型>` | 載入模型並開啟網頁介面 |
| `lemonade load <模型>` | 載入模型，不開瀏覽器 |
| `lemonade unload <模型>` | 卸載模型 |
| `lemonade delete <模型>` | 刪除模型 |
| `lemonade --version` | 顯示 CLI 版本 |

### 串接其他程式

Base URL 為 `http://localhost:13305/v1`；部分官方整合教學使用 `/api/v1`。連接埠請以 `lemonade status` 顯示的為準。

## 3. Linux 安裝與支援

官方列出 Ubuntu 24.04+、Debian 13+、Fedora 43+、Arch、Snap 和 Docker。

**Ubuntu**

```bash
sudo add-apt-repository ppa:lemonade-team/stable
sudo apt install lemonade-server
```

**Snap**

```bash
sudo snap install lemonade-server
```

**Arch**

```bash
sudo pacman -S lemonade-server
sudo systemctl enable --now lemond
```

**Fedora**：從 [Releases](https://github.com/lemonade-sdk/lemonade/releases) 下載 RPM 後執行（Fedora 44 請把 `fc43` 改成 `fc44`）：

```bash
sudo dnf install ./lemonade-server-*-fc43.x86_64.rpm
sudo systemctl enable --now lemond
```

**Debian 13**：先啟用 `trixie-backports`，再從 Releases 下載 deb 後執行：

```bash
sudo apt install ./lemonade-server_*-debian13_amd64.deb
sudo systemctl enable --now lemond
```

### Linux 硬體支援

| 硬體 | 支援情況 |
|---|---|
| CPU | x86_64、ARM64 |
| AMD GPU | Vulkan 或 ROCm；RDNA3、RDNA4 和 Strix Halo 的 ROCm 只註明 Ubuntu |
| NVIDIA GPU | CUDA，需 Turing 或更新的架構 |
| AMD NPU | 僅 XDNA 2，例如 Ryzen AI 300/400 系列 |

### 在 Linux 使用 NPU

- 核心 7.0 以上，或在較舊的核心安裝 `amdxdna-dkms`。
- NPU 韌體 1.1.0.0 以上。
- 核心參數不能有 `amd_iommu=off`。
- LLM 只能用 FastFlowLM；`ryzenai-llm` 和 Whisper 的 NPU 版本僅限 Windows。
- Ryzen 7000/8000/200 系列是 XDNA 1，不支援。

## 4. 硬體需求

沒有獨立顯示卡也能跑，實際門檻主要看記憶體。以下以 Q4 量化估算†：

| 模型大小 | 模型檔約 | 純 CPU：系統 RAM | 用 GPU：VRAM |
|---|---|---|---|
| 1B～4B | 1～3 GB | 8 GB | 4 GB |
| 7B～9B | 4～6 GB | 16 GB | 8 GB |
| 12B～14B | 7～9 GB | 16～32 GB | 12 GB |
| 24B～32B | 14～20 GB | 32～64 GB | 24 GB |

- 上下文越長，需要的記憶體越多。
- 建議使用 SSD，並預留 20 GB 以上†。

## 5. 與 Ollama、LM Studio 比較

| | Lemonade | Ollama | LM Studio |
|---|---|---|---|
| 定位 | 針對 AMD 最佳化的伺服器 | 以命令列和 API 為主 | 桌面聊天與模型管理 |
| 授權 | 開源 | 開源（MIT）† | 主程式閉源，可免費使用† |
| AMD NPU | 支援 XDNA 2 | 官方文件未列出 | 未查到 |
| AMD GPU | Vulkan、ROCm | ROCm、Vulkan | 主要用 Vulkan† |
| NVIDIA GPU | CUDA | CUDA† | CUDA† |
| OpenAI 相容 API | 有 | 有 | 有 |
| 無介面執行 | 有 | 有 | 有（`llmster`） |

**怎麼選**

- 想用 AMD NPU：Lemonade
- 重視工具相容性和教學資源：Ollama
- 想要好用的圖形介面：LM Studio
- 使用 Windows 10：先考慮 Ollama 或 LM Studio

## 6. 生圖與生影片

### 生圖模型

| 模型 | 特點 | 授權† |
|---|---|---|
| SD-Turbo、SDXL-Turbo | 步數少、速度快 | Stability AI 自家授權，商用有條件 |
| SD-1.5、SDXL-Base-1.0 | 經典模型 | OpenRAIL 系列，可商用但有使用限制 |
| Z-Image-Turbo | 預設 1024×1024 | Apache 2.0 |
| Flux-2-Klein-4B | 可生圖和編輯圖片 | Apache 2.0 |
| Qwen-Image | 較大，需要更多記憶體 | Apache 2.0 |

> 商用前請以各模型 Hugging Face 頁面上的條款為準。

```powershell
lemonade run SDXL-Turbo
```

`sd-cpp` 引擎在 Windows 和 Linux 上可用 CPU、Vulkan、ROCm 或 CUDA。

### 生影片模型

內建清單中有影片模型，但 README 的支援表沒有影片這一項；影片 API `/v1/videos` 屬實驗性功能。

| 模型 | 說明 |
|---|---|
| Wan2.1-T2V-1.3B | 文字生成影片，832×480，約 2 秒 |
| Wan2.2-TI2V-5B | 支援圖片生成影片，1280×704 |
| Wan2.2-A14B、LTX-2.3 等 | 大型模型；清單中最大約 68 GB |

### 記憶體估計†

- SD 1.5：4～6 GB VRAM
- SDXL、Z-Image：8～12 GB VRAM
- 影片：至少 8～12 GB VRAM，大型模型需 16～24 GB 以上

認真做圖或影片時，ComfyUI 的工作流程與擴充生態更完整†。AMD 有 [ComfyUI 搭配 Z-Image Turbo 的教學](https://developer.amd.com/playbooks/comfyui-image-gen/)。

## 7. Project Zenith

Microsoft 為本機 AI 開發打造的 Windows 11 開發環境，首發硬體是 AMD Ryzen AI Halo。以下規格來自媒體報導，尚未對照官方公告。

| 項目 | 最低需求 | 首發機 Ryzen AI Halo |
|---|---|---|
| 記憶體 | 64 GB 統一記憶體 | 192 GB，另有報導提到 128 GB 版 |
| 記憶體頻寬 | 250 GB/s | 273 GB/s |
| 處理器 | 未說明 | Ryzen AI Max+ PRO 495，16 核心 |
| GPU | 未說明 | Radeon 8065S，最多可分配 160 GB |
| NPU | 未說明 | XDNA 2，55 TOPS |
| 系統 | Windows 11 | Windows 11 |

- **價格**：byteiota 報導美國 Micro Center 售價為 128 GB 版 3,999 美元、192 GB 版 7,299 美元，限門市取貨。
- **與 Lemonade 的關聯**：不是同一個產品，也不互相依賴。AMD 教學同時收錄兩者，但讀過的四篇 Zenith 報導都沒提到 Lemonade。
- **是否需要**：只用 Lemonade 不需要這種機器。它比較適合在本機跑 30B 以上的模型。

## 8. 尚未確認的事項

- Lemonade 在 Windows 10 上能否正常運作
- Lemonade 在 Windows 上是否註冊為服務（推斷不是，詳見[學習手冊第 2 章](lemonade-學習手冊.md#2-安裝)）
- Lemonade 的聊天介面能否連接其他 MCP 伺服器（它本身可作為 MCP 伺服器，詳見[學習手冊第 10 章](lemonade-學習手冊.md#10-串接其他工具)）
- Lemonade 影片 API（`/v1/videos`，實驗性）的完整請求參數
- LM Studio 是否支援 AMD NPU
- Project Zenith 的官方規格原文，以及是否預裝 Lemonade
- 三款軟體在相同硬體上的可靠速度比較

## 9. 來源

**Lemonade**

- [GitHub README](https://github.com/lemonade-sdk/lemonade)
- [Windows 安裝說明](https://lemonade-server.ai/docs/guide/install/windows/)
- [Linux 安裝說明](https://github.com/lemonade-sdk/lemonade/blob/main/docs/guide/install/linux.md)
- [Linux NPU 指南](https://lemonade-server.ai/flm_npu_linux.html)
- [CLI 文件](https://github.com/lemonade-sdk/lemonade/blob/main/docs/guide/cli.md)
- [內建模型清單](https://raw.githubusercontent.com/lemonade-sdk/lemonade/main/src/cpp/resources/server_models.json)
- [AMD Lemonade Playbook](https://developer.amd.com/playbooks/lemonade-getting-started)

**Ollama、LM Studio**

- [Ollama GPU 文件](https://docs.ollama.com/gpu)
- [LM Studio 系統需求](https://lmstudio.ai/docs/app/system-requirements)
- [LM Studio llmster 文件](https://lmstudio.ai/docs/developer/core/headless_llmster)

**Project Zenith**

- [Made By Agents](https://www.madebyagents.com/hardware/project-zenith)
- [byteiota](https://byteiota.com/amd-and-microsoft-launch-project-zenith-192-gb-local-ai-dev-box/)
- [Backend News](https://backendnews.net/amd-ryzen-ai-halo-gets-project-zenith-for-local-ai-development/)
- [PC-Tablet](https://pc-tablet.com/microsoft-introduces-project-zenith-for-high-end-developer-pcs-running-local-ai-models/194398/)
