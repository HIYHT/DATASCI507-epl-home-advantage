# Did COVID-19 Change Home Advantage in the English Premier League?

DATASCI 507 final project (Fall 2026), Huanyang Tan, University of Michigan.

This project uses 25 Premier League seasons (2000/01–2024/25, 9,500 matches) to study how home advantage changed when matches were played behind closed doors during the COVID-19 pandemic. Each match is labeled by crowd status (Normal, Empty, Limited, Post), and the change in home advantage is estimated with ordinary least squares regression, controlling for a long-term trend and team strength. The project also compares different definitions of the pandemic period, runs a power simulation, and looks at yellow cards and fouls.

The final report (IEEE conference format) is `Tan_Huanyang_DATASCI507_Final_Report.pdf` in this repository.

## Research questions

1. **RQ1:** How did home advantage (goal difference) differ between pre-pandemic, behind-closed-doors and post-reopening matches?
2. **RQ2:** Is the change still present after accounting for the long-term trend and team strength?
3. **RQ3:** Can the different conclusions of earlier studies be explained by how the pandemic period is defined, by its timing, or by sample size (statistical power)?
4. **RQ4:** Did the difference in yellow cards and fouls between home and away teams change in behind-closed-doors matches?

## Data

| File | Source | Description |
|---|---|---|
| `data/raw/epl_final.csv` | Hugging Face dataset [Orib24/Epl_Stats_EDA](https://huggingface.co/datasets/Orib24/Epl_Stats_EDA) (accessed November 2026) | 9,380 matches, 22 variables (results, shots, corners, fouls, cards) |
| `data/raw/fd_E0_0304.csv`, `fd_E0_0405.csv`, `fd_E0_2425.csv` | [Football-Data.co.uk](https://www.football-data.co.uk) | Full 2003/04, 2004/05 and 2024/25 seasons, used to fill 120 missing matches |
| `data/processed/epl_complete.csv` | Created by `02_complete_data.ipynb` | 9,500 matches, 380 in every season |

The 1,020 matches that appear in both sources agree on every variable.

## Repository structure

```
├── 01_data_quality.ipynb     # load the Hugging Face data, data quality checks, crowd-status coding, preliminary results
├── 02_complete_data.ipynb    # fill the 120 missing matches from Football-Data.co.uk
├── 03_models.ipynb           # regression models (RQ1, RQ2), definitions and power simulation (RQ3), discipline (RQ4), figures
├── data/
│   ├── raw/                  # original downloaded data
│   └── processed/            # complete dataset used in the analysis
├── figures/                  # figures used in the report
├── tables/                   # result tables (CSV)
├── requirements.txt
├── README.md
└── Tan_Huanyang_DATASCI507_Final_Report.pdf   # final report
```

The tables `table1_season_counts.csv`, `period_summary.csv`, `baseline_model.csv`, `trend_model.csv` and the figure `fig1_season_gd.png` come from `01_data_quality.ipynb` and were used in the project proposal (before the missing matches were filled). All other tables and figures come from `03_models.ipynb` and use the complete data. The figures used in the final report are `fig1_ieee.png`, `fig2_ieee.png` and `fig3_ieee.png` (redrawn at IEEE column size in the last cell of `03_models.ipynb`).

## How to run

1. Install the packages: `pip install -r requirements.txt` (Python 3.13 was used).
2. Run the notebooks in order:
   - `01_data_quality.ipynb` (needs an internet connection; it downloads the data and saves it to `data/raw/`)
   - `02_complete_data.ipynb`
   - `03_models.ipynb`

The power simulation uses a fixed random seed (500), so the results can be reproduced exactly.

## Main results

| Result | Estimate (95% CI) |
|---|---|
| Mean goal difference, pre-pandemic matches | 0.389 |
| Mean goal difference, empty-stadium matches | 0.063 |
| Empty-stadium effect, baseline model | −0.326 (−0.510, −0.142) |
| Empty-stadium effect, with trend and team strength | −0.267 (−0.436, −0.098) |
| 2019/20 post-restart matches only (92 matches) | +0.058 (−0.259, 0.376) |
| 2020/21 empty matches only (303 matches) | −0.389 (−0.577, −0.201) |
| Power to detect the effect with 92 / 395 matches | 0.28 / 0.83 |
| Change in (away − home) yellow cards, empty matches | −0.226 (−0.397, −0.056) |

## Use of generative AI

Following University of Michigan guidelines, generative AI tools were used as a learning and research assistant: to explore research directions, brainstorm and choose the topic, find relevant resources, provide coding help, and polish the wording of the text.
