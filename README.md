# NLP Word Embeddings & Clustering

Exploring text similarity, product segmentation, and sentiment classification using word embeddings and clustering techniques.

## What's inside

- **Word co-occurrence analysis**: Built a word co-occurrence matrix from the Brown Corpus and used cosine similarity to identify semantically related words.
- **Product segmentation**: Developed an NLP pipeline combining product and shelf data, using FastText embeddings and K-Means clustering to identify fine-grained product categories.
- **Sentiment classification**: Trained a Word2Vec model on Amazon reviews and compared it against randomly initialized vectors to evaluate the effect of pre-training on a neural network classifier.

## Tech stack

`pandas` · `numpy` · `nltk` · `scipy` · `scikit-learn` · `torchtext` · `PyTorch`

## Setup

```bash
pip install -r requirements.txt
```

Place the required datasets (`brown.txt`, `aisles.csv`, `products.csv`, etc.) in a local `data/` folder before running the notebook.

## Author

Mina Nur Yıldırım — M.Sc. Quantitative Data Science, University of Tübingen
[LinkedIn](https://www.linkedin.com/in/minanuryildirim/)
