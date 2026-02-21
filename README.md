# 🧠 Next Word Prediction using LSTM (Shakespeare Hamlet Dataset)

## 📌 Overview

This project builds a **Next Word Prediction model** using an **LSTM (Long Short-Term Memory) neural network** trained on the text of *Hamlet* by William Shakespeare.
Given a sequence of words, the model predicts the most probable next word.

The project demonstrates an end-to-end NLP pipeline including:

* Text preprocessing
* Tokenization
* Sequence generation
* Padding
* LSTM-based deep learning model
* Word prediction inference

---

## 📂 Dataset

**Source:** Shakespeare’s *Hamlet* text

The dataset consists of the full play converted into plain text and used as a language corpus for training.

The text is treated as a continuous sequence and broken into smaller training sequences so the model can learn contextual word patterns.

---

## ⚙️ Methodology

### 1️⃣ Text Preprocessing

* Convert text to lowercase
* Remove unnecessary symbols (if applicable)
* Split text into sentences/lines

---

### 2️⃣ Tokenization

A Keras tokenizer is used to:

* Build a vocabulary of all unique words
* Convert words into integer indices

Example:

```
"to be or not to be"
→ [5, 9, 2, 10, 5, 9]
```

---

### 3️⃣ Sequence Creation

Training samples are generated using incremental n-grams.

Example:

```
Input:  "to"
Target: "be"

Input:  "to be"
Target: "or"

Input:  "to be or"
Target: "not"
```

This allows the model to learn progressive context.

---

### 4️⃣ Padding

All sequences are padded to the same length using:

```
pad_sequences(..., padding='pre')
```

This ensures compatibility with the neural network input size.

---

### 5️⃣ Label Encoding

Target words are converted to categorical format using:

```
to_categorical()
```

(or alternatively trained using sparse categorical crossentropy).

---

## 🧠 Model Architecture

Typical architecture used:

```
Embedding Layer
↓
LSTM Layer
↓
Dense Layer with Softmax activation
```

### Explanation

* **Embedding Layer**
  Converts word indices into dense vector representations.

* **LSTM Layer**
  Learns sequential dependencies and language structure.

* **Dense + Softmax**
  Outputs probability distribution across the vocabulary.

---

## 🏋️ Training

The model is trained to minimize categorical cross-entropy loss and optimize next-word probability predictions.

Typical parameters:

* Optimizer: Adam
* Loss: categorical_crossentropy / sparse_categorical_crossentropy
* Epochs: configurable
* Batch size: configurable

---

## 🔮 Prediction Example

Input:

```
"to be or not"
```

Output:

```
"to"
```

(The predicted word depends on learned probability distribution.)

---

## 💾 Saving Artifacts

The project saves:

* ✅ Trained LSTM model
* ✅ Tokenizer object (via pickle)

Saving the tokenizer is essential so that inference uses the exact same vocabulary mapping as training.

## 📊 Applications

* Text autocomplete
* Language modeling experiments
* Educational NLP demonstrations
* Shakespeare-style text generation

---
