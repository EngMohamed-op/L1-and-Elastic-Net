# L1-and-Elastic-Net
# 🏥 Insurance Cost Prediction — Lasso Regression (L1)-Elastic-net

## Project Overview
This project applies **Lasso Regression** and Elastic net to predict individual
medical insurance expenses based on personal attributes.

Built as part of the **Mini Project: Regression Algorithms Exploration**.

---

## Dataset
- **Source:** [Medical Cost Personal Dataset — Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Rows:** 1,338 patients
- **Target:** `expenses` (insurance cost in $)

| Feature  | Description              | Type        |
|----------|--------------------------|-------------|
| age      | Patient age in years     | Numeric     |
| sex      | male / female            | Categorical |
| bmi      | Body Mass Index          | Numeric     |
| children | Number of dependents     | Numeric     |
| smoker   | yes / no                 | Categorical |
| region   | Geographic region        | Categorical |
| expenses | Insurance cost ($)       | Target      |

---

## Project Structure
```
├── insurance.csv          # Dataset
├── lasso_regression.ipynb # Main Jupyter Notebook
├── README.md              # This file
```

---

## Notebook Structure
1. Introduction
2. Algorithm Explanation
3. Exploratory Data Analysis (EDA)
4. Data Preprocessing
5. Model Training — Linear vs Lasso
6. Model Evaluation
7. Bonus — Model Improvement
8. Conclusion

---

## Results

| Metric | Linear Regression | Lasso Regression |
|--------|-------------------|------------------|
| MAE    | $4,187            | $4,195           |
| RMSE   | $5,800            | $5,820           |
| R²     | 0.7833            | 0.7818           |

### Feature Coefficients (Lasso)
| Feature  | Coefficient | Impact        |
|----------|-------------|---------------|
| smoker   | 9,460$      | ⬆️ Very High  |
| age      | 3,533$      | ⬆️ High       |
| bmi      | 1,927$      | ⬆️ Medium     |
| children | 431$        | ⬆️ Low        |
| region   | -192$       | ⬇️ Minimal    |
| sex      | 0$          | ✂️ Eliminated |

---

## How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/insurance-lasso.git
cd insurance-lasso
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Run the Notebook
```bash
jupyter notebook lasso_regression.ipynb
```

---



## Dependencies
```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Algorithm
**Lasso Regression (L1 Regularization)**

Loss = Σ(yᵢ - ŷᵢ)² + λ * Σ|βⱼ|

The L1 penalty shrinks irrelevant feature coefficients
to exactly zero — performing automatic feature selection.

---

## Team
Mini Project — Regression Algorithms Exploration
