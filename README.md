# Store-Item Demand Forecasting

## Objective
This project implements an end-to-end demand forecasting model using machine learning to predict store-item level sales. Accurate demand forecasting is critical for inventory optimization and retail business planning.

## Approach
*   **Feature Engineering:** Engineered time-series lag features and rolling window statistics to capture sales trends, seasonal patterns, and store/item-specific characteristics.
*   **Model Development:** Designed and trained models (such as LightGBM) to achieve high predictive accuracy.
*   **Validation Strategy:** Implemented a sequential forecasting validation strategy to simulate production rollouts and accurately measure future error metrics.

## Repository Contents
*   `item-level-sales-forecasting.ipynb`: Jupyter Notebook containing the full exploratory data analysis (EDA), feature engineering, model training, and evaluation.
*   `requirements.txt`: Python dependencies required to run the notebook.

## How to Run
1. Clone this repository.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open and run the Jupyter Notebook. *(Note: You will need the `train.csv` and `test.csv` dataset files placed in the root directory. They are ignored by git to keep the repository lightweight.)*

## Skills Demonstrated
Predictive Modeling, Time-Series Forecasting, LightGBM, Feature Engineering, Python (pandas, numpy, scikit-learn).
