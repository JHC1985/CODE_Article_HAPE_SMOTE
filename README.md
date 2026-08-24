# HAPE Classification Using Random Forest and SMOTE

This repository contains the Python code used for the classification analysis of **High-Altitude Pulmonary Edema (HAPE)** using machine learning techniques.

The analysis evaluates a **Random Forest classifier** and investigates the effect of class balancing using the **Synthetic Minority Over-sampling Technique (SMOTE)**.

## Repository Contents

* `RandomForestClassifier_HAPE.ipynb` — Jupyter Notebook containing the complete analysis and model evaluation.
* `randomforestclassifier_HAPE.py` — Python version of the analysis.

## Methodology

The implemented workflow includes:

1. Data preprocessing.
2. Feature selection using LASSO logistic regression.
3. Selection of clinical variables for HAPE classification.
4. Feature standardization using `StandardScaler`.
5. Class balancing using SMOTE.
6. Training of a Random Forest classifier.
7. Model evaluation using:

   * Accuracy
   * Balanced accuracy
   * Confusion matrix
   * Classification report
   * ROC curve
   * Area Under the Curve (AUC)

The analysis considers clinical variables including:

* Gender
* Age
* Systolic pressure (SP)
* Diastolic pressure (DP)
* Body Mass Index (BMI)
* Mean Corpuscular Hemoglobin Concentration (MCHC)
* Hemoglobin (HGB)
* Red Blood Cell count (RBC)

The target variable is `Yhape`, representing the HAPE classification.

## Requirements

The analysis was developed in Python and requires the following libraries:

```text
pandas
scikit-learn
imbalanced-learn
matplotlib
seaborn
```

The required packages can be installed using:

```bash
pip install pandas scikit-learn imbalanced-learn matplotlib seaborn
```

## Data Availability

The datasets used in this study are **not included in this repository**.

The code expects the following data files:

```text
Raw_Data_ (1).csv
consolidated_data.csv
```

Users with authorized access to the datasets should place the corresponding files in the same directory as the notebook or modify the file paths in the code accordingly.

## Running the Analysis

Clone the repository:

```bash
git clone https://github.com/JHC1985/CODE_Article_HAPE_SMOTE.git
```

Open the Jupyter Notebook:

```text
RandomForestClassifier_HAPE.ipynb
```

and execute the cells sequentially.

## Reproducibility

Random seeds (`random_state=42`) are used in the machine learning workflow to improve reproducibility of the experiments.

## Citation

If you use this code in academic work, please cite the associated research article.

**Article citation:** To be added after publication.

## Authors

Code developed as part of the research study on machine-learning-based classification of High-Altitude Pulmonary Edema (HAPE).
