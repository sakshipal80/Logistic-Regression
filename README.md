# 📧 Email Spam Detection using Logistic Regression

## 📌 Overview

This project builds a Machine Learning model to classify emails as **Spam (1)** or **Not Spam (0)** based on message characteristics.

Since the output is categorical, **Logistic Regression** is used instead of Linear Regression to predict probabilities and perform classification.

---

## 🎯 Objective

To predict whether an email is spam or not using features like:

* Message Length

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## 🧠 Model Used

* Logistic Regression

---

## 📊 Dataset

A sample dataset is used with:

* Input Feature: `message_length`
* Target: `is_spam` (0 = Not Spam, 1 = Spam)

---

## 📈 Features

* Binary Classification (Spam / Not Spam)
* Probability-based prediction
* Simple and easy-to-understand dataset
* Visualization of decision boundary (if plotted)

---

## ▶️ How It Works

1. Data is created and stored in a DataFrame
2. Feature (`message_length`) and target (`is_spam`) are defined
3. Logistic Regression model is trained
4. Model predicts probability of spam
5. Output is classified as 0 or 1

---

## ▶️ How to Run

1. Open the notebook in Google Colab or Jupyter Notebook
2. Run all cells
3. Modify input values to test predictions

---

## 📈 Evaluation

* Accuracy Score
* (Optional) Confusion Matrix

---

## 💡 Future Improvements

* Use real-world email dataset
* Add multiple features (keywords, frequency, etc.)
* Try advanced models (Naive Bayes, SVM)
* Build a web app using Streamlit

---

## 🙌 Author

Sakshi Pal
