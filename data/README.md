# Dataset documentation

File: `disease_classification_dataset.csv`

## Summary

- 1,800 rows and 9 columns
- 8 input features and 1 target column (`Disease_Type`)
- 5 numerical input features and 3 categorical input features
- 90 missing values each in `BMI`, `Cholesterol`, and `Smoking_Habit`
- No duplicate rows detected in the supplied CSV

## Columns

| Column | Role | Type | Meaning |
|---|---|---|---|
| `Age` | Input | Numerical | Age |
| `BMI` | Input | Numerical | Body mass index |
| `Blood_Pressure` | Input | Numerical | Blood pressure |
| `Cholesterol` | Input | Numerical | Cholesterol |
| `Heart_Rate` | Input | Numerical | Heart rate |
| `Smoking_Habit` | Input | Categorical | Smoking category |
| `Physical_Activity_Level` | Input | Categorical | High, Moderate, or Low |
| `Family_History` | Input | Categorical | Yes/No |
| `Disease_Type` | Target | Categorical | Type A, Type B, or Type C |

## Target distribution

| Target | Records |
|---|---:|
| Type A | 589 |
| Type B | 634 |
| Type C | 577 |

## Provenance and responsible use

The supplied project report does not identify the original source of this dataset or explain how its disease labels were generated. Do not assume that the records are verified clinical observations or that the labels correspond to real diagnoses.

Before publishing this CSV in a public repository, verify the source and redistribution terms, applicable university/course rules, and permission from all project contributors. If these are real health records, confirm that they are appropriately de-identified and approved for public sharing. This dataset and the models built from it are for academic experimentation only, not clinical use.
