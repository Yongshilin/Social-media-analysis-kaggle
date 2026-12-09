# Social Media Sentiment Analysis

A methodology-focused sentiment analysis of 732 social media posts, covering data-quality diagnosis, VADER re-scoring, narrative word clouds, and hashtag analysis.

## Method

Descriptive checks → rule-based label normalization → text cleaning → VADER re-scoring → agreement check (32.79%) → narrative word clouds → hashtag × sentiment cross-analysis

## Outputs

**Sentiment structure**
![Sentiment distribution](sentiment_donut.png)

**Positive vs negative narratives**
![Positive](wordcloud_positive_vader.png)
![Negative](wordcloud_negative_vader.png)

Full analysis in `notebook/sentiment_analysis.ipynb` and slides in `report/`.

## Key Findings

- Positive 63.1%, Negative 25.8%, Neutral 11.1%; net sentiment +0.373
- Positive narratives center on relationships and experiences; negative on emotional struggles and social issues
- Hashtags are emotion words, not topic labels
- Engagement is flat and not used for efficiency conclusions

## Analysis Scope

| Dimension | Treatment | Rationale |
|---|---|---|
| Sentiment structure | Deep dive | VADER provides grouping |
| Narrative drivers | Deep dive | Positive/negative comparable |
| Hashtag risk | Deep dive | Tags cross with sentiment |
| Platform differences | Descriptive | Confounded with topic/year |
| Engagement efficiency | Supporting | Not organic behavior |
| Time trends | Out of scope | Years structurally skewed |
| Geographic attribution | Out of scope | Many countries, small samples |

## Data Notes

Source: [Kaggle — Social Media Sentiments Analysis Dataset](https://www.kaggle.com/datasets/kashishparmar02/social-media-sentiments-analysis-dataset). 

Reference notebook: [Social Media-Analysis Sentiment](https://www.kaggle.com/code/alkidiarete/social-media-analysis-sentiment/notebook) — VADER scoring 
