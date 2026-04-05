# Medical Cost Prediction using Linear Regression

## Project Overview

This project focuses on predicting individual medical insurance charges using machine learning. It utilizes a real-world healthcare dataset containing demographic and lifestyle information to estimate medical costs.

Unlike simple datasets, this project introduces categorical variables and more complex relationships, making it a more realistic regression problem.

---

## Objective

To build a regression model that predicts medical insurance charges based on factors such as age, BMI, smoking status, and region, and to interpret how these factors influence healthcare costs.

---

## Dataset

Source: https://www.kaggle.com/datasets/mirichoi0218/insurance  

Dataset Used:
- insurance.csv  

Dataset characteristics:

- Contains 1338 records  
- Includes both numerical and categorical features  
- Features:
  - age  
  - sex  
  - bmi  
  - children  
  - smoker  
  - region  

- Target variable: charges (medical cost)

---

## Tools & Technologies

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## Data Preprocessing

### Steps Performed

- Checked dataset structure using `info()` and `describe()`  
- Verified no missing values  
- Converted categorical variables using one-hot encoding  
- Converted boolean values to numerical (0 and 1)  
- Defined features (X) and target (y)  

### Explanation

Categorical variables such as sex, smoker, and region were encoded into numerical format since machine learning models require numeric inputs.

---

## Model — Linear Regression

### Steps Performed

- Split dataset into training (80%) and testing (20%) sets  
- Trained a Linear Regression model  
- Generated predictions on test data  

---

## Results

| Metric | Value |
|------|------|
| MAE | ~4176 |
| R² Score | ~0.78 |

---

## Interpretation

The model achieved an R² score of approximately 0.78, indicating that it explains around 78% of the variability in medical costs.

The Mean Absolute Error of approximately 4176 suggests moderate prediction error, which is expected due to the complexity and variability of healthcare data.

---

## Key Insights

- Smoking has a significant impact on medical costs  
- BMI and age also contribute to higher charges  
- Healthcare costs are influenced by multiple interacting factors  
- Linear Regression captures general trends but struggles with extreme values  

---

## Model Limitations

- The model assumes linear relationships between variables  
- It struggles with high-cost outliers  
- It may not capture complex interactions between features  

---

## Future Improvements

- Apply Random Forest Regressor for better performance  
- Use Gradient Boosting for higher accuracy  
- Perform feature engineering to improve predictions  
- Handle outliers and non-linear patterns  

---

## Conclusion

The Linear Regression model provides a solid baseline for predicting medical costs. While it performs well in capturing general trends, more advanced models can further improve accuracy for complex real-world data.

---

## Author

Allen Adajar  
Cost Accountant | Data Analyst | Aspiring Data Scientist  

GitHub: https://github.com/lenadajar0801-boop
