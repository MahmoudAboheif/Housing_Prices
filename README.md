# California House Price Prediction

This project builds a Machine Learning model to predict California housing prices using the California Housing dataset.  
The work follows a typical data science project cycle: exploring the data, preprocessing it, training models, and evaluating them.

## Project Structure and Cycle

The project is organized around a Jupyter Notebook that contains the entire workflow. The cycle is as follows:

1. Data Loading  
   The dataset (housing.csv) is read into a pandas DataFrame. Basic information and missing values are checked.

2. Exploratory Data Analysis (EDA)  
   The data is explored with plots and statistics.  
   - Distribution of house prices  
   - Average house value by proximity to the ocean  
   - Relationship between median income and house value  
   - Correlation heatmap of numerical features  

3. Data Preprocessing  
   Numerical features are scaled and missing values are imputed.  
   Categorical features (such as ocean proximity) are one-hot encoded.  
   A ColumnTransformer is used to ensure all preprocessing steps are applied consistently.

4. Model Training  
   Two models are trained for comparison:  
   - Linear Regression (baseline model)  
   - Random Forest Regressor (tuned with GridSearchCV)  

5. Model Evaluation  
   The models are evaluated using common regression metrics:  
   - RMSE (Root Mean Squared Error)  
   - MAE (Mean Absolute Error)  
   - R² Score  

6. Model Interpretation  
   Feature importances are extracted from the Random Forest model to understand which factors most influence house prices.
   

## Results

- Random Forest performed better than Linear Regression.  
- Median income was found to be the strongest predictor of house prices.  
- Proximity to the ocean was also strongly related to higher house prices.
