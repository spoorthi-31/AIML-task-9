Bank Marketing Prediction using Random Forest
📌 Project Overview

This project focuses on predicting whether a customer will subscribe to a term deposit based on marketing campaign data from a bank. Machine Learning models are used to analyze customer behavior and improve marketing effectiveness.

A Random Forest Classifier is implemented and compared with a Logistic Regression baseline model. Special attention is given to handling categorical features, class imbalance, and proper model evaluation metrics.

📂 Dataset

Source:

UCI Bank Marketing Dataset

File used: bank-full.csv

Target Variable:

y

yes → Customer subscribed (1)

no → Customer did not subscribe (0)

The dataset contains both numerical and categorical features such as age, job, marital status, education, contact type, and previous campaign outcomes.

🛠️ Tools & Technologies

Python

Pandas – Data handling and preprocessing

Scikit-learn – Model training and evaluation

Matplotlib – Visualization

Joblib – Model saving and loading

Models Used:

Logistic Regression (Baseline)

Random Forest Classifier

⚙️ Project Workflow
1. Data Loading

Load dataset from CSV

Inspect structure and target distribution

2. Data Preprocessing

Convert target variable (yes / no) to numeric format

Handle categorical features using OneHotEncoding

Scale numerical features using StandardScaler

Combine preprocessing steps using ColumnTransformer

3. Train-Test Split

Split data into training and testing sets

Use stratified sampling to preserve class distribution

4. Model Training

Train Logistic Regression as a baseline model

Train Random Forest with:

n_estimators = 100

class_weight = balanced

5. Model Evaluation

Models are evaluated using:

Precision

Recall

F1-score

Accuracy alone is avoided due to class imbalance.

6. Feature Importance

Extract and visualize top contributing features from Random Forest

7. Model Saving

Save trained model and preprocessing pipeline using joblib

Enables reuse without retraining

📊 Results & Observations

Random Forest outperforms Logistic Regression in overall performance

Better recall helps identify potential subscribers more effectively

Feature importance analysis provides interpretability of model decisions

📁 Project Structure
├── bank-full.csv.zip
├── random_forest_model.png
├── README.md

🚀 How to Run the Project

Clone the repository:

git clone https://github.com/your-username/bank-marketing-random-forest.git


Install dependencies:

pip install pandas scikit-learn matplotlib joblib


Open Jupyter Notebook:

jupyter notebook


Run the notebook cells top to bottom

🔮 Future Improvements

Hyperparameter tuning using GridSearchCV

Try advanced models like XGBoost or LightGBM

Handle class imbalance using SMOTE

Deploy model using Flask or FastAPI

🎓 Conclusion

This project demonstrates how machine learning techniques can be applied to real-world marketing data to improve decision-making. By combining proper preprocessing, robust models, and meaningful evaluation metrics, the system provides reliable predictions for bank marketing campaigns.
