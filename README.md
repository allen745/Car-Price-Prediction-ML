# Car-Price-Prediction-ML

# Car Price Prediction Using Linear and Lasso Regression

This repository contains a machine learning pipeline that collects, merges, and pre-processes car market datasets from multiple sources to predict a vehicle's selling price. It evaluates and compares the performance of both **Linear Regression** and **Lasso Regression** models.

## 📌 Project Overview
* **Data Sources:** Automatically merges and standardizes multiple variations of vehicle listing data (including v1, v3, and v4 formatted CSV files).
* **Pre-processing:** Handles automated casing alignment, string formatting, missing values, and custom integer mapping for categorical variables.
* **Models Implemented:** Linear Regression & Lasso Regression.
* **Evaluation Metric:** R² (Coefficient of Determination) Score.

---

## 📂 Project Structure
```text
├── data/
│   └── car data/
│       ├── car data.csv                 # Baseline dataset
│       ├── CAR DETAILS FROM CAR DEKHO.csv
│       ├── Car details v3.csv
│       └── car details v4.csv
├── project files/
│   └── Car Price Prediction.py         # Main pipeline script
└── README.md                            # Documentation
```

---

## 🛠️ Installation & Setup

1. **Clone the repository or navigate to your project workspace:**
   ```bash
   cd "C:\Users\allen\OneDrive\Desktop\understanding"
   ```

2. **Activate your virtual environment:**
   ```bash
   .venv\Scripts\activate
   ```

3. **Install the required packages:**
   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```

---

## 🤖 Features & Data Pipeline

### 1. Data Merging & Standardization
Because various versions of the dataset use slightly different column capitalizations (e.g., `selling_price` vs `Selling_Price`) and text casing (e.g., `petrol` vs `Petrol`), the pipeline automatically:
* Converts all file headers to **Title Case**.
* Maps alternative labels (like `Name` to `Car_Name`).
* Re-formats string inputs to prevent broken mappings during dictionary replacements.

### 2. Features Used for Model Training
* `Year`: The manufacturing year of the vehicle.
* `Present_Price`: The current showroom price of the car (in Lakhs).
* `Kms_Driven`: Total kilometers the car has traveled.
* `Fuel_Type`: Encoded numerically (`Petrol: 0`, `Diesel: 1`, `CNG: 2`).
* `Seller_Type`: Encoded numerically (`Dealer: 0`, `Individual: 1`).
* `Transmission`: Encoded numerically (`Manual: 0`, `Automatic: 1`).
* `Owner`: Number of previous owners.

### 3. Target Variable
* `Selling_Price`: The price at which the car is being sold (in Lakhs).

---

## 🚀 How to Run

Execute the core script through your terminal or IDE terminal path:
```bash
python "project files/Car Price Prediction.py"
```

---

## 📊 Results Summary

When tested against the baseline slice (`car data.csv`), the evaluation metrics yielded the following performance benchmarks:

| Model | Training $R^2$ Score | Testing $R^2$ Score |
| :--- | :---: | :---: |
| **Linear Regression** | ~0.88 | ~0.84 |
| **Lasso Regression** | ~0.84 | ~0.87 |

**MADE BY** :- 
**Allen Stivanson Christian** | **Patent Holder**
