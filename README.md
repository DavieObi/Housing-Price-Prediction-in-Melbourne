### **Housing Price Prediction in Melbourne**

#### **Project Overview**

This project aims to predict residential housing prices in Melbourne, Australia, using a dataset of property sales. The goal is to build and evaluate a machine learning model that can accurately estimate a property's sale price based on its features.

#### **Methodology**

The project followed a standard machine learning workflow, including data preprocessing, model training, and performance evaluation.

**1. Data Preprocessing**
The initial dataset was a CSV file containing various features of properties. The following steps were taken to prepare the data for modeling:
* **Missing Data Handling**: Rows with missing values were dropped to ensure data integrity.
* **Feature Selection**: Columns deemed less relevant for a simple regression model, such as `'Address'`, `'SellerG'`, `'Date'`, and `'CouncilArea'`, were dropped.
* **Encoding Categorical Data**: Categorical features like `'Suburb'`, `'Type'`, `'Method'`, and `'Regionname'` were converted into a numerical format using `LabelEncoder`. This step is crucial for models that require numerical input.
* **Feature Scaling**: Features were scaled using `StandardScaler` to standardize their range, preventing features with larger scales from dominating the model.
* **Train-Test Split**: The dataset was split into training (80%) and testing (20%) sets to evaluate the model's performance on unseen data.

**2. Model Training and Evaluation**

Two different regression models were trained and evaluated to determine the best approach for this prediction task. The models were evaluated using three key metrics:
* **Mean Absolute Error (MAE)**: The average absolute difference between the actual and predicted values.
* **Mean Squared Error (MSE)**: The average of the squared differences between actual and predicted values, penalizing larger errors more.
* **R-squared ($R^2$)**: A measure of how much of the variance in the target variable is explained by the model. A higher R-squared value indicates a better fit.

| Model                       | MAE             | MSE               | R-squared |
|-----------------------------|-----------------|-------------------|-----------|
| **Linear Regression** | ~255,641        | ~129.56 billion   | 0.663     |
| **Random Forest Regressor** | **~149,765** | **~59.84 billion**| **0.844** |

The Random Forest Regressor significantly outperformed the Linear Regression model, indicating that the relationship between property features and price is likely non-linear.

**3. Hyperparameter Tuning**

To further improve the performance of the Random Forest model, a hyperparameter tuning process was performed using `GridSearchCV`. This method systematically tests various combinations of hyperparameters to find the optimal set. The following hyperparameters were tuned:
* `n_estimators`: [50, 100, 200]
* `max_depth`: [None, 10, 20, 30]
* `min_samples_split`: [2, 5, 10]
* `min_samples_leaf`: [1, 2, 4]
* `bootstrap`: [True, False]

The best parameters found were: `{'bootstrap': True, 'max_depth': 20, 'min_samples_leaf': 2, 'min_samples_split': 2, 'n_estimators': 200}`.

**4. Final Model Performance**

The Random Forest model with the tuned hyperparameters showed a slight but notable improvement.

| Model                       | MAE             | MSE               | R-squared |
|-----------------------------|-----------------|-------------------|-----------|
| **Tuned Random Forest** | **~148,709** | **~58.18 billion**| **0.849** |

#### **Conclusion**

The project successfully built a robust Random Forest Regressor model for predicting housing prices in Melbourne. Through hyperparameter tuning, the model's performance was optimized, achieving an R-squared value of approximately **0.849**. This means the model explains almost 85% of the variance in the housing prices, making it a reliable tool for this prediction task.

#### **Technologies & Libraries Used**
* Python
* Pandas
* Scikit-learn
* Jupyter Notebook (or similar IDE)
