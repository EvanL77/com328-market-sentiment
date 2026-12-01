# Market Sentiment Classification from Financial Tweets

Final project for **COM 328: Predictive Data Modeling** (Connecticut College, Spring 2026), by **Evan Lyons** and **Stepan Ignatiev**.

We train deep-learning models to classify the market sentiment of stock-related tweets as **Bearish**, **Neutral** or **Bullish**, and compare two Keras architectures on a Kaggle dataset of about 300,000 tweets from financial influencers.

## Results

| Model | Architecture | Validation accuracy (5 epochs) |
|---|---|---|
| Baseline | TF-IDF (500 features) + logistic regression | 0.683 |
| Model 1 | Text classification from scratch: embedding + 1D CNN ([Keras example](https://keras.io/examples/nlp/text_classification_from_scratch/)) | **0.818** |
| Model 2 | Small Transformer: token + position embedding + one transformer block ([Keras example](https://keras.io/examples/nlp/text_classification_with_transformer/)) | 0.751 |

The CNN trained from scratch beat the Transformer. Tweets are short and full of slang, tickers and abbreviations, and the CNN learned those patterns directly from our data, while the Transformer setup was first tuned for a much smaller, cleaner dataset (Financial PhraseBank). The Transformer also took about 24 minutes to train.

The notebook also covers exploratory analysis: PCA (components needed for 90% of variance), KMeans clustering, and a UMAP 2D projection of the TF-IDF features.

## Repository layout

```
├── notebooks/
│   ├── final_project.ipynb                  # Main submission: data cleaning, EDA, both models, discussion
│   └── exploration/
│       ├── imdb_transformer_baseline.ipynb  # Keras Transformer example run on IMDB
│       ├── phrasebank_setup.ipynb           # First look at the Financial PhraseBank dataset
│       └── phrasebank_transformer.ipynb     # Transformer adapted to Financial PhraseBank, plus EDA
├── report/
│   └── Lyons_Ignatiev_report.pdf            # Written project report
├── data/
│   └── README.md                            # Where to put the dataset (not included)
└── requirements.txt
```

## Running it

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

The main notebook reads `data/financial_tweets.csv`, which is not in this repo (see [data/README.md](data/README.md)). The exploration notebooks download Financial PhraseBank and IMDB automatically.

## Data

- **[Financial Tweets](https://www.kaggle.com/datasets/amulyas/financial-tweets)** (Kaggle, MIT license; originally collected by [Stephan Akkerman](https://huggingface.co/datasets/StephanAkkerman/financial-tweets)): about 300,000 tweets from financial influencers. We use `description` (the tweet text) and `sentiment` (Bearish / Neutral / Bullish).
- **[Financial PhraseBank](https://huggingface.co/datasets/takala/financial_phrasebank)** (`sentences_allagree`): 2,264 financial news sentences labeled negative / neutral / positive, used for early experiments.
- **IMDB reviews** via `keras.datasets`, used to run the original Keras Transformer example.
