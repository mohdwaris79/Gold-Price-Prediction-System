:

🪙 Gold Price Prediction System

This project predicts Gold prices using Machine Learning in Python. It uses historical financial market data to analyze patterns and build an intelligent price prediction model. The system performs data cleaning, preprocessing, feature correlation analysis, and visualization, and then trains a Random Forest Regressor to predict gold prices with high accuracy.

✨ Features

Predicts future Gold prices using Random Forest Regressor

Dataset imported from Kaggle

Data cleaning & preprocessing to handle missing and irrelevant values

Feature correlation heatmap for deep insights

Visualizations to understand market trends

Model evaluation using R² Score (Coefficient of Determination)

🧠 Tech Stack
Tool / Library	Purpose
Python	Core programming
Pandas	Data handling & preprocessing
NumPy	Numerical operations
Matplotlib / Seaborn	Data visualizations & heatmap
Scikit-learn	Model training & evaluation
Google Colab	Development environment
📁 Dataset

Source: Kaggle Gold Price Dataset

Contains columns like:

Date, Open, High, Low, Close, Volume, SPX, USO, SLV, EUR/USD, etc.

🔧 Workflow

Load and explore dataset from Kaggle

Handle missing values and perform data cleaning

Apply EDA (Exploratory Data Analysis) and visualization

Generate correlation matrix & heatmap

Split dataset into training and testing sets

Train Random Forest Regression model

Predict and evaluate using R² Score

Save trained model for deployment / reuse

📊 Model Performance

The system evaluates prediction ability using:

R² Score

Visualization of actual vs predicted values

Random Forest produced strong prediction performance due to its ability to handle complex financial features and prevent overfitting.

🚀 How to Run the Project

Clone the repository:

git clone <repository-url>


Open the project in Google Colab

Install dependencies:

pip install pandas numpy matplotlib seaborn scikit-learn


Upload the dataset and run all notebook cells.

💾 Saving & Loading Model

The trained model is stored as a .pkl file:

import joblib
joblib.dump(model, "gold_model.pkl")


To load the model:

model = joblib.load("gold_model.pkl")

📌 Future Improvements

Add LSTM deep learning model for time-series prediction

Deploy using Streamlit or Flask as a web application

Automate live price prediction using API

👨‍💻 Author

Mohd Waris
Machine Learning & Full-Stack Developer
