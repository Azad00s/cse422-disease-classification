# Disease Classification Using Supervised and Unsupervised Learning

**University coursework project | CSE422 - Machine Learning**

This project investigates whether numerical, demographic, and lifestyle-related patient features can classify records into three disease categories: **Type A, Type B, and Type C**. It was completed as part of a university Machine Learning course and applies supervised and unsupervised AI/ML techniques in Python.

> **Important:** This is an academic machine-learning project, not a medical product. The models are not suitable for clinical diagnosis or treatment decisions.

## Project overview

The dataset used for the coursework contains 1,800 records and nine columns: eight input features and one target (`Disease_Type`). The input features are:

| Type | Features |
|---|---|
| Numerical | `Age`, `BMI`, `Blood_Pressure`, `Cholesterol`, `Heart_Rate` |
| Categorical | `Smoking_Habit`, `Physical_Activity_Level`, `Family_History` |
| Target | `Disease_Type` (`Type A`, `Type B`, or `Type C`) |

The dataset has missing values in BMI, cholesterol, and smoking habit. The original dataset file is **not included** in this repository. See [Running the notebook](#running-the-notebook) for the expected CSV structure.

## What the project does

1. **Exploratory data analysis:** examines distributions, missing values, potential outliers, correlations, and relationships between features and disease labels.
2. **Preprocessing:** uses a stratified 80/20 train-test split; imputes numerical values with the training median and categorical values with the training mode; standardizes numerical features; and one-hot encodes categorical features. Preprocessing is fitted on the training data before being applied to the test data.
3. **Feature selection:** evaluates Mutual Information scores and compares subsets of 3, 5, 7, and all 9 processed features using five-fold cross-validation. All 9 features are retained for the final supervised models.
4. **Supervised learning:** compares a majority-class baseline, Logistic Regression, Decision Tree, and a Neural Network built with TensorFlow/Keras. Logistic Regression and Decision Tree are evaluated in default and tuned configurations.
5. **Unsupervised learning:** applies K-Means without using disease labels during fitting. PCA is used to visualize the clusters; ARI and NMI are calculated afterward to compare cluster assignments with the known labels.
6. **Evaluation:** compares accuracy, macro precision, macro recall, macro F1-score, ROC-AUC, confusion matrices, and bootstrap confidence intervals.

## Results

The following values are taken from the accompanying project report. Precision, recall, F1, and ROC-AUC are macro-averaged.

| Model | Test accuracy | Macro F1 | Macro ROC-AUC |
|---|---:|---:|---:|
| Majority-class baseline | 0.353 | 0.174 | 0.500 |
| Logistic Regression (default) | 0.314 | 0.302 | 0.493 |
| Logistic Regression (tuned) | 0.322 | 0.321 | 0.486 |
| Decision Tree (default) | 0.331 | 0.331 | 0.497 |
| **Decision Tree (tuned)** | **0.383** | **0.383** | **0.532** |
| Neural Network (Keras) | 0.311 | 0.276 | 0.487 |

The tuned Decision Tree was the strongest supervised model in the reported test-set comparison. Its 95% bootstrap confidence interval for accuracy was **0.333 to 0.436**, which includes the majority-class baseline accuracy of 0.353. Its advantage should therefore be interpreted cautiously.

For K-Means, the selected number of clusters was **k = 2**. The training Silhouette Score was approximately **0.123**; test-set external evaluation gave an **Adjusted Rand Index (ARI) of 0.003** and **Normalized Mutual Information (NMI) of 0.0058**. These results indicate that the discovered clusters had very little agreement with the disease categories.

**Main takeaway:** the available features provided limited predictive information for distinguishing the three disease labels. The findings are specific to this dataset and do not establish medical causes or relationships.

## Repository structure

```text
cse422-disease-classification/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Disease_Classification_CSE422.ipynb
└── report/
    └── Project_Report_Public.pdf
```

## Running the notebook

The notebook was prepared for **Google Colab** and uses `google.colab.files.upload()` to select the dataset CSV.

1. Open `notebooks/Disease_Classification_CSE422.ipynb` in Google Colab.
2. Upload the CSV file when the dataset-loading cell prompts you.
3. Run the notebook from the first cell in order.

The CSV must contain these exact column names:

```text
Age, BMI, Blood_Pressure, Cholesterol, Heart_Rate,
Smoking_Habit, Physical_Activity_Level, Family_History, Disease_Type
```

The target column should contain the three labels `Type A`, `Type B`, and `Type C`. The dataset is not stored in this repository; only use or publish a dataset when you have permission to do so.

### Python packages

The notebook uses Python libraries listed in [`requirements.txt`](requirements.txt). Google Colab already provides many common scientific Python packages; the notebook's upload cell specifically requires the Colab environment.

## Files

- **Notebook:** the end-to-end analysis, preprocessing, training, evaluation, and visualizations.
- **Project report:** an eight-page report documenting the methodology, tables, figures, results, discussion, and references. The public copy keeps the authors' names and omits student ID numbers.

## Course context and authors

Completed as a university coursework project for **CSE422 - Machine Learning**.

**Authors listed in the project report:**
- Afifa Tanjeem Adiba
- Humaira Binte Azad

## Limitations and responsible use

- The dataset is not included, and its provenance and disease-label generation process are not established by this analysis.
- The reported model scores are modest; the best model's confidence interval overlaps the majority baseline.
- The Neural Network was not tuned in the reported comparison, and its training may vary between runs.
- Feature importance and model coefficients are predictive-model outputs, not evidence of medical causation.
- The project must not be used for clinical diagnosis, risk assessment, or treatment decisions.

## License

No open-source license is included. Before adding one, confirm that the course rules, dataset terms, and all project contributors permit public redistribution.
