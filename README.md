## README part of written by AI, analysis of the result and the interpretation can be checked in the pdf

# Free Rider Behavior in Group Working

A small-scale behavioral / experimental economics study on **free riding and social loafing** in group work, testing whether different group scoring rules (**Best-Shot** vs. **Weakest-Link**) change how much effort people exert in a **real-effort task**.

This repository contains everything needed to understand and reproduce the study: the full research report (PDF), the data-preparation pipeline (from raw Qualtrics exports to a payout-ready dataset), and the statistical analysis notebook that generates every table and figure in the report.

**Last updated:** 2026-02-11

---

## 1. What is this study about?

People tend to exert less effort in groups than when working alone ("social loafing"). Prior literature (e.g., Harrison & Hirshleifer 1989; Sheremeta 2011) mostly studied this with **public goods games**, where subjects contribute money. We instead ran a **one-shot real-effort experiment** online:

- **Task:** Subjects had 90 seconds to type binary digit strings (starting at 4 digits, up to 18 digits) shown on screen. Each correct answer = 1 point.
- **Treatment (between-subjects, random assignment):**
  - **Max group** (= *Best-Shot*): every group member is paid based on the **highest** score in a randomly matched group of 5.
  - **Min group** (= *Weakest-Link*): every group member is paid based on the **lowest** score in the group.
- **Payment:** £0.3 fixed completion fee + (group's max/min score × £0.1) as bonus, paid to every member.
- **Recruitment:** Prolific; experiment implemented in Qualtrics. N = 201 completed the main task.

**Hypotheses** (following Sheremeta 2011):
- *Best-Shot (Max)* → polarized, **bimodal** score distribution (some try hard, others free ride).
- *Weakest-Link (Min)* → concentrated, **unimodal** score distribution (everyone exerts similar effort).

**Main finding:** The manipulation did **not** produce the predicted difference. Score distributions of the two groups overlap almost completely (Cohen's *d* ≈ 0.143; power ≈ 0.2 at current N; ~766 subjects per group would be needed for 80% power). Manipulation checks also show the treatment was not salient to subjects. We attribute this mainly to the one-shot design (no learning about teammates) and the real-effort nature of the task (attention on execution rather than strategy). Full discussion is in the report.

📄 **Read the full report:** [`Free_Rider_Behavior_in_Group_Working.pdf`](./Free_Rider_Behavior_in_Group_Working.pdf)

---

## 2. Repository structure & what each file means

```text
.
├─ Free_Rider_Behavior_in_Group_Working.pdf   # Full study report (motivation, design, results)
├─ preparation/
│  └─ grouping_pipeline_final.ipynb           # STEP 1: raw Qualtrics data → cleaned dataset + payouts
├─ analysis/
│  ├─ Free_rider_analysis.ipynb               # STEP 2: all statistics, tables, and figures in the report
│  └─ figures/                                # Auto-generated plots (see list below)
├─ input/                                     # Outputs of the pipeline = inputs of the analysis
│  ├─ after_cleaning_with_bonus.csv           # Cleaned analysis dataset (one row per subject)
│  ├─ bonus.txt                               # Payout list in "ID, bonus" format (for Prolific payment)
│  ├─ 20_manual.txt                           # Manually excluded participant IDs (data-quality exclusions)
│  └─ pipeline_stats.json                     # Summary stats of the pipeline run (sample sizes, drops, etc.)
└─ raw_data/                                  # ⚠️ NOT included in this repo (privacy) — see note at bottom
   ├─ <qualtrics_export_1>.csv                # Raw Qualtrics export, main experiment
   ├─ <qualtrics_export_2>.csv                # Raw Qualtrics export, main experiment
   └─ pilot_result.csv                        # Pilot session data (used for pilot vs. real comparison)
```

### Key data files explained

| File | Role | Notes |
|---|---|---|
| `raw_data/*.csv` | Raw Qualtrics survey exports | Contain Prolific IDs and demographics → **not published** (privacy). |
| `input/after_cleaning_with_bonus.csv` | Main analysis dataset | One row per subject: treatment group (Min/Max), game score, finish time, demographics (age, gender, education, job), personality items (decision style, work-organization style), manipulation-check items (`Q1_*`), assigned bonus group, and computed bonus. |
| `input/bonus.txt` | Payout file | `ID, bonus` pairs uploaded to Prolific for bonus payments. |
| `input/20_manual.txt` | Manual exclusion list | IDs removed by hand (e.g., invalid/incomplete responses). |
| `input/pipeline_stats.json` | Pipeline audit trail | Records how many rows were read, dropped, grouped, etc., for transparency and reproducibility. |

---

## 3. What the two notebooks do

### Step 1 — `preparation/grouping_pipeline_final.ipynb` (data pipeline)

Turns raw Qualtrics exports into an analysis-ready dataset and a payout file:

1. Loads and merges the raw Qualtrics CSVs from `raw_data/`.
2. Cleans responses (drops previews/incompletes, applies manual exclusions from `20_manual.txt` / `EXCLUDE_IDS`).
3. Classifies each subject into the **Min** or **Max** treatment based on the payoff values shown to them (`MIN_VALUE` / `MAX_VALUE`).
4. Randomly shuffles subjects (seeded by `RANDOM_STATE`) and forms **bonus groups of 5** (`GROUP_SIZE`).
5. Computes each group's payoff — highest score (Max) or lowest score (Min) in the group — and each subject's bonus via `BONUS_MULTIPLIER` / `BONUS_OFFSET`.
6. Writes `after_cleaning_with_bonus.csv`, `bonus.txt`, and `pipeline_stats.json` to `input/`.

All parameters live in the `CONFIG` cell at the top of the notebook:

| Config | Meaning |
|---|---|
| `GROUP_SIZE` | Participants per bonus group (default 5) |
| `RANDOM_STATE` | Shuffle seed (`None` = fully random) |
| `MIN_VALUE` / `MAX_VALUE` | Target payoff values used to assign Min/Max treatment |
| `BONUS_MULTIPLIER` / `BONUS_OFFSET` | Bonus formula parameters (score → £) |
| `EXCLUDE_IDS_FILE` / `EXCLUDE_IDS` | Manual exclusions |
| `DROP_UNGROUPED` | Drop rows that can't be classified as Min or Max |

### Step 2 — `analysis/Free_rider_analysis.ipynb` (statistical analysis)

Reproduces **every number, table, and figure in the report**, in order:

- **Descriptive statistics** by group (Table 2): Score, Finish Time, Age, Male share.
- **Balance tests** (Table 3): Pearson chi-square tests on age, gender, highest education, job, decision style, and work-organization style — used to decide which controls enter the regression (only `Highest_edu` is imbalanced, p ≈ 0.012).
- **Main regressions** (Table 4): baseline `score ~ group` and a control model with `C(highest_edu)` fixed effects. Neither shows a significant treatment effect.
- **Manipulation checks** (Table 5): regressions of `Q1_1`, `Q1_4`, `Q1_5` on group, plus a sorted p-value table for **all** `Q1_*` items as a cross-check.
- **Distribution plots:** full-sample mirrored histogram + KDE (`figures/group_comparison_plots.png`) and the pilot/real splits (`figures/pilot_group_comparison.png`, `figures/real_group_comparison.png`; requires `raw_data/pilot_result.csv`).
- **Power analysis:** Cohen's *d*, required N per group, and Monte Carlo power simulation (`figures/power_analysis_comparison.png`).
- **Distribution fit diagnostics** (`figures/distribution_fits.png`): normal vs. chi-square fits, used to check the bimodality hypothesis from Sheremeta (2011).
- **Robustness:** quantile regressions with coefficient plot (95% CI) and a Levene test for variance differences between groups (relevant because the hypothesis is about distribution *shape*, not just means).

---

## 4. Reproducing the analysis

```bash
# 1. Environment
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter

# 2. Run notebooks in order
jupyter notebook preparation/grouping_pipeline_final.ipynb   # needs raw_data/ (see privacy note)
jupyter notebook analysis/Free_rider_analysis.ipynb          # runs from input/ files
```

Note: without `raw_data/`, Step 1 cannot be re-run, but the analysis notebook can still be executed end-to-end from the cleaned files already provided in `input/` (except the pilot-vs-real section, which needs `raw_data/pilot_result.csv`).

---

## 5. Authors & contributions

Po-Hsun Lai (experimental design in Qualtrics, subject recruitment on Prolific, data pipeline and analysis), Sheng-Yen Huang (experimental design), Yu-Chieh Li (data analysis and descriptive statistics), Hui-Yu Huang (literature review), Chuan-Chi Hsu (literature review), Hung-Yi Tsai (presentation).

## 6. References

- Fatas, E., Neugebauer, T., & Perote, J. (2006). Within-team competition in the minimum effort coordination game. *Pacific Economic Review*, 11(2), 247–266.
- Harrison, G. W., & Hirshleifer, J. (1989). An experimental evaluation of weakest link/best shot models of public goods. *Journal of Political Economy*, 97(1), 201–225.
- Hertel, G., Kerr, N. L., & Messé, L. A. (2000). Motivation gains in performance groups: Paradigmatic and theoretical developments on the Köhler effect. *Journal of Personality and Social Psychology*, 79(4), 580.
- Sheremeta, R. M. (2011). Perfect-substitutes, best-shot, and weakest-link contests between groups. *Korean Economic Review*, 27, 5–32.

---

## Notes

1. **This README was organized and written with the assistance of AI**, based on the study report and repository contents.
2. **`raw_data/` is not published in this repository for privacy reasons** — the raw Qualtrics exports contain participant identifiers and sensitive demographic information. If you need access to the raw data for research or replication purposes, please contact the authors by email with a brief description of your intended use.
