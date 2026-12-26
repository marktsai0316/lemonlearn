# Lemonade Server 學習手冊

從安裝、第一次對話，到用 API 開發自己的應用程式。

- 整理日期：2026-12-26，當時最新版為 v2026.52.0
- 內容依官方文件整理，**範例尚未在本機實際執行過**
- 標有「†」的是經驗建議或一般知識，並非出自 Lemonade 官方文件
- 安裝其他 Linux 發行版、軟體比較和 Project Zenith，請看 [lemonade-server-筆記.md](lemonade-server-筆記.md)

## 目錄

1. [認識 Lemonade](#1-認識-lemonade)
2. [安裝](#2-安裝)
3. [第一次使用](#3-第一次使用)
4. [圖形介面](#4-圖形介面)
5. [選擇與管理模型](#5-選擇與管理模型)
6. [後端與效能](#6-後端與效能)
7. [設定](#7-設定)
8. [使用 API](#8-使用-api)
9. [圖片、語音與影片](#9-圖片語音與影片)
10. [串接其他工具](#10-串接其他工具)
11. [區域網路與安全](#11-區域網路與安全)
12. [疑難排解](#12-疑難排解)
13. [更新與移除](#13-更新與移除)
14. [練習路線](#14-練習路線)
15. [指令速查表](#15-指令速查表)
16. [官方文件](#16-官方文件)

---

## 1. 認識 Lemonade

Lemonade 是由 AMD 支援的開源本機 AI 伺服器。它在你的電腦上載入模型，再透過網頁介面、命令列或 API 提供使用。

```text
你的程式 / 網頁介面 / 命令列
            │  HTTP API（預設連接埠 13305）
            ▼
     Lemonade Server
            │  依模型選擇後端
            ▼
 llama.cpp、FastFlowLM、sd-cpp、whisper.cpp…
            │
            ▼
      CPU / GPU / NPU
```

### 能做什麼

| 功能 | 範例模型 |
|---|---|
| 文字對話 | `Qwen3-0.6B-GGUF` |
| 圖片生成 | `SD-Turbo`、`SDXL-Turbo` |
| 圖片編輯 | `Flux-2-Klein-4B` |
| 語音轉文字 | `Whisper-Tiny` |
| 文字轉語音 | `kokoro-v1` |
| 文字向量（嵌入） | `nomic-embed-text-v1-GGUF` |
| 影片生成（實驗性） | `Wan2.1-T2V-1.3B` |

### 名詞解釋

| 名詞 | 意思 |
|---|---|
| 模型（model） | 實際產生內容的 AI 檔案 |
| 後端（backend） | 在特定硬體上執行模型的方式，例如 `vulkan`、`rocm`、`cpu` |
| Recipe | 執行模型的引擎，例如 `llamacpp`、`flm`、`sd-cpp` |
| GGUF | llama.cpp 使用的模型檔格式 |
| 量化 | 降低數值精度來縮小模型；`Q4_K_M` 是常見的平衡選擇† |
| 上下文（context） | 模型一次能處理的內容長度，越長越耗記憶體 |
| Token | 模型處理文字的單位 |

### 優點與限制

- **優點**：模型在本機執行時，內容不必送到雲端，沒有按量計費，也能離線使用。
- **限制**：小模型的能力不如大型雲端模型，速度和可用模型大小受硬體限制。
- **注意**：Lemonade 也能設定雲端供應商。使用雲端模型時，內容會送到該供應商。

---

## 2. 安裝

### Windows

> 官方支援表只列 Windows 11。Windows 10 可能裝得起來，但不保證能正常使用。

1. 下載並執行 [lemonade.msi](https://github.com/lemonade-sdk/lemonade/releases/latest/download/lemonade.msi)。
2. 安裝完成後，開**新的** PowerShell 視窗。
3. 確認版本與狀態：

```powershell
lemonade --version
```

```powershell
lemonade status
```

官方文件說明，安裝後伺服器會隨作業系統自動啟動。

#### 它是 Windows 服務嗎？

應該不是。官方文件沒有明說，但重新啟動的方式是結束程式後從開始功能表開啟，設定檔也放在使用者資料夾，因此推斷它是附系統匣圖示的背景程式。

| | Windows | Linux（deb、rpm、Arch） |
|---|---|---|
| 執行方式 | 背景程式加系統匣圖示（推斷） | systemd 服務 `lemond` |
| 重新啟動 | 結束後從開始功能表開啟 | `sudo systemctl restart lemond` |

如果 Windows 重開機後沒人登入，Lemonade 可能不會執行。要當成全天候的伺服器，Linux 較合適。

安裝後可以自行確認。沒有輸出，就表示沒有名稱含「lemon」的 Windows 服務：

```powershell
Get-Service | Where-Object { $_.Name -match 'lemon' -or $_.DisplayName -match 'lemon' }
```

### Ubuntu

```bash
sudo add-apt-repository ppa:lemonade-team/stable
sudo apt install lemonade-server
lemonade status
```

---

## 3. 第一次使用

### 步驟一：看看電腦支援什麼

```powershell
lemonade backends
```

### 步驟二：執行一個小模型

```powershell
lemonade run Qwen3-0.6B-GGUF
```

模型載入後，瀏覽器會開啟網頁介面。試著輸入：

> 用三句話介紹你自己。

這個模型很小，適合確認安裝成功，回答品質則有限。

### 步驟三：在終端機聊天

```powershell
lemonade chat Qwen3-0.6B-GGUF
```

### 步驟四：釋放記憶體

```powershell
lemonade unload Qwen3-0.6B-GGUF
```

---

## 4. 圖形介面

開啟方式：

- **瀏覽器**：前往 <http://localhost:13305>
- **Windows**：在系統匣的檸檬圖示上選擇 **Open Lemonade App**

| 分頁 | 用途 |
|---|---|
| Chat | 與模型對話 |
| Models | 搜尋、下載和設定模型 |
| Backends | 安裝和管理後端 |
| Apps | 查看可搭配的應用程式 |
| Monitor | 查看效能、遙測和日誌 |
| Settings | 設定伺服器連線等選項 |

按 `Ctrl+K` 可搜尋。要讓某個模型的載入設定長期生效，請在 **Models > Configuration** 按儲存。

---

## 5. 選擇與管理模型

### 依記憶體選擇†

以下以 Q4 量化估算：

| VRAM，或純 CPU 時的系統 RAM | 建議大小 |
|---|---|
| 4 GB VRAM／8 GB RAM | 1B～4B |
| 8 GB VRAM／16 GB RAM | 7B～9B |
| 12 GB VRAM／32 GB RAM | 12B～14B |
| 24 GB VRAM／64 GB RAM | 24B～32B |

官方建議的估算方式是：**模型檔大小，再加約 2～4 GB** 給 KV 快取和執行環境。

### 查看、下載、刪除

```powershell
lemonade list
```

```powershell
lemonade list --downloaded
```

```powershell
lemonade pull Qwen3-0.6B-GGUF
```

```powershell
lemonade delete Qwen3-0.6B-GGUF
```

### 從 Hugging Face 下載

不指定量化時，會出現選單：

```powershell
lemonade pull unsloth/Qwen3-8B-GGUF
```

直接指定量化：

```powershell
lemonade pull unsloth/Qwen3-8B-GGUF:Q4_K_M
```

需要授權的模型，要先在 Hugging Face 接受條款，並設定 `HF_TOKEN` 環境變數。

### 自訂模型名稱

```powershell
lemonade pull user.MyModel --checkpoint main unsloth/Qwen3-8B-GGUF:Q4_K_M --recipe llamacpp
```

### 使用現有的 GGUF 檔案

如果已經用 LM Studio 等工具下載過模型，可以指定資料夾，Lemonade 會搜尋其中所有的 `.gguf` 檔。請換成你的實際路徑：

```powershell
lemonade config set extra_models_dir="D:/models"
```

### 其他管理功能

| 功能 | 指令 |
|---|---|
| 設定別名 | `lemonade alias add llama Qwen3-0.6B-GGUF` |
| 固定模型，避免被自動卸載 | `lemonade pin Qwen3-0.6B-GGUF` |
| 取消固定 | `lemonade unpin Qwen3-0.6B-GGUF` |
| 檢查模型更新 | `lemonade update-models --check` |
| 匯出模型設定 | `lemonade export Qwen3-0.6B-GGUF --output model-info.json` |
| 匯入模型設定 | `lemonade import model-info.json` |

---

## 6. 後端與效能

### 後端的用途

後端才是真正執行模型的程式。Lemonade 負責提供統一的 API、管理模型，再把請求交給合適的後端，因此換後端時，應用程式不必修改。

| 引擎 | 用途 |
|---|---|
| llama.cpp（`llamacpp`） | 用 CPU 或 GPU 執行 GGUF 語言模型 |
| FastFlowLM（`flm`） | 用 AMD NPU 執行模型 |
| whisper.cpp | 語音轉文字 |
| stable-diffusion.cpp（`sd-cpp`） | 生圖 |

同一個引擎可以有多種後端，例如 `llamacpp:vulkan` 和 `llamacpp:cpu`。選擇會影響使用的硬體、支援的模型和速度。

### 該選哪個後端

| 硬體 | 建議 |
|---|---|
| 不確定 | 先用 `lemonade backends` 查看 |
| 多數 AMD GPU | 先試 `llamacpp:vulkan`† |
| ROCm 支援的 AMD GPU | 比較 `llamacpp:rocm` 和 Vulkan |
| NVIDIA Turing 或更新 | `llamacpp:cuda` |
| AMD XDNA 2 NPU | `flm:npu` |
| 沒有合適的 GPU | CPU |

安裝與設定預設後端：

```powershell
lemonade backends install llamacpp:vulkan
```

```powershell
lemonade config set llamacpp.backend=vulkan
```

### 調整上下文

預設為自動，會依裝置記憶體選擇。記憶體不足時，可以手動調小：

```powershell
lemonade load Qwen3-0.6B-GGUF --ctx-size 8192
```

加上 `--save-options` 可以記住這次的設定。

### 測試速度

```powershell
lemonade bench Qwen3-0.6B-GGUF
```

| 指標 | 意思 |
|---|---|
| TTFT | 送出後到出現第一個 token 的時間，越低越好 |
| PP t/s | 處理輸入的速度，越高越好 |
| TPS | 產生輸出的速度，越高越好 |
| VRAM | 使用的顯示記憶體 |

存下結果，之後可以比較設定前後的差異：

```powershell
lemonade bench --json --output baseline.json Qwen3-0.6B-GGUF
```

```powershell
lemonade bench --compare baseline.json Qwen3-0.6B-GGUF
```

---

## 7. 設定

查看所有設定：

```powershell
lemonade config
```

修改設定，會立即套用並保存：

```powershell
lemonade config set log_level=debug
```

| 設定 | 預設值 | 用途 |
|---|---|---|
| `port` | `13305` | 連接埠 |
| `host` | `localhost` | 接受連線的位址 |
| `ctx_size` | `-1`（自動） | 上下文長度 |
| `max_loaded_models` | `1` | 每種模型類型可同時載入的數量 |
| `models_dir` | `auto` | 模型儲存位置 |
| `extra_models_dir` | 空白 | 額外的 GGUF 資料夾 |
| `log_level` | `info` | 日誌詳細程度 |
| `offline` | `false` | 離線模式 |
| `auto_update_models` | `false` | 自動更新模型 |

設定檔位置：

- **Windows**：`%USERPROFILE%\.config\lemonade\config.json`
- **Linux（deb、rpm）**：`/var/lib/lemonade/config.json`

建議用 `lemonade config set`，不要直接改檔案。

---

## 8. 使用 API

### 端點

伺服器位址是 `http://localhost:13305`。

| 用途 | 位址 |
|---|---|
| OpenAI 相容程式的 base URL | `http://localhost:13305/v1` |
| Anthropic 相容端點 | `POST /v1/messages` |
| Ollama 相容端點 | `/api/chat`、`/api/generate` 等 |
| MCP | `POST /mcp` |

> 部分官方整合教學使用 `http://localhost:13305/api/v1`。API 文件則以 `/v1` 為主。

### 健康檢查

```powershell
Invoke-RestMethod http://localhost:13305/v1/health
```

### PowerShell 對話範例

```powershell
$body = @{
    model    = "Qwen3-0.6B-GGUF"
    messages = @(@{ role = "user"; content = "用一句話解釋什麼是 API" })
    stream   = $false
} | ConvertTo-Json -Depth 5

$r = Invoke-RestMethod http://localhost:13305/v1/chat/completions `
    -Method Post -ContentType "application/json; charset=utf-8" -Body $body

$r.choices[0].message.content
```

### Python 對話範例†

先安裝套件：

```powershell
pip install openai
```

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:13305/v1",
    api_key="not-needed",
)

response = client.chat.completions.create(
    model="Qwen3-0.6B-GGUF",
    messages=[
        {"role": "system", "content": "請用繁體中文簡潔回答。"},
        {"role": "user", "content": "什麼是本機 AI？"},
    ],
)

print(response.choices[0].message.content)
```

### 串流輸出†

沿用上面的 `client`，邊產生邊顯示：

```python
stream = client.chat.completions.create(
    model="Qwen3-0.6B-GGUF",
    messages=[{"role": "user", "content": "寫一首關於檸檬的短詩"}],
    stream=True,
)

for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

### 文字向量†

可用於語意搜尋和 RAG：

```python
result = client.embeddings.create(
    model="nomic-embed-text-v1-GGUF",
    input=["檸檬是水果", "電腦需要記憶體"],
    encoding_format="float",
)

print(len(result.data), len(result.data[0].embedding))
```

### 工具呼叫

聊天端點支援 `tools` 和 `tool_choice`。模型只會回傳要呼叫的工具與參數，實際執行由你的程式負責。小模型的工具呼叫通常較不穩定†。

### 常用端點

| 方法與路徑 | 用途 |
|---|---|
| `POST /v1/chat/completions` | 對話 |
| `POST /v1/responses` | Responses API |
| `POST /v1/embeddings` | 文字向量 |
| `GET /v1/models` | 模型清單 |
| `POST /v1/pull` | 下載模型 |
| `POST /v1/load` | 載入模型 |
| `POST /v1/unload` | 卸載模型 |
| `GET /v1/health` | 健康狀態 |
| `GET /v1/stats` | 效能統計 |
| `GET /v1/system-info` | 系統與硬體資訊 |
| `GET /v1/system-stats` | 即時的 CPU、GPU 和記憶體用量 |

---

## 9. 圖片、語音與影片

### 生圖

最簡單的方式是使用網頁介面：

```powershell
lemonade run SDXL-Turbo
```

用 Python 存成檔案†：

```python
import base64

image = client.images.generate(
    model="SD-Turbo",
    prompt="A serene mountain landscape at sunset",
    size="512x512",
    response_format="b64_json",
)

with open("output.png", "wb") as f:
    f.write(base64.b64decode(image.data[0].b64_json))
```

調整載入參數，並指定 ROCm 後端：

```powershell
lemonade load Z-Image-Turbo --sdcpp rocm --steps 8 --cfg-scale 1 --width 1024 --height 1024
```

### 語音轉文字

準備一個 WAV 檔：

```powershell
curl.exe http://localhost:13305/v1/audio/transcriptions -F "model=Whisper-Tiny" -F "file=@speech.wav" -F "response_format=text"
```

`Whisper-Tiny` 適合測試。中文辨識建議改用較大的 Whisper 模型†。

### 文字轉語音

```powershell
$body = @{
    model           = "kokoro-v1"
    input           = "Lemonade can speak!"
    response_format = "mp3"
} | ConvertTo-Json

Invoke-WebRequest http://localhost:13305/v1/audio/speech `
    -Method Post -ContentType "application/json; charset=utf-8" `
    -Body $body -OutFile output.mp3
```

### 生影片

影片 API 是實驗性功能，採非同步方式：

1. `POST /v1/videos` 建立工作
2. `GET /v1/videos/{id}` 查詢進度
3. `GET /v1/videos/{id}/content` 下載結果
4. `POST /v1/videos/{id}/cancel` 可取消工作

請求參數可能變動，使用前請看[官方端點文件](https://lemonade-server.ai/docs/api/lemonade/)。

---

## 10. 串接其他工具

### 通用設定

只要程式支援自訂 OpenAI 端點，通常填這三項即可：

| 欄位 | 內容 |
|---|---|
| Base URL | `http://localhost:13305/v1` |
| API key | 沒設定金鑰時，填任意文字 |
| Model | `lemonade list` 顯示的完整名稱 |

### Open WebUI

```powershell
pip install open-webui
```

```powershell
open-webui serve
```

1. 前往 <http://localhost:8080>，建立本機管理員帳號。
2. 開啟 **Settings > Connections**，按 **+**。
3. URL 填 `http://localhost:13305/api/v1`，API key 填 `-`。
4. 儲存後選擇模型。

### 程式代理工具

Lemonade 可以啟動 `claude`、`codex`、`opencode`、`pi` 和 `junie`，並改用本機模型。這些工具要先自行安裝：

```powershell
lemonade launch claude --model Qwen3.5-35B-A3B-GGUF
```

這個範例模型需要大量記憶體。小模型通常難以穩定完成程式代理工作†。

### 只支援 Ollama 的程式

Lemonade 支援主要的 Ollama 端點。能自訂位址的程式，填 `http://localhost:13305`。

只會自動偵測 Ollama 的程式，需要把 Lemonade 改用 Ollama 的預設連接埠。請先關閉 Ollama，避免衝突：

```powershell
lemonade config set port=11434
```

之後其他程式的連接埠也要一起改。

### MCP

Lemonade 內建 MCP 伺服器，支援 MCP 的程式可以把它當成工具，用本機模型生圖、轉錄語音等。

- 位址：`http://localhost:13305/mcp`
- 傳輸方式：Streamable HTTP（規格版本 2025-06-18）
- 驗證：有設定 `LEMONADE_API_KEY` 時，需要帶 Bearer token

| 類別 | 工具 |
|---|---|
| 對話 | `lemonade_chat`、`lemonade_omni` |
| 圖片與影片 | `lemonade_generate_image`、`lemonade_generate_video` |
| 語音與音訊 | `lemonade_transcribe_audio`、`lemonade_text_to_speech`、`lemonade_generate_audio` |
| 模型管理 | `lemonade_list_models`、`lemonade_load_model`、`lemonade_unload_model`、`lemonade_pull_model`、`lemonade_delete_model` |
| 其他 | `lemonade_web_search`、`lemonade_docs` |

在 Claude Code 中加入†：

```powershell
claude mcp add --transport http lemonade http://localhost:13305/mcp
```

```powershell
claude mcp list
```

限制：

- 只提供工具功能，沒有 resources 和 prompts。
- `lemonade_chat` 不支援串流輸出，也沒有文字向量工具。
- 工具包含刪除模型，建議在用戶端把這類操作設為需要確認†。
- Lemonade 的聊天介面能否連接**其他** MCP 伺服器，尚未確認。

### 官方列出的其他整合

AnythingLLM、Continue、AI Toolkit、CodeGPT、LangChain、OpenHands 等。

---

## 11. 區域網路與安全

預設只有本機能連線。**沒有需要就不要改。**

開放後，一台電腦執行 Lemonade，同一個區域網路的其他 PC 就能透過瀏覽器或 API 使用，運算都在主機上進行。

> **警告**：不設金鑰就開放連線，同網路的人不只能使用模型，還能存取修改設定和關閉伺服器的內部端點。請務必先完成步驟 1 和 2。

### 主機端設定（Windows）

1. 用**系統管理員**身分開啟 PowerShell，產生並設定 API 金鑰†：

   ```powershell
   [Environment]::SetEnvironmentVariable("LEMONADE_API_KEY", [guid]::NewGuid().ToString("N"), "Machine")
   ```

2. 結束 Lemonade，再從開始功能表重新開啟。如果金鑰沒生效，請重新開機。

3. 開**新的** PowerShell 視窗，開放區域網路連線：

   ```powershell
   lemonade config set host=0.0.0.0
   ```

4. 用系統管理員身分開放防火牆，只限「私人」網路中的同網段裝置†：

   ```powershell
   New-NetFirewallRule -DisplayName "Lemonade LAN" -Direction Inbound -Protocol TCP -LocalPort 13305 -Action Allow -Profile Private -RemoteAddress LocalSubnet
   ```

5. 查看主機 IP，通常是 `192.168.x.x`：

   ```powershell
   ipconfig
   ```

6. 顯示金鑰，供其他 PC 使用，不要公開分享：

   ```powershell
   [Environment]::GetEnvironmentVariable("LEMONADE_API_KEY", "Machine")
   ```

### 其他 PC 的連線方式

| 方式 | 設定 |
|---|---|
| 瀏覽器 | 開啟 `http://<主機 IP>:13305`，在 Settings > Server 填入金鑰 |
| OpenAI 相容程式 | Base URL 填 `http://<主機 IP>:13305/v1`，再填入金鑰 |
| Lemonade CLI | `lemonade status --host <主機 IP> --port 13305 --api-key <金鑰>` |

只用瀏覽器或 API 的電腦，不需要安裝 Lemonade，也不需要好的顯示卡。

### API 金鑰

Lemonade 沒有帳號密碼，而是用 API 金鑰。**預設沒有金鑰**，任何連得到伺服器的人都能使用和管理。金鑰是你自己決定的字串，不用向 Lemonade 申請。

#### 兩種金鑰

| 環境變數 | 保護範圍 |
|---|---|
| `LEMONADE_API_KEY` | 一般 API（`/api/*`、`/v0/*`、`/v1/*`、`/mcp`）、`/metrics` 和即時日誌 |
| `LEMONADE_ADMIN_API_KEY` | 管理端點 `/internal/*`，例如修改設定和關閉伺服器；也能用在一般 API |

| 設定了哪些 | 結果 |
|---|---|
| 都沒設 | 完全不驗證 |
| 只設一般金鑰 | 一般和管理功能都用同一組金鑰 |
| 只設管理金鑰 | 只保護管理端點，**一般 API 仍不需要金鑰** |
| 兩組都設 | 一般金鑰不能使用管理端點 |

要分享給別人使用時，建議兩組都設，只給對方一般金鑰。一般金鑰仍可下載和刪除模型，因為這些功能在 `/v1/*`。

#### 哪些路徑需要金鑰？

設定 `LEMONADE_API_KEY` 後，不只是聊天，讀取監控資訊也要帶金鑰：

| 路徑 | 設了金鑰後 |
|---|---|
| `/v1/*`、`/api/*`、`/v0/*`、`/mcp` | 需要 |
| `/metrics` | 需要，Prometheus 也要設定金鑰 |
| `/logs/stream` | 需要，用查詢參數 `?api_key=<金鑰>` |
| `/internal/*` | 需要管理金鑰；沒另外設定時，使用同一組金鑰 |
| `/live` | **不需要**，只回報伺服器是否活著 |

HTTP 端點的帶法：

```powershell
Invoke-RestMethod http://localhost:13305/v1/system-stats -Headers @{ Authorization = "Bearer 你的金鑰" }
```

區域網路廣播也不受金鑰影響，所以掃描工具仍能找到設了金鑰的伺服器，只是讀不到版本和模型。

#### 產生金鑰†

PowerShell 7：

```powershell
[Convert]::ToHexString([Security.Cryptography.RandomNumberGenerator]::GetBytes(32))
```

Linux：

```bash
openssl rand -hex 32
```

#### 在主機設定

**Windows**：用系統管理員身分執行，再重新啟動 Lemonade：

```powershell
[Environment]::SetEnvironmentVariable("LEMONADE_API_KEY", "你的金鑰", "Machine")
```

**Linux（systemd）**：執行 `sudo systemctl edit lemond`，加入以下內容：

```ini
[Service]
Environment="LEMONADE_API_KEY=你的金鑰"
```

再重新啟動服務：

```bash
sudo systemctl restart lemond
```

#### 用戶端怎麼填

用戶端**不會自動取得金鑰**，要由使用者提供。

| 用戶端 | 做法 |
|---|---|
| App、網頁介面 | 在 Settings > Server 填入位址和金鑰，再按 Connect |
| CLI | 加上 `--api-key <金鑰>`，或在用戶端電腦設定同名環境變數 |
| HTTP API | 加上標頭 `Authorization: Bearer <金鑰>` |
| WebSocket | 用 `api_key` 查詢參數 |

#### 能從遠端設定金鑰嗎？

讀過的文件中沒有這種方法，金鑰只能透過主機的環境變數設定。要從遠端更換，得先用 SSH 或遠端桌面登入主機，修改後再重新啟動 Lemonade。

#### 保管金鑰†

- 不要把金鑰貼到聊天、截圖或公開的 repo，也不要寫死在程式裡。
- 可以存在 Bitwarden、1Password 或 KeePassXC 之類的密碼管理器，方便之後查詢；這不是必要步驟。
- 懷疑外洩時，產生新的金鑰取代舊的，再更新所有用戶端。

### 遠端管理

完成上面的主機端設定後，就能從其他電腦管理 Lemonade。以下以 PowerShell 為例，請換成你的主機 IP 和金鑰：

```powershell
$env:LEMONADE_HOST = "192.168.1.10"
$env:LEMONADE_API_KEY = "你的金鑰"
```

設定只在目前的視窗有效。有另外設定管理金鑰時，再加上 `$env:LEMONADE_ADMIN_API_KEY`。之後的 `lemonade` 指令都會操作遠端主機：

| 想做什麼 | 指令 |
|---|---|
| 查看狀態 | `lemonade status` |
| 查看已下載的模型 | `lemonade list --downloaded` |
| 下載模型 | `lemonade pull <模型>` |
| 載入、卸載模型 | `lemonade load <模型>`、`lemonade unload <模型>` |
| 刪除模型 | `lemonade delete <模型>` |
| 查看、修改設定 | `lemonade config`、`lemonade config set <名稱>=<值>` |

不想用指令時，在網頁介面或桌面 App 的 Settings > Server 連線後，也能管理模型和後端，並在 Monitor 查看效能與日誌。

**只能在主機上做的事**：設定或更換金鑰、重新啟動 Lemonade、設定防火牆，以及安裝或更新 Lemonade。

#### 能從遠端啟動、停止或重新啟動嗎？

| 動作 | Lemonade 本身的支援 |
|---|---|
| 停止 | 有 `POST /internal/shutdown`，但屬於內部端點，需要管理金鑰（沒設時用 API 金鑰）；官方文件要求第三方程式不要對系統層級安裝的 Lemonade 使用 `/internal/*` |
| 啟動 | 沒有；程式停止後就無法接收請求 |
| 重新啟動 | 沒有對應的端點 |

建議改用 SSH 控制主機†，例如 Linux：

```powershell
ssh -t 使用者@主機IP "sudo systemctl restart lemond"
```

> **小心**：從遠端把 `host` 改回 `localhost` 或更改 `port`，會中斷目前的連線，之後可能要到主機上才能改回來。

### 監控資訊與擴充

管理或監控程式可以直接讀取以下資訊，不必修改 Lemonade：

| 端點 | 內容 |
|---|---|
| `GET /v1/health` | 版本、已載入的模型、使用裝置、是否忙碌 |
| `GET /v1/system-stats` | CPU、GPU、NPU 使用率，記憶體和 VRAM 用量 |
| `GET /v1/stats` | 生成速度、首字延遲、累計請求數和 token 數 |
| `GET /v1/system-info` | 作業系統、處理器、GPU/NPU、模型硬碟空間、支援的後端 |
| `GET /metrics` | Prometheus 格式的各模型統計，可接 Grafana |
| `ws://<主機 IP>:13305/logs/stream` | 即時日誌（WebSocket） |

- 主機設了 `LEMONADE_API_KEY` 時，以上端點都需要金鑰，見[哪些路徑需要金鑰](#哪些路徑需要金鑰)。
- 有些欄位可能是空值，例如伺服器偵測不到 GPU 時的 GPU 使用率和 VRAM。
- Lemonade 也能把追蹤資料主動送到 OTLP 收集器，見[遙測文件](https://github.com/lemonade-sdk/lemonade/blob/main/docs/guide/telemetry.md)。追蹤資料可能包含提示詞和回覆內容，請只送到信任的收集器。

在本機試試看：

```powershell
Invoke-RestMethod http://localhost:13305/v1/system-stats
```

**需要 Lemonade 沒有的資訊時**（例如溫度、風扇、自訂標籤）：讀過的文件中沒有外掛機制，可以考慮以下做法†：

| 做法 | 優點 | 缺點 |
|---|---|---|
| 另寫代理程式，裝在同一台主機，用自己的連接埠回報 | 不用改 Lemonade，升級不受影響 | 每台都要安裝，也要自行保護這個連接埠 |
| 修改 Lemonade 原始碼，新增端點 | 資訊集中在同一個 API | 自行維護時，每次升級都要重新合併 |

想把新功能貢獻回官方時，擴大功能範圍要先走[規格提案流程](https://github.com/lemonade-sdk/lemonade/blob/main/docs/dev/spec-driven-dev.md)。建議先用現有端點，確定缺少什麼再寫代理程式。

### 範例：Lemonade Manager

[Lemonade Manager](https://github.com/marktsai0316/lemonade-manager) 是用 C 和 LVGL 自製的管理程式（MIT 授權），會接收 Lemonade 的 UDP 廣播、列出區域網路中的伺服器，並用上面的端點組成儀表板：

- **用量**：CPU、記憶體、GPU、NPU 量表，以及最近 2 分鐘的走勢圖
- **推論**：生成速度、首字延遲、請求數
- **伺服器**：版本、已載入的模型、模型硬碟空間、處理器和作業系統

#### 下載與執行

從 [Releases](https://github.com/marktsai0316/lemonade-manager/releases/latest) 下載，解壓縮後就能執行。以下以 v0.1.1 為準：

| 系統 | 執行方式 |
|---|---|
| Windows 10/11（64 位元） | 執行 `lemonade_manager.exe`；沒有數位簽章，第一次執行時可能會出現警告 |
| Linux（x86-64，glibc 2.34 以上） | 先安裝 SDL2，再執行 `./lemonade_manager` |

在 Ubuntu 安裝 SDL2 和中文字型：

```bash
sudo apt install libsdl2-2.0-0 fonts-noto-cjk
```

沒有中文字型時會顯示英文介面。文字模式的 `scan_cli` 不需要 SDL2，例如 `./scan_cli 10` 會掃描 10 秒後列出結果。

#### 看不到或連不上伺服器時

| 情況 | 可能原因 |
|---|---|
| 清單中沒有 | 不在同一個網段、伺服器關閉了廣播，或接收端的防火牆擋住 UDP 13305 |
| 顯示「無法連線」 | 伺服器只允許本機連線，或主機的防火牆擋住 TCP 13305；見[主機端設定](#主機端設定windows) |
| 要求 API 金鑰 | 主機設了 `LEMONADE_API_KEY` |

#### 目前的限制

- 只在 Windows 10 和 WSL 的 Ubuntu 26.04 上測試過；金鑰功能只用模擬伺服器測試過。
- Linux 版還不能儲存金鑰，每次都要輸入。
- 只能監看，不能載入、卸載模型或重新啟動伺服器。

#### 程式如何安全保存金鑰†

這是開發時採用的規則，自己寫用戶端時也可以參考：

- 預設只放在記憶體；使用者勾選「記住金鑰」，而且伺服器接受後才儲存。
- 存在作業系統的保護區（這裡是 Windows 認證管理員），不寫進設定檔或日誌。
- 伺服器要求時才送出金鑰，而且位址和主機名稱都要與儲存時相同。
- 提供清除功能，並確認真的刪除。

這些做法仍有限制：廣播的名稱和位址可以偽造；HTTP 沒有加密；用同一個 Windows 帳號執行的程式，也能讀取認證管理員中的金鑰。

> **踩過的坑**：同名的憑證先存成「本機」類型，再被其他程式（例如 `cmdkey`）存成「漫遊」類型時，Windows 會保留兩份。`CredDelete` 回報成功後，另一份稍後還會出現。測試中有效的做法，是對兩種類型都先用空白內容覆寫，再刪除。

### 注意事項†

- 不要把連接埠直接開放到網際網路，因為連線是未加密的 HTTP。要從外面使用，建議透過 Tailscale 之類的 VPN。
- 主機不能睡眠，而且要保持 Lemonade 執行。
- 多人同時使用會變慢，也會增加記憶體用量。
- 建議在路由器為主機設定固定 IP。

### 恢復成只限本機

```powershell
lemonade config set host=localhost
```

再用系統管理員身分移除防火牆規則：

```powershell
Remove-NetFirewallRule -DisplayName "Lemonade LAN"
```

---

## 12. 疑難排解

| 問題 | 處理方式 |
|---|---|
| 找不到 `lemonade` 指令 | 重新開啟終端機；仍不行就重新安裝† |
| `lemonade status` 連不上 | 從開始功能表啟動 Lemonade；確認連接埠是否改過 |
| 模型沒出現在清單 | 可能被判定為不適合你的硬體，見下方指令 |
| 模型無法載入 | 確認已下載完成且後端已安裝，再看日誌 |
| 記憶體不足 | 換小模型、用較低的量化，或調小 `--ctx-size`† |
| 速度很慢 | 確認使用 GPU 後端；檢查模型是否超過 VRAM† |
| 回應 401 | 檢查 API 金鑰 |
| 回應 403 | 網頁來源未被允許，檢查 `allowed_origins` |
| 設定沒有保留 | 在 Models > Configuration 按儲存 |

查看日誌：

```powershell
lemonade logs
```

顯示被隱藏的模型，但它們不一定能執行：

```powershell
lemonade config set disable_model_filtering=true
```

仍無法解決時，可到 [GitHub Issues](https://github.com/lemonade-sdk/lemonade/issues) 搜尋或回報。

---

## 13. 更新與移除

**更新 Windows 版**：下載並執行最新的 [lemonade.msi](https://github.com/lemonade-sdk/lemonade/releases/latest/download/lemonade.msi)†。

**移除 Windows 版**：到「設定 → 應用程式」解除安裝。

移除程式後，模型可能還留在 `%USERPROFILE%\.cache\huggingface`。

> 其他 AI 工具也可能共用 `huggingface` 資料夾。刪除前請先確認內容。

---

## 14. 練習路線

**第一階段：會用**

- [ ] 安裝 Lemonade，並用 `lemonade status` 確認
- [ ] 執行 `Qwen3-0.6B-GGUF`，完成一次對話
- [ ] 下載一個適合自己記憶體的較大模型，比較回答品質

**第二階段：會調整**

- [ ] 用 `lemonade bench` 測試速度
- [ ] 比較 CPU 和 GPU 後端
- [ ] 改變上下文長度，觀察記憶體用量

**第三階段：會開發**

- [ ] 用 PowerShell 呼叫聊天 API
- [ ] 用 Python 寫一個串流聊天程式
- [ ] 用嵌入模型做一個簡單的文件搜尋

**第四階段：多模態應用**

- [ ] 用 `SD-Turbo` 生成一張圖片
- [ ] 把錄音轉成文字，再請模型寫摘要
- [ ] 把摘要轉成語音，串成完整流程

---

## 15. 指令速查表

| 指令 | 用途 |
|---|---|
| `lemonade status` | 查看伺服器狀態 |
| `lemonade backends` | 查看後端 |
| `lemonade backends install <recipe:backend>` | 安裝後端 |
| `lemonade list` | 列出模型 |
| `lemonade pull <模型>` | 下載模型 |
| `lemonade run <模型>` | 載入並開啟網頁介面 |
| `lemonade chat <模型>` | 在終端機聊天 |
| `lemonade load <模型>` | 只載入模型 |
| `lemonade unload [模型]` | 卸載模型 |
| `lemonade delete <模型>` | 刪除模型 |
| `lemonade config` | 查看設定 |
| `lemonade config set <名稱>=<值>` | 修改設定 |
| `lemonade bench <模型>` | 測試速度 |
| `lemonade logs` | 查看日誌 |
| `lemonade launch <工具>` | 啟動程式代理工具 |
| `lemonade --help-all` | 顯示完整說明 |

---

## 16. 官方文件

- [使用指南](https://lemonade-server.ai/docs/guide/)
- [CLI 指令](https://lemonade-server.ai/docs/guide/cli/)
- [設定](https://lemonade-server.ai/docs/guide/configuration/)
- [自訂模型](https://lemonade-server.ai/docs/guide/configuration/custom-models/)
- [桌面與網頁介面](https://lemonade-server.ai/docs/guide/app/)
- [常見問題](https://lemonade-server.ai/docs/guide/faq/)
- [API 總覽](https://lemonade-server.ai/docs/api/)
- [OpenAI 相容 API](https://lemonade-server.ai/docs/api/openai/)
- [Ollama 相容 API](https://lemonade-server.ai/docs/api/ollama/)
- [Anthropic 相容 API](https://lemonade-server.ai/docs/api/anthropic/)
- [Lemonade 專用 API](https://lemonade-server.ai/docs/api/lemonade/)
- [MCP](https://lemonade-server.ai/docs/api/mcp/)
- [Open WebUI 整合](https://lemonade-server.ai/docs/integrations/open-webui/)
- [Claude Code 整合](https://lemonade-server.ai/docs/integrations/claude-code/)
- [GitHub](https://github.com/lemonade-sdk/lemonade)
