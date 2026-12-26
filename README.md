House Price Prediction

Regression project to predict median house prices in California using Linear Regression and Random Forest.

Project Overview
This project builds an end-to-end regression pipeline to estimate median house values based on various housing features. It includes exploratory data analysis, preprocessing, model training, evaluation, and feature importance analysis.

Dataset
- California Housing dataset (built-in with Scikit-learn)
- Features: Median Income, House Age, Average Rooms, Average Bedrooms, Population, Average Occupancy, Latitude, Longitude
- Target: Median House Value (MedHouseVal)

Steps Covered
1. Loading and exploring the dataset
2. Exploratory Data Analysis (EDA)
3. Feature Scaling
4. Model Training
   - Linear Regression (baseline)
   - Random Forest Regressor
5. Model Evaluation (RMSE and R² Score)
6. Feature Importance Analysis
7. Actual vs Predicted visualization

Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

How to Run
1. Open the notebook in Google Colab or Jupyter
2. Run all cells sequentially
3. The dataset is loaded automatically

Results
- Random Forest significantly outperforms Linear Regression
- Median Income is the strongest predictor of house prices
- Random Forest typically achieves R² around 0.80


