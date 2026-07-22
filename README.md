## README part of written by AI, analysis of the result and the interpretation can be checked in the pdf

# Free Rider Behavior in Group Working

This repository contains the full data pipeline and analysis notebook for a behavioral/experimental economics study on free‑riding in group settings. It starts from raw Qualtrics exports, produces payout-ready bonus lists, and reproduces the statistical analysis reported in the PDF.

**Last updated**: 2026-02-11

**Primary artifacts**
- `Free_Rider_Behavior_in_Group_Working.pdf`: Study report with methods and results.
- `preparation/grouping_pipeline_final.ipynb`: Data cleaning, grouping, and bonus computation.
- `analysis/Free_rider_analysis.ipynb`: Descriptive stats, balance tests, regressions, and diagnostics.

## Repository Structure

```text
.
├─ Free_Rider_Behavior_in_Group_Working.pdf
├─ analysis/
│  ├─ Free_rider_analysis.ipynb
│  └─ figures/
├─ input/
│  ├─ after_cleaning_with_bonus.csv
│  ├─ bonus.txt
│  ├─ 20_manual.txt
│  └─ pipeline_stats.json
├─ preparation/
│  └─ grouping_pipeline_final.ipynb
└─ raw_data/
   ├─ <qualtrics_export_1>.csv
   ├─ <qualtrics_export_2>.csv
   └─ pilot_result.csv
```

## Data Flow

1. Place raw Qualtrics exports in `raw_data/`.
2. Run `preparation/grouping_pipeline_final.ipynb`.
3. The pipeline writes cleaned data and payout files to `input/`.
4. Run `analysis/Free_rider_analysis.ipynb` to reproduce tables and figures.

## Outputs

- `input/after_cleaning_with_bonus.csv`: Cleaned analysis dataset with grouping and bonus columns.
- `input/bonus.txt`: Payout list in `ID, bonus` format.
- `input/pipeline_stats.json`: Pipeline summary statistics.
- `analysis/figures/group_comparison_plots.png`: Full-sample mirrored histogram and KDE.
- `analysis/figures/pilot_group_comparison.png`: Pilot split distribution plots.
- `analysis/figures/real_group_comparison.png`: Real split distribution plots.
- `analysis/figures/power_analysis_comparison.png`: Monte Carlo power curves.
- `analysis/figures/distribution_fits.png`: Normal vs. chi-square fit diagnostics.
   (In order to check the hypothesis of  Sheremeta (2011) )

## Quick Start

1. Create and activate a Python environment.

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

2. Run the pipeline notebook.

3. Run the analysis notebook.

## Key Configuration (Grouping Pipeline)

Edit the `CONFIG` section at the top of `preparation/grouping_pipeline_final.ipynb`.

- `GROUP_SIZE`: Number of participants per bonus group (default: 5).
- `RANDOM_STATE`: Shuffle seed; set to `None` for full randomness.
- `MIN_VALUE` / `MAX_VALUE`: Target values used to assign Min/Max groups.
- `BONUS_MULTIPLIER` / `BONUS_OFFSET`: Bonus formula parameters.
- `EXCLUDE_IDS_FILE` / `EXCLUDE_IDS`: Manual exclusions.
- `DROP_UNGROUPED`: Drop rows not classified as Min or Max.

## Analysis Notebook Results (Required)

`analysis/Free_rider_analysis.ipynb` produces the following analyses, tables, and figures. These are part of the standard analysis workflow and are not optional in the documented results.

- Descriptive statistics table by group: Score, Finish Time, Age (midpoint), Male.
- Balance tests table (Pearson chi-square): Age, Gender, Highest education, Job, Make decision, Work organize.
- Regression results table: baseline `score ~ group` and control model with `C(highest_edu)`.
- Manipulation check table for `Q1_1`, `Q1_4`, `Q1_5`.
- Full `Q1_` item p-values table (sorted) for cross-checking the reported item.
- Pilot vs. real split summary: sample sizes, mirrored histogram + KDE plots saved to `analysis/figures/pilot_group_comparison.png` and `analysis/figures/real_group_comparison.png`, plus power analysis tables for each split. This requires `raw_data/pilot_result.csv`.
- Full-sample distribution plot saved to `analysis/figures/group_comparison_plots.png`.
- Simple power analysis summary table for the full sample (Cohen's d and required N per group).
- Monte Carlo power simulation plot saved to `analysis/figures/power_analysis_comparison.png`.
- Distribution fit diagnostics saved to `analysis/figures/distribution_fits.png`.
- Quantile regression results, coefficient plot with 95% CI, and Levene variance test report.

## Data Privacy

Raw survey exports can contain sensitive identifiers. Handle `raw_data/` and derived files under your IRB/data policy. Do not publish raw identifiers.
