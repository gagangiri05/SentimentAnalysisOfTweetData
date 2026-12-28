# Sentiment Analysis of Tweet Data

Two Jupyter notebooks that classify tweets about Barack Obama and Mitt Romney as positive, negative or neutral. They compare several machine learning models on bag-of-words features.

![Python 3](https://img.shields.io/badge/python-3-blue)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-notebook-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-f7931e)

Built by Gagan Giri and Ayush Gupta. For the full write-up, see the [project report](https://github.com/gagangiri05/Sentiment-Analysis-of-Tweet-data-using-Support-Vector-Machine-and-Logistic-Regression/files/7791562/76_82_project.report.pdf) (PDF).

> **Note:** the tweet dataset is not included, so you need your own copy to run the notebooks.

## Contents

- [Results](#results)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [Data format](#data-format)
- [Known issues](#known-issues)
- [Project structure](#project-structure)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)

## Results

Accuracy on a held-out 20% of the labelled tweets, from the saved notebook outputs:

| Model | Obama | Romney |
| --- | --- | --- |
| Logistic regression | **60.3%** | 53.0% |
| Support vector machine (RBF kernel) | 59.7% | **57.5%** |
| Linear classifier trained with SGD | 57.4% | 51.6% |
| XGBoost (regression, rounded to a class) | 44.2% | 45.0% |
| *Baseline: always predict the largest class* | *About 35%* | *About 51%* |

- **Obama:** logistic regression performed best, well above the baseline.
- **Romney:** the SVM performed best, but only slightly above the baseline. Its macro F1 score of 0.46 shows that it handles some classes poorly. More than half of these tweets are negative.

The notebooks also train a Naive Bayes model, but it has no saved scores. Run them with the dataset to get its results.

## How it works

1. **Load and filter:** read the labelled tweets, and remove those marked as mixed or irrelevant.
2. **Clean:** remove HTML tags, usernames, hashtags, links, special characters, standalone numbers and English stopwords. Convert text to lowercase and reduce words to their stems with the Porter stemmer.
3. **Vectorize:** count the most frequent words with `CountVectorizer` (3,000 for Obama, 3,300 for Romney).
4. **Train and compare:** split the data 80/20, then train each model and measure accuracy, precision, recall and F1 score.
5. **Predict:** label a separate set of unlabelled tweets with the chosen model, and write the results to a text file.

Labelled tweets after filtering:

| Dataset | Negative | Neutral | Positive | Total |
| --- | --- | --- | --- | --- |
| Obama | 1,968 | 1,977 | 1,679 | 5,624 |
| Romney | 2,893 | 1,680 | 1,075 | 5,648 |

## Getting started

You need Python 3, Git and your own copy of the data in the [format below](#data-format).

```bash
git clone https://github.com/gagangiri05/SentimentAnalysisOfTweetData.git
cd SentimentAnalysisOfTweetData
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install notebook pandas numpy openpyxl nltk scikit-learn xgboost gensim
jupyter notebook
```

Put the Excel files in the project folder and open either notebook. `gensim` is imported but not used, so you can skip it if you delete that import.

Each notebook writes its cleaned data to `cleaned_tweets.xlsx`, so running one overwrites the other's file.

## Data format

| File | Sheets | Contents |
| --- | --- | --- |
| `training-Obama-Romney-tweets.xlsx` | `Obama`, `Romney` | Labelled tweets |
| `final-testData-no-label-Obama-tweets(3).xlsx` | `Obama` | Unlabelled tweets |
| `final-testData-no-label-Romney-tweets(2).xlsx` | `Romney` | Unlabelled tweets |

- **Labelled sheets:** the tweet is in a column named `Anootated tweet` (spelled this way in the original data). The label is in the fifth column, which has no header. The first row below the header is a legend and is skipped.
- **Unlabelled sheets:** the tweet is in the second column, which has no header.
- **Labels:** `1` positive, `0` neutral, `-1` negative, `2` mixed (removed).

## Known issues

**The F1, precision and recall scores for Obama logistic regression look wrong.** All three are identical to the accuracy, which suggests the saved output came from an earlier version of the cell. Run the cell again before you use them.

## Project structure

```text
SentimentAnalysisOfTweetData/
├── Sentiment_Analysis_Obama.ipynb     # Models for tweets about Obama
├── Sentiment_Analysis_Romney.ipynb    # Models for tweets about Romney
└── README.md
```

## Limitations

- **Not reproducible as is:** the results cannot be checked without the original dataset.
- **Word counts only:** the models ignore word order, so they miss sarcasm and context. Stopword removal also drops negations such as "not".
- **Hashtags are discarded:** the project report describes keeping hashtag words, but the code removes them.
- **Slight test leakage:** the vocabulary is built before the data is split, so it includes words from the test tweets.
- **Narrow topic:** the models learned from tweets about two politicians and may not work on other subjects.

## Roadmap

- [ ] Run both notebooks again with the original dataset to refresh the saved outputs
- [ ] Combine the vectorizer and model in a scikit-learn `Pipeline`, fitted on training data only
- [ ] Replace `XGBRegressor` with `XGBClassifier`
- [ ] Keep negations and hashtag words, and try TF-IDF with word pairs
- [ ] Merge the two notebooks into one with a dataset setting
- [ ] Compare against a pretrained transformer model

## Contributing

Issues and pull requests are welcome. If you change a model, include its accuracy and macro F1 score before and after.
