# Product Review Sentiment Analysis using Transformers & Machine Learning

> A sentiment analysis project that classifies customer product reviews into **Positive**, **Neutral**, and **Negative** sentiments using **Sentence Transformers** and Machine Learning classifiers.

Customer reviews contain valuable insights about customer satisfaction and product quality. Manually analyzing thousands of reviews is time-consuming and inefficient.

Uses **Transformer-based sentence embeddings** along with **Machine Learning models** to automatically classify product reviews into three sentiment categories:

* Positive
* Neutral
* Negative

The project compares the performance of **Random Forest** and **Gradient Boosting** classifiers to identify the best-performing model.

---

## Objectives

* Analyze customer product reviews.
* Generate sentence embeddings using a pre-trained Transformer model.
* Classify reviews into Positive, Neutral, and Negative sentiments.
* Compare multiple Machine Learning classifiers.
* Evaluate models using Accuracy and F1-Score.
* Identify the best-performing sentiment classification model.

---

## Dataset

The dataset consists of customer product reviews with corresponding sentiment labels.

## Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* Sentence Transformers
* Matplotlib
* Seaborn
  

---

## Exploratory Data Analysis

* Dataset overview
* Missing value analysis
* Sentiment distribution
* Class imbalance analysis
* Review statistics

---

## Machine Learning Models

### Random Forest Classifier

* Uses multiple decision trees.
* Final prediction is based on majority voting.
* Reduces overfitting.
* Achieved the best performance.

### Gradient Boosting Classifier

* Builds trees sequentially.
* Each new tree corrects previous errors.
* Produces strong predictive performance.
* Slightly lower performance than Random Forest.

---

##  Model Evaluation Metrics

### Accuracy

Measures the percentage of correctly classified reviews.

$$
\text{Accuracy}=\frac{\text{Number of Correct Predictions}}{\text{Total Number of Predictions}}\times100
$$

### F1-Score

Measures the balance between Precision and Recall.

$$
\text{F1-Score}=2\times\frac{\text{Precision}\times\text{Recall}}{\text{Precision}+\text{Recall}}
$$

---

##  Model Performance

| Model             |  Accuracy |  F1-Score |
| ----------------- | --------: | --------: |
| Random Forest     | **86.1%** | **81.4%** |
| Gradient Boosting |    84.07% |     80.3% |

**Best Model:** Random Forest Classifier

---

##  Results

* Reviews successfully classified into three sentiment classes.
* Transformer embeddings improved text representation.
* Random Forest achieved the highest accuracy.
* The model can assist businesses in understanding customer feedback automatically.

---



---

