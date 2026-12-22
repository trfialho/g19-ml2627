# Predicting Repeat Purchases Within 90 Days

Binary classification of whether a wholesale customer buys again within 90 days of a purchase. Group project for Machine Learning 2026/2027, MDSAA, NOVA IMS. Group 19: Diogo Maneta, Fábio Carretas, Pedro Gaspar and Tomás Fialho.

The final notebook is [`notebooks/project/work_base.ipynb`](notebooks/project/work_base.ipynb), exactly as submitted on 22 December 2026.

## Results
The final model is a soft-voting ensemble of a logistic regression, a random forest and a gradient boosting, inside one scikit-learn pipeline.

| Metric | Score |
|---|---|
| Validation ROC AUC (5 time-ordered folds) | 0.7927 |
| Validation F1 | 0.7497 |
| Public Kaggle F1 | 0.79045 |

## Structure
- `notebooks/project/`: the final notebook.
- `notebooks/exploration/`: working notebooks that led to it.
- `notebooks/homework/`: the homework, submitted on 26 October 2026 (tag `homework-final`).
- `submissions/`: prediction files sent to Kaggle for the homework and the project.

## How to run
1. Create the environment with `conda env create -f environment.yml` and activate it with `conda activate machine_learning`.
2. The course data is not in this repository. Create a folder called `data` next to this file, with `train.csv`, `test.csv`, `clientes.csv` and `sample_submission.csv`.
3. Open the final notebook and run all cells in order. A full run takes between 45 minutes and one hour.
