# Free Rider Behavior in Group Working（自由搭便車行為）

本專案包含完整的資料處理與分析流程，從 Qualtrics 原始匯出檔開始，建立分組與獎金名單，並重現研究報告中的描述統計、平衡性檢定與迴歸分析。

**最後更新**：2026-02-11

**主要檔案**
- `Free_Rider_Behavior_in_Group_Working.pdf`：研究方法與結果報告。 主要分析結果可從此處確認。
- `preparation/grouping_pipeline_final.ipynb`：資料清理、分組與獎金計算。
- `analysis/Free_rider_analysis.ipynb`：統計分析與圖表重現。

## 目錄結構

```text
.
├─ Free_Rider_Behavior_in_Group_Working.pdf  # 五頁研究報告（方法、結果、限制與結論）
├─ README.md                                 # 英文說明
├─ README_zh.md                              # 中文說明（本檔）
├─ analysis/
│  ├─ Free_rider_analysis.ipynb              # 統計分析主程式
│  └─ figures/                               # 分析 Notebook 產生的圖
├─ input/
│  ├─ after_cleaning_with_bonus.csv          # 清理、分組並計算獎金後的分析主檔
│  ├─ bonus.txt                              # 目前 Pipeline 產生的付款名單
│  ├─ pipeline_stats.json                    # 目前 Pipeline 的筆數、組數與獎金摘要
│  ├─ 20_manual.txt                          # 舊的人工處理付款名單（目前設定不會重建）
│  ├─ length_mismatch.txt                    # 舊的 ID 長度異常名單
│  └─ other.txt                              # 舊的其他／替代付款名單
├─ preparation/
│  └─ grouping_pipeline_final.ipynb          # 原始資料清理、Min/Max 分組與獎金計算
└─ raw_data/
   ├─ Time-Skip-Test_..._notfinished.csv     # 較早、未完成的 Qualtrics 匯出
   ├─ Time-Skip-Test_....csv                 # 主要 Qualtrics 匯出
   └─ pilot_result.csv                       # Pilot 參與者 ID，用於 Pilot/正式樣本分流
```

`raw_data/*.csv` 與 `input/after_cleaning_with_bonus.csv` 受 `.gitignore` 的
`*.csv` 規則保護，不會被 Git 追蹤。`20_manual.txt`、`length_mismatch.txt`、
`other.txt` 是歷史付款紀錄，不是目前標準 Pipeline 的重複程式碼；刪除前應先確認
會計或付款核對已不再需要。

## 資料流程

1. 將 Qualtrics 原始匯出檔放入 `raw_data/`。
2. 執行 `preparation/grouping_pipeline_final.ipynb`。
3. Pipeline 會輸出清理後資料與獎金名單到 `input/`。
4. 執行 `analysis/Free_rider_analysis.ipynb` 重現表格與圖表。

## 主要輸出

- `input/after_cleaning_with_bonus.csv`：包含分組與獎金欄位的分析主檔。
- `input/bonus.txt`：獎金名單，格式為 `ID, bonus`。
- `input/pipeline_stats.json`：Pipeline 摘要統計。
- `analysis/figures/group_comparison_plots.png`：全樣本鏡像直方圖與 KDE。
- `analysis/figures/pilot_group_comparison.png`：Pilot 組分佈比較圖。
- `analysis/figures/real_group_comparison.png`：Real 組分佈比較圖。
- `analysis/figures/power_analysis_comparison.png`：Monte Carlo power 曲線。
- `analysis/figures/distribution_fits.png`：常態 vs. 卡方分佈擬合診斷。

## 快速開始

1. 建立並啟用 Python 環境。

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

2. 執行資料處理 notebook。

3. 執行分析 notebook。

## 重要設定（Grouping Pipeline）

請在 `preparation/grouping_pipeline_final.ipynb` 最上方的 `CONFIG` 區段調整。

- `GROUP_SIZE`：每組人數（預設 5）。
- `RANDOM_STATE`：洗牌種子，設為 `None` 表示完全隨機。
- `MIN_VALUE` / `MAX_VALUE`：分組判定的目標值。
- `BONUS_MULTIPLIER` / `BONUS_OFFSET`：獎金計算公式參數。
- `EXCLUDE_IDS_FILE` / `EXCLUDE_IDS`：手動排除名單。
- `DROP_UNGROUPED`：是否移除未被分到 Min/Max 的樣本。

## 分析 Notebook 產出（必做）

`analysis/Free_rider_analysis.ipynb` 會產出以下分析、表格與圖表。

- 分組描述統計表：Score、Finish Time、Age（midpoint）、Male。
- 平衡性檢定表（卡方）：Age、Gender、Highest education、Job、Make decision、Work organize。
- 迴歸結果表：基礎模型 `score ~ group` 與含 `C(highest_edu)` 的控制模型。
- 操弄檢核表：`Q1_1`、`Q1_4`、`Q1_5`。
- 全部 `Q1_` 題項的 p-value 表（排序後）。
- Pilot vs. real 分組摘要：樣本數、鏡像直方圖 + KDE 圖（輸出至 `analysis/figures/pilot_group_comparison.png` 與 `analysis/figures/real_group_comparison.png`），並包含各組的 power analysis 表。此步驟需要 `raw_data/pilot_result.csv`。
- 全樣本分佈比較圖：輸出 `analysis/figures/group_comparison_plots.png`。
- 全樣本簡單 power analysis 表（Cohen's d 與每組所需樣本數）。
- Monte Carlo power 模擬圖：輸出 `analysis/figures/power_analysis_comparison.png`。
- 分佈擬合診斷圖：輸出 `analysis/figures/distribution_fits.png`。
- 分位數迴歸結果、係數曲線圖（含 95% CI）與 Levene 變異數檢定結果。

## 資料隱私

原始問卷可能包含敏感識別資訊，故無上傳。
