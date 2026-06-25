# 😊 Customer Review Sentiment Analysis

A Machine Learning-powered **Customer Review Sentiment Analysis** web application that classifies customer reviews into **Positive**, **Negative**, or **Neutral** sentiments. The project helps businesses analyze customer feedback, understand user opinions, and improve decision-making using Natural Language Processing (NLP).

---

## 🚀 Features

- 📝 Analyze customer reviews instantly
- 😀 Detect Positive, Negative, and Neutral sentiments
- 🤖 Machine Learning-based prediction
- 📊 Confidence score visualization
- 🌐 Interactive Streamlit web application
- ⚡ Fast and accurate predictions
- 📱 User-friendly interface

---

## 🛠️ Tech Stack

- Python 3.11
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- NLTK
- Joblib
- Matplotlib

---

## 📂 Project Structure

```
Sentiment-Analysis/
│
├── app.py                  # Streamlit application
├── model.pkl               # Trained ML model
├── vectorizer.pkl          # TF-IDF Vectorizer
├── train_model.py          # Model training script
├── requirements.txt
├── README.md
├── dataset/
│   └── reviews.csv
└── .gitignore
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/SharvatoshPandey21/Sentiment-Analysis.git

cd Sentiment-Analysis
```

---

### 2️⃣ Create a Virtual Environment

Windows

```bash
python -m venv venv
```

Activate

```bash
venv\Scripts\activate
```

Linux/macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

Open your browser and visit:

```
http://localhost:8501
```

---

## 📸 How to Use

1. Launch the application.
2. Enter or paste a customer review.
3. Click the **Analyze Sentiment** button.
4. View:
   - Sentiment Prediction
   - Confidence Score
   - Emoji Indicator
   - Analysis Result

---

## 🧠 Machine Learning Pipeline

```
Customer Review
        │
        ▼
Text Preprocessing
        │
        ▼
Tokenization
        │
        ▼
TF-IDF Vectorization
        │
        ▼
Machine Learning Model
        │
        ▼
Sentiment Prediction
        │
        ▼
Positive / Neutral / Negative
```

---

## 📊 Model Information

- **Algorithm:** Logistic Regression / Naive Bayes / SVM *(update according to your model)*
- **Vectorizer:** TF-IDF
- **Language:** English
- **Framework:** Scikit-learn

---

## 📈 Sample Predictions

| Customer Review | Predicted Sentiment |
|-----------------|---------------------|
| Excellent product! Highly recommended. | 😀 Positive |
| The quality is average. | 😐 Neutral |
| Very disappointing experience. | 😞 Negative |

---

## 📋 Requirements

- Python 3.11+
- Streamlit
- Scikit-learn
- Pandas
- NumPy
- NLTK
- Joblib

---

## 🔮 Future Improvements

- Multi-language sentiment analysis
- Aspect-Based Sentiment Analysis (ABSA)
- Voice review analysis
- Emotion Detection
- Real-time social media sentiment analysis
- Deep Learning (LSTM/BERT)
- Batch CSV file analysis
- Dashboard with visual analytics
- REST API integration
- Docker deployment

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Sharvatosh Pandey**

B.Tech Computer Science & Engineering  
Shri Ramswaroop Memorial College of Engineering & Management, Lucknow

**GitHub:**  
https://github.com/SharvatoshPandey21

---

## ⭐ Support

If you found this project useful:

- ⭐ Star this repository
- 🍴 Fork the repository
- 🐞 Report issues
- 💡 Suggest improvements

Happy Coding! 🚀
