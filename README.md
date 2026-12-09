# Lakmé Eyeconic vs Maybelline Colossal Kajal: Text Analytics of Flipkart Reviews
*Social Media Analytics (SMA), final individual project*

## Objective
This project scrapes Flipkart customer reviews of two rival kajal brands, **Lakmé Eyeconic Kajal** and **Maybelline Colossal Kajal**, with **requests + BeautifulSoup**, then applies the full text-analytics pipeline from the course. The goal is to find out what buyers praise and complain about, which problems pull ratings down, and where each product is weaker than its rival.

## Repository
| File | Contents |
|---|---|
| `SMA_Lakme_vs_Maybelline_971_FINAL.ipynb` | Main notebook: scraping, analysis, commentary and results |
| `reviews_raw.csv` | Scraped reviews (product, rating, title, review, date, sort order) |
| `reviews_analysed.csv` | Reviews with sentiment scores, labels and topics |
| `requirements.txt` | Python libraries |

## Pipeline
| Stage | Method | Library |
|---|---|---|
| Data collection | Flipkart review pages; BeautifulSoup reads the JSON embedded in the page's script tags, with a fallback on the visible HTML review cards. Three Flipkart listings per brand, four sort orders each (most recent, negative first, positive first, most helpful) | `requests`, `BeautifulSoup` |
| EDA | Rating mix, review length, trend over time | `pandas`, `matplotlib` |
| Preprocessing | Lowercasing, noise removal, contraction expansion, tokenization, stop-words (negations kept), stemming vs POS-aware lemmatization, n-grams | `nltk` |
| NER and POS | Entity types and top entities, adjectives/nouns per product, adjective-noun pairs, NLTK vs spaCy tagger agreement | `spacy`, `nltk` |
| Sentiment (2 methods + bonus) | VADER vs TextBlob, evaluated against star ratings (accuracy, macro F1, Spearman, confusion matrices, error analysis), plus TF-IDF + Logistic Regression | `nltk`, `textblob`, `scikit-learn` |
| Topic modelling (2 methods) | LDA vs NMF, k chosen by C_v coherence, compared on coherence, diversity and topic overlap | `gensim`, `scikit-learn` |
| Insights | Product scorecard, topic x product x sentiment, priority matrix, recommendations | |

**Why BeautifulSoup is enough:** Flipkart's review pages are server-side rendered, so the reviews are in the first HTML response and no browser automation (Selenium) is needed. A first attempt on Trustpilot was blocked with HTTP 403 by its anti-bot firewall, so Flipkart was used instead.

## Key results
- **Data:** 1,241 reviews scraped with BeautifulSoup from 6 Flipkart listings, **971 unique** after removing duplicates (Lakmé 549, Maybelline 422).
- **Lakmé leads:** 3.58 vs 3.10 average stars and 32% vs 44% negative reviews. VADER (0.35 vs 0.20) and TextBlob (0.23 vs 0.16) agree on the direction.
- **VADER was the better lexicon method:** 89.8% accuracy vs 87.8% for TextBlob, macro F1 0.66 vs 0.65, and Spearman correlation with stars of 0.80 vs 0.74. A supervised TF-IDF + Logistic Regression model reached 96.9% accuracy (macro F1 0.89).
- **Topics:** NMF (7 topics, C_v 0.425) beat LDA (10 topics, C_v 0.410). Themes: colour and darkness, smudge-proof and waterproof claims, long-lasting wear, breakage and quality, value for money, genuineness and duplicates, delivery.
- **Colour is Lakmé's edge:** the colour and darkness theme averages 3.80 stars for Lakmé vs 2.79 for Maybelline.
- **Most damaging theme:** "waste of money: smudges and breaks" (about 1.1 stars), found in 9.2% of Maybelline reviews vs 5.8% of Lakmé.
- **Maybelline's authenticity problem:** LDA's fake or duplicate product themes average only 1.75 and 2.27 stars for Maybelline.
- **Lakmé's weak spot:** quality and breakage complaints (9.8% of its reviews vs 6.9% for Maybelline).

## How to run
1. Open the notebook in Google Colab (or Jupyter).
2. The six Flipkart review links (three per brand) are already in `PRODUCTS` (Section 1).
3. Click **Runtime > Run all** (about 10 minutes). Re-running scrapes fresh reviews, so the numbers can change slightly from those above.

If Flipkart refuses Colab's servers, run the same notebook in Jupyter on your own computer.

## Limitations
Flipkart shows a limited number of pages per sort order, and negative-first and positive-first orders were scraped on purpose, so the star mix is not the true rating distribution. English-only lexicons and spaCy model miss some Hinglish. Topic names are the analyst's interpretation.
