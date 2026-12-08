# Week 3 – Day 4 | Deep Learning + NLP

## Task 1: Prepare Data and Trainer

### Project Overview

This project demonstrates text classification using Hugging Face Datasets and the Hugging Face Trainer API. A DistilBERT model is prepared, fine-tuned, evaluated, saved, and tested using the Emotion dataset.

### Dataset Information

- **Dataset:** Emotion
- **Hugging Face dataset:** `dair-ai/emotion`
- **Total records:** 2,000
- **Training records:** 1,600
- **Validation records:** 400
- **Number of classes:** 6

### Label Distribution

| Label | Emotion | Records |
|---|---|---:|
| 0 | Sadness | 544 |
| 1 | Joy | 702 |
| 2 | Love | 173 |
| 3 | Anger | 268 |
| 4 | Fear | 236 |
| 5 | Surprise | 77 |
| | **Total** | **2,000** |

### Technologies Used

- Python
- PyTorch
- Hugging Face Datasets
- Hugging Face Transformers
- DistilBERT
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

### Implementation Steps

1. Load the Emotion dataset using the Hugging Face `datasets` library.
2. Inspect dataset size, columns, and label distribution.
3. Split the dataset into training and validation sets.
4. Load the DistilBERT tokenizer.
5. Define a tokenization function.
6. Tokenize datasets using `map(tokenize, batched=True)`.
7. Load `AutoModelForSequenceClassification` with six labels.
8. Define accuracy and weighted F1 metrics using `compute_metrics`.
9. Configure Hugging Face `TrainingArguments`.
10. Create the Hugging Face `Trainer`.
11. Train and evaluate the model.
12. Save and reload the trained model and tokenizer.
13. Test emotion predictions on sample sentences.

### Model Configuration

| Parameter | Value |
|---|---|
| Pretrained model | `distilbert-base-uncased` |
| Number of labels | 6 |
| Learning rate | 0.00002 |
| Training batch size | 16 |
| Evaluation batch size | 16 |
| Epochs | 2 |
| Maximum sequence length | 128 |
| Evaluation strategy | Every epoch |
| Best model metric | Weighted F1 |

### Model Evaluation Results

| Metric | Result |
|---|---:|
| Training loss | 1.2553 |
| Validation loss | 1.0463 |
| Validation accuracy | 62.75% |
| Weighted F1 score | 0.5496 |
| Training runtime | 1518.03 seconds |

**Execution environment:** CPU (CUDA unavailable).

These results represent the model trained on the selected 2,000-record subset.

### Model Saving

The trained model and tokenizer are saved locally in:

`saved_emotion_model/`

The model weights and training checkpoints are excluded from GitHub to avoid uploading large files. They remain available locally.

### How to Run

**1. Clone the repository**

```bash
git clone https://github.com/kalyanasundar66/Week3_Day4_SecondHalf_Task1_Prepare_Data_Trainer.git
```

**2. Open the project directory**

```bash
cd Week3_Day4_SecondHalf_Task1_Prepare_Data_Trainer
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the environment on Windows**

```powershell
.venv\Scripts\Activate.ps1
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Open Jupyter Notebook**

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` directory and execute the cells sequentially.

### Concepts Covered

- Hugging Face Datasets
- Text preprocessing and tokenization
- Train/validation splitting
- DistilBERT sequence classification
- Hugging Face TrainingArguments
- Hugging Face Trainer API
- Accuracy and F1 evaluation metrics
- Model saving and loading
- Text classification inference

### Author

**Kalyana Sundar**

GitHub: https://github.com/kalyanasundar66

### Repository

https://github.com/kalyanasundar66/Week3_Day4_SecondHalf_Task1_Prepare_Data_Trainer