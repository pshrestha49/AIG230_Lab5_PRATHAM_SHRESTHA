# NLP Assignment 1: Austen-Emma Analysis

## Part A: Preprocessing
- **Task:** Cleaned `austen-emma.txt` by lowercasing, tokenizing, and removing punctuation.
- **Choices:** Lemmatization was used over stemming to maintain readability. Stopwords were removed for TF-IDF to highlight plot-specific terms.

## Part B: Vectorization
- **Strategy:** Document splitting by 100-sentence chunks.
- **Models:** Compared CountVectorizer (BoW) and TfidfVectorizer.
- **Metric:** Cosine Similarity used to find related sections of the text.

## Part C: Word2Vec
- **Training:** Gensim Word2Vec using Skip-gram architecture.
- **Parameters:** size=100, window=5, min_count=5.
- **Results:** Semantic similarity and vector analogies (e.g., King - Man + Woman).