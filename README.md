# NLP Spam Classifier

Email classification project (Spam vs Ham) built during a Deep Learning training.

## Pipeline
1. **Preprocessing** — tokenization, stopword removal, stemming (PorterStemmer)
2. **Vectorization** — TF-IDF
3. **Models** — Naive Bayes, Logistic Regression, Linear SVC, Random Forest

## Results
Naive Bayes, Logistic Regression and Linear SVC all reach **100% accuracy** on the test set.
Random Forest underperforms (50%) due to the small dataset size — a classic reminder that complex models need more data.

## Stack
`Python` `NLTK` `scikit-learn` `pandas` `matplotlib` `wordcloud`
