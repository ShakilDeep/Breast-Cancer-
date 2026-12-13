# Breast Cancer Classification

Classifies tumours as benign or malignant from cell-nucleus measurements. A learning project, not a diagnostic tool.

## How it works

- Data: the breast cancer dataset bundled with scikit-learn (569 samples, 30 features)
- Model: logistic regression

## Result

93% accuracy on a held-out 10% test split (57 samples).

## Run it

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook "Breast Cancer.ipynb"
```
