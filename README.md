
# MSCS 634 – Project Deliverable 2: Regression Modeling and Performance Evaluation

This repository contains my work for **Deliverable 2** of the project.  
In this phase, I build and evaluate regression models to predict the **Total**
bill amount in a supermarket sales dataset.

## Files in This Repository

- `MSCS_634_ProjectDeliverable_2_Regression.ipynb`  
  Jupyter Notebook that includes:
  - Data loading and exploration of the **Supermarket Sales** dataset.
  - Feature engineering:
    - Converting `Date` and `Time` into numeric features (`Year`, `Month`,
      `Day`, `DayOfWeek`, `Hour`).
    - Removing the constant `gross margin percentage` column.
  - Preprocessing:
    - Scaling numerical features using `StandardScaler`.
    - One-hot encoding of categorical variables (e.g., Branch, City,
      Customer type, Gender, Product line, Payment).
    - Optional polynomial feature expansion (degree 2) for numeric features.
  - Regression models:
    - **Linear Regression** with baseline features.
    - **Ridge Regression** with polynomial features (L2 regularization).
    - **Lasso Regression** with polynomial features (L1 regularization).
  - Model evaluation:
    - Metrics: **R²**, **Mean Squared Error (MSE)**, **Root Mean Squared Error (RMSE)**.
    - **5-fold cross-validation** to estimate generalization performance.
  - Visualizations:
    - Bar chart comparing test RMSE across models.
    - Actual vs. predicted scatter plot for all models on the test set.
  - Discussion section where I summarize which model performed best
    and what insights were gained.

- `supermarket_sales.csv` (to be added by you)  
  The original dataset file should be placed in the same folder as the notebook
  and named `supermarket_sales.csv` (or you can adjust the path in the notebook).

## How to Run the Notebook

1. Place the following files in the same folder:
   - `MSCS_634_ProjectDeliverable_2_Regression.ipynb`
   - `supermarket_sales.csv` (your dataset)

2. Create and activate a Python environment, then install dependencies:
   ```bash
   pip install numpy pandas matplotlib scikit-learn
   ```

3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```

4. Open `MSCS_634_ProjectDeliverable_2_Regression.ipynb` and run all cells
   in order.

## Summary of Dataset and Modeling Process

- **Dataset:** Supermarket sales transactions, including branch, city, customer type,
  gender, product line, payment type, unit price, quantity, tax, total bill, cogs,
  gross income, rating, and transaction date/time.
- **Target Variable:** `Total` – the total bill per transaction.
- **Features:**
  - Categorical: Branch, City, Customer type, Gender, Product line, Payment.
  - Numeric: Unit price, Quantity, Tax 5%, cogs, gross income, Rating,
    and engineered features (Year, Month, Day, DayOfWeek, Hour).
- **Models:** Linear Regression, Ridge Regression, and Lasso Regression, using
  scikit-learn pipelines with appropriate preprocessing.

## Key Insights (to be customized by you)

After running the notebook, you should summarize:

- Which model achieved the best **test RMSE** and **R²**.
- How polynomial features and regularization (Ridge/Lasso) affected performance.
- Whether cross-validation scores were close to test scores, indicating good
  generalization.
- Any interesting relationships observed between predictors and `Total`
  (e.g., certain product lines, times of day, or customer types leading to higher bills).

## Challenges and How They Were Addressed

Examples of challenges you may describe:

- Choosing the appropriate target variable and evaluation metrics.
- Avoiding overfitting when adding polynomial features.
- Selecting regularization strengths (`alpha`) for Ridge and Lasso.
- Ensuring that categorical variables are encoded correctly.

Update this section with the specific issues you encountered and how you resolved them.

---
