# Heart Disease Prediction using Machine Learning

[![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()

---

## Overview

This repository provides a complete workflow for predicting the presence of heart disease using clinical data and a variety of machine learning techniques.  
It demonstrates an end-to-end example: data analysis, visualization, modeling, parameter tuning, and evaluation.

- **Problem Framing:** Predict whether a patient has heart disease based on clinical parameters.
- **Real-World Dataset:** [UCI Heart Disease Dataset (Kaggle)](https://www.kaggle.com/datasets/ronitf/heart-disease-uci)
- **Techniques Demonstrated:** Data cleaning, EDA, visualization, model benchmarking, hyperparameter tuning, and performance reporting.

---

## Contents

- `heart_disease.py` — Main script covering all steps: data loading, EDA, modeling, and evaluation.
- Auto-generated outputs/plots — create your own results by running the script.

---

## Datasets & Tools

- **Dataset:** [Heart Disease UCI (Kaggle)](https://www.kaggle.com/datasets/ronitf/heart-disease-uci)
- **Libraries Used:**
    - [pandas](https://pandas.pydata.org/)
    - [NumPy](https://numpy.org/)
    - [matplotlib](https://matplotlib.org/)
    - [seaborn](https://seaborn.pydata.org/)
    - [scikit-learn](https://scikit-learn.org/)

---

## Requirements

- Python 3.x

Install dependencies with:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## Usage

1. **Download the dataset** ([Kaggle link](https://www.kaggle.com/datasets/ronitf/heart-disease-uci)) and update the path in your script if needed.
2. **Run the script:**
    ```bash
    python heart_disease.py
    ```
3. **Review output:** Plots, accuracy scores, feature importances, and model comparison charts.

---

## Features

- Data exploration and correlation visualization
- Comparison of multiple classifiers (Logistic Regression, KNN, Random Forest)
- Automated model evaluation and reporting (accuracy, precision, recall, F1, ROC/AUC)
- Hyperparameter tuning using GridSearchCV and RandomizedSearchCV
- Feature importance reporting

---

## Example Output

```text
Heart Disease Frequency for Sex plotted
Correlation heatmap plotted
Heart Disease in function of Age and Max Heart Rate plotted
Model scores:
{'KNN': 0.7049, 'Logistic Regression': 0.8852, 'Random Forest': 0.8524}
Tuned model accuracy: 90.16%
Cross-validated metrics:
Accuracy: 84.75%
Precision: 83.41%
Recall: 86.89%
F1: 85.03%
Feature Importance plot rendered
```

---

## File Structure

- `heart_disease.py` — Main code (notebook/script)
- You may create additional data, output, or image folders as needed.

---

## Notes

- Ensure the dataset CSV is accessible and the path is correctly set in the code.
- Plots and analysis are saved/displayed automatically.
- Script is designed for clarity and reproducibility (step-by-step EDA and ML pipeline).

---

## License

MIT License  
Please check dataset usage terms on [Kaggle](https://www.kaggle.com/datasets/ronitf/heart-disease-uci).
