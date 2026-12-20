繁體中文 | [English](README.en.md)

# SecOps 資安事件處理流程 Demo

![Python](https://img.shields.io/badge/python-3.11+-blue)
![Tests](https://img.shields.io/badge/tests-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Status](https://img.shields.io/badge/status-demo%20project-informational)
![Config Driven](https://img.shields.io/badge/design-config--driven-orange)

一個以設定檔驅動的 Python 處理流程：從多個來源讀入模擬的資安事件，統一格式並補上背景資訊，把相關的警示關聯起來，評估事件風險，最後匯出排好優先順序的事件清單與摘要。

---

## 重點

- 從多個來源讀入模擬事件
- 統一成共同的資料格式
- 補上使用者與資產的背景資訊
- 事件關聯與去重
- 用 YAML 設定的規則評估風險
- 輸出 CSV、Markdown 與 JSON
- 從命令列在本機執行

---

## 為什麼做這個專案

和資安有關的事件，常常來自不同的系統，例如：

- 身分驗證服務的登入紀錄
- 端點偵測（EDR）警示
- 防火牆流量紀錄
- 弱點掃描結果
- 使用者與資產清冊

這些來源的格式、嚴重度分級和背景資訊完整度通常都不一樣。

這個專案示範如何用 Python 處理流程，把零散的原始事件整理成一致、有優先順序的事件清單。

---

## Demo 情境

這個 repo 模擬一家虛構中型企業的 SecOps／SOC 工作流程：

**AcmeRetail Taiwan**
- 350 名員工
- 多個辦公地點
- 電商平台
- 內部系統與雲端服務並存的混合式 IT 環境

資安團隊從不同系統收到零散的事件，但這些資料很難靠人工判斷先後。
這個 demo 示範如何用 Python 把這些訊號統一、補充、關聯並排出優先順序，變成可以處理的事件。

---

## 架構

![架構圖](docs/architecture.png)

<details>
<summary>看 Mermaid 原始碼版流程圖</summary>

```mermaid
flowchart TD
    A[Raw Sources] --> A1[idp_events.jsonl]
    A --> A2[edr_alerts.jsonl]
    A --> A3[firewall_logs.csv]
    A --> A4[vuln_findings.csv]
    A --> A5[users.csv]
    A --> A6[assets.csv]

    A1 --> B[Ingest]
    A2 --> B
    A3 --> B
    A4 --> B
    A5 --> B
    A6 --> B

    B --> C[Normalize]
    C --> D[Enrich]
    D --> E[Correlate / Deduplicate]
    E --> F[Risk Scoring]
    F --> G[Outputs]

    G --> G1[incidents.csv]
    G --> G2[incident_summary.md]
    G --> G3[metrics.json]
```

</details>

---

## 處理流程的階段

### 1. 讀入（Ingest）
從 JSONL 和 CSV 來源讀入模擬的原始資料。

### 2. 統一格式（Normalize）
把各來源專屬的欄位對應到共同的事件格式。

### 3. 補充資訊（Enrich）
從使用者、資產與弱點的參考資料補上背景資訊。

### 4. 關聯（Correlate）
把相關的事件歸成同一件事，減少重複。

### 5. 評分（Score）
套用 YAML 設定的風險評分規則，決定優先順序。

### 6. 匯出（Export）
寫出排好順序的結果，供分析人員檢視與報告使用。

---

## 模擬資料來源

這個專案只使用模擬的 demo 資料，不含任何真實公司或個人資料。

### 原始事件來源
- `data/raw/idp_events.jsonl`
- `data/raw/edr_alerts.jsonl`
- `data/raw/firewall_logs.csv`
- `data/raw/vuln_findings.csv`

### 參考資料
- `data/ref/users.csv`
- `data/ref/assets.csv`

這些資料集模擬了：
- 特權與一般使用者
- 關鍵與非關鍵資產
- 可被利用的弱點
- 可疑的登入行為
- 端點偵測活動
- 網路流量異常

---

## 風險評分

風險評分以規則為基礎，透過 YAML 設定。

考量的因素例如：
- 來源標示的嚴重度
- 是否為特權使用者
- 是否為關鍵資產
- 是否有已知可被利用的弱點
- 可疑的地理位置
- 可能的中繼站（C2）連線
- 重複出現的關聯活動

輸出欄位範例：
- `risk_score`
- `priority`
- `recommended_action`

設定檔位置：
- `config/scoring_rules.yaml`
- `config/pipeline.yaml`

---

## 專案結構

```text
secops-incident-pipeline-demo/
├─ README.md
├─ README.en.md
├─ requirements.txt
├─ pyproject.toml
├─ .env.example
├─ Makefile
├─ config/
│  ├─ pipeline.yaml
│  ├─ scoring_rules.yaml
│  └─ source_map.yaml
├─ data/
│  ├─ raw/
│  ├─ ref/
│  └─ output/
├─ src/
│  ├─ main.py
│  ├─ pipeline/
│  │  ├─ ingest.py
│  │  ├─ normalize.py
│  │  ├─ enrich.py
│  │  ├─ correlate.py
│  │  ├─ score.py
│  │  └─ export.py
│  ├─ models/
│  ├─ rules/
│  └─ utils/
├─ tests/
└─ docs/
   ├─ architecture.png
   └─ sample-output.png
```

---

## 快速開始

### 1. 建立虛擬環境

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. 安裝套件

```bash
pip install -r requirements.txt
```

### 3. 準備環境變數

```bash
cp .env.example .env
```

### 4. 執行處理流程

```bash
python src/main.py --config config/pipeline.yaml
```

---

## 輸出範例

執行後，處理流程會產生：

- `data/output/incidents.csv`
- `data/output/incident_summary.md`
- `data/output/metrics.json`

### 輸出畫面預覽

![輸出範例](docs/sample-output.png)

### 事件欄位範例

| incident_id | primary_asset | risk_score | priority | recommended_action |
|---|---|---:|---|---|
| INC-0001 | ad-admin-01 | 95 | P1 | Isolate host and review privileged account activity |
| INC-0002 | fin-app-01 | 72 | P2 | Investigate suspicious process and validate external traffic |

---

## 測試

執行測試：

```bash
pytest
```

建議涵蓋的測試範圍：
- 統一格式的邏輯
- 補充資訊的行為
- 評分規則
- 整個流程的冒煙測試

---

## 設定

這個專案刻意以設定檔驅動，改規則時不需要大改程式碼。

### 主要設定
- `config/pipeline.yaml`

### 評分規則
- `config/scoring_rules.yaml`

### 環境變數範例
`.env.example` 裡有：
- 記錄層級
- 輸入／輸出資料夾
- 關聯時間窗
- 功能開關

---

## 之後可以改進的地方

可能的下一步：

- 支援 Docker
- GitHub Actions CI
- 用 DuckDB 做分析查詢
- 匯出 HTML 報告
- Streamlit 儀表板
- 更豐富的偵測規則
- 模擬 API 的來源轉接器
- 更嚴格的資料品質驗證

---

## 備註

- 這個 repo 裡的資料全部是模擬的，只為示範用途而製作。
- 這個專案是用來展示工程做法與處理流程設計，不代表可直接上線的 SOC 平台。

---

## 授權
本專案採用 [MIT 授權](./LICENSE)。
