# Naive Bayes Diagnosis System 🩺

This repository contains the implementation of a medical diagnosis system using the **Naive Bayes algorithm built from scratch in Python** (without using ready-made classifiers like `GaussianNB`, `MultinomialNB`, or `BernoulliNB` from scikit-learn). 

This project was developed for the **Introduction to Artificial Intelligence** course under the instruction of **Omar Odeh**.

---

## 📋 Project Objective
The main goal of this assignment is to build a classification model to diagnose patients based on a set of 6 binary symptom features:
* `Fever`
* `Cough`
* `Fatigue`
* `Headache`
* `Sneezing`
* `SoreThroat`

The model predicts one of the following 4 target categories (`Diagnosis`):
* `Flu`
* `Cold`
* `Allergy`
* `COVID`

---

## 🛠️ Required Tasks
1. **Load the Dataset**: Load the Excel sheet `naive_bayes_500_rows_dataset.xlsx`.
2. **Data Preprocessing**: Convert categorical symptom values:
   * `Yes` $\rightarrow 1$
   * `No` $\rightarrow 0$
3. **Data Splitting**: Split the dataset into **80% training data** (400 samples) and **20% testing data** (100 samples).
4. **Naive Bayes Implementation from Scratch**:
   * Calculate **Prior Probability**: 
     $$P(c) = \frac{\text{count}(c)}{\text{total samples}}$$
   * Calculate **Conditional Probability**:
     $$P(x_i \mid c) = \frac{\text{count}(x_i, c)}{\text{count}(c)}$$
   * Implement **Prediction Rule**:
     $$P(c \mid X) \propto P(c) \prod_{i} P(x_i \mid c)$$
     Choose the class with the highest probability.
5. **Prediction**: Predict the diagnosis for the 20% test dataset.
6. **Evaluation**: Compute and output the classification accuracy.

---

## 📂 Repository Structure
* `Assignment_3.pdf`: The official assignment guidelines.
* `naive_bayes_500_rows_dataset.xlsx`: The dataset containing 500 rows of patient symptoms and diagnoses.
* `Naive_Bayes_Diagnosis_System.ipynb`: The Jupyter Notebook containing the full implementation, step-by-step comments, and executed outputs.
* `README.md`: Project overview and documentation.

---

## 🚀 How to Run the Project

### Prerequisites
Make sure you have the following Python libraries installed:
```bash
pip install pandas numpy openpyxl scikit-learn notebook
```

### Running the Notebook
1. Clone the repository:
   ```bash
   git clone https://github.com/zaidmoen/Naive-Bayes-algorithm.git
   cd Naive-Bayes-algorithm
   ```
2. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open `Naive_Bayes_Diagnosis_System.ipynb` and run the cells.

---

## 📊 Results & Output Format
The system prints the predictions, actual values, and the classification accuracy on the test set.

* **Accuracy achieved:** **61.0%** (Matches the scikit-learn standard `BernoulliNB` classifier exactly).

### Example Output
```text
Predictions:
['Allergy', 'Flu', 'Flu', 'COVID', 'COVID', 'COVID', 'Allergy', 'COVID', 'Flu', ...]

Actual Values:
['Allergy', 'COVID', 'Flu', 'COVID', 'COVID', 'COVID', 'Allergy', 'Flu', 'Flu', ...]

Accuracy: 0.61 (61.0%)
```

---
*Good Luck!* 👍
