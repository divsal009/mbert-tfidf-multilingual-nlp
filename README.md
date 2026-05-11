# Statistical Behaviour and Compute Cost of mBERT and Sparse Models in Multilingual NLP

## **Overview**

This repository contains the code, dataset links, experimental workflow, evaluation scripts, statistical testing outputs, and computational profiling used for the study **“Statistical Behaviour and Compute Cost of mBERT and Sparse Models in Multilingual NLP.”**

The study compares **TF-IDF with Logistic Regression** and **multilingual BERT (mBERT)** for multilingual text classification. The main aim is to examine whether mBERT provides a statistically reliable improvement over a strong sparse lexical baseline when both models are evaluated under controlled experimental conditions.

The work focuses on **predictive performance**, **paired statistical comparison**, **uncertainty estimation**, **cross-lingual generalisation**, and **computational efficiency**.

---

## **Datasets Used**

The experiments use three publicly available Kaggle datasets. The original datasets are not redistributed in this repository. Users should download them directly from the original sources and comply with the respective dataset licensing terms.

### **1. Hinglish Top Dataset**

This dataset is used for **code-mixed Hinglish domain classification**.

**Dataset link:**  
https://www.kaggle.com/datasets/nexuswho/hinglish-top-dataset

### **2. Restaurant Reviews Dataset**

This dataset is used for **English binary sentiment classification** and strict paired comparison between TF-IDF and mBERT.

**Dataset link:**  
https://www.kaggle.com/datasets/d4rklucif3r/restaurant-reviews

### **3. Hindi Movie Reviews Dataset**

This dataset is used for **Hindi multi-class sentiment classification** and **English-to-Hindi transfer analysis**.

**Dataset link:**  
https://www.kaggle.com/datasets/disisbig/hindi-movie-reviews-dataset

---

## **Models Evaluated**

### **TF-IDF with Logistic Regression**

The sparse lexical baseline uses **TF-IDF vectorisation** with **Logistic Regression**. It uses unigram and bigram features, a maximum vocabulary size of 20,000, minimum document frequency of 2, L2 regularisation, the `lbfgs` solver, and a maximum of 1,000 optimisation iterations.

This model provides a strong, efficient, and interpretable baseline for short-text and sentiment classification tasks.

### **Multilingual BERT**

The contextual transformer model uses **`bert-base-multilingual-cased`** with a task-specific classification head. The model is fine-tuned on the English and Hindi sentiment datasets using fixed training settings.

Identical held-out splits are used where paired comparison is required, especially for the English restaurant sentiment classification task.

---

## **Experimental Tasks**

### **1. Hinglish Domain Classification**

The Hinglish dataset contains short Romanised code-mixed queries. This task evaluates whether sparse lexical features can capture domain-level intent patterns in mixed English-Hindi text.

### **2. English Restaurant Sentiment Classification**

This task compares TF-IDF with Logistic Regression and mBERT on the same held-out English test split. It provides the main strict paired comparison between the lexical and contextual models.

### **3. Hindi Movie Sentiment Classification**

This task evaluates both models on Hindi movie reviews under a three-class sentiment classification setting. It examines model behaviour under smaller supervision scale and greater linguistic variation.

### **4. English-to-Hindi Cross-Lingual Transfer**

A TF-IDF model trained on English restaurant reviews is tested directly on binarised Hindi movie reviews without retraining. This experiment is used as a diagnostic stress test for vocabulary shift, script variation, and cross-lingual distribution shift.

---

## **Evaluation Methods**

The study reports the following evaluation measures:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- ROC-AUC
- Precision-Recall Average Precision
- Confusion matrices
- Bootstrap confidence intervals
- Exact paired McNemar testing
- Training time
- Inference latency per sample
- Trainable parameter count

---

## **Main Results**

For **Hinglish domain classification**, TF-IDF with Logistic Regression achieved **Accuracy = 0.9249** and **Macro-F1 = 0.9111**.

For **English restaurant sentiment classification**, TF-IDF achieved **Accuracy = 0.8350** and **Macro-F1 = 0.8349**, while mBERT achieved **Accuracy = 0.8450** and **Macro-F1 = 0.8448**.

Although mBERT produced a small numerical improvement, the difference was **not statistically significant** under paired McNemar testing. The McNemar p-value was **0.864166**, and the bootstrap confidence intervals overlapped substantially.

For **Hindi movie sentiment classification**, TF-IDF achieved **Accuracy = 0.4861** and **Macro-F1 = 0.4516**, while mBERT achieved **Accuracy = 0.3889** and **Macro-F1 = 0.3853**.

In the **English-to-Hindi transfer setting**, TF-IDF achieved **Accuracy = 0.4737** and **Macro-F1 = 0.3339**, showing substantial degradation under cross-lingual shift.

---

## **Computational Efficiency**

The computational analysis showed that TF-IDF models were substantially faster and lighter than mBERT.

TF-IDF training took between **0.01 and 1.19 seconds**, with inference latency between **0.001 and 0.016 ms per sample**.

mBERT required approximately **178 million trainable parameters**, with training time between **17.30 and 22.36 seconds** and inference latency between **0.619 and 3.106 ms per sample**.

These results show that computational cost should be considered alongside predictive performance, especially when the observed performance gain is small or statistically non-significant.

---

## **Key Finding**

The main finding of this study is that increased representational capacity alone does not guarantee statistically reliable gains in multilingual text classification.

Strong lexical baselines such as **TF-IDF with Logistic Regression** remain important, particularly for small datasets, short text classification, and efficiency-sensitive settings.

The results also show that multilingual and cross-lingual performance depends strongly on dataset size, class structure, language shift, script variation, and evaluation design.

---

## **How to Use This Repository**

Clone the repository using:

```bash
git clone https://github.com/divsal009/mbert-tfidf-multilingual-nlp.git
