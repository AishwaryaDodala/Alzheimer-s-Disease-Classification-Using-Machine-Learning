# 🧠 Alzheimer’s Disease Classification Using Machine Learning

## 📌 Project Definition
This project aims to classify patients into three diagnostic categories: **Cognitive Normal (CN), Alzheimer’s Disease (AD), and Late Mild Cognitive Impairment (LMCI)** using clinical, cognitive, demographic, and neuroimaging data.

A Random Forest Classifier is developed to identify patterns in patient data and predict the corresponding diagnostic category.

## 📊 Dataset Overview
The project uses the provided Excel workbook containing multiple sheets with patient-related information.

The dataset includes:

- **Diagnosis Target:** Patient ID (`RID`), test-data indicator (`Test_data`), diagnosis label (`Diagnosis`), and FDG-PET measurements.
- **Cognitive Scores:** Cognitive assessment measurements used to understand patients’ cognitive performance.
- **Demographic and Brain Measurements:** Patient demographic details and neuroimaging-related features.

**Target Classes:**
- `CN` – Cognitive Normal
- `AD` – Alzheimer's Disease
- `LMCI` – Late Mild Cognitive Impairment

The dataset also contains other diagnosis labels, such as EMCI, which are excluded from this three-class classification task.

## ⚙️ Methodology

1. **Data Loading:** Imported the Excel sheets using Pandas.
2. **Data Integration:** Combined diagnosis, cognitive, demographic, and brain measurement data using patient identifiers.
3. **Data Cleaning:** Checked missing values, data types, and duplicate records.
4. **Exploratory Data Analysis:** Examined feature distributions and diagnosis patterns.
5. **Feature Engineering:** Created additional features from available brain measurements to improve the model input.
6. **Data Preprocessing:** Applied missing-value imputation and categorical encoding.
7. **Model Training:** Built a Random Forest Classifier.
8. **Hyperparameter Tuning:** Used GridSearchCV to identify suitable model parameters.
9. **Model Evaluation:** Evaluated predictions using accuracy, precision, recall, F1-score, and a confusion matrix.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas & NumPy** – Data manipulation and numerical operations
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Preprocessing, model training, hyperparameter tuning, and evaluation
- **Jupyter Notebook / Google Colab** – Development environment
- **Random Forest** – Classification algorithm

## 🔍 Key Insights

- Patient diagnosis can be studied using a combination of cognitive, clinical, demographic, and neuroimaging measurements.
- Integrating multiple data sources provides a broader view of patient characteristics.
- Missing values require careful preprocessing before model training.
- Feature engineering can help create additional information from existing brain measurements.
- Random Forest provides a classification approach for distinguishing between the three diagnostic categories.

## 📝 Conclusion

This project demonstrates an end-to-end machine learning workflow for multi-class Alzheimer's disease classification. It combines multiple patient data sources, applies feature engineering and preprocessing, and uses a Random Forest model to predict diagnostic categories.

The project provides practical experience in healthcare data analysis, multi-source data integration, feature engineering, and machine learning model evaluation.

**Note:** This model is developed for educational and analytical purposes and is not intended to replace professional medical diagnosis.
