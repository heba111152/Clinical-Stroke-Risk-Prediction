# Clinical Stroke Risk Prediction

## Project Overview
This project aims to predict the risk of stroke using machine learning techniques. It explores patient health and demographic features to identify patterns associated with stroke occurrence.

## Dataset
The dataset contains patient information, including:
- Age
- Gender
- Hypertension
- Heart disease
- Average glucose level
- BMI
- Smoking status
- Stroke status

**Dataset Source:**  
https://data.mendeley.com/datasets/2d9332pzfr/

## Data Preprocessing
The preprocessing steps include:
- Handling missing BMI values using median imputation.
- Creating an indicator for missing BMI values.
- Encoding categorical features using One-Hot Encoding.
- Handling the `Unknown` category in smoking status.
- Splitting the data into training, validation, and testing sets.

## Machine Learning Models
The following models were evaluated:
- Logistic Regression
- Balanced Logistic Regression
- Random Forest
- Balanced Random Forest
- Decision Tree
- Balanced Decision Tree

## Evaluation Metrics
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC

## Additional Experiment
An additional experiment treated `Unknown` values in smoking status as missing values and applied imputation. The results were compared across the six machine learning models.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Project Files
- **Google Colab Notebook:** [Open Notebook](https://colab.research.google.com/drive/10kbsQhns0VIHPP1LQX0QegO_E-ExvZ21?usp=sharing)
- **Dataset:** The dataset used for model training and evaluation.
- **PDF Report:** Detailed project documentation and experimental results.

## Team Members
- Hager Mohamed Ayman
- Hager Mostafa Thabet
- Heba alla Mohamed Swidan
