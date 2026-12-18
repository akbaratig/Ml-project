# Iris Species Classification with KNN 🌸

A complete end-to-end Machine Learning classification project on the classic **Iris Dataset** using **K-Nearest Neighbors (KNN)**, Scikit-learn Pipelines, and Hyperparameter Tuning (`GridSearchCV`).

---

## 📌 Project Overview

The goal of this project is to classify iris flowers into three species (**Setosa**, **Versicolor**, and **Virginica**) based on four morphological features. The workflow covers Exploratory Data Analysis (EDA), feature scaling, baseline modeling, and systematic hyperparameter optimization using Stratified Cross-Validation.

---

## 📊 Dataset

* **Source:** Built-in `sklearn.datasets.load_iris`
* **Samples:** 150 (50 samples per class — perfectly balanced)
* **Features:**
  * `sepal length (cm)`
  * `sepal width (cm)`
  * `petal length (cm)`
  * `petal width (cm)`
* **Missing Values:** None

---

## 🔄 Workflow

1. **Exploratory Data Analysis (EDA):**
   * Inspected data types, summary statistics, and checked for missing values.
   * Visualized class balance, feature distributions (histograms with KDE), and the feature correlation matrix.
2. **Data Splitting & Preprocessing:**
   * Stratified train-test split (**80% train / 20% test**, `random_state=1234`) to preserve class proportions.
   * Standardized features using `StandardScaler` inside a Scikit-learn `Pipeline` to prevent data leakage.
3. **Baseline Modeling:**
   * Trained a baseline `KNeighborsClassifier` with `n_neighbors=5`.
4. **Hyperparameter Tuning:**
   * Performed `GridSearchCV` with 5-fold `StratifiedKFold` cross-validation over:
     * `n_neighbors`: odd values from `1` to `25`
     * `weights`: `["uniform", "distance"]`
     * `metric`: `["minkowski"]` with `p` in `[1, 2]` (Manhattan & Euclidean)

---

## 📈 Results

### Baseline Model (`k=5`)
| Metric | Score |
| :--- | :---: |
| **Test Accuracy** | `0.9000` (90.0%) |
| **Macro Precision** | `0.9024` |
| **Macro Recall** | `0.9000` |

### Tuned Model (`GridSearchCV`)
* **Best 5-Fold CV Accuracy:** `0.9667` (96.67%)
* **Best Hyperparameters:**
  * `n_neighbors`: `7`
  * `weights`: `'uniform'`
  * `metric`: `'minkowski'`
  * `p`: `2` (Euclidean distance)

---

## 🛠️ Tech Stack

* **Python**
* **Data Manipulation:** NumPy, Pandas
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (`Pipeline`, `StandardScaler`, `KNeighborsClassifier`, `GridSearchCV`, `StratifiedKFold`)

---

## 🚀 How to Run

1. Make sure you have the required libraries installed:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter