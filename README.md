# Twitter Sentiment Analysis

## Project Overview
This project focuses on analyzing Twitter data and identifying the sentiment expressed in tweets. It uses Natural Language Processing (NLP) techniques and Machine Learning to classify tweets into four sentiment categories: Positive, Negative, Neutral, and Irrelevant.

This project was completed as part of my Data Science Internship at Prodigy InfoTech.

## Objectives
- Analyze Twitter data.
- Clean and preprocess tweet text.
- Explore sentiment distribution through visualizations.
- Identify frequently used words.
- Build a machine learning model for sentiment classification.
- Evaluate model performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- NLP (Natural Language Processing)

## Dataset
The project uses two datasets:
- `twitter_training.csv`
- `twitter_validation.csv`

The datasets contain tweet IDs, entities, sentiment labels, and tweet text.

## Data Preprocessing
The following preprocessing steps were performed:
- Removed missing values.
- Removed duplicate records.
- Converted text into lowercase.
- Removed URLs and usernames.
- Removed special characters and unnecessary spaces.
- Created cleaned text for analysis.

## Exploratory Data Analysis (EDA)
The following visualizations were created:
- Sentiment distribution.
- Sentiment percentage distribution.
- Sentiment analysis by entity.
- Tweet length distribution.
- Tweet length by sentiment.
- Top 15 most frequent words.
- Sentiment distribution heatmap.

## Machine Learning
A Logistic Regression model was developed using TF-IDF (Term Frequency–Inverse Document Frequency) for text feature extraction.

The model was trained using the training dataset and evaluated using the validation dataset.

## Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

Actual and predicted sentiment values were also compared.

## Conclusion
This project helped me understand how Natural Language Processing and Machine Learning can be used to analyze social media text and classify sentiments. It also improved my understanding of data preprocessing, exploratory data analysis,
