Titanic Survival Prediction using EDA and Machine Learning
This project analyzes the Titanic passenger dataset to uncover patterns that influenced survival during the disaster. It combines exploratory data analysis (EDA) with a machine learning model to predict whether a passenger survived based on features like age, gender, class, fare, and family relationships.

Project Objectives
Perform data cleaning and preprocessing
Explore survival patterns using visualizations
Engineer meaningful features (e.g., FamilySize, IsAlone)
Build a Decision Tree classifier to predict survival
Evaluate model performance using accuracy and confusion matrix
Visualize the decision tree for interpretability
Technologies Used
Python – Core programming language for data analysis and modeling
Pandas – Data manipulation and cleaning
NumPy – Numerical operations and array handling
Matplotlib – Basic data visualization
Seaborn – Advanced statistical visualizations
Scikit-learn – Machine learning library used for:
  • Decision Tree Classifier
  • Train-test splitting
  • Model evaluation (accuracy, confusion matrix)
Jupyter Notebook – Interactive environment for writing and running code

Dataset
The dataset used is the Titanic dataset from Kaggle, which contains information about passengers such as age, sex, class, fare, and survival status.

Key Insights
Females and first-class passengers had significantly higher survival rates.
Traveling alone reduced survival chances.
Higher fare and younger age were loosely associated with better survival odds.
Embarkation port had a subtle influence on survival.
Results
The Decision Tree classifier achieved reasonable accuracy and provided interpretable decision paths. The model can be further improved using ensemble methods like Random Forest or XGBoost.

How to Run
Clone the repository
Open the notebook in Jupyter
Run all cells in order
Ensure required libraries are installed (pandas, numpy, matplotlib, seaborn, scikit-learn)
Future Work
Try advanced models like Random Forest or XGBoost
Submit predictions to the Kaggle Titanic competition
Deploy the model using Streamlit or Gradio for interactive use
