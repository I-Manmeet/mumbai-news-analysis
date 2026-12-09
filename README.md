# Mumbai News Sentiment Analysis

A Python data analysis project that collects Mumbai news headlines from Google News, scores their sentiment with VADER, and explores coverage trends, sources, and topics through visualizations.

## Objectives

- Track how much news coverage Mumbai receives over time
- Measure the sentiment (positive / neutral / negative) of news headlines
- Test whether news volume on a given day relates to its average sentiment
- Identify the most common topics and the outlets covering Mumbai most

## Dataset

| Detail | Value |
|---|---|
| Source | Google News RSS (India English edition) |
| Search queries | Mumbai, Mumbai crime, politics, weather, economy, traffic, metro, police |
| Articles (after removing duplicates) | 776 |
| Unique news sources | 129 |
| Date range | Mostly Aug 2025 – Mar 2026 (collected around 11 March 2026) |

**Columns in `mumbai_news_final_dataset.csv`:**

| Column | Description |
|---|---|
| `publish_date` | Publication date and time |
| `headline` | Original headline |
| `source` | News outlet |
| `url` | Google News article link |
| `clean_headline` | Lowercased headline with numbers and punctuation removed |
| `sentiment_score` | VADER compound score (−1 = most negative, +1 = most positive) |
| `sentiment` | Positive (> 0.05), Negative (< −0.05), or Neutral |

`mumbai_news_dataset.csv` is the raw collected data before cleaning and sentiment scoring.

## Project Pipeline

1. **Data collection** – query Google News RSS for 8 Mumbai topics and parse with BeautifulSoup
2. **Dataset creation** – remove empty and duplicate headlines, convert dates
3. **Data cleaning** – lowercase text, strip numbers and punctuation
4. **Exploratory analysis** – articles per day
5. **Sentiment analysis** – VADER compound score and Positive/Neutral/Negative labels
6. **Regression analysis** – daily article count vs. average daily sentiment
7. **Visualization** – word cloud and interactive Plotly charts

## Key Findings

- **Coverage leans negative.** 40.5% of headlines are negative, 32.9% neutral, and 26.7% positive; the average sentiment score is −0.11. Crime, accidents, the March 2026 LPG shortage, and heatwave stories drive much of the negativity.
- **A few outlets dominate.** The Times of India (151 articles) and Mid-day (79) together make up about 30% of the dataset, followed by The Indian Express, Hindustan Times, NDTV, and The Hindu.
- **Little relationship between volume and sentiment.** The regression plot shows no clear trend between how many articles appear on a day and how positive or negative they are.

## Visualizations

- Articles per day (static and interactive)
- Sentiment distribution
- Volume vs. sentiment regression plot
- Top 10 news sources
- Average sentiment over time
- Word cloud of common headline words

## Limitations

- **Recency bias:** Google News RSS returns mostly recent articles, so about a third of the data falls in March 1–11, 2026. Volume spikes reflect collection timing more than real events.
- **Headline-only sentiment:** VADER is a general-purpose lexicon and can misread news, e.g. scoring some tragedy headlines as neutral.
- **Cleaning before VADER** removes capitalization and punctuation, which VADER uses for intensity.
- **Duplicate stories** from different outlets are counted separately.
- **Outlet names** remain in headlines and appear in the word cloud.
- **Not reproducible:** re-running the notebook fetches new headlines, so results will change. The saved CSVs preserve the original snapshot.

## Possible Improvements

- Run VADER on the original headline, or use a news-tuned transformer model
- Strip outlet names and stopwords before building the word cloud
- Collect data daily over a fixed period to avoid recency bias
- Group near-duplicate stories
- Report the correlation coefficient for the regression
- Break down sentiment by topic query and by source

## Tech Stack

Python · Pandas · Requests · BeautifulSoup · VADER Sentiment · Matplotlib · Seaborn · Plotly · WordCloud · Jupyter

## How to Run

```bash
git clone https://github.com/I-Manmeet/mumbai-news-analysis.git
cd mumbai-news-analysis
pip install -r requirements.txt
jupyter notebook mumbai_news_project.ipynb
