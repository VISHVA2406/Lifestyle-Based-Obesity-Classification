# Lifestyle-Based-Obesity-Classification
Lifestyle-Based Obesity Level Classification Using Machine Learning | Alcott Systems Internship Task 4
# Lifestyle-Based Obesity Level Classification Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-green)
![Status](https://img.shields.io/badge/Project-Completed-success)
![Internship](https://img.shields.io/badge/Internship-Alcott%20Systems-orange)

## 📌 Project Overview

This project focuses on predicting obesity levels based on lifestyle habits and physical condition using Machine Learning algorithms.

The system uses the UCI Obesity Level Estimation dataset and classifies individuals into seven obesity-level categories using supervised machine learning techniques.

The project also includes Exploratory Data Analysis (EDA), data preprocessing, feature engineering, model evaluation, data visualization, and a Flask-based web application prototype.

## 🎯 Project Objectives

- Analyze lifestyle and physical-condition data.
- Perform data cleaning and preprocessing.
- Calculate BMI using height and weight.
- Apply machine learning classification algorithms.
- Compare model performance.
- Visualize important data insights.
- Develop a Flask-based prediction application.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Imbalanced-learn | SMOTENC |
| Flask | Web application |
| Google Colab | Development environment |

## 📂 Dataset Information

**Dataset:** Estimation of Obesity Levels Based on Eating Habits and Physical Condition

**Source:** UCI Machine Learning Repository

Dataset Link:
https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition

Dataset Details:
- Total Records: 2,111
- Original Input Features: 16
- Target Variable: NObeyesdad
- Additional Feature: BMI
- Target Categories: 7

## 🔍 Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Engineering (BMI Calculation)
6. Data Preprocessing
7. Train-Test Splitting
8. SMOTENC Implementation
9. Model Training
10. Model Evaluation
11. Data Visualization
12. Flask Application Development

## 🤖 Machine Learning Algorithms

Two classification algorithms were implemented:

### 1. Logistic Regression
Used as a baseline classification model.

### 2. Random Forest Classifier
An ensemble learning algorithm used to improve classification performance.

## 📊 Model Performance

The following results were obtained on the held-out test dataset:

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 91.02% | 97.40% |
| Precision | 90.95% | 97.54% |
| Recall | 91.02% | 97.40% |
| F1-Score | 90.96% | 97.41% |
| ROC-AUC | 99.12% | 99.98% |

**Best Performing Model:** Random Forest Classifier

Random Forest achieved the highest test accuracy of 97.40%.

## 📈 Data Visualizations

The project includes 12 visualizations:

1. Obesity Class Distribution
2. Age Distribution
3. BMI Distribution
4. Correlation Heatmap
5. Random Forest Feature Importance
6. Model Accuracy Comparison
7. Precision, Recall and F1-Score Comparison
8. Confusion Matrix
9. Multiclass ROC Curve
10. Learning Curve
11. Physical Activity by Obesity Class
12. Vegetable Consumption by Obesity Class

## 🌐 Flask Web Application

A Flask-based web application prototype was developed to demonstrate the trained machine learning model.

**Main Features:**
- User input form
- Lifestyle information input
- BMI calculation
- Machine learning prediction
- Obesity-level classification result

The application uses the saved trained model to generate predictions.

## 📁 Project Structure

```text
Lifestyle-Based-Obesity-Classification/
│
├── README.md
│
├── Lifestyle_Based_Obesity_Level_Classification_Using_Machine_Learning.ipynb
│
├── graphs/
│   ├── 01_obesity_class_distribution.png
│   ├── 02_age_distribution.png
│   ├── 03_bmi_distribution.png
│   ├── 04_correlation_heatmap.png
│   ├── 05_feature_importance.png
│   ├── 06_accuracy_comparison.png
│   ├── 07_precision_recall_f1_comparison.png
│   ├── 08_confusion_matrix.png
│   ├── 09_multiclass_roc_curve.png
│   ├── 10_learning_curve.png
│   ├── 11_physical_activity_by_class.png
│   └── 12_vegetable_consumption_by_class.png
│
├── report/
│   ├── Project_Report.pdf
│   └── Project_Report.docx
│
├── app.py
│
├── obesity_model.pkl
│
└── requirements.txt
```

## ⚙️ How to Run the Project

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project Folder

```bash
cd Lifestyle-Based-Obesity-Classification
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn ucimlrepo flask joblib
```

### Step 4: Run the Notebook

Open the `.ipynb` file using Google Colab or Jupyter Notebook and execute the cells in order.

### Step 5: Run Flask Application

After creating the required model file and Flask application:

```bash
python app.py
```

Open the local URL displayed in the terminal to access the application.

## 🎓 Internship Details

- Organization: Alcott Systems
- Internship Domain: Artificial Intelligence and Machine Learning
- Project Title: Lifestyle-Based Obesity Level Classification Using Machine Learning
- Task Number: Task 4
- Student: Your Name
- Course: B.Sc. Information Technology

## 🚀 Future Enhancements

- Improve model performance through hyperparameter tuning.
- Add an interactive dashboard.
- Improve the Flask user interface.
- Add downloadable prediction reports.
- Perform additional model validation.

## ⚠️ Disclaimer

This project is developed for educational and internship purposes only. The predictions are based on the dataset and should not be considered medical diagnoses or professional health advice.

## 👨‍💻 Author

**Your Name**

B.Sc. Information Technology

GitHub: YOUR_GITHUB_USERNAME

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
