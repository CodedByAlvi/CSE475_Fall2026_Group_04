# CSE475_Fall2026_Group_04

# A Comparative Study of Transformer-Based Text Classification

<p align="center">
  <strong>East West University</strong><br>
  Department of Computer Science and Engineering<br>
  <strong>CSE475 – Machine Learning Project</strong><br>
  Fall 2026 | Section: 3 | Group: 04
</p>

---

## 1. Project Overview

This project presents a comparative study of Transformer-based models for six-class emotion classification across three language representations: Bengali, Banglish, and English.

The primary objective is to compare the performance of different Transformer architectures across these language representations, using Multilingual BERT (mBERT) as a common baseline.

The project focuses on classifying text into six emotion categories:

- Anger
- Disgust
- Fear
- Joy
- Sadness
- Surprise

We evaluate six model-language combinations to understand how language-specific Transformer models perform compared with a multilingual baseline.

## 2. Group Members

| No. | Name | Student ID |
|---|---|---|
| 1 | Riyadh Hossain | 2023-3-60-262 |
| 2 | Shahriar Haque | 2023-2-60-138 |
| 3 | MD Asif Khan | 2023-3-60-221 |
| 4 | Syed Alve Hossain | 2023-3-60-184 |

## 3. Dataset Information

**Dataset Name:** Bengali_Banglish_80K_Dataset

**Dataset Source:** Mendeley Data

**Dataset Link:**  
https://data.mendeley.com/datasets/4dnrwbxt8n/2

The dataset contains approximately 80,000 records with three language representations and their corresponding emotion labels.

### Dataset Features

| Column | Description |
|---|---|
| Label | Emotion category |
| Bengali | Text written in native Bengali script |
| Banglish | Bengali text written using Roman characters |
| English | English language text |

### Emotion Categories

The dataset contains six emotion classes:

1. Anger
2. Disgust
3. Fear
4. Joy
5. Sadness
6. Surprise

### Data Preprocessing and Splitting

Each language track is independently cleaned and prepared for model training and evaluation.

The dataset is divided using stratified sampling:

- Training Set: 70%
- Validation Set: 15%
- Testing Set: 15%
- Random State: 42

### Dataset Statistics

| Language | Cleaned Samples | Training | Validation | Testing |
|---|---:|---:|---:|---:|
| Bengali | 79,372 | 55,560 | 11,906 | 11,906 |
| Banglish | 77,975 | 54,582 | 11,696 | 11,697 |
| English | 78,512 | 54,958 | 11,777 | 11,777 |

## 4. Kaggle Notebooks

The project implementation is divided into three language-specific Kaggle notebooks.

| No. | Language | Kaggle Notebook |
|---|---|---|
| 1 | Bengali | [Bangla Classification V4](https://www.kaggle.com/code/harleyz/bangla-clasification-v4) |
| 2 | Banglish | [Banglish V3](https://www.kaggle.com/code/mdasifkhan92/banglish-v3) |
| 3 | English | [English Finale](https://www.kaggle.com/code/shahriar2703/eng-finale) |

Each notebook contains the corresponding language-specific preprocessing, model training, and evaluation workflow.

## 5. Models Evaluated

The project evaluates six model-language combinations.

| Language | Baseline Model | Selected Second Model |
|---|---|---|
| Bengali | mBERT | BanglaBERT |
| Banglish | mBERT | BanglaBERT |
| English | mBERT | RoBERTa |

### Model Description

**1. Multilingual BERT (mBERT)**

- Used as the common baseline model across all three language tracks.
- Supports multilingual text representations.
- Fine-tuned for six-class emotion classification.

**2. BanglaBERT**

- Evaluated for Bengali and Banglish emotion classification.
- Selected as the second model for both language tracks.

**3. RoBERTa**

- Evaluated for English emotion classification.
- Used as an alternative to the mBERT baseline.

For Banglish, XLM-RoBERTa, MuRIL, and BanglaBERT were screened using validation Macro-F1. BanglaBERT was selected because it achieved the highest recorded validation Macro-F1 among these candidates.

## 6. Experimental Results

The following results represent the held-out test performance reported by the project notebooks.

### 6.1 Overall Test Performance

| Language | Model | Accuracy | Macro-F1 |
|---|---|---:|---:|
| Bengali | mBERT | 63.06% | 62.69% |
| Bengali | BanglaBERT | **70.96%** | **70.87%** |
| Banglish | mBERT | 59.03% | 58.60% |
| Banglish | BanglaBERT | **60.96%** | **60.78%** |
| English | mBERT | 60.67% | 60.34% |
| English | RoBERTa | **62.27%** | **62.16%** |

### Key Observation

Bengali BanglaBERT achieved the highest performance among all six model-language combinations, obtaining:

- Test Accuracy: 70.96%
- Macro-F1: 70.87%

It was the only model to exceed 70% in both test accuracy and Macro-F1.

### 6.2 Detailed Evaluation Metrics

| Language | Model | Macro Precision | Macro Recall | Weighted F1 |
|---|---|---:|---:|---:|
| Bengali | mBERT | 62.26% | 63.31% | 62.97% |
| Bengali | BanglaBERT | 71.27% | 70.52% | 71.00% |
| Banglish | mBERT | 60.91% | 57.30% | 59.02% |
| Banglish | BanglaBERT | 61.58% | 60.25% | 60.99% |
| English | mBERT | 59.96% | 60.88% | 60.56% |
| English | RoBERTa | 61.91% | 62.65% | 62.01% |

### 6.3 Per-Class F1 Performance

The following results represent the selected second model for each language track.

| Emotion | Bengali (BanglaBERT) | Banglish (BanglaBERT) | English (RoBERTa) |
|---|---:|---:|---:|
| Anger | 59.77% | 47.58% | 49.31% |
| Disgust | 65.45% | 55.50% | 58.12% |
| Fear | 72.34% | 63.22% | 66.06% |
| Joy | **85.78%** | **77.73%** | **77.77%** |
| Sadness | 66.44% | 57.25% | 56.13% |
| Surprise | 75.44% | 63.40% | 65.60% |

**Observation:** Joy achieved the highest F1-score across all three selected models, whereas Anger was the most challenging emotion category.

## 7. Confusion Matrix Analysis

Confusion matrices were used to analyze classification errors and identify frequently confused emotion categories.

The most notable confusion patterns are:

| Language / Model | Frequent Confusion Patterns |
|---|---|
| Bengali / BanglaBERT | Sadness → Anger: 387; Anger → Disgust: 334; Anger → Sadness: 330 |
| Banglish / BanglaBERT | Anger → Disgust: 480; Sadness → Anger: 422; Anger → Sadness: 410 |
| English / RoBERTa | Sadness → Anger: 473; Anger → Disgust: 462 |

These results indicate that distinguishing between negative emotions remains challenging across all three language representations.

## 8. Training Efficiency

The following table summarizes the recorded training runtimes using the Tesla T4 GPU environment.

| Language | Baseline Runtime (mBERT) | Selected Model Runtime | Runtime Reduction |
|---|---:|---:|---:|
| Bengali | 59.13 min | 33.40 min | 43.5% |
| Banglish | 54.20 min | 45.00 min | 17.0% |
| English | 67.90 min | 58.32 min | 14.1% |

**Note:** These are observed notebook runtimes, not controlled speed benchmarks, because training configurations differ across language tracks.

## 9. Key Findings

The major findings of this comparative study are:

1. **Bengali:** BanglaBERT achieved the strongest performance, improving accuracy by 7.90 percentage points and Macro-F1 by 8.18 percentage points over mBERT.

2. **Banglish:** BanglaBERT improved accuracy by 1.93 percentage points and Macro-F1 by 2.18 percentage points over mBERT.

3. **English:** RoBERTa outperformed mBERT, improving accuracy by 1.60 percentage points and Macro-F1 by 1.82 percentage points.

4. **Emotion Classification:** Joy was consistently the easiest emotion category to classify, while Anger remained the most challenging.

5. **Language Representation:** Model performance varied across Bengali, Banglish, and English, highlighting the importance of language-specific preprocessing and model selection.

## 10. Limitations and Future Improvements

### Limitations

- Emotion labels can be ambiguous, particularly among negative emotions such as anger, disgust, and sadness.
- Banglish contains inconsistent Romanized spellings and transliteration patterns, which can affect tokenization.
- Class imbalance may make less frequent emotion categories harder to recognize.
- Long text sequences may be truncated by maximum sequence-length settings.
- Training configurations differ across language tracks, limiting direct comparisons.
- The experiments use one random seed and do not include an external test dataset.
- A shared source-record split across all three language tracks has not been established in the current notebooks.

### Future Improvements

- Review ambiguous emotion labels and establish consistent annotation guidelines.
- Investigate Banglish normalization and transliteration-aware preprocessing.
- Evaluate longer sequence lengths using validation data.
- Preserve source-record IDs and establish a shared group-disjoint data split.
- Perform experiments using multiple random seeds.
- Evaluate models on an independent external test dataset.
- Conduct further error analysis and ablation studies.

## 11. Conclusion

This project presents a comparative evaluation of Transformer-based emotion classification across Bengali, Banglish, and English.

Among the six evaluated model-language combinations, Bengali BanglaBERT achieved the strongest performance, with 70.96% test accuracy and 70.87% Macro-F1.

Banglish BanglaBERT and English RoBERTa also outperformed their respective mBERT baselines.

Overall, the findings highlight the importance of language-specific preprocessing, suitable pretrained Transformer architectures, and class-wise evaluation for multilingual emotion classification.

## 12. Technologies and Tools

The following technologies and libraries were used throughout the project:

- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Kaggle

---

<p align="center">
  <strong>CSE475 – Machine Learning Project</strong><br>
  A Comparative Study of Transformer-Based Text Classification<br>
  East West University | Section 3 | Group 04<br>
  Fall 2026
</p>
