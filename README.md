# Customer Churn Prediction using Machine Learning

A Machine Learning project that predicts whether a bank customer is likely to leave the bank (customer churn) based on customer demographics, account details, and financial information. This project demonstrates the complete Machine Learning workflow, from data preprocessing and exploratory data analysis (EDA) to model training and evaluation.

---

## 🔗 GitHub Repository

**Repository:**  
https://github.com/SanketBacche/Machine-Learning-Project

Clone the repository:

```bash
git clone https://github.com/SanketBacche/Machine-Learning-Project.git
```

---

## 📌 Project Overview

Customer churn prediction is one of the most common classification problems in Machine Learning. Banks lose significant revenue when customers leave their services. By analyzing customer behavior, this project predicts whether a customer is likely to churn, enabling businesses to take preventive actions.

---

## 📂 Dataset Information

- **Dataset Name:** Customer Churn Modelling
- **Number of Records:** 10,000
- **Number of Features:** 14
- **Target Variable:** Exited

### Dataset Features

| Feature | Description |
|---------|-------------|
| RowNumber | Row number |
| CustomerId | Unique customer ID |
| Surname | Customer surname |
| CreditScore | Customer credit score |
| Geography | Customer location |
| Gender | Customer gender |
| Age | Customer age |
| Tenure | Years with the bank |
| Balance | Bank account balance |
| NumOfProducts | Number of products used |
| HasCrCard | Credit card ownership |
| IsActiveMember | Active membership status |
| EstimatedSalary | Estimated annual salary |
| Exited | Target variable (0 = Stayed, 1 = Left) |

---

## 🎯 Project Objective

Build a Machine Learning classification model that predicts whether a customer will leave the bank based on historical customer information.

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Machine Learning Workflow

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Feature Scaling
- Train-Test Split
- Model Training
- Model Evaluation
- Prediction

---

## 🔄 Data Preprocessing

- Removed unnecessary columns
- Checked for missing values
- Encoded categorical variables
- Standardized numerical features
- Split the dataset into training and testing sets

---

## 🤖 Machine Learning Models

The following classification algorithms can be implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Gradient Boosting Classifier
- XGBoost (Optional)

---

## 📈 Model Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

---

## 📁 Project Structure

```
Machine-Learning-Project/
│
├── Churn_Modelling.csv
├── Customer_Churn_Prediction.ipynb
├── README.md
├── requirements.txt
├── model.pkl
└── images/
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/SanketBacche/Machine-Learning-Project.git
```

### 2. Navigate to the Project Folder

```bash
cd Machine-Learning-Project
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and run all cells.

---

## 📊 Expected Output

The trained Machine Learning model predicts:

- **0 → Customer Will Stay**
- **1 → Customer Will Leave**

The prediction can help banks improve customer retention by identifying customers at risk of leaving.

---

## 🔮 Future Enhancements

- Hyperparameter Tuning
- Cross Validation
- Feature Selection
- Model Deployment using Flask or Streamlit
- Interactive Dashboard
- Real-Time Prediction System

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repository and submit a pull request for improvements.

---

## 👨‍💻 Author

**Sanket Bacche**

GitHub: https://github.com/SanketBacche

---

## ⭐ Support

If you found this project useful, please give it a ⭐ on GitHub.

---

## 📄 License

This project is licensed under the MIT License and is intended for educational and learning purposes.
