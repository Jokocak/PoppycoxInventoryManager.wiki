# Poppycox Inventory Optimization Project


## 1. Business Understanding
### Problem Statement
Predict weekly inventory stock levels for the Poppycox food truck to minimize expenses and maximize profits.
### Business Value (Success Criteria)
- Increase profit margins by reducing unnecessary stock purchases
- Minimize waste from unsold perishables
- Achieve high accuracy in weekly predictions


### Deliverable
- **Business Overview Document**









## 2. Data Collection & Exploration (EDA)
### Gather Data
- **Internal Data:**
     - Sales data
     - Purchase records for inventory items
     - Quantity of item sales

- **External Data:**
     - Weather
     - Holidays
     - Events
     - Location

### Visualize Data and Identify Patterns
- Plot sales trends
- Analyze seasonal patterns, weekly/monthly variations
- Perform correlation analysis with external factors (weather, events, etc.)
- Identify missing data and anomalies (outliers, unexpected patterns)

### Deliverable
- **Python Notebook** documenting data exploration, visualizations, and insights
- **Preliminary Insights Report** highlighting trends and correlations


## 3. Data Preparation
### Clean Data
- Handle missing values and outliers
- Normalize or standardize numerical features
- Encode categorical variables

### Feature Engineering
- Day-of-Week
- Month
- Holiday indicator
- Location
- Weather conditions
- Rolling averages of sales (3-4 weeks)
- Event indicators

### Data Split
- Training, Validation, and Testing datasets

### Deliverable
- **Processed and Feature-Engineered Dataset**
- **Documentation of Data Transformations**


## 4. Model Building & Evaluation
### Experiment with Various Algorithms
- **Time Series Models:**
     - ARIMA
     - Prophet
     - LSTM (Recurrent Neural Network)


- **Regression Models:**
     - Linear Regression
     - Ridge Regression
     - Random Forest
     - XGBoost


### Evaluate Model Performance
- **Performance Metrics:**
     - Root Mean Squared Error (RMSE)
     - Mean Absolute Error (MAE)
     - R² (Coefficient of Determination)
     - F1 Score (if classification approach applied)
- Validate models using cross-validation or rolling-window evaluation


### Interpret Results with Explainable Machine Learning
- SHAP
- LIME


### Deliverable
- **Selected Best Performing Model** based on metrics
- **Explanation of Model Choice and Interpretability Results**


## 5. Deployment & Automation
### Deployment
- Deploy predictive model to **Azure Machine Learning**
- Automate data ingestion pipelines using **Databricks**

### Deliverable
- **Fully Automated Data-to-Prediction Pipeline** deployed in Azure / Databricks
- **Documentation** of deployment process and scheduled jobs


## 6. Trustworthy and Ethical Considerations
### Evaluate Model for:
- Bias
- Fairness
- Transparency
- Robustness

### Deliverable
**Short Report** highlighting considerations around fairness, reliability, and transparency


## 7. Visualization & Reporting
### Dashboard Creation
- Utilize **Power BI** for interactive visualizations
     - Visualize past sales and inventory trends
     - Display future inventory predictions
     - Highlight top-performing items and predicted waste


### Deliverable
- **Interactive Dashboard / Report**
- **Final Project Presentation or Notebook** summarizing key insights and recommendations