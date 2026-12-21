# 🎓 Student Exam Score Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Predicts a student's exam score from study habits and background (hours studied, attendance, sleep, previous scores, tutoring, motivation, parental involvement…) and finds what matters most.

## 📊 Results

| Metric | Value |
|---|---|
| **R²** | **0.979** |
| RMSE | 0.47 points |
| MAE | 0.38 points |

Linear regression was compared with polynomial regression (R² between 0.974 and 0.979 across the variants).

## ⚙️ How it works

1. EDA on 6,607 students and 20 features: distributions, missing values, correlations with the exam score.
2. Outlier removal with the IQR rule (1,591 rows removed).
3. Linear regression, compared with polynomial regression, on 4,263 training / 753 test students.
4. Evaluation with MSE, RMSE, MAE and R², plus predicted-vs-actual plots.

## 📁 Data

Download [Student Performance Factors](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)
and save it as `data/StudentPerformanceFactors.csv`.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook "Task-1.ipynb"
```

---

Built by **Zeyad Tantawy** as part of the Elevvo Machine Learning internship (Task 1) · [LinkedIn](https://www.linkedin.com/in/zeyad-tantawy-6a5859314/) · [GitHub](https://github.com/Zeyad-Tantawy1)
