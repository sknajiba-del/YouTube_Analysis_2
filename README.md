# Social Media Analytics & Product Innovation: Apple Watch vs Samsung Galaxy Watch Ultra

## Project Overview

This project is part of my unit Social Media Analytics Assingment 2. It explores how social media analytics can support product innovation by examining consumer discussions surrounding the **Apple Watch Series 10** and **Samsung Galaxy Watch Ultra**.

Building on an initial comparative product analysis, this project takes a deeper look at consumer-generated content collected from YouTube review videos. Rather than relying solely on engagement metrics such as views, likes and comment volumes, the analysis examines the actual content of consumer discussions to identify product preferences, recurring concerns, sentiment patterns and potential innovation opportunities.

Using the Social Media for Open Innovation Implementation Framework proposed by Mount and Martinez (2014), the project follows three stages: Ideation, R&D and Commercialisation.

The objective was to translate unstructured social media discussions into meaningful consumer insights and actionable product development recommendations.

**Grade: Distinction**
## Project Objectives

- Analyse consumer feedback to identify recurring product attributes, preferences and pain points.
- Compare consumer perceptions of Apple's and Samsung's competing smartwatch products.
- Apply sentiment analysis and topic modelling to understand consumer attitudes and discussion themes.
- Identify unmet customer needs and potential product innovation opportunities.
- Examine social network structures to explore potential communication and product launch strategies.

## Data Collection

Consumer comments were collected from 20 YouTube review videos for each product using the YouTube Data API.

| Dataset | Raw Comments | English Comments |
|---|---:|---:|
| Apple Watch Series 10 | 1,648 | 1,452 (88.1%) |
| Samsung Galaxy Watch Ultra | 1,530 | 1,428 (93.3%) |

**Collection date:** 28 August 2026.

The datasets were filtered to retain English-language comments. Text preprocessing included lowercasing, URL removal, tokenisation and stop-word removal. Additional platform-specific terms and conversational fillers were excluded to improve the relevance of the analysis.

## Methodology & Technical Implementation

The project was structured around three stages of the Open Innovation Framework.

### 1. Ideation – Identifying Consumer Needs

The first stage focused on identifying recurring themes and product attributes within consumer discussions.

Techniques:
- Word frequency analysis to identify commonly discussed product features.
- Word cloud visualisations to explore prominent discussion themes.
- Bigram analysis to identify frequently occurring word combinations.
- Network visualisation of bigrams to examine relationships between commonly associated terms.

**Key findings:**

- Apple discussions highlighted battery performance, sleep tracking, health features and aesthetics.
- Samsung discussions showed stronger emphasis on battery endurance, rotating bezel functionality, classic design and comparisons with Garmin devices.

These findings provided an initial understanding of the different priorities and expectations associated with each product.

### 2. R&D – Sentiment Analysis & Topic Modelling

The second stage investigated consumer attitudes and validated the initial findings using sentiment analysis and Latent Dirichlet Allocation (LDA).

**Sentiment Analysis**

TextBlob was used to calculate sentiment polarity and subjectivity for individual comments.

The analysis classified comments into:
- Positive sentiment
- Neutral sentiment
- Negative sentiment

It also examined the distribution of sentiment across different discussion topics.

**Overall sentiment comparison:**

| Metric | Apple Watch Series 10 | Samsung Galaxy Watch Ultra |
|---|---:|---:|
| Average Polarity | 0.156 | 0.131 |
| Positive | 56.5% | 54.6% |
| Neutral | 28.6% | 27.5% |
| Negative | 14.9% | 17.9% |

**Topic Modelling (LDA)**

Latent Dirichlet Allocation was implemented using Scikit-learn to identify underlying themes within the consumer comments.

- Apple: 9 topics.
- Samsung: 10 topics.

Topics were interpreted and labelled based on their most prominent keywords and representative comments.

The resulting topics were combined with sentiment scores and topic proportions to investigate which product-related discussions attracted positive or negative consumer perceptions.

**Key findings:**

- Apple consumers showed positive perceptions of charging convenience, while battery endurance remained an opportunity for improvement.
- Samsung discussions revealed stronger dissatisfaction around battery performance and aspects of design.
- Outdoor navigation and software functionality emerged as additional areas of potential improvement.

The combination of topic modelling and sentiment analysis provided more meaningful insights than examining overall sentiment scores independently.

### 3. Commercialisation – Social Network Analysis

The final stage explored how consumer insights could be translated into communication strategies.

Using a separate X (formerly Twitter) interaction dataset, NetworkX was used to construct a directed retweet network.

The analysis included:
- Network construction using retweet relationships.
- Degree centrality to measure account connectivity.
- In-degree and out-degree analysis to distinguish content-sharing behaviour from message amplification.
- Network visualisation to identify highly connected accounts.

The resulting network contained **203 unique nodes and 153 directed edges**.

Highly connected accounts were identified as potential communication channels for product launch awareness and technical demonstrations.

The analysis also considered the limitations of network centrality, recognising that retweet activity does not necessarily indicate endorsement, positive sentiment or purchase intent.

## Innovation Recommendations

The combined findings informed three recommendations for Apple:

1. **Native GPX Route Integration:** Introduce native GPX route-file support within Apple Workouts to improve outdoor navigation and interoperability for running, cycling and hiking users.

2. **Adaptive Power Optimisation:** Investigate an adaptive power management feature that improves usable battery endurance while prioritising essential health-monitoring functionality.

3. **Network-Driven Commercialisation:** Use highly connected social media accounts selectively to communicate product improvements, generate awareness and facilitate technical discussions with consumers.

These recommendations demonstrate how social media analytics can inform both product development and commercialisation decisions.

## Tools & Technologies

- **Python** – Data processing and analytical implementation.
- **Google Colab / Jupyter Notebook** – Development environment.
- **Pandas** – Data manipulation and analysis.
- **NLTK** – Text preprocessing, tokenisation and frequency analysis.
- **TextBlob** – Sentiment polarity and subjectivity analysis.
- **Scikit-learn** – CountVectorizer and Latent Dirichlet Allocation.
- **NetworkX** – Bigram networks and social network analysis.
- **Matplotlib** – Data visualisation.
- **WordCloud** – Text frequency visualisation.
- **YouTube Data API** – Consumer comment collection.

## Limitations & Critical Evaluation

Several methodological limitations were identified:

- **Sentiment misclassification:** TextBlob occasionally struggled with sarcasm, comparative language and contextual meaning.
- **Sampling bias:** YouTube review commenters may disproportionately represent technology enthusiasts and early adopters rather than the broader consumer market.
- **Topic interpretation:** LDA topics require human interpretation and do not automatically represent distinct customer needs.
- **Network limitations:** Degree centrality measures structural connectivity, not actual influence, endorsement or purchasing behaviour.

The findings should therefore be interpreted as indicators of consumer discussion patterns rather than definitive representations of the entire smartwatch market.

## Key Skills Demonstrated

- Social media and consumer analytics
- Data collection through APIs
- Data cleaning and text preprocessing
- Exploratory data analysis
- Natural Language Processing (NLP)
- Sentiment analysis
- Topic modelling (LDA)
- Network analysis and graph visualisation
- Comparative product analysis
- Customer pain point identification
- Translating analytical findings into business and innovation recommendations

## Project Files

- `YouTube_Analysis_2.ipynb` – Jupyter Notebook containing the data collection, preprocessing, exploratory analysis, sentiment analysis, topic modelling and network analysis.

**Note:** The original comment datasets and X interaction dataset are required to reproduce the complete analysis. A valid YouTube Data API key is also required to repeat the comment collection process. API credentials should be stored securely using environment variables or Google Colab Secrets rather than committed to GitHub.

---

**Academic Context:** Deakin University | MIS362 – Social Media Analytics | Assessment 2 | 2026

**Framework:** Mount, M., & Martinez, M. G. (2014). *Social Media: A Tool for Open Innovation.* California Management Review, 56(4), 124–143.
