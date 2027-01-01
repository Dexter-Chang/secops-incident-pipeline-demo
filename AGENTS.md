# AGENTS.md

給維護這個專案的人與 AI 編碼工具看的說明。對外介紹寫在 `README.md`。

這是公開 repo，本檔也看得到：不要寫金鑰、token、個人資料或本機路徑。

## 專案概要

以設定檔驅動的 Python 處理流程：讀入多個來源的模擬資安事件，統一格式、補上背景資訊、關聯去重、評分，最後輸出排好優先順序的事件清單。所有資料都是模擬的。

## 檔案

| 路徑 | 用途 |
| --- | --- |
| `src/main.py` | 命令列入口，依序呼叫各階段 |
| `src/pipeline/` | 六個階段：`ingest` → `normalize` → `enrich` → `correlate` → `score` → `export` |
| `config/pipeline.yaml` | 資料夾、關聯時間窗、設定檔位置 |
| `config/scoring_rules.yaml` | 基本分數、加分項目、P1～P4 門檻 |
| `config/source_map.yaml` | 各來源設定 |
| `data/raw/`、`data/ref/` | 模擬事件與使用者、資產參考資料 |
| `data/output/` | 執行結果，不進 git |

## 指令

套件裝在虛擬環境，從 repo 根目錄執行。

```bash
pip install -r requirements.txt
python -m src.main --config config/pipeline.yaml
python -m pytest -q
```

環境變數（見 `.env.example`）會覆蓋 `config/pipeline.yaml` 的同名設定，結果和預期不同時先檢查 `.env`。Markdown 摘要例外：程式只讀 `ENABLE_MARKDOWN_SUMMARY`，`pipeline.yaml` 的 `enable_markdown_summary` 目前沒有作用。

## 修改時注意

- 用 `python -m src.main` 執行；程式用 `src.` 開頭的 import，直接執行 `src/main.py` 會找不到模組。
- 調整評分改 `config/scoring_rules.yaml`，不要把分數寫死在 `score.py`。
- 新增事件來源要一起改 `source_map.yaml`、`ingest.py` 與 `normalize.py`，並補測試。
- 資料只能用虛構內容，不放真實的 IP、主機、帳號或公司名稱。
- `README.md` 與 `README.en.md` 內容要一起改。

## 流程圖：改了要提醒重產圖片

`docs/architecture.png` 不會跟著 `README.md` 裡的 Mermaid 自動更新。

- 只要改到 Mermaid 流程圖，或改了流程本身，回報時一定要提醒維護者「流程圖有改，需要重產 `docs/architecture.png`」，不要只改文字就結束。
- 開始工作時先檢查有沒有漏掉的：執行 `git log -1 --format=%h -- docs/architecture.png` 找出圖片最後更新的 commit，再用 `git diff <那個 commit> HEAD -- README.md` 看 Mermaid 區塊有沒有變；有變就提醒。
- 這張圖是另外畫的，不是由 Mermaid 轉出來，還多了 `Config` 區塊；重產前先問維護者要照原樣式重畫，還是改用 Mermaid 產生。
- 完成後確認 `README.en.md` 的 Mermaid 也一致。
