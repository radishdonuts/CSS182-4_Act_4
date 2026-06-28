# NLP Model Comparison: BERT, GPT, and Text-GAN

## Project Overview

This project compares three distinct Natural Language Processing (NLP) model variants using one consistent text dataset split. The models implemented are:

1. **BERT Variant** for sentiment classification
2. **GPT Variant** for causal language modeling and text generation
3. **Text-GAN Variant** for adversarial synthetic text generation

The goal of the project is to evaluate and compare the operational mechanics, performance limits, and behavioral differences of a language representation model, an autoregressive language generation model, and an adversarial text generation model.

## Dataset

The dataset used in this project is the **PRDECT-ID Dataset**, an Indonesian product review dataset from Kaggle.

The dataset contains product reviews collected from Tokopedia, one of the major e-commerce platforms in Indonesia. The reviews include sentiment and emotion annotations.

For this project, the following columns were used:

| Item | Description |
|---|---|
| Main Text Column | `Customer Review` |
| Main Label Column | `Sentiment` |
| Labels Used | `Positive`, `Negative` |
| Language | Mostly Indonesian |
| Cleaned Dataset Size | 5,305 samples |
| Training Set | 3,713 samples |
| Validation Set | 796 samples |
| Test Set | 796 samples |

Although the dataset also contains emotion labels such as love, happiness, anger, fear, and sadness, this implementation focused on binary sentiment classification using the `Sentiment` column.

## Model Variants

### 1. BERT Variant

The BERT model was implemented using `bert-base-uncased` with a sequence classification head. It was used for sentiment classification, where the model classified customer reviews as either positive or negative.

**Evaluation metrics:**

- Accuracy
- Precision
- Recall
- F1-score

### 2. GPT Variant

The GPT model was implemented using `distilgpt2`. It was fine-tuned on the customer review text and used for causal language modeling and review-style text generation.

**Evaluation metrics:**

- Perplexity
- BLEU
- ROUGE

### 3. Text-GAN Variant

The Text-GAN model used a lightweight generator and a 1D-CNN discriminator. The generator attempted to produce synthetic review-like text, while the discriminator attempted to distinguish real reviews from generated samples.

**Evaluation metrics:**

- Discriminator accuracy
- BLEU
- ROUGE

## Results Summary

| Model Variant | Main Task | Key Result | Main Observation |
|---|---|---|---|
| BERT | Sentiment Classification | F1-score: 0.9296 | Strong classification performance |
| GPT | Text Generation | Perplexity: 2.5288 | Suitable for text continuation, but BLEU/ROUGE were low |
| Text-GAN | Adversarial Text Generation | Discriminator Accuracy: 0.9818 | Discriminator was strong, but generator struggled |

## Repository Structure

```text
nlp-bert-gpt-textgan-comparison/
│
├── README.md
├── requirements.txt
│
├── ipynb/
│   ├── CSS182_3_Act_4_UPLOAD.ipynb
│   └── CSS182_3_Act_4_FINAL.ipynb
│
├── data/
│   ├── PRDECT-ID Dataset.csv
│   └── dataset_link.txt
│
├── outputs/
│   ├── cleaned_dataset_used.csv
│   ├── train_split.csv
│   ├── validation_split.csv
│   ├── test_split.csv
│   ├── bert_training_history.csv
│   ├── gpt_training_history.csv
│   ├── text_gan_training_history.csv
│   ├── bert_test_inferences.csv
│   ├── gpt_test_inferences.csv
│   ├── gan_test_inferences.csv
│   └── performance_comparison_matrix.csv
│
└── docs/
    ├── CSS182-4_Act_4.pdf
    └── CSS182_3_Act_4_FINAL.ipynb - Colab.pdf
```

The `CSS182_3_Act_4_UPLOAD.ipynb` notebook is included so the notebook preview renders cleanly on GitHub. The `CSS182_3_Act_4_FINAL.ipynb` notebook contains executed cell outputs, so GitHub may not preview it as reliably.

## Output Files

The `outputs/` folder contains the supporting files generated during the experiment.

| File | Description |
|---|---|
| `cleaned_dataset_used.csv` | Cleaned dataset used for training and evaluation |
| `train_split.csv` | Training split |
| `validation_split.csv` | Validation split |
| `test_split.csv` | Test split |
| `bert_training_history.csv` | BERT training and evaluation logs |
| `gpt_training_history.csv` | GPT training and evaluation logs |
| `text_gan_training_history.csv` | Text-GAN training history |
| `bert_test_inferences.csv` | Sample BERT test predictions |
| `gpt_test_inferences.csv` | GPT generated text outputs |
| `gan_test_inferences.csv` | Text-GAN generated text outputs |
| `performance_comparison_matrix.csv` | Final model comparison matrix |

## Key Discussion Points

The results show that BERT performed best for classification because it uses bidirectional contextual representation. GPT was more appropriate for generation because it predicts text from left to right. Text-GAN demonstrated adversarial learning, but it struggled to generate coherent text because text is made of discrete tokens.

A limitation of this implementation is that the dataset is mostly Indonesian, while `bert-base-uncased` and `distilgpt2` are mainly English-based models. Future work may improve performance by using multilingual BERT, IndoBERT, or Indonesian GPT-style models.

## How to Run

1. Open `ipynb/CSS182_3_Act_4_UPLOAD.ipynb` in Google Colab or Jupyter for the preview-friendly version.
2. Use GPU runtime if available.
3. Upload the PRDECT-ID dataset CSV or ZIP when prompted.
4. Run all cells from top to bottom.
5. If you want the executed version with saved outputs, open `ipynb/CSS182_3_Act_4_FINAL.ipynb`.
6. Check the generated files in the `outputs/` folder.

## Technologies Used

- Python
- Google Colab
- PyTorch
- TensorFlow/Keras
- Hugging Face Transformers
- Hugging Face Datasets
- scikit-learn
- NLTK
- Evaluate
- Pandas
- NumPy
