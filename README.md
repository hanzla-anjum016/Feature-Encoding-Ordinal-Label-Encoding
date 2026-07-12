# Feature Engineering — Encoding Categorical Data

A practice notebook exploring two common **categorical encoding techniques** — Ordinal Encoding and Label Encoding — using a small customer dataset.

## 📌 Overview

Most ML algorithms require numeric input, so categorical (text-based) columns need to be converted into numbers before training a model. This notebook walks through identifying which encoding technique fits which type of categorical column, and applies them using scikit-learn.

## 📂 Files

| File | Description |
|---|---|
| `feature-engineering-practice-encoding-categories.ipynb` | Main notebook with all analysis and encoding steps |
| `customer.csv` | Customer dataset (50 rows) — age, gender, review, education, and purchase decision |

## 🧪 Dataset

The dataset contains 5 columns: `age`, `gender`, `review`, `education`, and `purchased` (target). This notebook focuses on the **`review`**, **`education`**, and **`purchased`** columns to practice ordinal and label encoding. (`age` and `gender` are excluded from this particular exercise — gender would typically need One-Hot Encoding since it has no natural order, while age is already numeric.)

## 🔍 What the Notebook Covers

1. **Loading the data** — reads `customer.csv` and inspects its shape and sample rows.
2. **Identifying encoding needs** — reasoning through which columns need which encoding technique based on whether categories have a natural order:
   - `review` (Poor → Average → Good) and `education` (School → UG → PG) have a clear rank order → **Ordinal Encoding**
   - `purchased` (Yes/No) is a binary target → **Label Encoding**
3. **Train/test split** — splits the data 70/30 using `train_test_split`.
4. **Ordinal Encoding** — fits `OrdinalEncoder` (with explicitly defined category order) on the training data and transforms both train and test sets.
5. **Label Encoding** — fits `LabelEncoder` on the target column (`purchased`) and transforms train/test labels into 0/1.

## 🛠️ Requirements

```
pandas
numpy
seaborn
matplotlib
scikit-learn
```

Install with:
```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

## ▶️ How to Run

1. Make sure `customer.csv` is in the same directory as the notebook.
2. Open the notebook in Jupyter:
   ```bash
   jupyter notebook feature-engineering-practice-encoding-categories.ipynb
   ```
3. Run all cells in order.

## 📚 Concepts Learned

- **Ordinal Encoding**: converts categories into numbers based on a meaningful rank/order (e.g. `Poor=0, Average=1, Good=2`). Important to explicitly define the order — otherwise the encoder may assign it alphabetically, which can be wrong.
- **Label Encoding**: converts categories (typically a target/output column) into numeric labels (e.g. `No=0, Yes=1`). Best suited for binary or target columns, not for input features with no inherent order (those should use One-Hot Encoding instead).

---

*Part of my Machine Learning practice journey — learning core feature engineering concepts hands-on.*
