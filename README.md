# Text Mining Project: IMDB Movie Reviews Analysis

## Project Overview
This project demonstrates text mining techniques on a sample of IMDB movie reviews. It covers preprocessing, TF-IDF calculation, cosine similarity analysis, and sentiment analysis to extract insights from textual data.

## Dataset
- **Source**: IMDB Dataset (Kaggle)
- **Sample Used**: 10 reviews (5 positive, 5 negative) to meet the 6-20 documents requirement
- **Full Dataset**: 50,000 reviews (not included in repo due to size; download from Kaggle if needed)

## Techniques Applied
1. **Preprocessing**:
   - Text cleaning (remove HTML tags)
   - Tokenization
   - Stop word removal
   - Lemmatization

2. **TF-IDF**: Computed term frequency-inverse document frequency for feature extraction.

3. **Cosine Similarity**: Measured document similarities, revealing higher intra-sentiment group similarities.

4. **Sentiment Analysis**: Used TextBlob to predict review polarities and compared with actual labels.

## Key Results
- **Word Frequency**: Top words include "film", "movie", "one".
- **TF-IDF**: Identifies important terms per document (e.g., "film": 0.44 in first review).
- **Similarity**: Highest similarity (0.19) between certain reviews; positive reviews more similar to each other (avg 0.27) than to negative (avg 0.06).
- **Sentiment**: TextBlob predictions matched actual labels in the sample.

## Files
- `notebook.ipynb`: Jupyter notebook with complete code and analysis.
- `IMDB Dataset.csv`: Full dataset, not included. Download it from Kaggle and place it next to the notebook.
- `README.md`: This summary.

## Tools Used
- Python (pandas, NLTK, sklearn, TextBlob, matplotlib)

## How to Run
1. Install dependencies: `pip install pandas nltk sklearn textblob matplotlib seaborn wordcloud`
2. Download NLTK data: `nltk.download('stopwords')`, `nltk.download('wordnet')`
3. Open and run `notebook.ipynb` in Jupyter.

## Conclusion
The project successfully applies text mining for sentiment and similarity analysis, providing insights for movie review categorization and recommendations.