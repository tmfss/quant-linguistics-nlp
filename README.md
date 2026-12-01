# quant-linguistics-nlp 🧠📚

A Python pipeline for **Quantitative Linguistics**, **Natural Language Processing (NLP)**, and **Complex Networks**, originally developed for my B.Sc. Physics thesis (*Complexidade e Emergência em Linguagens Naturais*, UFV, 2025).

## ✨ Features
- **Linguistic Preprocessing (`spaCy` + `dframcy`):** Tokenization, lemmatization, and POS tagging for English and Portuguese corpora.
- **Statistical Laws of Language:** Rigorous validation of Zipf's law and the lexical spectrum (inverse Zipf) using MLE, Kolmogorov–Smirnov minimization, and goodness-of-fit $p$-values via [`mle_fit`](https://github.com/tmfss/mle_fit).
- **Word-Adjacency Networks:** Construction of word co-occurrence/adjacency lists and degree-distribution fitting to test scale-free behavior.
- **Sentiment Analysis (`pysentimiento`):** Opinion polarity classification (POS/NEG/NEU) and confidence-threshold filtering applied to Portuguese social media text.

## 🛠️ Stack
`Python` · `spaCy` · `Pandas` · `pysentimiento` · `Matplotlib` · [`mle_fit`](https://github.com/tmfss/mle_fit) (Modern Fortran)