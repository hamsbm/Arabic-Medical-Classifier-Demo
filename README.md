# MedGuide AI | Arabic Medical Specialty Classifier

## Project Overview

MedGuide AI is a medical specialty classifier that uses Arabic Natural Language Processing (NLP), Machine Learning, and Deep Learning to analyze medical inquiries and suggest the most relevant medical category.

The project compares several text classification approaches to simplify medical navigation and help users identify a relevant specialty before seeking professional care.

## Live Demo

[**Launch MedGuide AI**](https://medguide-medicalspecialtyclassifier.streamlit.app/)

## Project Objectives

- Leverage Artificial Intelligence (AI) to support intelligent medical specialty classification.
- Apply Natural Language Processing (NLP) to analyze Arabic medical text.
- Automatically classify medical inquiries into eight medical categories.
- Develop and compare Machine Learning and Deep Learning models.
- Evaluate model performance using multiple classification metrics.
- Provide an accessible bilingual, AI-powered medical classification platform.
- Support preliminary medical guidance and help users identify relevant medical specialties.
  
## Dataset

The project uses the Arabic Medical Q&A Dataset from Kaggle, which contains Arabic medical questions, doctors' answers, and category labels.

**Source:** [Arabic Medical Q&A Dataset - Kaggle](https://www.kaggle.com/datasets/yassinabdulmahdi/arabic-medical-q-and-a-dataset)

After preprocessing, the dataset contains **52,507 records** across eight categories.

### Medical Categories

| Medical Category | Records |
|---|---:|
| Benign and Malignant Tumors | 10,278 |
| General Surgery | 10,208 |
| Endocrinology | 9,261 |
| Diabetes | 6,854 |
| Respiratory Diseases | 5,916 |
| Hypertension | 4,128 |
| Orthopedic Surgery | 3,683 |
| Hematology | 2,179 |
| **Total** | **52,507** |

### Data Split

| Set | Records | Purpose |
|---|---:|---|
| Training | 31,583 | Model fitting |
| Validation | 10,516 | Model comparison and tuning |
| Test | 10,408 | Final evaluation |

The original dataset splits are used. Validation and test records whose answer also appears in the training set are excluded to avoid inflated results.

## Project Workflow

### 1. Data Preprocessing

- Unified label spellings into eight categories.
- Removed Arabic diacritics and elongation.
- Normalized letter variants (Alef forms, Alef Maqsura, Hamza carriers, Taa Marbuta).
- Removed punctuation and reduced repeated characters.
- Kept English terms and numbers, such as drug names and lab values.
- Removed duplicate questions and questions with conflicting labels.

### 2. Exploratory Data Analysis

- Category distribution.
- Missing value and duplicate analysis.
- Question and answer length analysis.
- Word frequency analysis (with stopword filtering) and word clouds.
- Words shared across categories.
- TF-IDF term analysis.

### 3. Feature Engineering

- **Baseline models:** word unigrams and bigrams with TF-IDF.
- **Improved SVM:** word (1-2) and character (3-4) n-gram TF-IDF combined. Character n-grams help with Arabic prefixes, suffixes, and spelling variation.
- **BiLSTM:** learned word embeddings.

### 4. Model Development

**Machine Learning:** Naive Bayes, Logistic Regression, Linear SVM, Random Forest, Improved SVM

**Deep Learning:** Bidirectional LSTM (128-dimension embedding, 64 LSTM units, global max pooling, dropout, early stopping)

Class weighting was used to handle class imbalance in all models except Naive Bayes.

### 5. Model Evaluation

Accuracy, Precision, Recall, Macro F1-score, and Weighted F1-score.

## Model Performance

### Validation Results (Question + Answer)

| Model | Accuracy | Precision | Recall | Macro F1 | Weighted F1 |
|---|---:|---:|---:|---:|---:|
| Random Forest | 75.21% | 74.67% | 75.33% | 74.98% | 75.21% |
| Improved SVM | 75.05% | 74.43% | 75.18% | 74.78% |
