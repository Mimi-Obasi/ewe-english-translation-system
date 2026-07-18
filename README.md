# 🗣 Ewe–English Bidirectional Translation System

> An NLP-powered translation system for bidirectional Ewe ↔️ English translation — developed as a final-year thesis project at Global Wealth University, Lomé, Togo.

---

## 📌 Overview

Ewe is a tonal Niger-Congo language spoken by millions across Ghana, Togo, and Benin, yet it remains largely unsupported by mainstream translation tools like Google Translate. This project addresses that gap by building an intelligent, context-aware translation system using a fine-tuned Transformer model.

---

## ✨ Features

- 🔁 Bidirectional translation — Ewe → English and English → Ewe
- 🧠 Fine-tuned Helsinki-NLP Transformer model (opus-mt-ew-en)
- 📦 Custom bilingual corpus of ~12,000 sentence pairs
- 🌐 Web interface built with Flask backend + Streamlit frontend
- 💾 Translation history stored in SQLite database
- 📊 Evaluated with BLEU/METEOR scores and native speaker human ratings

---

## 📊 Results

| Metric | Score |
|---|---|
| BLEU Score (Ewe → English) | 28.5 |
| BLEU Score (English → Ewe) | 25.2 |
| Human Fluency Rating | 4.3 / 5 |
| Human Adequacy Rating | 4.1 / 5 |
| User Satisfaction | 92% |

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10 |
| ML Framework | PyTorch, Hugging Face Transformers |
| Tokenization | SentencePiece, NLTK |
| Backend | Flask |
| Frontend | Streamlit / HTML + CSS |
| Database | SQLite |
| Training | Google Colab (NVIDIA T4 GPU) |

---

## 🗂 Project Structure

ewe-english-translation-system/
├── data/
│   └── AIModel.csv           # Bilingual corpus (12,000 sentence pairs)
├── model/
│   └── fine_tuned_model/     # Saved model weights
├── app/
│   ├── app.py                # Flask backend
│   ├── translate.py          # Translation engine
│   └── templates/            # HTML frontend
├── notebooks/
│   └── training.ipynb        # Model fine-tuning notebook
├── requirements.txt
└── README.md

---

## ⚙️ Setup & Installation

# Clone the repository
git clone https://github.com/Mimi-Obasi/ewe-english-translation-system.git
cd ewe-english-translation-system

# Install dependencies
pip install -r requirements.txt

# Run the app
python app/app.py

Then open http://localhost:5000 in your browser.

---

## 👩‍💻 Author

Obasi Miracle — Global Wealth University, Lomé, Togo
📧 miracleobasi@gmail.com