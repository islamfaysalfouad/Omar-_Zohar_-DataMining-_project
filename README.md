# Diabetes Risk Assessment: A Data Mining Study 🩺

This project was developed by **Omar Atef** and his project partner as part of the Data Mining course at Alexandria National University. It implements a full pipeline to analyze health indicators and predict diabetes risk using advanced clustering and fuzzy logic techniques.

---

## 🚀 Project Overview
This study performs a complete data mining cycle on the **Diabetes Health Indicators Dataset**. The project integrates several advanced techniques to provide a comprehensive health analysis:
* **Clustering:** Grouping patients based on health similarities (K-Medoids & Hierarchical).
* **Fuzzy Logic:** Handling the "gray areas" of health risks using linguistic rules derived from medical domain knowledge.
* **Genetic Algorithms:** Optimizing feature selection to improve the accuracy and efficiency of the clustering process.
* **Dimensionality Reduction:** Utilizing **PCA** for meaningful 2D visualization and noise reduction.

---

## 🛠️ Tech Stack
* **Python 3.x**
* **Key Libraries:** `Pandas`, `NumPy`, `Scikit-learn-extra` (K-Medoids), `SciPy` (Hierarchical), `Scikit-Fuzzy`, `Matplotlib`, `Seaborn`.

---

## 📈 Pipeline Architecture
The system follows a structured and documented data mining pipeline:
1.  **Exploratory Data Analysis (EDA):** Detailed visualization of BMI distributions, correlation matrices, and health factor breakdowns.
2.  **Preprocessing:** Robust data cleaning including outlier capping, median imputation for skewed data, and standard feature scaling.
3.  **Dimensionality Reduction (Bonus):** PCA implementation to reduce high-dimensional data into 2 principal components for clear cluster interpretation.
4.  **Genetic Optimization:** A Genetic Algorithm is employed to identify the most significant features, optimizing the system's performance based on the Silhouette Score.
5.  **Clustering Engine:** * **K-Medoids:** Applied for its robustness against medical outliers.
    * **Hierarchical:** Ward-linkage dendrogram used to identify multi-level patient risk groups.
6.  **Fuzzy Inference System:** A sophisticated 9-rule system that translates numerical health data into a "Risk Percentage" score.

---

## 📂 Dataset Source
The analysis is conducted on the **Diabetes Health Indicators Dataset (BRFSS 2015)**, a reputable real-world dataset available on [Kaggle](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset).

---

## 👥 Contributors
* **Omar Atef** - *Level 3 Computer Science Student*
* **Project Partner** - *Alexandria National University*

---
