# Customer Classification – Customer Churn Prediction

## Project Description
This project predicts whether a customer will leave a telecom service or continue using it. It uses Machine Learning techniques to classify customers based on their service usage and account details.

## Objective
- To analyze customer information.
- To identify customers who are likely to leave the service.
- To predict customer churn using Logistic Regression.
- To evaluate the model's accuracy.

## Dataset
**Dataset Name:** Telco Customer Churn

The dataset contains customer details such as:
- Customer Tenure
- Monthly Charges
- Total Charges
- Internet Service
- Contract Type
- Payment Method
- Churn Status

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithm
**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for classification. In this project, it predicts whether a customer will churn or not.

## Project Workflow
1. Load the customer dataset.
2. Explore and clean the data.
3. Select input features and target variable.
4. Convert categorical data using One-Hot Encoding.
5. Scale numerical features using StandardScaler.
6. Split the dataset into training and testing data.
7. Train the Logistic Regression model.
8. Predict customer churn.
9. Evaluate model accuracy.
10. Visualize the results using graphs.

## Visualizations
- Customer Churn Distribution
- Confusion Matrix

## How to Run the Project
1. Clone or download this repository.
2. Install the required libraries:
   ```bash
   pip install pandas matplotlib scikit-learn jupyter
   ```
3. Keep the dataset CSV file in the same folder as the notebook.
4. Open the Jupyter Notebook.
5. Run all the cells.

## Expected Output
- Customer churn predictions.
- Model accuracy.
- Confusion matrix.
- Customer churn distribution graph.

## Conclusion
This project uses Logistic Regression to predict customer churn. It helps understand customer behaviour and identify customers who may stop using a telecom service.
