# SafeClick AI: Comparing Machine Learning Models for Spam and Phishing-Style Message Detection

**By:** Anish Atharva Rangu  
**Completed on:** July 30, 2026

*Markdown transcription of the author's five-page research paper; layout adapted for GitHub.*

## Abstract

Spam/Phishing messages are risky because they can be used to steal your account information, such as passwords. My goal is to compare 3 different Machine Learning models to see which one of them is the best for detecting spam/phishing messages. My dataset combines 2 datasets from Kaggle and includes 5,341 messages: 4,591 ham and 750 spam. My method used TF-IDF to convert the text into numerical features so the model could understand the messages, and then I trained and tested all 3 models on the same dataset. I compared them using the results, such as accuracy, precision, recall, and F1 scores. SVM demonstrated the strongest overall performance, achieving the highest accuracy, spam recall, and spam F1 score, while Naive Bayes achieved the highest spam precision. I put more weight on spam recall because that means there were fewer missed spam messages.

## Introduction

Spam/Phishing messages are messages in which the sender impersonates another person/third-party (e.g., Amazon or Google) and lures you into clicking a link and entering your details and/or password. This is dangerous because it can be used to steal your account username and password, allowing the attacker to log in as you and do whatever they want. It is important to detect them to avoid problems such as getting your money stolen because you fell for a phishing scam and gave them your account details.

## Research Question

Which of the 3 models – Naive Bayes, Logistic Regression, SVM – best detects spam/phishing messages while also reducing the amount of missed spam messages?

## Dataset

I used 2 datasets from Kaggle, which, combined, produced a total of 5341 messages, with 4591 ham and 750 spam.

## Methodology

I loaded both CSV files and combined them. After that, I split the test and train data, then I started to test it across different machine learning models, but before that, I used TF-IDF to convert the text to numbers for the models, the first of which was Naive Bayes, then Logistic Regression, and then finally SVM. I took the recall values, F1 scores, precision, and accuracy of each model and compared them, giving the recall of spam messages more weight, as it is better for normal messages to be flagged as spam than for spam messages to get through as ham.

## Models Tested

Naive Bayes was a good baseline to compare the other models to. It was slightly better than Logistic Regression in all of the sections, including accuracy, F1 score, and recall for both ham and spam. SVM demonstrated the strongest overall performance, achieving the highest accuracy, spam recall, and spam F1 score, while Naive Bayes achieved the highest spam precision.

## Evaluation Metrics

Accuracy is the ratio of correct predictions to all predictions. Precision is, out of all the messages predicted as spam, how many of them are actually spam, and the same thing for ham. Recall, on the other hand, is how many of the messages that were spam are actually predicted as spam, and the same thing for ham. The F1 score is the “mean” of both the recall and precision and can be found by the equation: 2*((precision*recall)/(precision+recall)). Spam recall matters most in cybersecurity because it is better for a normal message to get marked as spam than a spam message to get marked as normal.

## Results

| Model | Accuracy | Spam Precision | Spam Recall | Spam F1 Score | Decision |
| --- | ---: | ---: | ---: | ---: | --- |
| Naive Bayes | 0.96 | 1.00 | 0.71 | 0.83 | Good baseline |
| Logistic Regression | 0.95 | 0.96 | 0.70 | 0.81 | Weaker |
| SVM | 0.98 | 0.97 | 0.89 | 0.93 | Best |

## Discussion

SVM performed the best as it had the highest recall and F1 score, but Naive Bayes had the highest spam precision. Spam precision shows, out of all the messages flagged by the model as spam, how many were actually spam, while recall shows how many spam messages were actually flagged by the model as spam. The F1 score is an “average” or combination of both the precision and recall scores.

## Limitations

Spam isn’t the same as phishing; the dataset has a major imbalance; real-world messages sent out can be harder to identify as they could change and adapt, etc.

## Conclusion

The best model was SVM as it had the highest F1 scores, accuracy, etc. The score that mattered most was the spam recall to see how many spam messages actually got caught. I learned TF-IDF and the basics of machine learning, such as True Positives, True Negatives, F1 scores, recall, etc.

## Future Work

I would train it with a more balanced dataset where there are the same number of spam and ham messages, test it against real spam messages, add an explanation feature, and build a demo app.

## References

| Source | Link |
| --- | --- |
| Google Colab | https://colab.research.google.com/ |
| pandas documentation | https://pandas.pydata.org/docs/ |
| scikit-learn documentation | https://scikit-learn.org/stable/ |
| scikit-learn classification report | https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html |
| Codebasics Precision/Recall/F1 video | https://www.youtube.com/watch?v=2osIZ-dSPGE |
| TF-IDF beginner video | https://www.youtube.com/watch?v=ATK6fm3cYfI |
| TF-IDF with Python/scikit-learn video | https://www.youtube.com/watch?v=i74DVqMsRWY |
| Pandas playlist | https://www.youtube.com/playlist?list=PLUaB-1hjhk8GZOuylZqLz-Qt9RIdZZMBE |
| Kaggle #1 | https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset?resource=download |
| Kaggle #2 | https://www.kaggle.com/datasets/ozlerhakan/spam-or-not-spam-dataset |
