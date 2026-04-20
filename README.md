# WiDS 2025 – Multimodal ADHD Analysis & Classification

## 📌 Overview
This project was developed as part of the WiDS 2025 Datathon. It focuses on analyzing multimodal data (demographic, behavioral, and neuroimaging) to identify key patterns and build machine learning models for ADHD diagnosis and gender classification.

---

## 🚀 Problem Statement
ADHD is a complex neurodevelopmental disorder influenced by behavioral and neurological factors. This project leverages multimodal data to improve classification and understand key predictors.

---

## 🧠 Methodology
![Pipeline](results/pipeline.png)

---

## ⚙️ Workflow
- Data Acquisition & Integration  
- Exploratory Data Analysis (EDA)  
- Missing Value Handling & Feature Engineering  
- Feature Selection  
- Model Training (XGBoost, LightGBM)  
- Evaluation  

---

## 📊 Model Performance

### ADHD Classification
![ADHD Confusion Matrix](results/confusion_matrix_adhd.png)

### Gender Classification
![Gender Confusion Matrix](results/confusion_matrix_gender.png)

---

## 📈 Feature Importance

### ADHD Prediction
![Feature Importance ADHD](results/feature_importance_adhd.png)

### Gender Prediction
![Feature Importance Gender](results/feature_importance_gender.png)

---

## 🔍 Key Insights
- Behavioral features (e.g., hyperactivity, externalizing scores) strongly influence ADHD prediction.
- ADHD model shows high recall with majority of ADHD cases correctly classified.
- Gender classification demonstrates balanced performance across classes.
- Principal component features play a key role in gender prediction.

---

## 📁 Project Structure
