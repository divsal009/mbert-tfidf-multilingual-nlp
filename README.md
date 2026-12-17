# Statistical Behaviour and Compute Cost of mBERT and Sparse Models in Multilingual NLP

## Overview

This repository contains the code, dataset links, experimental workflow, evaluation procedures, statistical testing, and computational profiling used for the study **“Statistical Behaviour and Compute Cost of mBERT and Sparse Models in Multilingual NLP.”**

The study compares **TF-IDF with Logistic Regression** and **multilingual BERT (mBERT)** for multilingual text classification. The objective is to examine whether the increased representational capacity of mBERT provides a statistically reliable improvement over a strong sparse lexical baseline when models are evaluated under controlled experimental conditions.

The analysis focuses on:

- predictive performance
- paired model comparison
- uncertainty estimation
- multilingual classification
- cross-lingual generalisation
- computational efficiency

---

## Repository Contents

The principal analysis is provided in:

- `Hindienglish.ipynb` — complete experimental notebook containing dataset acquisition, preprocessing, model training, evaluation, statistical analysis, visualisation, cross-lingual transfer analysis, and computational profiling.

The notebook reproduces the experimental workflow reported in the manuscript.

---

## Datasets Used

The experiments use three publicly available Kaggle datasets. The original datasets are not redistributed in this repository. Users should download them directly from their respective public sources and comply with the applicable licensing terms.

### 1. Hinglish Top Dataset

Used for **code-mixed Hinglish domain classification**.

Dataset link:  
https://www.kaggle.com/datasets/nexuswho/hinglish-top-dataset

The notebook uses the human-annotated training data containing the fields:

- `en_query`
- `cs_query`
- `en_parse`
- `cs_parse`
- `domain`

The code-mixed query field `cs_query` is used for the classification experiment.

---

### 2. Restaurant Reviews Dataset

Used for **English binary sentiment classification** and the strict paired TF-IDF versus mBERT comparison.

Dataset link:  
https://www.kaggle.com/datasets/d4rklucif3r/restaurant-reviews

The dataset contains:

- `Review`
- `Liked`

The experiment contains 1,000 restaurant reviews.

---

### 3. Hindi Movie Reviews Dataset

Used for **Hindi three-class sentiment classification** and **English-to-Hindi cross-lingual transfer analysis**.

Dataset link:  
https://www.kaggle.com/datasets/disisbig/hindi-movie-reviews-dataset

The analysed training data contain:

- `text`
- `experience`

The experiment contains 718 Hindi movie reviews.

---

## Models Evaluated

### TF-IDF with Logistic Regression

The sparse lexical baseline uses **TF-IDF vectorisation** followed by **Logistic Regression**.

The principal settings are:

- unigram and bigram features: `ngram_range=(1,2)`
- maximum vocabulary size: `40,000`
- lowercase normalisation enabled
- Logistic Regression maximum iterations: `3,000`
- stratified train-test splitting
- random seed: `42`

The TF-IDF model provides a computationally efficient lexical baseline for multilingual and sentiment classification.

---

### Multilingual BERT

The contextual model uses:

`bert-base-multilingual-cased`

with a sequence-classification head.

The principal fine-tuning settings are:

- maximum sequence length: `128`
- training batch size: `16`
- evaluation batch size: `32`
- learning rate: `2e-5`
- training epochs: `3`
- weight decay: `0.01`
- random seed: `42`
- FP16 training when CUDA is available

The English restaurant experiment uses the same held-out test observations for TF-IDF and mBERT to support paired comparison.

---

## Experimental Design

An **80/20 stratified train-test split** is used for the within-language classification experiments with a fixed random seed of `42`.

For the English restaurant sentiment experiment, the split is generated once and shared between TF-IDF with Logistic Regression and mBERT. This produces a strict paired evaluation on identical held-out observations.

The Hindi classification experiment also uses an 80/20 stratified split with the same random seed.

---

## Experimental Tasks

### 1. Hinglish Domain Classification

The Hinglish dataset contains short Romanised code-mixed queries.

TF-IDF with Logistic Regression is evaluated to determine how effectively sparse lexical representations capture domain-level patterns in code-mixed text.

---

### 2. English Restaurant Sentiment Classification

TF-IDF with Logistic Regression and mBERT are evaluated on the same held-out test observations.

This experiment provides the principal direct paired comparison between sparse lexical and contextual transformer representations.

---

### 3. Hindi Movie Sentiment Classification

TF-IDF with Logistic Regression and mBERT are evaluated on Hindi movie reviews under a three-class sentiment setting.

This experiment examines model behaviour under a smaller multilingual dataset and a multi-class prediction setting.

---

### 4. English-to-Hindi Cross-Lingual Transfer

The Hindi labels are restricted to negative and positive classes for the binary transfer experiment, with the neutral class excluded.

A TF-IDF with Logistic Regression classifier is trained on the complete English Restaurant Reviews dataset and evaluated directly on the binarised Hindi Movie Reviews dataset without retraining on Hindi.

This experiment provides a diagnostic evaluation of performance under language, vocabulary, script, and distribution shift.

---

## Evaluation Metrics

The experimental workflow reports:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- ROC-AUC for binary sentiment classification
- Precision-Recall Average Precision
- confusion matrices
- bootstrap confidence intervals
- exact paired McNemar testing
- training time
- inference latency per sample
- trainable parameter count

---

## Bootstrap Analysis

Bootstrap confidence intervals are calculated using **2,000 resampling iterations** with random seed `42`.

During each bootstrap iteration, held-out test observations are sampled with replacement and the relevant performance metric is recalculated.

Percentile-based confidence intervals are obtained from the empirical bootstrap distribution.

For the strict English restaurant comparison, both models are evaluated on the same held-out observations.

---

## Paired Statistical Comparison

The English restaurant sentiment experiment uses an **exact paired McNemar test** because TF-IDF with Logistic Regression and mBERT are evaluated on the same test observations.

The original experiment produced:

- McNemar p-value: **0.864166**
- discordant-pair table: `[[0, 16], [18, 0]]`

The test therefore provides a paired comparison of the models' classification errors on the common held-out test set.

---

## Main Results

### Hinglish Domain Classification

TF-IDF with Logistic Regression achieved:

- Accuracy: **0.924875**
- Macro Precision: **0.945058**
- Macro Recall: **0.894965**
- Macro F1-score: **0.911099**

---

### English Restaurant Sentiment Classification

TF-IDF with Logistic Regression achieved:

- Accuracy: **0.835000**
- Macro Precision: **0.835840**
- Macro Recall: **0.835000**
- Macro F1-score: **0.834897**
- ROC-AUC: **0.9037**
- Precision-Recall AP: **0.9247**

mBERT achieved:

- Accuracy: **0.845000**
- Macro Precision: **0.846699**
- Macro Recall: **0.845000**
- Macro F1-score: **0.844810**
- ROC-AUC: **0.9248**
- Precision-Recall AP: **0.9185**

The exact paired McNemar test yielded:

- **p = 0.864166**

The model-specific bootstrap results were:

- TF-IDF with Logistic Regression: Macro-F1 mean **0.8343**, 95% CI **[0.7800, 0.8849]**
- mBERT: Macro-F1 mean **0.8448**, 95% CI **[0.7900, 0.8949]**

---

### Hindi Movie Sentiment Classification

TF-IDF with Logistic Regression achieved:

- Accuracy: **0.486111**
- Macro Precision: **0.468452**
- Macro Recall: **0.462916**
- Macro F1-score: **0.451606**

mBERT achieved:

- Accuracy: **0.388889**
- Macro Precision: **0.383904**
- Macro Recall: **0.396671**
- Macro F1-score: **0.385311**

---

### English-to-Hindi Transfer

TF-IDF with Logistic Regression achieved:

- Accuracy: **0.473684**
- Macro Precision: **0.635236**
- Macro Recall: **0.505243**
- Macro F1-score: **0.333907**

The transfer experiment provides complementary evidence on lexical-model behaviour under cross-lingual distribution shift.

---

## Computational Efficiency

The experiments also quantify computational requirements.

### TF-IDF with Logistic Regression

Hinglish:

- training time: **1.19 seconds**
- inference latency: **0.001 ms per sample**

English Restaurant:

- training time: **0.01 seconds**
- inference latency: **0.002 ms per sample**

Hindi Movie Reviews:

- training time: **1.09 seconds**
- inference latency: **0.016 ms per sample**

---

### mBERT

English Restaurant:

- trainable parameters: **177,854,978**
- training time: **22.36 seconds**
- inference latency: **0.619 ms per sample**

Hindi Movie Reviews:

- trainable parameters: **177,855,747**
- training time: **17.30 seconds**
- inference latency: **3.106 ms per sample**

The computational analysis enables predictive performance to be considered together with model size, training cost, and inference requirements.

---

## Reproducibility

The analysis uses a fixed random seed:

```python
SEED = 42
```

The original datasets can be reconstructed directly from the public Kaggle sources listed above.

The notebook contains the complete workflow for:

- downloading the datasets
- loading the analysed files
- preprocessing
- generating stratified splits
- TF-IDF feature extraction
- Logistic Regression training
- mBERT tokenisation
- mBERT fine-tuning
- model evaluation
- ROC and precision-recall analysis
- bootstrap uncertainty estimation
- exact McNemar testing
- cross-lingual transfer analysis
- error analysis
- computational profiling
- figure generation

---

## Running the Analysis

Clone the repository:

```bash
git clone https://github.com/divsal009/mbert-tfidf-multilingual-nlp.git
```

Move into the repository:

```bash
cd mbert-tfidf-multilingual-nlp
```

Open:

```text
Hindienglish.ipynb
```

The notebook is designed for execution in **Google Colab** and automatically downloads the required public datasets using the Kaggle command-line interface.

A CUDA-enabled GPU is recommended for mBERT fine-tuning.

---

## Main Python Dependencies

The analysis uses:

- Python
- pandas
- NumPy
- scikit-learn
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Accelerate
- Statsmodels
- Matplotlib
- Kaggle
- Tabulate

The original workflow uses Kaggle version:

```text
kaggle==1.6.17
```

---

## Data Availability

The original datasets used in this study are publicly available from their respective Kaggle repositories:

Hinglish Top Dataset:  
https://www.kaggle.com/datasets/nexuswho/hinglish-top-dataset

Restaurant Reviews Dataset:  
https://www.kaggle.com/datasets/d4rklucif3r/restaurant-reviews

Hindi Movie Reviews Dataset:  
https://www.kaggle.com/datasets/disisbig/hindi-movie-reviews-dataset

The datasets are not redistributed in this repository. The executable notebook provides the preprocessing, split-generation, training, evaluation, and statistical-analysis procedures required to reconstruct the analysed datasets and reproduce the experimental workflow from the public source data.

---

## Citation

If you use this repository, please cite the associated PLOS ONE article:

**Statistical Behaviour and Compute Cost of mBERT and Sparse Models in Multilingual NLP**

---

## Repository

https://github.com/divsal009/mbert-tfidf-multilingual-nlp
