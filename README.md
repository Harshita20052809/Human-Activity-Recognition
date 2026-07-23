# Human Activity Recognition using Machine Learning

## Overview

This project implements a **Human Activity Recognition (HAR)** system using the **MHEALTH dataset** and Machine Learning algorithms. The objective is to classify different human activities based on wearable sensor data collected from accelerometers and gyroscopes.

The project includes data preprocessing, exploratory data analysis (EDA), model training, performance evaluation, and comparison of multiple machine learning algorithms.

---

## Dataset

This project uses the **MHEALTH Dataset** for Human Activity Recognition.

The dataset contains **1,215,745 samples** with **14 columns**, including accelerometer and gyroscope readings collected from wearable sensors, along with activity labels and subject IDs.

### Dataset Download

Kaggle (CSV Version):
https://www.kaggle.com/datasets/nirmalsankalana/mhealth-dataset-data-set-csv

Original UCI Repository:
https://archive.ics.uci.edu/dataset/319/mhealth+dataset

> Note: The dataset is not included in this repository because it exceeds GitHub's file size limit (100 MB). Download the dataset from the above link and place `mhealth_raw_data.csv` inside the `dataset/` folder before running the notebook.
---

## Features

- Data Cleaning
- Class Balancing
- Outlier Removal
- Exploratory Data Analysis (EDA)
- Feature Scaling using RobustScaler
- Model Comparison
- Model Saving using Joblib

---

## Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## Project Structure

```
Human-Activity-Recognition/
│
├── Human_Activity_Recognition.ipynb
├── README.md
├── requirements.txt
├── human_activity_model.pkl
├── robust_scaler.pkl
└── dataset/
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Human-Activity-Recognition.git
```

Move to the project folder

```bash
cd Human-Activity-Recognition
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook Human_Activity_Recognition.ipynb
```

---

## Results

The performance of Logistic Regression, KNN, Decision Tree, and Random Forest models was compared using Accuracy, Precision, Recall, and F1-Score.

Random Forest achieved the best overall performance among the implemented models.

---

## Future Work

- Hyperparameter tuning using GridSearchCV
- Deep Learning models (CNN/LSTM)
- Real-time Human Activity Recognition
- Web deployment using Streamlit or Flask

---

## Author

**Harshita Gavel"
B.Tech (Hons.) Computer Science & Engineering (Data Science)