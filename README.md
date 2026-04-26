# 📡 Fiberbits Customer Activity Classification

A machine learning project that predicts whether a telecom customer is active or inactive using the Fiberbits dataset.

---

## 🎯 Objective

Perform exploratory data analysis and build classification models to identify key factors influencing customer activity, helping telecom companies make data-driven decisions to reduce churn and improve retention.

---

## 📁 Project Structure
📦 fiberbits-classification
┣ 📓 fiberbits_simple_model.ipynb    # EDA + Single-feature Logistic Regression
┣ 📓 fiberbits_advanced_model.ipynb  # Multi-feature LR + Random Forest + Comparison
┣ 📊 fiberbits.xlsx                  # Dataset
┗ 📄 README.md
---

## 📊 Dataset Features

| Feature | Description |
|---|---|
| `active_cust` | Target — 1 = Active, 0 = Inactive |
| `income` | Customer monthly income |
| `months_on_network` | Tenure in months |
| `Num_complaints` | Number of complaints raised |
| `number_plan_changes` | Number of plan changes made |
| `relocated` | Whether customer relocated (binary) |
| `monthly_bill` | Monthly billing amount |
| `technical_issues_per_month` | Technical issues logged per month |
| `Speed_test_result` | Internet speed test score |

---

## 🔬 Tasks Covered

### Task 1 — EDA & Preprocessing
- Summary statistics and data structure exploration
- Missing value detection and handling
- Correlation heatmap and feature-target association analysis
- Distribution plots by customer activity status

### Task 2 — Simple Model (Single Feature)
- Best predictor selected: `Num_complaints` (r = −0.63)
- Binary Logistic Regression
- Evaluated using Accuracy, Confusion Matrix, Precision, Recall, F1-score

### Task 3 — Advanced Model (Multiple Features)
- Logistic Regression with all 8 features
- Random Forest Classifier
- ROC curve comparison across all models
- Feature importance analysis

---

## 📈 Results

| Model | Features | Accuracy | AUC |
|---|---|---|---|
| Logistic Regression (simple) | 1 | ~74% | ~0.81 |
| Logistic Regression (multi) | 8 | ~90% | ~0.96 |
| Random Forest | 8 | ~95%+ | ~0.99 |

---

## 🔑 Key Customer Activity Indicators

1. **`Num_complaints`** — strongest churn signal; high complaints = likely inactive
2. **`Speed_test_result`** — better speed retains customers
3. **`relocated`** — relocated customers tend to stay active
4. **`number_plan_changes`** — frequent changes indicate engagement
5. **`technical_issues_per_month`** — rising issues signal churn risk

---

## 💡 Business Insights

- Flag customers with **6+ complaints** for proactive support intervention
- Prioritise **network upgrades** in areas with poor speed test scores
- Monthly bill alone is **not** a strong churn predictor — service quality matters more
- Reward customers who actively **manage their plans** with loyalty benefits

---

## ⚙️ Setup & Usage

**1. Clone the repository**
```bash
git clone https://github.com/your-username/fiberbits-classification.git
cd fiberbits-classification
```

**2. Install dependencies**
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

**3. Run the notebooks in order**
fiberbits_simple_model.ipynb   → first
fiberbits_advanced_model.ipynb → second
> Make sure `fiberbits.xlsx` is in the same directory as the notebooks.

---

## 🛠️ Libraries Used

`pandas` · `numpy` · `matplotlib` · `seaborn` · `scikit-learn`


