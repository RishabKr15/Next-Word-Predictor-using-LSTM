# 🔤 Next Word Predictor using LSTM

A deep learning project that predicts the **next most probable word** in a user-provided text sequence using an LSTM-based language model.

---

## 📌 Objective

To design and implement a Long Short-Term Memory (LSTM) neural network capable of understanding sequential patterns in text and generating context-aware word predictions for text autocompletion purposes.

---

## 🚀 Features

- Trained using Keras/TensorFlow
- Converts text to sequences using Tokenizer & One-Hot Encoding
- Embedding layer to represent words in dense vector space
- LSTM-based architecture for sequence modeling
- Supports real-time next-word predictions
- Easily extendable to larger datasets

---

## 🧠 Model Architecture

```text
Embedding Layer → LSTM Layer → Dense Softmax Layer
