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

## Who did what
Copied from the final notebook; the numbers in brackets are its sections.

| Member | Work done | Contribution (%) |
| :--- | :--- | :--- |
| Diogo Maneta | Feature engineering: the five optional feature groups and their analysis (sections 2.2.3 and 2.4). Open-ended section: neighbour disagreement and learning curve (4.4 and 4.5), and putting the full section together with its final answer (4.7). Final text of sections 3.5 to 3.8, IV and V. | 22% |
| Fábio Carretas | Missing values: separation between missing by design and unexpected, and their tests against the target (2.1.3). Skewness study and the `by_design_fill` and `log1p` steps (2.1.4, 2.2.7 and 2.2.8). First tests of the random forest and the MLP. Open-ended section: purchase hardness and the profile of the hard purchases (4.3 and 4.6). | 18% |
| Pedro Gaspar | Implausible values: cross-column checks and the final treatment (2.1.2). Data exploration by family of variables, features against the target, and the insights and actions table (2.1.4 to 2.1.6). Feature selection: comparison of four methods, the 2-of-3 vote and the final choice (3.4). Text of section I. Text review of sections 2.1 and 3.1 to 3.4. | 30% |
| Tomás Fialho | Coordination of the group and integration of everyone's work into this notebook. Pipeline and assessment strategy (2.5 and 3.1), preprocessing ablation (3.3), model benchmark, tuning and ensemble (3.5 to 3.8), and the Kaggle predictions (V). Choice of the question and plan of the open-ended section (4.1). Text of sections 2.2 to 2.5. | 30% |

## Structure
- `notebooks/project/`: the final notebook.
- `notebooks/exploration/`: working notebooks that led to it.
- `notebooks/homework/`: the homework, submitted on 26 October 2026 (tag `homework-final`).
- `submissions/`: prediction files sent to Kaggle for the homework and the project.
- `docs/`: the Git guide and notes the group used while working (in Portuguese).

## How to run
1. Create the environment with `conda env create -f environment.yml` and activate it with `conda activate machine_learning`.
2. The course data is not in this repository. Create a folder called `data` next to this file, with `train.csv`, `test.csv`, `clientes.csv` and `sample_submission.csv`.
3. Open the final notebook and run all cells in order. A full run takes between 45 minutes and one hour.

## Use of AI
We used AI assistants (large language models) throughout this project, and each member chose their own tools. They helped us plan the work, review the notebook and find errors. They also wrote or edited parts of the code and of the text, including the abstract and the conclusions. We chose the methods, the final model and the open-ended question, and checked the results against the notebook's outputs. Many of the commits made with AI help name the tool as co-author.
