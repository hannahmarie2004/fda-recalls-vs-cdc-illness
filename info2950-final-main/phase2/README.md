# Phase 2: Data Cleaning, Exploratory Analysis, and Hypotheses

This phase turns the raw FDA and CDC files into one dataset we could analyze, explores it, and preregisters the two hypotheses we test in Phases 3 and 4.

## Files

| File | What it is |
|---|---|
| [`phase_ii.ipynb`](phase_ii.ipynb) | Commented cleaning and exploration notebook. It runs from the raw files and exports the cleaned CSVs. |
| [`data/fda_food_recalls_raw.csv`](data/fda_food_recalls_raw.csv) | Raw FDA Enforcement Report records, collected with [`../fda_recalls.py`](../fda_recalls.py) through the FDA iRES API |
| [`data/cdc_nors_raw.csv`](data/cdc_nors_raw.csv) | Raw CDC National Outbreak Reporting System (NORS) records |
| [`data/fda_food_recalls_phase2_clean.csv`](data/fda_food_recalls_phase2_clean.csv) | FDA recalls after cleaning and classification |
| [`data/cdc_nors_clean.csv`](data/cdc_nors_clean.csv) | CDC foodborne outbreaks after cleaning |
| [`data/food_pathogen_analysis.csv`](data/food_pathogen_analysis.csv) | Final analysis dataset: one row per food category × pathogen × year |

## Cleaning steps

1. Removed exact duplicate rows and parsed FDA recall dates, treating impossible years as missing.
2. Inferred the pathogen (Salmonella, Listeria, E. coli, Norovirus) from FDA recall-reason text, since the FDA data has no pathogen field.
3. Kept only foodborne CDC outbreaks and standardized pathogen names.
4. Mapped FDA product descriptions to CDC-style food categories with documented keyword rules. Mainly USDA-regulated foods (meat and poultry) were left out to match FDA's scope.
5. Restricted both sources to 2002–2023.
6. Counted unique FDA recall events and added up CDC outbreaks, illnesses, hospitalizations and deaths for each food category × pathogen × year.
7. Built a complete annual panel, merged the two sources, and saved the outputs.

## Exploratory analysis

- Summary statistics
- FDA recall activity compared with CDC-recorded illnesses
- Differences across pathogens, food categories and years

Both count variables are heavily right-skewed, so we log-transformed them.

## Preregistered hypotheses

1. Rows with greater CDC-recorded illness burden will have greater FDA recall activity.
2. The relationship between illness burden and recall activity differs between produce and non-produce foods.

The tests and results are in [Phase 4](../phase4/).
