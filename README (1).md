# Disease Classification Using Supervised and Unsupervised Learning

**University coursework project | CSE422 Artificial Intelligence | Machine Learning focus**

This project explores whether numerical and categorical patient-related features can classify records into three disease categories: **Type A, Type B, and Type C**. It was completed as part of a university AI course and applies supervised and unsupervised machine-learning techniques in Python.

> **Academic-use disclaimer:** This project is an educational experiment. Its models are not validated medical tools and must not be used for diagnosis, screening, risk assessment, or treatment decisions.

## Project at a glance

- **Task:** Three-class classification
- **Dataset:** 1,800 records, 8 input features, and 1 target column
- **Supervised models:** Logistic Regression, Decision Tree, and a Neural Network (TensorFlow/Keras)
- **Unsupervised method:** K-Means clustering
- **Evaluation:** Accuracy, macro precision/recall/F1, ROC-AUC, confusion matrices, bootstrap confidence intervals, Silhouette Score, ARI, and NMI

## Dataset

The CSV is stored at [`data/disease_classification_dataset.csv`](data/disease_classification_dataset.csv).

| Column | Type | Description |
|---|---|---|
| `Age` | Numerical | Age value |
| `BMI` | Numerical | Body mass index |
| `Blood_Pressure` | Numerical | Blood pressure |
| `Cholesterol` | Numerical | Cholesterol value |
| `Heart_Rate` | Numerical | Heart rate |
| `Smoking_Habit` | Categorical | Smoking category |
| `Physical_Activity_Level` | Categorical | High, Moderate, or Low activity |
| `Family_History` | Categorical | Yes/No |
| `Disease_Type` | Target | Type A, Type B, or Type C |

### Dataset checks

| Check | Result |
|---|---:|
| Records | 1,800 |
| Columns | 9 |
| Duplicate rows | 0 |
| Missing `BMI` values | 90 |
| Missing `Cholesterol` values | 90 |
| Missing `Smoking_Habit` values | 90 |
| Type A records | 589 |
| Type B records | 634 |
| Type C records | 577 |

There are five numerical input features and three categorical input features. The target is nearly balanced across the three classes.

**Data provenance:** The accompanying project report does not identify the original source or label-generation process for this dataset. Do not interpret the records as verified clinical data. The dataset should only be redistributed publicly if its source terms, course rules, and contributor permissions allow it.

## Methodology

1. **Exploratory data analysis (EDA):** reviews feature distributions, missing values, potential outliers, correlations, and relationships between features and disease labels.
2. **Train-test split:** uses a stratified 80/20 split with `random_state=42`, producing 1,440 training records and 360 test records.
3. **Preprocessing:** imputes numerical values using the training median and categorical values using the training mode; standardizes numerical features and one-hot encodes categorical features. Preprocessing is fitted on the training partition and then applied to the test partition.
4. **Feature selection:** examines Mutual Information scores and compares subsets of 3, 5, 7, and all 9 processed features using five-fold cross-validation. All 9 features are retained for the reported supervised-model comparison.
5. **Supervised learning:** compares a majority-class baseline, Logistic Regression, Decision Tree, and a Neural Network implemented with TensorFlow/Keras. Logistic Regression and Decision Tree are evaluated in default and tuned configurations.
6. **Unsupervised learning:** applies K-Means without disease labels during fitting. PCA is used for visualization; ARI and NMI are calculated afterward to compare cluster assignments with the known labels.
7. **Evaluation:** reports accuracy, macro precision, macro recall, macro F1-score, ROC-AUC, confusion matrices, and bootstrap confidence intervals.

## Results

The following results are taken from the accompanying project report. Precision, recall, F1, and ROC-AUC are macro-averaged.

| Model | Test accuracy | Macro F1 | Macro ROC-AUC |
|---|---:|---:|---:|
| Majority-class baseline | 0.353 | 0.174 | 0.500 |
| Logistic Regression (default) | 0.314 | 0.302 | 0.493 |
| Logistic Regression (tuned) | 0.322 | 0.321 | 0.486 |
| Decision Tree (default) | 0.331 | 0.331 | 0.497 |
| **Decision Tree (tuned)** | **0.383** | **0.383** | **0.532** |
| Neural Network (Keras) | 0.311 | 0.276 | 0.487 |

The tuned Decision Tree was the strongest supervised model in the reported test-set comparison. Its 95% bootstrap confidence interval for accuracy was **0.333 to 0.436**, which includes the majority-class baseline accuracy of 0.353. Its advantage should therefore be interpreted cautiously.

For K-Means, the selected number of clusters was **k = 2**. The training Silhouette Score was approximately **0.123**. Test-set external evaluation produced an **Adjusted Rand Index (ARI) of 0.003** and **Normalized Mutual Information (NMI) of 0.0058**, indicating very little agreement between the discovered clusters and the disease categories.

**Main finding:** the available features provided limited predictive information for distinguishing the three disease labels. These results apply only to this dataset and do not establish medical causes or relationships.

## Selected visualizations

The following figures are included from the executed project notebook. They summarize the exploratory analysis and the reported model evaluation.

### Numerical feature relationships

![Correlation heatmap of numerical input features](assets/correlation-heatmap.png)

### Supervised model comparison

![Test-set comparison of supervised machine-learning models](assets/model-comparison.png)

### Confusion matrices

![Confusion matrices for the evaluated supervised models](assets/confusion-matrices.png)

### ROC analysis

![Macro-average ROC curves for the supervised models](assets/macro-roc-curves.png)

### Tuned Decision Tree feature importance

![Feature importance scores from the tuned Decision Tree](assets/decision-tree-feature-importance.png)

### K-Means clustering visualization

![K-Means training clusters projected onto the first two principal components](assets/kmeans-pca.png)

*These figures are visual summaries of this academic experiment. They do not establish clinical relationships or diagnostic performance.*

## Repository structure

```text
cse422-disease-classification/
├── assets/
│   ├── confusion-matrices.png
│   ├── correlation-heatmap.png
│   ├── decision-tree-feature-importance.png
│   ├── kmeans-pca.png
│   ├── macro-roc-curves.png
│   └── model-comparison.png
├── data/
│   ├── README.md
│   └── disease_classification_dataset.csv
├── notebooks/
│   └── Disease_Classification_CSE422.ipynb
├── report/
│   └── Project_Report_Public.pdf
├── .gitignore
├── README.md
└── requirements.txt
```

## Getting started

### Option 1: Run in Google Colab

1. Open the notebook: [`notebooks/Disease_Classification_CSE422.ipynb`](notebooks/Disease_Classification_CSE422.ipynb).
2. Open it in Google Colab.
3. Run the cells from top to bottom.
4. The notebook will use the dataset if it is available in the expected folder. Otherwise, it will prompt you to upload the CSV.

### Option 2: Run locally

You need Python 3.10 or later.

```bash
git clone https://github.com/Azad00s/cse422-disease-classification.git
cd cse422-disease-classification
pip install -r requirements.txt
jupyter notebook
```

Then open `notebooks/Disease_Classification_CSE422.ipynb` and run the cells in order. Keep the CSV in the `data/` folder; the notebook checks common repository-relative paths before offering the Google Colab upload fallback.

## Project files

- **Notebook:** end-to-end analysis, preprocessing, model training, evaluation, and visualizations.
- **Dataset:** CSV used by the notebook.
- **Project report:** eight-page report documenting the methodology, tables, figures, results, discussion, and references. The public copy retains the authors' names and omits student ID numbers.

## Course context and authors

This project was completed as university coursework for **CSE422**, with a focus on artificial intelligence and machine learning.

**Authors listed in the project report:**
- Afifa Tanjeem Adiba
- Humaira Binte Azad

## Limitations and responsible use

- The original dataset source and the method used to generate the disease labels are not established in the report.
- The reported model scores are modest; the best model's confidence interval overlaps the majority-class baseline.
- The Neural Network was not tuned in the reported comparison, and training may vary between runs.
- Feature importance and model coefficients are predictive-model outputs, not evidence of medical causation.
- The models are not suitable for clinical diagnosis or treatment decisions.
- Confirm that public redistribution of the dataset and report is permitted by the relevant source terms, course rules, and all project contributors.

## License

No open-source license is included. Before adding one, confirm that the course rules, dataset terms, and all project contributors permit public redistribution.
