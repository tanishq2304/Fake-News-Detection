# Fake News Detection using Machine Learning

A Machine Learning-based web application that classifies news articles as **Real** or **Fake** using **Natural Language Processing (NLP)** and **TF-IDF Vectorization**. The application is developed using **Python** and deployed with **Streamlit**.

---

# Project Overview

The Fake News Detection System is designed to identify whether a news article is genuine or fake by analyzing its textual content. The project uses various Natural Language Processing techniques to preprocess the news text and compares multiple Machine Learning algorithms to select the best-performing model.

The application provides an easy-to-use web interface where users can paste a news article and instantly receive the prediction along with the confidence score.

---

# Dataset

**Dataset Source:** Kaggle – Fake and Real News Dataset

**Files Used**
- Fake.csv
- True.csv

**Total Records:** 44,898 News Articles

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Joblib
- Streamlit

---

# Machine Learning Models

The following Machine Learning algorithms were trained and evaluated:

- Logistic Regression
- Passive Aggressive Classifier
- Multinomial Naive Bayes
- Random Forest

**Selected Model:** Random Forest

---

# Text Preprocessing

The following preprocessing steps are performed before training the model:

- Convert text to lowercase
- Remove URLs
- Remove HTML tags
- Remove punctuation
- Remove numbers
- Remove special characters
- Remove stop words
- Apply Porter Stemming
- TF-IDF Vectorization

---

# Project Structure

```text
Fake-News-Detection/
│
├── app.py
├── train_model.py
├── requirements.txt
├── README.md
├── cmnds.txt
│
├── dataset/
│   ├── Fake.csv
│   └── True.csv
│
├── models/
│   ├── home.png
│   ├── real-news.png
│   └── fake-news.png
│   
├── models/
│   ├── best_model.pkl
│   ├── tfidf_vectorizer.pkl
│   ├── metrics.json
│   └── model_metadata.json
│
└── src/
    ├── __init__.py
    ├── preprocessing.py
    ├── training.py
    ├── predict.py
    └── utils.py
```

---

# Model Performance

| Model | Accuracy | F1 Score |
|:-------------------------------|:-------:|:-------:|
| Logistic Regression | 98.89% | 98.84% |
| Passive Aggressive Classifier | 99.51% | 99.49% |
| Multinomial Naive Bayes | 94.48% | 94.23% |
| **Random Forest** | **99.75%** | **99.74%** |

**Best Performing Model:** Random Forest

---

# Features

- Detects whether a news article is **Real** or **Fake**
- Natural Language Processing (NLP)
- TF-IDF Feature Extraction
- Confidence Score
- Probability Prediction
- Interactive Streamlit Web Interface

---

# Installation

Clone the repository

```bash
git clone https://github.com/your-username/Fake-News-Detection.git
```

Move to the project directory

```bash
cd Fake-News-Detection
```

Install the required libraries

```bash
pip install -r requirements.txt
```

---

# Running the Project

Launch the Streamlit application

```bash
streamlit run app.py
```

To retrain the model (optional)

```bash
python train_model.py
```

---

# Screenshots

### Home Page
![Home Page](screenshots/home.png)
---

### Real News Prediction
![Real News Prediction](screenshots/real-news.png)
---

### Fake News Prediction
![Fake News Prediction](screenshots/fake-news.png)

---

# Future Enhancements

- Live News API Integration
- Deep Learning Models (LSTM/BERT)
- URL-based Fake News Detection
- Multi-language Support
- News Source Verification

---


# Conclusion

This project demonstrates the practical implementation of **Machine Learning** and **Natural Language Processing** for detecting fake news. After comparing four different algorithms, the **Random Forest** model achieved the highest performance with an accuracy of **99.75%** and was selected as the final prediction model.

---

# Author

**Samarth Bhatnagar**

B.Tech Computer Science Engineering

GitHub: https://github.com/sxmarthh

LinkedIn: https://www.linkedin.com/in/samarth-bhatnagar-811890318/