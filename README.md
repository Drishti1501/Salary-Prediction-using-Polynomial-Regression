# Assignment 3 - Polynomial Regression

## Objective
Develop a Polynomial Regression model to estimate the salary of employees based on their position level, given the non-linear relationship between the two variables.

## Dataset Link
Dataset is available at: [Kaggle - Position Salaries](https://www.kaggle.com/datasets/akram24/position-salaries)

## Libraries Used
*   `pandas`: For data manipulation.
*   `numpy`: For numerical computations.
*   `matplotlib.pyplot`: For data visualization.
*   `sklearn`: For splitting data, building the model, and calculating metrics.

## Methodology
*   **Data Prep**: Loaded the dataset, identified 'Level' as input and 'Salary' as target. Checked for nulls and performed an 80-20 train/test split.
*   **Modeling**: Applied `PolynomialFeatures` with degree 3 to the input. Trained a `LinearRegression` model on the transformed data.
*   **Evaluation**: Used MAE, MSE, and R2 score to check performance. Plotted the polynomial curve against actual data points.

## Results
The degree-3 polynomial model accurately traced the path of the original dataset points, proving much better at predicting salaries than a straight line would be.

## Conclusion
In this assignment, we analyzed the Position Salaries dataset to predict employee compensation based on their level. **Key findings** indicate that salary increases exponentially as the position level rises.

The **difference between Linear Regression and Polynomial Regression** is fundamentally about the shape of the function fitted to the data. Linear regression models a straight line, which underfits this data. Polynomial regression models curves.

**One advantage of Polynomial Regression for this dataset** is that it provides a significantly better fit and lower error for higher position levels where the salary spikes.
