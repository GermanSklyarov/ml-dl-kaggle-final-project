# ML and deep learning project plan

Work on both competitions one phase at a time. Stop after each phase for manual review and experimentation. For each future experiment, record the question, configuration, seed, validation split, metric, outcome and next decision.

| Phase | Scope | Review goal |
| --- | --- | --- |
| 0 | Project setup | Verify the environment, file layout, Git exclusions and competition settings. |
| 1 | EDA | Describe the data, target distributions, missing values and possible leakage. |
| 2 | Baseline and cross-validation | Establish simple reference scores and repeatable folds for each task. |
| 3 | Preprocessing experiments | Compare imputation, encoding and scaling fitted inside each training fold. |
| 4 | Classic ML models | Compare linear and tree-based methods using the same folds. |
| 5 | Gradient boosting | Compare CatBoost, LightGBM and XGBoost on CPU. |
| 6 | Feature engineering | Test feature hypotheses individually and measure their effects. |
| 7 | Deep learning | Compare tabular neural networks with the strongest earlier baselines. |
| 8 | Hyperparameter optimization | Define an Optuna budget and check for overfitting to validation folds. |
| 9 | Ensembles and stacking | Evaluate blends and stacking with out-of-fold predictions. |
| 10 | Results and error analysis | Compare scores and fold variability, then investigate recurring errors. |
| 11 | Reproducibility and final review | Repeat selected runs in a fresh environment and explain choices, trade-offs and limitations. |

**Current checkpoint** — Phase 1.1 [Titanic EDA](notebooks/titanic/01_eda.ipynb) is implemented and awaiting manual review. Run the notebook, answer the review questions and complete the experiment table before moving on.
