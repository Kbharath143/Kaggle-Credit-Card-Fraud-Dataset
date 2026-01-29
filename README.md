# Kaggle-Credit-Card-Fraud-Dataset
#Random Forest – Credit Card Fraud Detection 

##Project Title 

Credit Card Fraud Detection using Random Forest 

##Project Description 

This project focuses on detecting fraudulent credit card transactions using machine learning. A Random Forest Classifier is 
trained to classify transactions as fraudulent or non-fraudulent. The task highlights handling highly imbalanced data and 
comparing model performance using appropriate evaluation metrics. 

##Objectives 

• Load and explore the credit card transaction dataset 

• Identify the target variable (Fraud / Non-Fraud) 

• Handle large and imbalanced data efficiently 

• Split data into training and testing sets 

• Train Logistic Regression and Random Forest models 

• Evaluate models using precision, recall, and F1-score 

• Identify important features influencing fraud detection 

##Dataset Used 

Credit Card Fraud Dataset 

Target Variable: 

• Class 

o 0 → Normal Transaction 

o 1 → Fraud Transaction 

Features: 

• V1 to V28 (PCA transformed features) 

• Amount 

##Tools & Libraries Used 

• Python 

• Pandas 

• NumPy 

• Scikit-learn 

• Matplotlib 

• Jupyter Notebook 

##Steps Performed 

1. Loaded the credit card fraud dataset 
2. Analyzed class imbalance in the target variable 
3. Separated features (X) and target (y) 
4. Reduced dataset size for faster training 
5. Performed stratified train-test split 
6. Trained a Logistic Regression model as baseline 
7. Trained a Random Forest Classifier with balanced class weights 
8. Evaluated models using classification report 
9. Compared performance of both models 
10. Visualized feature importance from Random Forest 

##Evaluation Metrics 

• Precision – Correctly predicted fraud cases 

• Recall – Ability to detect actual frauds 

• F1 Score – Balance between precision and recall 

Accuracy alone was avoided due to class imbalance. 

##Key Learnings 

• Fraud datasets are highly imbalanced 

• Accuracy is not a reliable metric for fraud detection 

• Random Forest handles complex patterns better than single models 

• Reducing model complexity improves training time 

• Feature importance helps interpret the model 

##Files in this Repository 

• Random_Forest.ipynb – Jupyter Notebook 

• random_forest_fraud_model.pkl – Saved model 

• README.md – Project documentation 

##How to Run 

1. Clone the repository 
2. Place the dataset in the project folder 
3. Open the Jupyter Notebook 
4. Run all cells step by step 
5. Review model performance and outputs 

##Conclusion 

This task demonstrates how ensemble learning techniques like Random Forest can effectively detect fraudulent 
transactions in highly imbalanced datasets. Proper preprocessing and evaluation metrics are crucial for reliable fraud 
detection systems. 
