# Week 3 Day 4 – Task 1: Prepare Data and Trainer

## Project Overview

This project demonstrates how to prepare a text classification dataset and configure a DistilBERT model using Hugging Face Transformers.

## Dataset

- Dataset: Emotion
- Source: `dair-ai/emotion`
- Records: 2,000
- Training samples: 1,600
- Validation samples: 400
- Number of emotion classes: 6

## Technologies

- Python
- PyTorch
- Hugging Face Datasets
- Hugging Face Transformers
- DistilBERT
- Scikit-learn
- Jupyter Notebook

## Implementation

1. Load the Emotion dataset.
2. Inspect dataset size and label distribution.
3. Split the dataset into training and validation sets.
4. Tokenize text using the DistilBERT tokenizer.
5. Load `AutoModelForSequenceClassification`.
6. Configure TrainingArguments.
7. Define accuracy and weighted F1 evaluation metrics.
8. Train and evaluate the model.
9. Save and reload the trained model.
10. Test emotion predictions.

## Training Configuration

- Model: `distilbert-base-uncased`
- Learning rate: `2e-5`
- Batch size: `16`
- Epochs: `2`
- Maximum sequence length: `128`

## Evaluation

- Validation accuracy: 62.75%
- Weighted F1 score: 0.5496

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

Run the notebook cells sequentially.

## Author

Kalyana Sundar

GitHub: [kalyanasundar66](https://github.com/kalyanasundar66)