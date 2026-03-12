# 🎬 Anime Sentiment Analysis (Haikyuu Reviews)

This project performs **sentiment analysis on anime reviews of *Haikyuu!!*** using both **Deep Learning and Traditional Machine Learning approaches**.

The goal of this project is to classify review sentiments into **negative, neutral, and positive categories**, and compare the performance of different models.

---

# 📌 Project Overview

Sentiment analysis is a Natural Language Processing (NLP) task used to determine the emotional tone behind text data.
In this project, anime reviews of **Haikyuu!!** are analyzed to determine whether they express **positive, neutral, or negative sentiments**.

Three different models were implemented and evaluated to determine which method performs best for this dataset.

---

# 🧠 Models Used

The following models were trained and compared:

### 1️⃣ LSTM (Long Short-Term Memory)

A deep learning model capable of capturing sequential dependencies in text data.

### 2️⃣ Support Vector Machine (TF-IDF)

A classical machine learning model trained using TF-IDF feature vectors.

### 3️⃣ Random Forest (TF-IDF)

An ensemble tree-based model trained on TF-IDF features.

---

# ⚙️ Machine Learning Workflow

The sentiment analysis pipeline includes:

1. Data Collection (Web Scraping)
2. Text Preprocessing
3. Feature Engineering
4. Model Training
5. Model Evaluation
6. Performance Comparison

---

# 🔧 Text Preprocessing

The text preprocessing steps include:

* Lowercasing text
* Removing punctuation
* Removing stopwords
* Tokenization

For classical models, **TF-IDF vectorization** is used to transform text into numerical features.

---

# 📊 Model Performance

## Accuracy Comparison

| Model                  | Accuracy   |
| ---------------------- | ---------- |
| LSTM                   | **95.76%** |
| SVM (TF-IDF)           | **97.25%** |
| Random Forest (TF-IDF) | **85.46%** |

### Key Findings

* **SVM with TF-IDF achieved the best performance** on this dataset.
* **LSTM also produced strong results**, showing the capability of deep learning models for sentiment classification.
* **Random Forest performed worse** compared to the other models, likely due to the high dimensionality of TF-IDF features.

---

# 📈 Example Evaluation Metrics

### LSTM

Accuracy: **95.76%**

```
Precision / Recall / F1 Score

Negative : 0.87 / 0.97 / 0.92
Neutral  : 0.92 / 0.96 / 0.94
Positive : 0.99 / 0.95 / 0.97
```

### SVM (TF-IDF)

Accuracy: **97.25%**

```
Negative : 0.95 / 0.92 / 0.94
Neutral  : 0.92 / 0.96 / 0.94
Positive : 0.98 / 0.99 / 0.98
```

### Random Forest (TF-IDF)

Accuracy: **85.46%**

```
Negative : 0.75 / 0.83 / 0.78
Neutral  : 0.46 / 0.99 / 0.63
Positive : 0.98 / 0.85 / 0.91
```

---

# 📂 Project Structure

```
anime-sentiment-analysis
│
├── data
│   └── haikyuu_review.csv
│
├── notebooks
│   ├── scraping.ipynb
│   └── notebook_training.ipynb
│
├── requirements.txt
└── README.md
```

---

# 🧾 Dataset

The dataset consists of **anime reviews from Haikyuu!!** collected through web scraping.

Each review is labeled into one of three sentiment categories:

* Negative
* Neutral
* Positive

---

# 🛠️ Technologies Used

* Python
* Scikit-learn
* TensorFlow / Keras
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

# ▶️ How to Run the Project

Install dependencies:

```
pip install -r requirements.txt
```

Run Jupyter Notebook:

```
jupyter notebook
```

Open:

```
notebook_training.ipynb
```

---

# 🎯 Project Purpose

This project was developed to explore **different machine learning approaches for sentiment analysis** and to compare the performance between **deep learning and classical machine learning models**.

---

# 👨‍💻 Author

Developed by **Nur Rahmawati**.