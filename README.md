
# 🫀 Heart Failure Prediction  

Welcome to the **Heart Failure Prediction** project!  
This repository provides machine learning models and resources to predict the likelihood of heart failure based on patient data.  
The goal is to support **early detection** and **better management** of heart conditions through **data-driven insights**.  

---

## 📌 Project Overview  

Heart failure is a critical health issue, but its risks can be reduced with timely diagnosis and proactive care.  
This project leverages machine learning techniques to:  

- 🔎 Analyze patient health records  
- 📈 Predict the probability of heart failure  
- 🩺 Assist healthcare professionals in making informed decisions  

---

## 📊 Dataset  

- **Source**: [Kaggle – Heart Failure Prediction Dataset](https://www.kaggle.com/)  
- **Description**: Contains clinical and demographic attributes such as age, blood pressure, cholesterol levels, and ECG results.  

---

## 🔑 Dataset Features  

- Age  
- Sex  
- Chest Pain Type *(4 categories)*  
- Resting Blood Pressure  
- Serum Cholesterol *(mg/dl)*  
- Fasting Blood Sugar *(> 120 mg/dl)*  
- Resting ECG Results *(0, 1, 2)*  
- Maximum Heart Rate Achieved  
- Exercise-Induced Angina *(Yes/No)*  
- Oldpeak *(ST depression relative to rest)*  
- Slope of Peak Exercise ST Segment  
- Number of Major Vessels *(0–3 by fluoroscopy)*  
- Thalassemia (Thal):  
  - `0 = Normal`  
  - `1 = Fixed Defect`  
  - `2 = Reversible Defect`  

---

## 🛠️ Project Workflow  

```mermaid
flowchart LR
    A[📂 Data Collection] --> B[🧹 Data Preprocessing]
    B --> C[📊 Exploratory Data Analysis]
    C --> D[🤖 Model Training]
    D --> E[📈 Model Evaluation]
    E --> F[🩺 Prediction & Insights]
````

### Steps:

1. **Data Collection** – Load dataset from Kaggle
2. **Data Preprocessing** – Handle missing values, scaling, encoding categorical features
3. **Exploratory Data Analysis (EDA)** – Visualize patterns & correlations
4. **Model Training** – Train multiple ML algorithms *(Logistic Regression, Random Forest, etc.)*
5. **Model Evaluation** – Compare performance using metrics *(Accuracy, F1-Score, ROC-AUC)*
6. **Prediction & Insights** – Deploy best model for risk prediction

---

## ⚙️ How to Run

Clone this repository:

```bash
git clone https://github.com/aaryansrawat18/ML_Heart_disease_project.git
cd ML_Heart_disease_project
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run preprocessing and training scripts:

```bash
python preprocess.py
python train_model.py
```

Evaluate models and visualize results using provided notebooks/scripts.

---

## 🤝 Contributions

Contributions are welcome! 🚀

* Fork this repository
* Open an issue for suggestions/bugs
* Submit a pull request

Together, we can make this project more robust and impactful.

---

✨ If you find this project useful, consider giving it a ⭐ on GitHub!

