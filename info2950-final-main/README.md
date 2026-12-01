# INFO 2950 Final Project: FDA Recalls vs. CDC Illness Burden

Group project for INFO 2950: Introduction to Data Science at Cornell University, Fall 2026.

**Group:** AAH (Angela Chan, Avery Yang, Hannah Renner)

## Project phases

| Phase | Folder | What's in it |
|---|---|---|
| 1 | [`phase1/`](phase1/) | Brainstorm: three project ideas, data sources, and plans for combining datasets |
| 2 | [`phase2/`](phase2/) | Data collection and cleaning, exploratory analysis, and two preregistered hypotheses |
| 3 | [`phase3/`](phase3/) | Graded draft and the feedback we addressed |
| 4 | [`phase4/`](phase4/) | Final report: regressions, significance tests, conclusions, and limitations |

[`fda_recalls.py`](fda_recalls.py) collects FDA Enforcement Report records from the iRES API. It asks for your own FDA credentials when it runs.

## How to reproduce

1. Run `phase2/phase_ii.ipynb` to clean the raw files in `phase2/data/` and export `food_pathogen_analysis.csv`.
2. Run `phase4/phase4.ipynb`, which loads that CSV and runs both analyses.
