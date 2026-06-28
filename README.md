# 🚢 Titanic Survival Prediction

## 📌 Project Overview

Titanic Survival Prediction is a Machine Learning project developed as part of the **CodSoft Data Science Internship Program**. The objective of this project is to predict whether a passenger survived the Titanic disaster based on passenger information such as age, gender, passenger class, fare, and family details.

This project demonstrates the complete Data Science workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and deployment through a Flask web application.

---

## 🎯 Problem Statement

The Titanic disaster remains one of the most well-known maritime tragedies in history. Using historical passenger data, the goal is to build a machine learning model capable of predicting whether a passenger would survive based on their characteristics.

This is a binary classification problem where:

* **0 = Did Not Survive**
* **1 = Survived**

---

## 📊 Dataset Information

The dataset contains passenger information such as:

* Passenger ID
* Name
* Gender
* Age
* Passenger Class (Pclass)
* Fare
* Embarkation Port
* Number of Siblings/Spouses (SibSp)
* Number of Parents/Children (Parch)
* Survival Status

### Dataset Features

| Feature  | Description                |
| -------- | -------------------------- |
| Pclass   | Passenger Class            |
| Sex      | Gender                     |
| Age      | Passenger Age              |
| SibSp    | Number of Siblings/Spouses |
| Parch    | Number of Parents/Children |
| Fare     | Ticket Fare                |
| Embarked | Embarkation Port           |
| Survived | Target Variable            |

---

## 🔍 Exploratory Data Analysis (EDA)

The following analyses were performed:

### Gender vs Survival

* Female passengers had significantly higher survival rates.
* Male passengers experienced lower survival rates.

### Passenger Class vs Survival

* First-class passengers had the highest survival probability.
* Third-class passengers had the lowest survival probability.

### Age vs Survival

* Children had a better chance of survival.
* Elderly passengers showed lower survival rates.

### Fare vs Survival

* Passengers with higher ticket fares generally had better survival rates.

### Embarkation Analysis

* Survival rates varied slightly depending on embarkation port.

---

## ⚙️ Data Preprocessing

The dataset underwent several preprocessing steps:

* Missing value handling
* Age imputation using median values
* Embarked value replacement using mode
* Duplicate record verification
* Feature encoding for categorical variables
* Feature scaling where necessary

---

## 🛠️ Feature Engineering

Additional features were created to improve model performance:

### Family Size

```python
FamilySize = SibSp + Parch + 1
```

### IsAlone

```python
IsAlone = 1 if FamilySize == 1 else 0
```

### Title Extraction

Passenger titles were extracted from names:

* Mr
* Mrs
* Miss
* Master
* Others

These features helped improve prediction accuracy.

---

## 🤖 Machine Learning Models Used

The following algorithms were trained and compared:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN)

---

## 📈 Model Evaluation

Evaluation metrics used:

* Accuracy Score
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

### Sample Accuracy Comparison

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 80%      |
| Decision Tree       | 78%      |
| KNN                 | 81%      |
| Random Forest       | 85%      |

### Best Performing Model

🏆 **Random Forest Classifier**

---

## 📊 Visualizations Included

* Survival Distribution
* Gender Survival Analysis
* Passenger Class Survival Analysis
* Age Distribution
* Fare Distribution
* Correlation Heatmap
* Feature Importance Chart

All visualizations are available in the **output_images** folder.

---

## 🌐 Web Application

A Flask-based web application has been developed for real-time prediction.

### User Inputs

* Age
* Gender
* Passenger Class
* Fare
* Family Members

### Prediction Output

* Survived ✅
* Did Not Survive ❌
* Confidence Percentage

---

## 🧰 Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Flask
* Jupyter Notebook

---

## 📁 Project Structure

```text
Task1_Titanic_Survival_Prediction/
│
├── Titanic-Dataset.csv
├── Titanic_Survival_Prediction.ipynb
├── app.py
├── model.pkl
├── requirements.txt
├── README.md
│
├── templates/
│   └── index.html
│
├── static/
│   └── style.css
│
└── output_images/
    ├── survival_distribution.png
    ├── gender_survival.png
    ├── class_survival.png
    └── feature_importance.png
```

---

## ▶️ How to Run

### Clone Repository

```bash
git clone <repository-url>
cd Task1_Titanic_Survival_Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Flask Application

```bash
python app.py
```

### Open Browser

```text
http://localhost:5000
```

---

## 🚀 Future Improvements

* Hyperparameter Tuning
* Advanced Ensemble Models
* Cross Validation
* Deployment on Cloud Platforms
* Real-Time API Integration
* Interactive Dashboard

---

## 🏆 Conclusion

This project successfully demonstrates the application of Machine Learning techniques to predict Titanic passenger survival. Through data analysis, feature engineering, model comparison, and deployment, the project showcases practical Data Science skills and provides a complete end-to-end predictive analytics solution.

---

### 👨‍💻 Developed for CodSoft Data Science Internship Program

**Author:** Chalapati Sarika
**Internship:** CodSoft Data Science Internship
**Task:** Titanic Survival Prediction 🚢
