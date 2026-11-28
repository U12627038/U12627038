# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627038]
* **姓名**：[劉恆佑]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[請填寫您安裝的狀態：Windows CUDA 12.1 / Mac Default / Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [X] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [X] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [X] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [X] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [X] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。





### 8. README.md 更新

請將以下「Week 4 任務清單」複製貼上，並將您本週已完成的項目打勾（`[x]`）：

```text
### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
- [x] 1-A
- [x] 1-B
- [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
- [x] 拓撲錨定率
- [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
- [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
- [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
- [X] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。

```
# Week 10｜從計數到向量：關鍵字檢索 vs 語意檢索
### 下課前檢查清單

- [x] 所有 7 個 `TODO` 檢查都通過，notebook **保留輸出**並存檔
- [x] 反思 3 題已作答
- [x] `week10_retrieval_comparison.json` 已產生
- [x] `requirements.txt` 和 `.gitignore` 已更新（由 `10_0_setup.ipynb` 自動完成）
- [x] `AI_USAGE.md` 已新增 **Week 10** 段落：今天哪些地方問了 AI、AI 的回答哪裡正確或錯誤、你如何查證
- [x] `README.md` 已更新：新增 **Week 10** 的說明（本週完成的內容、新增的檔案）
- [x] commit & push，並**打開 GitHub 網頁確認**檔案已經上傳


### Week 12: Chunking Strategies & Vector Index

- [x] **依結構切塊**：使用 `src/rechunk_v2.py` 產生 `data/processed_v2/`，共 271 個 chunks（策略 C、D）。
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`，每塊 500 字、重疊 100 字，共 835 個 chunks（策略 B）。
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy` 與 `week12_v2_ids.json`（策略 D，第 14 週使用）。
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，使用 24 題比較四種策略。

| 策略 | hit@3 | hit@5 |
|---|---:|---:|
| A 第8週 | 0.75 | 0.79 |
| B 固定長度＋重疊 | 0.79 | 0.92 |
| C 依條文（無標題） | 0.67 | 0.83 |
| D 依條文＋標題 | 0.71 | 0.88 |

- [x] **自己出題**：完成正式用詞與口語問法各一題，比較 A、B、D 的排名並填寫觀察。
- [x] **選做**：將策略 D 的切塊上限由 500 字改為 800 字，另外產生 `data/processed_v2_800/` 並比較結果。

| 選做策略 | chunks | hit@3 | hit@5 | 前五名最大總字數 |
|---|---:|---:|---:|---:|
| D 500 字 | 271 | 0.71 | 0.88 | 1832 |
| D 800 字 | 252 | 0.79 | 0.92 | 2229 |

觀察：D 的 800 字版本提升了 hit@3、hit@5，但 hit@1 從 0.54 降至 0.50。它與 B 的 hit@3、hit@5 相同，前五名最大總字數則比 B 少 271 字，因此若系統取前五名，可優先考慮 D 的 800 字版本。