# Natural Language Processing – Coursework & Benchmark Project

A comprehensive collection of hands-on Natural Language Processing (NLP) implementations covering classical text preprocessing, statistical language modeling, word embeddings, recurrent neural networks, transformer fine-tuning, and topic modeling—culminating in an end-to-end comparative benchmark across three eras of NLP.

---

## 📚 Table of Contents – Repository Structure

### 🏆 Capstone Assignment
* **[Assignment_The Evolution of NLP.ipynb](./Assignment_The%20Evolution%20of%20NLP.ipynb)** – Empirical comparison of Traditional ML (TF-IDF + Logistic Regression), Deep Learning (PyTorch Vanilla RNN & Bi-LSTM), and Pretrained Off-the-Shelf Models (NLTK VADER & DistilBERT) on the NLTK Movie Reviews corpus.

---

### 📅 Weekly Labs & Implementations (Week 1 – Week 11)

| Week | Topic | Notebooks & Supporting Files |
| :--- | :--- | :--- |
| **Week 1** | **Text Normalization** | • [W1 - Alternate Ways for Removing Stopwords.ipynb](./W1%20-%20Alternate%20Ways%20for%20Removing%20Stopwords.ipynb)<br>• [W1 - Alternate Ways to Implement Stemming & Lemmatization.ipynb](./W1%20-%20Alternate%20Ways%20to%20Implement%20Stemming%20%26%20Lemmatization.ipynb) |
| **Week 2** | **Text Preprocessing Pipelines** | • [W2 - Alternate Ways for Removing Stopwords.ipynb](./W2%20-%20Alternate%20Ways%20for%20Removing%20Stopwords.ipynb)<br>• [W2 - Complete text preprocessing.ipynb](./W2%20-%20Complete%20text%20preprocessing.ipynb) |
| **Week 3** | **Syntactic Analysis** | • [W3 - POS tagging and Chunk Parsing with NLTK SPACY.ipynb](./W3%20-%20POS%20tagging%20and%20Chunk%20Parsing%20with%20NLTK%20SPACY.ipynb) |
| **Week 4** | **Exploratory NLP** | • [W4 - Corpus Analysis.ipynb](./W4%20-%20Corpus%20Analysis.ipynb) |
| **Week 5** | **Statistical Language Models** | • [W5 - NGram.ipynb](./W5%20-%20NGram.ipynb) |
| **Week 6** | **Dense Word Embeddings** | • [W6 - Glove - Implementing sematic search engine.ipynb](./W6%20-%20Glove%20-%20Implementing%20sematic%20search%20engine.ipynb) |
| **Week 7** | **Sequential Neural Networks** | • [W7 - Next Word Prediction with RNN, LSTM, GRU.ipynb](./W7%20-%20Next%20Word%20Prediction%20with%20RNN%2C%20LSTM%2C%20GRU.ipynb)<br>• [loss_comparison.png](./loss_comparison.png) *(Training loss curve comparison)* |
| **Week 9** | **Transfer Learning & Transformers** | • [W9 - Fine Tuning BERT Model for Classification.ipynb](./W9%20-%20Fine%20Tuning%20BERT%20Model%20for%20Classification.ipynb) |
| **Week 10** | **Evaluation & Applied Classification** | • [W10 - Practical Implementation of Confusion Matrix.ipynb](./W10%20-%20Practical%20Implementation%20of%20Confusion%20Matrix.ipynb)<br>• [W10 - Sentiment Analysis.ipynb](./W10%20-%20Sentiment%20Analysis.ipynb)<br>• [W10 - Spam_Detector_Theory_&_Implementation.ipynb](./W10%20-%20Spam_Detector_Theory_%26_Implementation.ipynb)<br>• [spam.xlsx](./spam.xlsx), [tweets.json](./tweets.json) *(Datasets)* |
| **Week 11** | **Topic Modelling** | • [W11 - LSA for Topic Modelling.ipynb](./W11%20-%20LSA%20for%20Topic%20Modelling.ipynb)<br>• [W11 - Topic Modelling.ipynb](./W11%20-%20Topic%20Modelling.ipynb)<br>• [W11_GSDMM_for_Topic_Modelling.ipynb](./W11_GSDMM_for_Topic_Modelling.ipynb)<br>• [W11- Implementing Topic Modelling with BERTopic.ipynb](./W11-%20Implementing%20Topic%20Modelling%20with%20BERTopic.ipynb) |

---

## 📊 Featured Project: The Evolution of NLP Benchmark

Evaluates five distinct NLP pipelines on the **exact same stratified 20% hold-out test set (400 movie reviews)** from the NLTK corpus:

| Pipeline | Era / Paradigm | Training Time (s) | Test Accuracy (%) | Test F1-Score |
| :--- | :--- | :---: | :---: | :---: |
| **1. TF-IDF + Logistic Regression** | Traditional ML | **0.90s** | **86.00%** | **0.8621** |
| **2A. PyTorch Vanilla RNN** | Deep Learning | 7.09s | 74.00% | 0.7581 |
| **2B. PyTorch Bi-LSTM** | Deep Learning | 31.11s | 73.75% | 0.7273 |
| **3A. NLTK VADER** | Pretrained Lexicon | 0.00s *(0.63s inf.)* | 64.75% | 0.6968 |
| **3B. DistilBERT (SST-2)** | Pretrained Transformer | 0.00s *(16.05s inf.)* | 81.75% | 0.7967 |

### Key Takeaways
* **Full-Document Coverage vs. Token Truncation:** TF-IDF + Logistic Regression achieved the highest accuracy (**86.00%**) because it processes full-length movie reviews (500–800+ words), whereas zero-shot DistilBERT (**81.75%**) truncates inputs beyond **512 tokens**.
* **Domain Mismatch in Rule-Based Lexicons:** VADER (**64.75%**) struggles with long-form film critiques where negative plot vocabulary outweighs positive acting/directing reviews.
* **Small-Dataset Deep Learning Trade-offs:** From-scratch RNN and Bi-LSTM models (~74% accuracy) require up to **35x longer training time** without matching linear n-gram baselines on 1,600 training samples.

---

## 🛠️ Tech Stack & Dependencies

* **Core Libraries:** `Python 3.10+`, `numpy`, `pandas`, `matplotlib`
* **Classical NLP:** `nltk`, `spacy`, `scikit-learn`, `gensim`
* **Deep Learning & Transformers:** `torch`, `transformers`, `bertopic`

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd Natural_Language_Processing
   ```

2. **Install core dependencies**
   ```bash
   pip install nltk spacy scikit-learn torch transformers bertopic matplotlib pandas numpy openpyxl
   ```

3. **Launch Jupyter / VS Code**
   Open any weekly notebook or `Assignment_The Evolution of NLP.ipynb` and run the cells sequentially.

---

## 👤 Author

* **Anil Ghatge**
* M.S. Program – BITS Pilani