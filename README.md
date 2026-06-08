# Application-of-ML-models-on-Breast-Cancer-Datasets
## Overview
This project applies multiple Machine Learning classification algorithms 
on the Wisconsin Diagnostic Breast Cancer (WDBC) dataset to predict 
whether a tumor is Benign (B) or Malignant (M).

The project was developed as part of an academic research study to 
compare the performance of various ML models on medical diagnostic data.

Dataset
- Source: UCI Machine Learning Repository
- Name: Wisconsin Diagnostic Breast Cancer (WDBC)
- Samples:569 patients
- Features:30 numeric features (radius, texture, perimeter, area, etc.)
- Target:Diagnosis — Benign (0) or Malignant (1)

| Class | Label | Count |
|-------|-------|-------|
| Benign | 0 | 357 |
| Malignant | 1 | 212 |

---

ML Models Used
| Model | Accuracy |
|-------|----------|
| K-Nearest Neighbors (KNN) | ~95% |
| Decision Tree | ~93% |
| Random Forest | ~96% |
| Support Vector Machine (SVM) | ~97% |
| Linear Regression (for analysis) | ~96% |

## Project Structure
├── breast_cancer_ml_research.ipynb   # Main notebook with all code
├── requirements.txt                  # Required libraries
└── README.md                         # Project documentation

## Steps Covered in the Notebook
1. Importing Libraries
2. Loading the Dataset
3. Data Preprocessing (missing values, encoding, scaling)
4. Exploratory Data Analysis (EDA)
5. Train-Test Split (80/20)
6. SMOTE Balancing
7. ML Model Implementation & Evaluation
8. Model Comparison

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/ShreyaChourasia/Application-of-ML-models-on-Breast-Cancer-Datasets.git
```

**2. Install required libraries**
```bash
pip install -r requirements.txt
```

3. Open the notebook
```bash
jupyter notebook breast_cancer_ml_research.ipynb

## Libraries Used
- Pandas, NumPy, Matplotlib, Seaborn
- Scikit-learn, Imbalanced-learn

## Author
Shreya Chourasia
B.Tech — Artificial Intelligence & Machine Learning