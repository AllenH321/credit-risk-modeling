# Predicting serious delinquency within two years

[Read the executed analysis](Credit_Risk_Analysis.ipynb) · [Data access](DATA_ACCESS.md) · [Environment](requirements.txt)

This project estimates the probability that a borrower will fall at least 90 days past due within two years. I compared ten models on 100,000 labeled borrowers and examined how a small change in ranking affected lending decisions. The project originated in the Fall 2026 Machine Learning in Finance Credit Risk Challenge.

**6,684 borrowers experienced serious delinquency.** Prior payment history and revolving utilization were the strongest predictors in a grouped permutation test. Gradient boosting led the individual models. Averaging its probabilities with a neural network improved mean AUC in four of five holdouts.

## Selected results

| Model | Mean ROC AUC | Fold SD | Brier score | Refusal rate | Simulated cost |
|---|---:|---:|---:|---:|---:|
| Revised L2 logistic | 0.845027 | 0.005405 | 0.051204 | 7.271% | 23,129 |
| Gradient boosting | 0.863769 | 0.005522 | 0.049239 | 10.024% | 21,634 |
| Equal blend | **0.864272** | 0.005732 | **0.049177** | 10.210% | **21,610** |

These are cross-validation results. The private competition test set contains 50,000 unlabeled borrowers. Each candidate used the same five stratified outer folds. A three-fold inner search selected hyperparameters, with learned preprocessing fitted inside each training split.

The exercise charged five units for a missed delinquency and one unit for a false refusal. At the resulting threshold of 1/6, the blend prevented 35 additional missed delinquencies and generated 151 additional false refusals compared with boosting. The difference was **24 units per 100,000 applicants**. That narrow margin warrants independent validation before maintaining a second model.

## Reading the report

- **Sections 1–6** cover the assignment, source data, income reporting, unusual payment codes and validation design.
- **Sections 7–11** run all ten candidates, including the logistic feature trials and paired PCA comparisons.
- **Sections 12–14** compare calibration and cost, examine age exclusion, interpret risk drivers and reproduce both final entries.

The report contains all training code and saved aggregate outputs. The individual notebooks below preserve the original experiments. Running them separately is optional.

| Experiment | Source notebooks |
|---|---|
| Logistic regression | [L2 Logistic Regression](models/logistic_l2/L2%20Logistic%20Regression.ipynb) · [Spline Logistic Regression](models/logistic_splines/Spline%20Logistic%20Regression.ipynb) · [PCA Logistic Regression](models/logistic_pca/PCA%20Logistic%20Regression.ipynb) |
| Discriminant analysis | [Linear Discriminant Analysis](models/lda/Linear%20Discriminant%20Analysis.ipynb) · [Quadratic Discriminant Analysis](models/qda/Quadratic%20Discriminant%20Analysis.ipynb) |
| Tree ensembles | [Random Forest](models/random_forest/Random%20Forest.ipynb) · [Gradient Boosted Trees](models/gradient_boosting/Gradient%20Boosted%20Trees.ipynb) |
| Neural networks | [Feedforward Neural Network](models/mlp/Feedforward%20Neural%20Network.ipynb) · [PCA Feedforward Neural Network](models/mlp_pca/PCA%20Feedforward%20Neural%20Network.ipynb) |
| Probability averaging | [Boosted Trees and Neural Network Blend](models/boosted_mlp_blend/Boosted%20Trees%20and%20Neural%20Network%20Blend.ipynb) |

## Reproducing the analysis

The [data guide](DATA_ACCESS.md) explains how authorized participants can obtain the private split. Create a local `data/` folder and place the three unmodified CSVs in `data/`. The saved report is readable without the data.

From the project root, using CPython 3.12.12 on macOS or Linux, create a local environment and register a dedicated kernel.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --sys-prefix --name credit-risk --display-name "Credit risk"
jupyter lab Credit_Risk_Analysis.ipynb
```

Select **Credit risk**, restart the kernel and run all cells. To execute a separate copy from the command line, use the following command in the same environment.

```bash
mkdir -p output
jupyter nbconvert --to notebook --execute Credit_Risk_Analysis.ipynb \
  --ExecutePreprocessor.kernel_name=credit-risk \
  --ExecutePreprocessor.timeout=1800 --output-dir=output
```

The verified run took approximately 4.8 minutes with five parallel workers. Set `WORKERS = 1` to reduce memory usage. Seed 42 controls split generation, stochastic estimators and the permutation audit. The original row order matters. Library versions, hardware and numerical routines can affect the final digits.

The report writes two files to `output/reproduced/`. Each has 50,000 rows, the original test ID order and probabilities in [0, 1].

- `Gradient Boosted Trees_Output.csv`
- `Boosted Trees and Neural Network Blend_Output.csv`

## Access and attribution

I completed this project as part of **FIN-UY 3773 Machine Learning in Finance** at **New York University (NYU)** in Fall 2026. I applied the course’s methods for model validation and probability calibration to assess how prediction errors affect lending decisions.

The course used a private re-split of Credit Fusion’s *Give Me Some Credit* data. The course rules prohibit sharing code or predictions with other students. The local archive, borrower records, competition instructions and generated predictions are excluded from version control.

I used Codex to consolidate my original experiments, prepare the portfolio narrative and verify the rerun. The report describes the limitations of the exercise and the additional checks needed before any lending use.
