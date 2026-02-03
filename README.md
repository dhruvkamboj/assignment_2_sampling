# Sampling Techniques for Imbalanced Data in Machine Learning 💳📊

**Assignment**  
**UCS654**

_Submitted by:_  
**Dhruv Kamboj**  
**102303645**  
**3C45**

---

## 🎯 Objective

The objective of this project is to analyze the effect of **different sampling techniques** on the performance of **machine learning classification models** when applied to a **highly imbalanced dataset**.

Using a **credit card fraud detection dataset**, this study aims to:
- Handle class imbalance using oversampling techniques
- Apply multiple sampling strategies
- Compare the performance of different classifiers under each sampling method

---

## 📁 Dataset Description

The dataset consists of **credit card transaction records**, where the task is to classify transactions as **fraudulent** or **non-fraudulent**.

### 🔑 Key Characteristics
- Highly **imbalanced dataset**
- Target column: `Class`
  - `0` → Legitimate transaction  
  - `1` → Fraudulent transaction
- Features include:
  - `Time`
  - Anonymized numerical variables (`V1` to `V28`)
  - `Amount`

### 📄 Sample Rows from Dataset

| Time | V1 | V2 | V3 | V4 | V5 | … | Amount | Class |
|------|----|----|----|----|----|----|--------|-------|
| 0 | -1.3598 | -0.0728 | 2.5363 | 1.3781 | -0.3383 | … | 149.62 | 0 |
| 0 | 1.1919 | 0.2661 | 0.1665 | 0.4481 | 0.0600 | … | 2.69 | 1 |
| 1 | -1.3584 | -1.3402 | 1.7732 | 0.3798 | -0.5032 | … | 378.66 | 0 |
| 1 | -0.9663 | -0.1852 | 1.7930 | -0.8633 | -0.0103 | … | 123.50 | 0 |
| 2 | -1.1582 | 0.8777 | 1.5487 | 0.4030 | -0.4072 | … | 69.99 | 0 |

---

## ⚖️ Handling Class Imbalance

To handle class imbalance, **Random Over Sampling** was applied using the `RandomOverSampler` from the **imblearn** library.

### Oversampling Method
- Minority class samples were duplicated
- Ensures equal representation of both classes
- Prevents model bias toward the majority class

---

## 🔍 Sampling Techniques Implemented

The following sampling techniques were implemented and evaluated:

1. **Simple Random Sampling**
2. **Systematic Sampling**
3. **Stratified Sampling**
4. **Cross-Validation Sampling (K-Fold)**
5. **Bootstrap Sampling**

Each technique was applied independently to study its impact on model performance.

---

## 🤖 Machine Learning Models Used

Five classification models were trained and evaluated:

- **Logistic Regression**
- **Decision Tree Classifier**
- **Random Forest Classifier**
- **Support Vector Machine (SVM)**
- **K-Nearest Neighbors (KNN)**

Feature scaling was applied using **StandardScaler** to ensure fair model comparison.

---

## 📊 Evaluation Metric

Model performance was evaluated using:

- **Accuracy (%)**

Accuracy was chosen to maintain uniform comparison across all sampling techniques.

---

## 📈 Model Performance Comparison

| Model | Simple Random | Systematic | Stratified | Cross-Validation | Bootstrap |
|------|--------------|------------|------------|------------------|-----------|
| Logistic Regression | 90.97 | 85.98 | 91.70 | 92.66 | 93.67 |
| Decision Tree | 99.69 | 97.20 | 99.13 | 99.60 | 100.00 |
| Random Forest | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 |
| SVM | 98.13 | 96.26 | 97.82 | 98.10 | 98.69 |
| KNN | 98.13 | 95.95 | 97.82 | 97.97 | 98.25 |

---

## 🧠 Observations and Insights

- **Random Forest Classifier** achieved **perfect accuracy** across all sampling techniques.
- **Decision Tree** also performed exceptionally well, especially with bootstrap and cross-validation sampling.
- **Logistic Regression** showed comparatively lower performance, indicating limited ability to capture complex patterns.
- **Stratified and Cross-Validation sampling** produced more stable and reliable results.
- **Systematic sampling** resulted in slightly lower accuracy for most models.

---

## 📝 Conclusion

This project highlights the importance of **sampling techniques** when working with **imbalanced datasets** in machine learning.

Balancing the dataset using oversampling significantly improved model performance. Among all models evaluated, **Random Forest** proved to be the most robust and reliable classifier across all sampling strategies.

---

## ✅ Key Takeaway

> **Proper sampling combined with ensemble learning models can significantly enhance classification performance on imbalanced datasets.**

---
