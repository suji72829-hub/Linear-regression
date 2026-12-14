# House Price Prediction using Linear Regression

## Project Overview
This project implements Simple Linear Regression and Multiple Linear Regression to predict house prices using Python and Scikit-learn.

## Objective
To understand and implement linear regression models, evaluate their performance, and interpret model coefficients.

## Dataset
- **File:** `House.csv`
- **Rows:** 545
- **Features:** 13 input features after encoding
- **Target:** `price`

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Jupyter Notebook

## Project Workflow
1. Load and explore the dataset.
2. Check for missing values and duplicate records.
3. Encode categorical variables using one-hot encoding.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets.
6. Build Simple Linear Regression and Multiple Linear Regression models.
7. Evaluate models using MAE, MSE, and R² score.
8. Visualize the results.
9. Save the trained model using Joblib.

## Model Performance

| Model | MAE | MSE | R² Score |
|---|---:|---:|---:|
| Simple Linear Regression | 1,474,748.13 | 3.68 × 10¹² | 0.2729 |
| Multiple Linear Regression | 970,043.40 | 1.75 × 10¹² | 0.6529 |

Multiple Linear Regression performed better than Simple Linear Regression on the test dataset.

## Sample Prediction
- **Predicted House Price:** 5,164,653.90
- **Actual House Price:** 4,060,000

## Saved Model
The trained Multiple Linear Regression model is saved as `house_price_model.pkl` using Joblib.

## How to Run
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `linear_regression.ipynb` in Jupyter Notebook.
4. Run the notebook cells.

## Repository Contents
- `House.csv` – Dataset
- `linear_regression.ipynb` – Implementation and analysis
- `house_price_model.pkl` – Saved trained model
- `requirements.txt` – Required Python libraries
- `.gitignore` – Ignored files

## Conclusion
This project demonstrates the implementation and evaluation of Simple and Multiple Linear Regression for house price prediction.
