# Car Price Estimation Using Machine Learning

This project focuses on predicting car prices using machine learning techniques. The goal is to understand which factors affect car prices and to build models that can accurately estimate the price of a car based on its features.

---

## Project Overview

Car prices depend on many factors such as engine size, car age, weight, and fuel efficiency. In this project:

* Exploratory Data Analysis (EDA) is performed to understand patterns in the data
* Data is cleaned and prepared for modeling
* Multiple regression models are trained and compared
* The best-performing model is selected based on evaluation metrics

This project was implemented using **Google Colab**.

---

## Tools & Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib & Seaborn (for visualization)
* Scikit-learn

---

## Steps Performed

1. **Exploratory Data Analysis (EDA)**

   * Analyzed price distribution
   * Studied relationships between price and other features
   * Identified outliers and missing values

2. **Data Preprocessing**

   * Handled missing values
   * Converted categorical data into numeric form
   * Scaled features for better model performance

3. **Model Building**

   * Multilinear Regression
   * Decision Tree Regression
   * KNN Regression

4. **Model Evaluation**

   * Mean Squared Error (MSE)
   * R² Score

---

## Results

| Model                  | MSE        | R² Score    |
| ---------------------- | ---------- | ----------- |
| Multilinear Regression | High       | Lower       |
| Decision Tree          | Medium     | Better      |
| **KNN Regression**     | **Lowest** | **Highest** |

**KNN Regression performed the best**, showing that car prices follow non-linear patterns.

---

## Key Learnings

* Engine size, car age, and weight strongly affect car prices
* Proper data preprocessing is crucial for good model performance
* Non-linear models can perform better than simple linear models

---

## 👤 Author

**Furqan Rauf**
AI Engineer
GitHub: [@FurqanRaufHere](https://github.com/FurqanRaufHere)

---

⭐ If you found this project helpful, feel free to star the repository!
