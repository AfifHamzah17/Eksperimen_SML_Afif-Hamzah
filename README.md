# Eksperimen SML — Automobile Dataset

Data-preprocessing experiment for the Dicoding *Membangun Machine Learning System*
course: cleaning and preparing the Automobile dataset for model training.

**Python · Jupyter Notebook · pandas**

---

## Contents

```
Automobile_raw.csv                  Original dataset (missing values, mixed types)
preprocessing/
├── Eksperimen_Afif_Hamzah.ipynb    EDA + cleaning notebook
└── automobile_clean.csv            Cleaned output
```

---

## What the notebook does

1. Loads the raw CSV and inspects dtypes, nulls and duplicates
2. Handles missing values and normalises inconsistent categorical values
3. Encodes categorical features and scales numerics
4. Exports `automobile_clean.csv` for the training step

---

## Running

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook preprocessing/Eksperimen_Afif_Hamzah.ipynb
```
