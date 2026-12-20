# DS821-financial-news-sentiment-analysis

Comparing Fin-Pythia, FinBERT and a Naive Bayes model for financial news sentiment analysis (DS821, SDU).

## Notebooks (run in order, in `notebooks/`)

1. `data.ipynb`: selects 3,000 English-language financial news headlines from the FNSPID dataset.
2. `sentiment.ipynb`: trains and evaluates the Naive Bayes model using the saved Fin-Pythia and FinBERT predictions and 120 manually labelled headlines.
3. `stock_return_analysis.ipynb`: analyses the relationship between news sentiment and subsequent stock returns.

## Setup

```powershell
git clone https://github.com/Bennybadehat/DS821-financial-news-sentiment-analysis2026
cd DS821-financial-news-sentiment-analysis
python -m venv ds821-env
ds821-env\Scripts\Activate.ps1
pip install -r requirements.txt
```

Open the notebooks in VS Code and select the `ds821-env` kernel.
