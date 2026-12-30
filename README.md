# Titanic and House Prices

A course project for comparing machine learning and deep learning methods on two Kaggle tasks. Phase 0 covers setup only. See [the project plan](PROJECT_PLAN.md) for review checkpoints.

## Local setup

Run commands from the repository root on Apple Silicon macOS. Use Python 3.11. If you need Python and the OpenMP runtime for boosting libraries, install them with `brew install python@3.11 libomp`.

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

If using Conda, you can substitute the full path to a Python 3.11 interpreter in the first command. The requirements pin direct dependencies. No GPU is required.

## Download the data manually

Sign in to Kaggle, join each competition and accept its rules if prompted. Use **Download All** on each Data page. Extract each archive separately so the two sets of train and test files stay distinct.

| Competition | Directory | Files |
| --- | --- | --- |
| [Titanic](https://www.kaggle.com/competitions/titanic/data) | `data/titanic/` | `train.csv`, `test.csv`, `gender_submission.csv` |
| [House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) | `data/house_prices/` | `train.csv`, `test.csv`, `sample_submission.csv` |

Place the files directly in the listed directories. Keep credentials outside the repository. Manual downloads require no API token.

## Check the environment and launch JupyterLab

Activate the environment again in each new terminal.

```sh
source .venv/bin/activate
python -c "import numpy, pandas, matplotlib.pyplot, seaborn, sklearn, catboost, lightgbm, xgboost, torch, optuna, jupyterlab, ipykernel, yaml, pytest"
python -m jupyterlab
```

If a boosting library reports a missing `libomp.dylib`, install `libomp` with Homebrew and retry the import check.

## Competition settings

Paths in `configs/` are relative to the repository root. Both configurations use seed 42 and five shuffled folds.

- [Titanic](configs/titanic.yaml) uses stratified folds for binary classification of `Survived`. Higher accuracy is better.
- [House Prices](configs/house_prices.yaml) uses standard K-fold for regression of `SalePrice`. Lower RMSE between the natural logs of positive predicted and actual prices is better.
