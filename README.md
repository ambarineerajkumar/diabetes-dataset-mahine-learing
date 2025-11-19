# 🩺 Diabetes Prediction Using Machine Learning  
Capstone Project | Python | Machine Learning | Healthcare Analytics

## 📘 Project Overview
This project focuses on predicting diabetes in women using the PIMA Indians Diabetes Dataset.  
Using machine learning algorithms such as Logistic Regression, SVM, Decision Tree, and Random Forest, the project identifies which model performs best for diabetes classification.

The project includes:
- Data cleaning  
- Exploratory data analysis (EDA)  
- Feature scaling  
- Model training  
- Model evaluation  
- Cross-validation  
- Results & discussion  

---

## 📊 Dataset Description
The dataset consists of **768 patient records** and **9 attributes**:

| Feature | Description |
|--------|-------------|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | Insulin levels |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Family history function |
| Age | Patient's age |
| Outcome | 0 = No diabetes, 1 = Diabetes |

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-Learn (Sklearn)

---

## 📈 Methodology

### **1. Data Cleaning**
- Verified missing values  
- Handled outliers  
- Standardized numerical features  

### **2. Exploratory Data Analysis (EDA)**
- Histograms  
- Correlation heatmaps  
- Summary statistics  

### **3. Model Training**
Models trained:
- Logistic Regression  
- Support Vector Machine (SVM)  
- Decision Tree  
- Random Forest  

### **4. Model Evaluation**
Metrics used:
- Accuracy  
- Precision  
- Recall  
- F1-score  
- Confusion Matrix  
- K-Fold Cross Validation (5-fold)

---

## 🏆 Results

| Model | Accuracy |
|-------|----------|
| **SVM** | **0.77089** |
| Logistic Regression | 0.77088 |
| Random Forest | 0.76177 |
| Decision Tree | 0.71100 |

➡️ **SVM achieved the highest accuracy and performed the best overall.**

---

## 📌 Key Findings
- Glucose, BMI, and Age show strongest correlation with diabetes.  
- Insulin values had high variance.  
- Feature distributions were skewed, requiring preprocessing.  
- SVM outperformed other models in cross-validation.

- ## 
---

---

## 🧾 Conclusion
This project demonstrates how machine learning can effectively predict diabetes risk using patient medical data.  
Support Vector Machine (SVM) achieved the best performance.  
The results can support healthcare providers with early diagnosis and preventive care.

---

## 🚀 Future Improvements
- Hyperparameter tuning  
- Feature engineering  
- Deploy model using Flask / Streamlit  
- Train on larger datasets  
- Use advanced ML models (XGBoost, ANN, etc.)

---
#### 🙌 Author
**AMBARI NEERAJ KUMAR**  
Capstone Project – COGNICO  


