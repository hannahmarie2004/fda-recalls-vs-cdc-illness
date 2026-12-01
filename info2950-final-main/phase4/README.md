# Phase 4: Final Results

**Research question:** Across food categories and pathogens from 2002 to 2023, to what extent does FDA recall activity align with CDC-recorded illness burden?

[`phase4.ipynb`](phase4.ipynb) is the final, fully executed report. It loads the cleaned dataset from [Phase 2](../phase2/) and runs both preregistered analyses.

## Data

- 1,122 rows: 51 food-category × pathogen pairs × 22 years (2002–2023)
- Pathogens: Salmonella, Listeria, E. coli, Norovirus
- Outcome: `log(1 + FDA recall events)`
- Main predictor: `log(1 + CDC-recorded illnesses)`

## Results

| Hypothesis | Test | Estimate | p-value | Result |
|---|---|---|---|---|
| **H1:** More recorded illness goes with more recall activity | OLS with year, pathogen and food-category controls (n = 1,121, R² = 0.478) | Illness coefficient 0.0508 (95% CI 0.026–0.076) | < 0.001 | Supported, but the effect is weak |
| **H2:** The relationship differs for produce vs. non-produce | OLS with an illness × produce interaction plus year and pathogen controls | Interaction 0.012 (SE 0.022). Slopes: 0.074 non-produce, 0.086 produce | 0.582 | Not supported |

**What it means:** FDA recall activity rises slightly as CDC-recorded illness burden rises, but the alignment is weak. In this model, 10 times more recorded illnesses goes with only about 12% more recall activity. Produce and non-produce foods follow similar patterns.

## Diagnostics

- **Residual plot:** diagonal bands (recalls are counts with many zeros) and uneven spread (heteroskedasticity). Treat the OLS standard errors with caution.
- **Largest outlier:** Nuts-seeds × Salmonella in 2009, with 460 recalls and 0 recorded illnesses. It traces to the Peanut Corporation of America outbreak, where one contaminated ingredient set off recalls of thousands of downstream products.

## Limitations

- FDA recalls and CDC outbreaks can't be linked one-to-one, and their timing can fall in different years.
- NORS only counts outbreaks that were detected and reported, so illness burden is undercounted.
- The keyword classifier labeled 49.34% of pathogen-related FDA product rows. Manual review found errors on mixed products.
- Count data and repeated food-pathogen pairs break some OLS assumptions. Count models or clustered standard errors would be a good next step.

## Tools

Python, pandas, NumPy, statsmodels, scikit-learn, Matplotlib
