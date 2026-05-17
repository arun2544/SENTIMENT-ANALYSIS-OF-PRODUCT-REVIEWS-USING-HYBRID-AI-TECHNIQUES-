# SENTIMENT-ANALYSIS-OF-PRODUCT-REVIEWS-USING-HYBRID-AI-TECHNIQUES-
# Amazon Review Sentiment Analysis

A machine learning and deep learning project for performing sentiment analysis on Amazon product reviews. This project classifies customer reviews as **positive** or **negative** using traditional ML models, deep learning architectures, and transformer-based models.

---

## 📌 Project Overview

This project explores different Natural Language Processing (NLP) techniques and machine learning approaches to analyze customer sentiment from Amazon reviews.

The workflow includes:

* Text preprocessing using NLP libraries
* Feature extraction with TF-IDF and Word2Vec
* Training and evaluation of multiple ML/DL models
* Fine-tuning transformer models for improved accuracy

---

## 📂 Project Structure

```bash
├── Amazon_review_Sentiment_analysis.ipynb
├── README.md
└── dataset/
```

### Main Notebook

* **Amazon_review_Sentiment_analysis.ipynb**

  * Data loading and preprocessing
  * Feature engineering
  * Model training and evaluation
  * Deep learning implementation
  * BERT fine-tuning

---

## 🚀 Features

### 🔹 Text Preprocessing

Implemented various NLP preprocessing techniques using **NLTK** and **SpaCy**:

* Tokenization
* Stopword removal
* Lemmatization
* Text cleaning

---

### 🔹 Feature Extraction

#### TF-IDF Vectorization

Converted text reviews into numerical feature vectors using:

* TF-IDF (Term Frequency–Inverse Document Frequency)

#### Word Embeddings

Used **Word2Vec** embeddings with **Gensim** for deep learning models.

---

## 🤖 Machine Learning Models

Implemented and compared multiple machine learning algorithms:

* Logistic Regression
* Random Forest
* Decision Tree
* Support Vector Machine (SVM)
* Naive Bayes

### 📊 Best ML Result

* **Logistic Regression Accuracy:** **85.4%**

---

## 🧠 Deep Learning Models

Implemented deep learning architectures for improved contextual understanding:

* RNN
* LSTM
* Bi-RNN
* Bi-LSTM
* CNN

### 📊 Best DL Result

* **LSTM Accuracy:** **85.6%**

---

## 🔥 Transformer Model

Fine-tuned a **BERT transformer model** from Hugging Face for sentiment classification.

### 📊 Best Overall Result

* **BERT Accuracy:** **90%**

---

## 📈 Model Evaluation

Models were evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* NLTK
* SpaCy
* Scikit-learn
* TensorFlow / Keras
* Gensim
* Hugging Face Transformers
* Pandas
* NumPy
* Matplotlib

---

## 📊 Results Summary

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | 85.4%    |
| LSTM                | 85.6%    |
| Fine-tuned BERT     | 90.0%    |

---

## 📁 Dataset

This project uses Amazon product review datasets for sentiment classification.

> Make sure the dataset is available in the project directory before running the notebook.

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/amazon-review-sentiment-analysis.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook

```bash
jupyter notebook
```

4. Open and run:

```bash
Amazon_review_Sentiment_analysis.ipynb
```

---

## 📌 Future Improvements

* Multi-class sentiment classification
* Hyperparameter tuning
* Deployment using Flask or Streamlit
* Real-time review prediction API
* Explainable AI visualizations



## 👨‍💻 Author

**Arun Kumar**
4th Year Undergraduate, IIT Kanpur
Aerospace Engineering | Machine Learning Enthusiast
