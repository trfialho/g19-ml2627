# Project Kaggle submissions

Prediction files uploaded to Kaggle for the final project.

- Naming: `ML_Group_XX_VersionYY.csv` (a new version number for every upload).
- Format: columns `ID,repeat_purchase_90d`, all 986 test IDs once, values 0 or 1,
  no index column.
- The file selected as the final Kaggle submission must be reproducible by the
  delivered notebook; its version is recorded below.

Final selected submission: `ML_Group_19_Version08.csv`

| Version | Model / change | Leaderboard score |
|---|---|---|
| 08 | Equal-weight soft vote of tuned logistic regression, random forest and gradient boosting, with the feature selection vote, threshold 0.5 | 0.79045 |
