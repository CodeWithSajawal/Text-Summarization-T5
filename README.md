A Python-based deep learning project for generating high-quality abstractive summaries using Hugging Face’s T5 Transformer model.

📌 Overview

This repository implements an abstractive text summarization pipeline using the T5 (Text-to-Text Transfer Transformer) model.
The project includes:

Dataset preprocessing

Tokenization using Hugging Face Transformers

Model fine-tuning (training)

Evaluation using standard NLP metrics

Generation of summaries for custom input text

This project is ideal for NLP research, academic projects, and real-world applications like news summarization, document condensation, and chatbots.

🧠 Model Used: T5

T5 treats every NLP task as a text-to-text task.
For summarization, the model uses the prompt:

"summarize: {your text here}"


This makes it powerful and flexible for abstractive summarization.

🚀 Features
✔️ Complete Training Pipeline

Includes dataset loading, preprocessing, tokenization, and model training.

✔️ Customizable Model Versions

Supports:

t5-small

t5-base

t5-large

✔️ Clean Evaluation Metrics

ROUGE-1

ROUGE-2

ROUGE-L

✔️ Text Generation Interface

Run inference on any input text to generate human-like summaries.

✔️ GPU/CPU Compatible

Runs on Google Colab, Kaggle, or local GPU systems.

📁 Project Structure
├── data/
│   ├── raw/                 # Original dataset
│   └── processed/           # Cleaned dataset
├── notebooks/
│   ├── training.ipynb       # Model training notebook
├── src/
│   ├── preprocess.py        # Data preprocessing
│   ├── train.py             # Model training script
│   ├── evaluate.py          # Evaluation script
│   ├── generate.py          # Summary generation script
├── results/
│   ├── model_output/        # Generated summaries
│   ├── metrics.json         # ROUGE scores
├── requirements.txt
└── README.md

📦 Installatio
