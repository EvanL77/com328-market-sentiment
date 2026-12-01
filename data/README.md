# Data

The tweet dataset is too large to keep in this repository, so it is not included.

To run `notebooks/final_project.ipynb`, place the file here as:

```
data/financial_tweets.csv
```

It must contain at least the columns `timestamp`, `description`, `embed_title`, `tweet_type`, `financial_info` and `sentiment`.

## Source

**[Financial Tweets](https://www.kaggle.com/datasets/amulyas/financial-tweets)** on Kaggle (`financial_tweets.csv`, 213.84 MB, 13 columns, about 300,000 tweets, MIT license). Download it from that page (a free Kaggle account is required) and move the file into this folder.

> "This dataset is a comprehensive collection of all the tweets from a Discord bot that keeps track of financial influencers on Twitter. The data includes a variety of information, such as the tweet and the price of the tickers in that tweet at the time of posting."

We only use two columns: `description` (the tweet text) and `sentiment` (Bearish, Neutral or Bullish).

The data was originally collected by Stephan Akkerman's [fintwit-bot](https://github.com/StephanAkkerman/fintwit-bot) and published on [Hugging Face](https://huggingface.co/datasets/StephanAkkerman/financial-tweets). The same CSV can be downloaded from there without an account:

```bash
curl -L -o data/financial_tweets.csv \
  https://huggingface.co/datasets/StephanAkkerman/financial-tweets/resolve/main/financial_tweets.csv
```
