# 🧠 GPT From Scratch — PyTorch

<p align="center">
  <b>Building a decoder-only Transformer language model from the ground up.</b>
  <br>
  Exploring the architecture behind GPT through hands-on implementation.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Architecture-Decoder--Only%20Transformer-8A2BE2" alt="Decoder-only Transformer">
  <img src="https://img.shields.io/badge/Project-Learning%20%7C%20From%20Scratch-2EA44F" alt="Learning project">
</p>

---

## 📌 Overview

This project is an educational implementation of a **GPT-style, decoder-only Transformer language model** using PyTorch.

The model is trained on the Tiny Shakespeare text dataset to learn character-level language patterns and generate Shakespeare-inspired text.

The goal of this project was to understand how a GPT-like model works internally — from tokenization and attention to training and text generation — by implementing its core components step by step.

## ✨ What I Built

- Character-level tokenizer and text encoding/decoding
- Training and validation data preparation
- Mini-batch data loader
- Bigram language model
- Token and positional embeddings
- Causal self-attention
- Query, Key, and Value projections
- Multi-head self-attention
- Feed-forward neural network
- Residual connections and Layer Normalization
- Stacked Transformer blocks
- Next-token prediction and loss calculation
- Model training with AdamW
- Autoregressive text generation

## 🏗️ Model Architecture

```text
Input Text
    │
    ▼
Character Tokenization
    │
    ▼
Token Embeddings + Positional Embeddings
    │
    ▼
┌─────────────────────────────┐
│      Transformer Block      │
│                             │
│  Masked Self-Attention      │
│           │                 │
│     Residual + LayerNorm    │
│           │                 │
│    Feed-Forward Network     │
│           │                 │
│     Residual + LayerNorm    │
└─────────────────────────────┘
    │
    ▼
Repeated Transformer Blocks
    │
    ▼
Final Layer Normalization
    │
    ▼
Linear Language Model Head
    │
    ▼
Next Character Prediction
    │
    ▼
Generated Text
```

## ⚙️ How It Works

The model learns to predict the next character based on the characters that came before it.

During training, it receives a sequence of characters and learns to predict the next character at every position.

During generation, the model repeatedly predicts one character, appends it to the context, and uses the updated context to predict the next one.

This is the basic autoregressive process used by GPT-style language models.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PyTorch | Neural network implementation and training |
| Jupyter Notebook | Interactive development and experimentation |
| Tiny Shakespeare | Training text dataset |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Sjhere11/GPT-From-Scratch-PyTorch.git
```

### 2. Open the project

```bash
cd GPT-From-Scratch-PyTorch
```

### 3. Install dependencies

```bash
pip install torch jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `building GPT.ipynb` and run the notebook cells in order.

Make sure `input.txt` is in the same directory as the notebook.

## 🧪 Example

After training, the model can generate text by predicting one character at a time.

The output may resemble Shakespearean dialogue, but it can also contain incorrect words, repeated patterns, and incoherent sentences.

This is expected for a small language model trained on a limited dataset.

## 📚 Key Learning Outcomes

Through this project, I explored:

- How token embeddings represent input text
- How positional embeddings provide sequence information
- How causal masking prevents the model from looking at future tokens
- How attention uses Query, Key, and Value representations
- How Transformer blocks combine attention and feed-forward layers
- How next-token prediction trains a language model
- How autoregressive generation works

## ⚠️ Limitations

This is a **small educational language model**, not a production-ready chatbot or a ChatGPT replacement.

- Trained on a small text dataset
- Uses character-level tokenization
- Has limited context and model capacity
- Generates text rather than reliably answering questions
- Does not have general world knowledge or conversational instruction tuning

The project focuses on understanding the fundamentals of GPT architecture rather than building a large, capable language model.

## 🔮 Future Improvements

- Experiment with larger model dimensions
- Improve training and validation evaluation
- Add temperature and top-k sampling
- Save and load trained model checkpoints
- Build a simple text-generation interface
- Explore subword tokenization
- Experiment with larger datasets

## 🙌 Acknowledgements

Inspired by the educational work of **Andrej Karpathy**, especially his walkthrough of building a GPT-style language model in PyTorch.

---

<p align="center">
  <b>Built to understand the architecture behind GPT — one layer at a time.</b>
</p>
