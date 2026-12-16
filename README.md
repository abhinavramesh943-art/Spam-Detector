# Spam-Detector

Dataset used:-

https://drive.google.com/file/d/1ZLwcLQw9xvfX_qbapnl3SeNT_ChM3GsI/view?usp=drivesdk


Dataset Source:-

The dataset used in this project is "sms_messages.csv", provided with the project task.

1) Total messages: 5,520
2) Ham (Not Spam): 4,730
3) Spam: 790
4) Columns: "label" and "message"

The dataset contains SMS messages labelled as either Spam or Ham. It was used to train and evaluate the machine learning classification models.

Metrics Table:-

Model Evaluation and Metrics

Two machine learning algorithms were trained and evaluated using an 80:20 train-test split.

Model| Accuracy| Spam Precision| Spam Recall| Spam F1-score


Multinomial Naive Bayes| 98.73%| 99.32%| 91.77%| 95.39%


Logistic Regression| 98.73%| 99.32%| 91.77%| 95.39%


The dataset is imbalanced because it contains more Ham messages than Spam messages.

A model that predicts every message as Ham would achieve approximately 85.7% accuracy but would fail to identify any Spam messages.

Therefore, Precision, Recall and F1-score are important for evaluating Spam detection performance.

Both models achieved identical results on this particular test split.

Error Examples:-

The following five messages were incorrectly classified by the Logistic Regression model.

Message| Actual Label| Predicted Label

URGENT: submit the English assignment by 7:30 pm today or marks will be cut| Spam| Ham

Reached safely. Will call later| Spam| Ham

What time does home close?| Spam| Ham

Wifi password is on the fridge| Spam| Ham

You have 4196 reward points expiring today! Redeem now| Ham| Spam


1) The assignment reminder resembles a normal school announcement, so the model predicts Ham.
2) The second message is short and resembles an ordinary conversation.
3) The third message contains insufficient distinctive words to identify Spam.
4) The fourth message resembles a normal personal message.
5) The fifth message contains words such as "reward", "expiring" and "redeem", which are commonly associated with Spam.


These errors demonstrate that machine learning models learn patterns from training data but may struggle with ambiguous messages, short sentences and contextual meaning.

Colab Notebook:-

https://share.google/x5NapphpmMTwLAR8b

Requirements:-

  1)Pandas

  2)Numpy

  3)Matplotlib 

  4)re

  5)Scikit-learn 

  6)TF-IDF Vectorization

  7)Multinomial Naive Bayes

  8)Logistic Regression




Conclusion:-

The Spam Message Detector project successfully demonstrates the application of Natural Language Processing (NLP) and Machine Learning techniques to classify SMS messages as Spam or Ham (Not Spam).

In this project, text cleaning and TF-IDF vectorization were used to convert messages into numerical features. Two machine learning algorithms, Multinomial Naive Bayes and Logistic Regression, were trained and evaluated using an 80-20 train-test split.

Overall, this project provided practical experience in text preprocessing, feature extraction, machine learning model training, performance evaluation, and real-world text classification challenges.

Future improvements could include testing additional classification algorithms, improving text preprocessing, and evaluating the models on new SMS datasets.
