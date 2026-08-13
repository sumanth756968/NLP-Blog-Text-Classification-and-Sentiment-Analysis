# NLP Blog Text Classification and Sentiment Analysis

## Overview

This project demonstrates **Natural Language Processing (NLP)** techniques for analyzing and classifying blog text.

The project performs two main tasks:

1. Blog text classification
2. Sentiment analysis

A **Multinomial Naive Bayes** classifier is trained to categorize blog posts based on their text content.

## Dataset

The project uses `blogs.csv`, containing **2,000 blog records** with two main columns:

* `Data` – Blog text
* `Labels` – Category of the blog

The dataset contains 2,000 non-null records.

## NLP Workflow

1. Import required libraries
2. Load the blog dataset
3. Explore the dataset structure
4. Convert text to lowercase
5. Remove numbers
6. Remove punctuation
7. Tokenize text
8. Remove English stopwords
9. Create a cleaned text column
10. Convert text into numerical features using TF-IDF
11. Split the dataset into training and testing sets
12. Train a Multinomial Naive Bayes classifier
13. Generate predictions
14. Evaluate classification performance
15. Perform sentiment analysis
16. Visualize sentiment distribution across categories

## Text Preprocessing

The text preprocessing pipeline includes:

* Lowercasing
* Number removal
* Punctuation removal
* Word tokenization
* Stopword removal

The processed text is stored in the `Clean_Text` column.

## Feature Extraction

**TF-IDF (Term Frequency-Inverse Document Frequency)** is used to convert the cleaned text into numerical features.

The notebook creates up to **5,000 TF-IDF features** and uses an 80:20 train-test split.

## Machine Learning Model

### Multinomial Naive Bayes

Multinomial Naive Bayes is trained on the TF-IDF features to classify blog posts into their respective categories.

## Model Performance

The model achieved:

**Accuracy: 84.25%**

The notebook also evaluates the model using:

* Precision
* Recall
* F1-score
* Confusion Matrix

The reported weighted average F1-score is approximately **0.84**.

## Sentiment Analysis

The project additionally performs sentiment analysis and categorizes blog content into:

* Positive
* Negative
* Neutral

The sentiment distribution is analyzed across different blog categories using cross-tabulation and visualization.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* NLTK
* Scikit-learn
* Jupyter Notebook / Google Colab

## Files

```text
NLP-Blog-Text-Classification-and-Sentiment-Analysis/
│
├── NLP.ipynb
├── blogs.csv
└── README.md
```

## Conclusion

The project demonstrates how NLP techniques can be used to transform raw blog text into useful machine-learning features. Text preprocessing and TF-IDF feature extraction were followed by Multinomial Naive Bayes classification, achieving **84.25% accuracy**. The project also performs sentiment analysis to understand the emotional tone of blog content.
