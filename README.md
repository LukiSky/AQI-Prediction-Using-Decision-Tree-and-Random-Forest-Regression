# AQI-Prediction-Using-Decision-Tree-and-Random-Forest-Regression

Absolutely — here is a polished, complete **README.md** tailored specifically to your AQI Prediction (Decision Tree vs Random Forest) project.
You can copy-paste this directly into your GitHub repository.

---

# 📘 **Air Quality Index (AQI) Prediction Using Decision Tree & Random Forest Regression**

This repository contains an AI regression project aimed at predicting the **annual Air Quality Index (AQI)** using **monthly AQI data** from the Kaggle *Air Quality Index* dataset.
Two machine learning models were developed, optimised, and compared:

* 🌳 **Decision Tree Regressor**
* 🌲 **Random Forest Regressor**

The project demonstrates how tree-based machine learning models can provide accurate, low-cost support for environmental monitoring where physical sensors can be expensive to deploy and maintain.

---

## 📁 **Project Structure**

```
├── data/                        # Dataset (if included)
├── notebook/                    # Jupyter Notebook solution
├── reports/                     # Project report documents
├── README.md                    # Project documentation (this file)
```

---

## 📖 **Project Overview**

Physical AQI monitoring requires costly equipment and maintenance. This project explores whether AI models can reliably predict the **annual average AQI** using only 12 monthly AQI values.

### **Objectives**

* Clean and prepare the AQI dataset
* Train Decision Tree and Random Forest regression models
* Optimise both models using **GridSearchCV (5-fold CV)**
* Evaluate and compare model performance
* Recommend the best model for real-world implementation

---

## 📊 **Dataset Description**

**Source:** Kaggle — *Air Quality Index* dataset (Samudrala, 2024)

The dataset contains AQI data for **5,377 cities** worldwide, with:

* Rank
* City name
* Annual average AQI
* Monthly AQI values (Jan–Dec)

After cleaning missing values:

* **Final dataset:** 4,419 complete city records
* **Input features:** 12 monthly AQI values
* **Target variable:** Annual average AQI

---

## 🔧 **Technologies & Libraries**

* **Python 3.x**
* **NumPy** – numerical operations
* **Pandas** – data processing
* **Matplotlib** – visualisation
* **Scikit-learn** – machine learning

  * DecisionTreeRegressor
  * RandomForestRegressor
  * GridSearchCV
  * train_test_split
  * Regression metrics

---

## 🚀 **Methodology**

### **1. Data Preprocessing**

* Dropped rows with missing or invalid values
* Selected monthly AQI values as features
* Retained outliers to preserve real pollution events
* 80/20 train-test split
* Two samples reserved for “future validation”

### **2. Hyperparameter Tuning**

Used **GridSearchCV** (5-fold CV) to find the optimal parameters.

#### **Decision Tree (Best Parameters)**

* `max_depth = None`
* `min_samples_split = 2`
* `min_samples_leaf = 1`
* `criterion = friedman_mse`

#### **Random Forest (Best Parameters)**

* `n_estimators = 200`
* `max_depth = None`
* `min_samples_split = 2`
* `min_samples_leaf = 1`
* `max_features = "sqrt"`

---

## 📈 **Results**

### **Performance Comparison**

| Metric       | Decision Tree | Random Forest | Best |
| ------------ | ------------- | ------------- | ---- |
| **MAE**      | 2.1939        | **0.8515**    | ✓    |
| **RMSE**     | 3.9373        | **1.9046**    | ✓    |
| **R² Score** | 0.9803        | **0.9954**    | ✓    |
| **MAPE**     | 0.0680        | **0.0277**    | ✓    |

The **Random Forest Regressor** outperformed the Decision Tree across all metrics, with:

* ✔ Higher accuracy
* ✔ Lower error
* ✔ Better generalisation
* ✔ More stability

---

## 📌 **Conclusion**

The optimised **Random Forest Regressor** is the best model for predicting annual AQI from monthly data.
Its high R² score (0.9954) and low error metrics demonstrate strong predictive capability suitable for:

* Government environmental monitoring
* City planning and pollution forecasting
* Public health decision support

Random Forest provides a reliable, low-cost alternative to physical AQI monitoring infrastructure.

---


Just tell me what you’d like!
