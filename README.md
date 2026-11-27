# SafeClick AI

Comparing Machine Learning Models for Spam and Phishing-Style Message Detection

**Author:** Anish Atharva Rangu  
**Research completed:** July 30, 2026

## Overview

SafeClick AI is a student research project comparing three supervised machine learning classifiers for spam detection, prioritizing spam recall to reduce missed spam messages.

## Research paper

[Read the original research paper (PDF)](SafeClick%20AI_%20Comparing%20Machine%20Learning%20Models%20for%20Spam%20and%20Phishing-Style%20Message%20Detection%20%285%29.pdf) — completed July 30, 2026.

A [Markdown transcription](research_paper.md) is also available for convenient reading on GitHub. This is a student research project, not a peer-reviewed publication.

## Dataset

The prepared dataset contains 5,341 messages: 4,591 ham and 750 spam, with no missing values or exact duplicate message texts.

Sources:
- [SMS Spam Collection](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- [Spam or Not Spam Dataset](https://www.kaggle.com/datasets/ozlerhakan/spam-or-not-spam-dataset)

The original experiment expects a prepared CSV named `combined_messages.csv` with columns `label` (ham or spam) and `message` (text). The raw CSV is not distributed here pending licensing and privacy review. The exact merging and preprocessing procedure is not included.

## Methodology

- Stratified 80/20 train-test split with random seed 2022 (4,272 training and 1,069 test messages).
- TF-IDF with English stop words; fit on training text only and transform test text.
- Multinomial Naive Bayes, Logistic Regression (max_iter=1000), and LinearSVC.
- Classification reports and confusion matrices for the same test split.

## Results

The original paper's rounded results were reproduced on November 27, 2026 using the supplied prepared CSV, pandas 2.2.3 and scikit-learn 1.8.0. The equivalent model pipeline was run locally without the Colab upload interface.

| Model | Accuracy | Spam precision | Spam recall | Spam F1 |
| --- | ---: | ---: | ---: | ---: |
| Multinomial Naive Bayes | 95.98% | **100%** | 71.33% | 83.27% |
| Logistic Regression | 95.42% | 96.33% | 70.00% | 81.08% |
| Linear SVM | **98.04%** | 97.08% | **88.67%** | **92.68%** |

### Confusion matrices

Rows are actual classes (ham, spam); columns are predicted classes (ham, spam).

| Model | True ham | False spam alerts | Missed spam | Detected spam |
| --- | ---: | ---: | ---: | ---: |
| Naive Bayes | 919 | 0 | 43 | 107 |
| Logistic Regression | 915 | 4 | 45 | 105 |
| Linear SVM | 915 | 4 | 17 | 133 |

SVM achieved the strongest overall performance, while Naive Bayes achieved the highest spam precision.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and create a notebook.
2. Copy the original [Python script](safeclick_ai.py) into a code cell.
3. If needed, install the tested dependencies using `%pip install pandas==2.2.3 scikit-learn==1.8.0`.
4. Run the code and upload your prepared `combined_messages.csv` when prompted.
5. Inspect the classification reports and confusion matrices.

The original script uses the Colab file upload API and is not directly runnable in ordinary local Python without adapting that step.

## Limitations and future work

- Spam labels do not establish phishing ground truth. This is not a validated phishing detector.
- The dataset is imbalanced.
- Although no exact duplicate messages were found, six distinct messages normalized for case and whitespace occur in both train and test sets. This potential leakage should be addressed before stronger performance claims.
- Future work: deduplicate before splitting, test on independent datasets, add explainability and build a demonstration application.

This is an educational research project, not a production security system or peer-reviewed publication.
