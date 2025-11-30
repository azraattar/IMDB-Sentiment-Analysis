IMDB Sentiment Analysis — TF-IDF vs BERT (Kaggle)

A complete NLP pipeline comparing traditional ML and Transformer-based models.

📌 Project Overview

This project performs binary sentiment classification (positive/negative) on the IMDB Movie Reviews dataset.
It compares two approaches:

🔹 1. Logistic Regression + TF-IDF (Traditional NLP Baseline)

Lightweight, fast, interpretable.

🔹 2. BERT Fine-Tuning (Transformers / Deep Learning)

State-of-the-art performance.

Both models are trained and evaluated inside Kaggle Notebooks, and the results (metrics + plots) are saved inside a results/ folder.

🚀 Models Used
### 🧠 TF-IDF + Logistic Regression

Converts text → numeric vectors using TF-IDF

Trains a Logistic Regression classifier

Acts as a baseline to compare against deep learning models

🤖 BERT (bert-base-uncased)

Tokenized using HuggingFace Transformers

Fine-tuned end-to-end

Evaluated each epoch

Produces accuracy & loss curves
📝 Dataset

The IMDB dataset was loaded from Kaggle’s built-in source:

50,000 labeled movie reviews

Balanced (25k positive, 25k negative)

Used for binary classification
🛠️ Built With

Python

Scikit-Learn

HuggingFace Transformers

PyTorch

Matplotlib / Seaborn

Kaggle GPU

🎯 Key Learnings

Difference between traditional ML and Transformer-based NLP

How TF-IDF vectorization works

Fine-tuning pre-trained LLMs

Working with Kaggle datasets & GPUs

Saving and visualizing results programmatically

💡 Future Improvements

Add hyperparameter tuning for BERT

Add DistilBERT for a smaller/faster model

Deploy as an API (FastAPI/Flask)

Build a Streamlit/Gradio UI