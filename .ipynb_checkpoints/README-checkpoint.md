Mumbai News Sentiment Analysis

This project analyzes news headlines related to Mumbai using Python. The goal is to explore trends in news coverage, understand the sentiment of headlines, and examine whether the volume of news coverage affects overall sentiment.

Project Objectives

Analyze trends in Mumbai-related news coverage
Perform sentiment analysis on news headlines
Study the relationship between news volume and sentiment
Identify common themes in Mumbai news

Technologies Used

Python
Pandas for data manipulation
Requests and BeautifulSoup for web scraping
Matplotlib and Seaborn for data visualization
Plotly for interactive visualizations
VADER Sentiment Analysis for sentiment scoring
WordCloud for topic visualization

Project Pipeline

Data Collection
News headlines collected from Google News RSS feeds.

Dataset Creation
A structured dataset was created containing headline, publication date, source, and article link.

Data Cleaning
Text preprocessing and removal of duplicate headlines.

Exploratory Data Analysis
Analysis of news volume trends and distribution of news sources.

Sentiment Analysis
Sentiment scores calculated using the VADER sentiment analysis model.

Regression Analysis
Examined the relationship between the number of articles published per day and the average sentiment.

Visualization
Created visualizations showing news trends, sentiment distribution, regression analysis, and common topics in headlines.

Key Visualizations

Articles per day showing changes in news activity
Sentiment distribution of headlines
Regression analysis between news volume and sentiment
Word cloud of frequent topics in Mumbai news
Top news sources covering Mumbai

Dataset Features

The dataset includes the following information:

headline – news headline text
publish_date – publication date
source – news outlet
url – article link
sentiment_score – sentiment polarity score

Example Insights

Most Mumbai news headlines tend to be neutral in sentiment.
Occasional spikes in article volume correspond to major events or incidents.
Regression analysis suggests there is little correlation between news volume and sentiment.
Common topics in Mumbai news include crime, infrastructure, transportation, and governance.

This project was created as part of a data analytics learning project demonstrating skills in data collection, analysis, sentiment analysis, and visualization using Python.
