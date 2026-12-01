# FDA Recalls vs. CDC Illness Burden

Do FDA food recalls track the illnesses the CDC actually records? This project builds a food × pathogen × year panel to find out.

- **Data:** 39,833 FDA recall records and 66,713 CDC outbreak records (106K+ total), merged into a 1,122-row panel
- **Cleaning:** sorted 16,357 free-text recall descriptions into CDC food categories, making 7,453 recalls comparable to 1,106 outbreaks
- **Analysis:** exploratory analysis with log transforms for skewed counts; 2 preregistered hypotheses tested with regression
- **Tools:** SQL (DuckDB), Python (pandas, NumPy, statsmodels, scikit-learn), Jupyter, matplotlib, seaborn, Git

## Findings

- **H1 supported, but weak.** Food-pathogen-years with more CDC-recorded illnesses had more FDA recalls (OLS with year, pathogen and food controls: coefficient 0.0508, 95% CI 0.026–0.076, p < 0.001, R² = 0.478). Ten times more illnesses went with only about 12% more recall activity.
- **H2 not supported.** The relationship didn't differ between produce and non-produce foods (interaction 0.012, p = 0.582).
- **Biggest outlier:** Nuts-seeds × Salmonella in 2009 had 460 recalls and 0 recorded illnesses. It traces to the Peanut Corporation of America outbreak, where one contaminated ingredient set off recalls of thousands of products.

Full write-up: [Phase 4 final report](info2950-final-main/phase4/)

## Repository

| Phase | What's in it |
|---|---|
| [Phase 1](info2950-final-main/phase1/) | Brainstorm and data sources |
| [Phase 2](info2950-final-main/phase2/) | Data cleaning, exploratory analysis, preregistered hypotheses |
| [Phase 3](info2950-final-main/phase3/) | Graded draft and the feedback we addressed |
| [Phase 4](info2950-final-main/phase4/) | Final report and results |

Built for INFO 2950 (Introduction to Data Science) at Cornell University, Fall 2026, with Angela Chan and Avery Yang.
