# MLNN Assignment: Diabetes Outcome Prediction

**Name:** Muhammad Aamar Raza
**Student ID:** 25023032
**Module:** Machine Learning and Neural Networks, University of Hertfordshire

This repository predicts the binary `Outcome` (1 = positive, 0 = negative) from eight health measurements, using **Random Forest** and **XGBoost**. The same task was coded twice, once with ChatGPT and once with Claude, so that the two genAI tools can be compared.

## Files

| File | What it is |
|---|---|
| `mlnn_assignment_25023032_M_raza_chatgpt_version.ipynb` | Notebook written with ChatGPT |
| `mlnn_assignment_25023032_M_raza_Claude_version.ipynb` | Notebook written with Claude |
| `MLNN_assignment_data_2026A.xlsx` | Original dataset (not changed by the code) |
| `requirements.txt` | Python libraries needed |
| `README.md` | This file |

## How to run

1. Install Python 3 and the libraries:
   ```
   pip install -r requirements.txt
   ```
2. Keep `MLNN_assignment_data_2026A.xlsx` in the **same folder** as the notebooks.
3. Open a notebook in Jupyter and choose **Run All**.

Each notebook runs on its own and produces every plot used in the report. The hyperparameter tuning step is the slowest: the Claude notebook's tuning took about 25 minutes on my laptop.

## What each notebook does

Both notebooks follow the same steps:

1. **Cleaning:** maps the different target spellings to 1/0, removes units and quotes, changes decimal commas to points, turns placeholders and impossible values (such as an age of 500 or a glucose of 0) into missing values, and removes 8 duplicate rows (768 rows remain).
2. **Exploration:** class balance, feature distributions by outcome and a correlation matrix.
3. **Baseline models:** Random Forest and XGBoost with default settings on 80/20 and 70/30 stratified splits (seed 42).
4. **Tuning:** 5-fold stratified cross-validation on the training data only, scored on F1, with the decision threshold also chosen on training data. Missing values are filled with the training-set median after splitting, to avoid data leakage.
5. **Final evaluation:** F1, precision, recall and ROC-AUC on the test sets, confusion matrices, training curves and feature importance.

Each notebook also saves its cleaned data (`chatgpt clean data.xlsx` or `claude_clean_data.xlsx`) in the same folder.

## Results in brief

Default models overfitted (training F1 of 1.00, test F1 about 0.6). After tuning, the best test F1 was 0.672 (Claude notebook, Random Forest, 80/20 split). Random Forest performed slightly better than XGBoost overall, and glucose was the most important feature. Full results and discussion are in the report.

## Note on reproducibility

A fixed random seed (42) is used, but tuned XGBoost results can differ slightly between computers and library versions. The results in the report come from the saved outputs in these notebooks.

## Use of AI

The code in each notebook was written with the genAI tool named in its file name, as required by the assignment. The prompts and answers are included in the submitted chat PDF.
