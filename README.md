# Regression Metrics Notebook

This project demonstrates a complete workflow for evaluating regression models using key metrics in Python. The notebook guides you through data preparation, model training, and interpretation of results, making it a practical reference for regression analysis.

## Contents
- **Data Loading and Exploration**: Import and inspect your dataset.
- **Feature Encoding**: Convert categorical variables to numeric using one-hot encoding.
- **Train-Test Split**: Divide data for training and evaluation.
- **Feature Scaling**: Standardize numerical features for better model performance.
- **Model Training**: Fit a Linear Regression model.
- **Prediction and Visualization**: Predict on test data and visualize results.
- **Regression Metrics**: Calculate and interpret:
  - MAE (Mean Absolute Error)
  - MSE (Mean Squared Error)
  - RMSE (Root Mean Squared Error)
  - R Squared (R²)
  - Adjusted R Squared (R² Adj)

## Key Metrics Explained
- **MAE**: Average absolute difference between actual and predicted values. Lower is better.
- **MSE**: Average squared difference. Penalizes larger errors more.
- **RMSE**: Square root of MSE, in the same units as the target variable.
- **R²**: Proportion of variance explained by the model (0 to 1).
- **Adjusted R²**: R² adjusted for the number of features, penalizing unnecessary complexity.

## Example Results
```
MAE: 7469.64
MSE: 103,140,891.12
RMSE: 10,155.83
```
- These values indicate the average and typical prediction errors. Lower values mean better model performance.

## How to Use
1. Place your dataset as `data.csv` in the project directory.
2. Open `metrics.ipynb` in Jupyter or VS Code.
3. Run the notebook cells step by step.
4. Review the markdown explanations for each step and metric.

## Requirements
- Python 3.x
- pandas
- numpy
- scikit-learn
- matplotlib

Install dependencies with:
```bash
pip install pandas numpy scikit-learn matplotlib
```

## License
This project is for educational purposes. Feel free to use and modify for your own regression analysis tasks.
