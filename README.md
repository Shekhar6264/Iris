# 🌳 Decision Tree vs Ensemble Learning (Iris Dataset)

## 📌 Overview

This project demonstrates the implementation and comparison of a **Decision Tree classifier** with various **ensemble techniques** such as:

* Random Forest
* Bagging
* AdaBoost (Boosting)
* Stacking

The experiment is performed on the **Iris dataset**, including full **data preprocessing, exploratory data analysis (EDA), outlier detection, and model evaluation**.

---

## 🎯 Objectives

* Build Decision Tree models (ID3 & CART)
* Apply ensemble learning techniques
* Perform data preprocessing (handling missing values, scaling)
* Conduct EDA (histograms, boxplots)
* Detect and remove outliers using IQR method
* Compare model performance using multiple metrics

---

## 📊 Dataset

* Dataset: **Iris Dataset**
* Features:

  * Sepal Length
  * Sepal Width
  * Petal Length
  * Petal Width
* Target:

  * Setosa, Versicolor, Virginica

---

## 🔍 Exploratory Data Analysis (EDA)

* Feature distribution using histograms
* Boxplots for outlier detection
* Statistical summary of dataset

### Key Observations:

* Petal features show **clear class separation**
* Sepal features are **less discriminative**
* Minimal outliers present

---

## ⚙️ Data Preprocessing

* Missing value handling using **Mean Imputation**
* Feature scaling using **StandardScaler**
* Outlier detection using **IQR method**
* Removal of extreme values

---

## 🌳 Models Implemented

### Decision Tree Variants

* ID3 (Entropy)
* CART (Gini)
* Depth-limited Trees

### Ensemble Methods

* Random Forest
* Bagging
* AdaBoost (Boosting)
* Stacking (DT + SVM + Logistic Regression)

---

## 📈 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Cross-validation

---

## 🏆 Results

| Model                     | Accuracy   |
| ------------------------- | ---------- |
| Stacking                  | **97.72%** |
| Decision Tree (ID3, CART) | 95.45%     |
| Random Forest             | 95.45%     |
| Bagging                   | 95.45%     |
| AdaBoost                  | 95.45%     |

---

## 🧠 Key Insights

* The Iris dataset is **well-separated**, so even simple models perform well
* **Ensemble methods** improve robustness but show limited gain here
* **Stacking** performs best by combining multiple models
* Petal features are the **most important for classification**

---

## 💡 Conclusion

Ensemble methods generally outperform single models; however, for simple datasets like Iris, the improvement is marginal. Stacking provides the best performance due to model combination.

---

## 🛠️ Technologies Used

* Python
* Scikit-learn
* Pandas
* NumPy
* Matplotlib

---

## 🚀 How to Run

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

Open the notebook:

```bash
jupyter notebook decision_tree.ipynb
```

---

## 👨‍💻 Author

**Shekhar Jamalpuri**

---


