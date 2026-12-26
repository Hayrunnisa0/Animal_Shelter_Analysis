# PawPredict — Animal Shelter Adoption Prediction

Data Mining (FEE308), Team PawPredict

- Hayrunnisa Gökduman — Notebook 3
- Muammer Bora Dalçık — Notebooks 1, 2 and 4

Repository: https://github.com/MuammerBora/AnimalShelterAdoption

## Research question

Can information available at shelter intake predict whether a visit ends in adoption? Adoption and Rto-Adopt are positive labels. Other known outcomes are negative.

## Setup (Windows / PowerShell)

From the repository root:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --user --name pawpredict --display-name "Python (PawPredict)"
```

Select Python (PawPredict) in VS Code. The final Notebook 3 uses the modern scikit-learn LogisticRegression `l1_ratio` API and Matplotlib boxplot `orientation` API. Use the exact package versions from the environment that produced the final results. Required packages include numpy, pandas, matplotlib, seaborn, scikit-learn, joblib, jupyter, ipykernel and jinja2. If requirements.txt is missing or outdated, activate the successful environment and run `python -m pip freeze > requirements.txt` from the root. Exact installed versions have not been verified from the submitted files.

## Data

Download [Animal Shelter Analytics](https://www.kaggle.com/datasets/jackdaoud/animal-shelter-analytics) and extract the two files below. Check the dataset licence on the source page before redistribution. The original municipal source is the [City of Austin Open Data Portal](https://data.austintexas.gov/).

```text
PawPredict/
  data/raw/
    Austin_Animal_Center_Intakes.csv
    Austin_Animal_Center_Outcomes.csv
  src/
    __init__.py
    data.py
    preprocessing.py
  notebooks/
    MuammerBoraDalcik_23040102037_PawPredict_FEE308_1.ipynb
    MuammerBoraDalcik_23040102037_PawPredict_FEE308_2.ipynb
    HayrunnisaGokduman_23040102066_PawPredict_FEE308_3.ipynb
    MuammerBoraDalcik_23040102037_PawPredict_FEE308_4.ipynb
  results/
  report/figures/
  models/
  requirements.txt
  README.md
```

Rename the completed Notebook 3 to the canonical name above before submission. Do not change the shared data modules independently.

## Run order

1. Notebook 1: shared exploratory analysis (legacy full-dataset descriptive EDA; decision-driving EDA must be training-only).
2. Notebook 2: decision tree experiments (legacy metrics; revision required).
3. Notebook 3: data checks, training EDA, L1 feature selection, dummy, Logistic Regression, Gaussian NB, Random Forest, Extra Trees, tuning, final evaluation and interpretation. Run all cells in one kernel session; tuning can take tens of minutes. The final validation cell should print `ALL VALIDATION CHECKS PASSED!`.
4. Notebook 4: team comparison. **The supplied version is not yet compatible with the revised Notebook 3 outputs.** Update it to use common metrics and result schemas before running the final team comparison. The old version expects `lr_cv_folds.csv` and binary F1.

## Evaluation

Shared seed: 42. Grouped stratified split by animal ID: 98,357 train / 24,589 test visits; zero overlapping animals. Five-fold grouped stratified CV on training only. Notebook 3 primary metric: macro F1; secondary metrics: balanced accuracy, ROC-AUC, average precision. Selection and preprocessing are fitted inside CV. Test results are not used to choose the model.

## Verified Notebook 3 results

| Model | Feature path | CV macro F1 | Test macro F1 | Test ROC-AUC |
|---|---|---:|---:|---:|
| Random Forest | Full | 0.7313 | 0.7300 | 0.8074 |
| Extra Trees | Full | 0.7128 | 0.7064 | 0.7814 |
| Logistic Regression | L1 | 0.6735 | 0.6658 | 0.7328 |
| Gaussian NB | L1 | 0.5867 | 0.5713 | 0.6717 |
| Dummy | Full input | 0.3546 | 0.3546 | 0.5000 |

L1 reduces 160 encoded columns to 110. Random Forest is the best verified individual configuration, not yet a confirmed team-wide winner.

## Outputs

Notebook 3 exports `results/data_dictionary.csv`, `raw_data_dictionary.csv`, `lr_feature_selection.csv`, `preliminary_model_comparison.csv`, `tuned_model_comparison.csv`, `final_model_comparison.csv`, `report_comparison_table.csv`, prediction files and error/importance tables. Figures are saved under `report/figures/`. The trained best model is saved to `models/pawpredict_best_model.joblib`; it is optional for reproduction and should not be committed if too large.

## Submission checklist

- Complete Notebook 2 with a distinct selection path, a second base model and two ensemble models using the common four metrics.
- Harmonize Notebook 4 and the team comparison report; do not compare binary F1 with macro F1.
- Verify exact dependency versions, dataset licence, repository visibility and required video link (if applicable).
- Keep raw CSVs, virtual environments, caches and large model binaries out of Git; commit notebooks, shared source, results, figures, report, README and requirements.
- Run the final notebooks from top to bottom and submit matching versions to GitHub and ALMS.
