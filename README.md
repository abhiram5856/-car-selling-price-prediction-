# -car-selling-price-prediction-

ML model for car selling price prediction using CarDekho.com guideded by Krish Naik

# 🚗 Car Price Prediction System

A Machine Learning project that predicts the **selling price of a used car** based on various features such as present price, kilometers driven, fuel type, transmission, and ownership.

---

## 🚀 Project Overview

This project builds a regression model to estimate the resale value of cars using real-world data. It follows a complete ML lifecycle:

* Data Cleaning & Preprocessing
* Feature Engineering
* Exploratory Data Analysis (EDA)
* Model Training & Hyperparameter Tuning
* Model Evaluation
* Model Deployment (via saved `.pkl` file)

---

## 📂 Dataset Information

The dataset contains **301 records** with the following features :

* Year
* Selling Price (Target Variable)
* Present Price
* Kms Driven
* Fuel Type (Petrol / Diesel / CNG)
* Seller Type (Dealer / Individual)
* Transmission (Manual / Automatic)
* Owner

---

## 🛠️ Tech Stack

* **Language:** Python 🐍
* **Libraries:**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn
  * Scikit-learn
  * Pickle

---

## ⚙️ Workflow

### 1. Data Preprocessing

* Removed irrelevant column (`Car_Name`)
* Checked and confirmed no missing values
* Created new feature:

  * `Car Age = Current Year - Year`
* Dropped unnecessary columns

---

### 2. Feature Engineering

* Applied **One-Hot Encoding** on categorical variables:

  * Fuel Type
  * Seller Type
  * Transmission

---

### 3. Exploratory Data Analysis (EDA)

* Pairplot visualization
* Correlation heatmap
* Feature importance analysis using ExtraTreesRegressor

---

### 4. Model Building

* Used **Random Forest Regressor**
* Performed **Hyperparameter Tuning** using `RandomizedSearchCV`

#### Best Parameters:

* n_estimators: 1000
* max_depth: 17
* max_features: sqrt
* min_samples_split: 2
* min_samples_leaf: 1

---

### 5. Model Evaluation

Evaluation metrics:

* **MAE:** ~1.00
* **MSE:** ~8.47
* **RMSE:** ~1.00

✔️ Model performs well with low prediction error

---

## 📊 Key Insights

* Present price is the most influential feature
* Newer cars (low age) have higher resale value
* Diesel cars tend to have better resale value
* Manual transmission dominates dataset
* Kilometers driven negatively impacts price

---

## 💾 Model Saving

The trained model is saved using Pickle:

```bash
random_forest_regression_model.pkl
```

---

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/your-username/car-price-prediction.git
cd car-price-prediction
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the notebook:

```bash
jupyter notebook
```

---

## 📈 Future Improvements

* Deploy as a web app (Flask / FastAPI + React)
* Add more features (brand, engine type, location)
* Use advanced models (XGBoost, LightGBM)
* Improve dataset size and quality

---

## 💡 Use Cases

* Used Car Pricing Platforms
* Dealership Price Estimation
* Resale Value Prediction
* Automotive Market Analysis

---

## 👨‍💻 Author

**Abhiram Modukuru**

* AIML Student | Tech Enthusiast | Future Entrepreneur 🚀
* Interested in ML, Web Dev & Building Real Products

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!

---
