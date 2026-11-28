{\rtf1\ansi\ansicpg1252\cocoartf2908
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 # Natural Language Processing \'96 Coursework & Benchmark Project\
\
A comprehensive collection of hands-on Natural Language Processing (NLP) implementations covering classical text preprocessing, statistical language modeling, word embeddings, recurrent neural networks, transformer fine-tuning, and topic modeling\'97culminating in an end-to-end comparative benchmark across three eras of NLP.\
\
---\
\
## \uc0\u55357 \u56538  Table of Contents \'96 Repository Structure\
\
### \uc0\u55356 \u57286  Capstone Assignment\
* **[Assignment_The Evolution of NLP.ipynb](./Assignment_The%20Evolution%20of%20NLP.ipynb)** \'96 Empirical comparison of Traditional ML (TF-IDF + Logistic Regression), Deep Learning (PyTorch Vanilla RNN & Bi-LSTM), and Pretrained Off-the-Shelf Models (NLTK VADER & DistilBERT) on the NLTK Movie Reviews corpus.\
\
---\
\
### \uc0\u55357 \u56517  Weekly Labs & Implementations (Week 1 \'96 Week 11)\
\
| Week | Topic | Notebooks & Supporting Files |\
| :--- | :--- | :--- |\
| **Week 1** | **Text Normalization** | \'95 `W1 - Alternate Ways for Removing Stopwords.ipynb`<br>\'95 `W1 - Alternate Ways to Implement Stemming & Lemmatization.ipynb` |\
| **Week 2** | **Text Preprocessing Pipelines** | \'95 `W2 - Alternate Ways for Removing Stopwords.ipynb`<br>\'95 `W2 - Complete text preprocessing.ipynb` |\
| **Week 3** | **Syntactic Analysis** | \'95 `W3 - POS tagging and Chunk Parsing with NLTK SPACY.ipynb` |\
| **Week 4** | **Exploratory NLP** | \'95 `W4 - Corpus Analysis.ipynb` |\
| **Week 5** | **Statistical Language Models** | \'95 `W5 - NGram.ipynb` |\
| **Week 6** | **Dense Word Embeddings** | \'95 `W6 - Glove - Implementing sematic search engine.ipynb` |\
| **Week 7** | **Sequential Neural Networks** | \'95 `W7 - Next Word Prediction with RNN, LSTM, GRU.ipynb`<br>\'95 `loss_comparison.png` *(Training loss curve comparison)* |\
| **Week 9** | **Transfer Learning & Transformers** | \'95 `W9 - Fine Tuning BERT Model for Classification.ipynb` |\
| **Week 10** | **Evaluation & Applied Classification** | \'95 `W10 - Practical Implementation of Confusion Matrix.ipynb`<br>\'95 `W10 - Sentiment Analysis.ipynb`<br>\'95 `W10 - Spam_Detector_Theory_&_Implementation.ipynb`<br>\'95 `spam.xlsx`, `tweets.json` *(Datasets)* |\
| **Week 11** | **Topic Modelling** | \'95 `W11 - LSA for Topic Modelling.ipynb`<br>\'95 `W11 - Topic Modelling.ipynb`<br>\'95 `W11_GSDMM_for_Topic_Modelling.ipynb`<br>\'95 `W11- Implementing Topic Modelling with BERTopic.ipynb` |\
\
---\
\
## \uc0\u55357 \u56522  Featured Project: The Evolution of NLP Benchmark\
\
Evaluates five distinct NLP pipelines on the **exact same stratified 20% hold-out test set (400 movie reviews)** from the NLTK corpus:\
\
| Pipeline | Era / Paradigm | Training Time (s) | Test Accuracy (%) | Test F1-Score |\
| :--- | :--- | :---: | :---: | :---: |\
| **1. TF-IDF + Logistic Regression** | Traditional ML | **0.90s** | **86.00%** | **0.8621** |\
| **2A. PyTorch Vanilla RNN** | Deep Learning | 7.09s | 74.00% | 0.7581 |\
| **2B. PyTorch Bi-LSTM** | Deep Learning | 31.11s | 73.75% | 0.7273 |\
| **3A. NLTK VADER** | Pretrained Lexicon | 0.00s *(0.63s inf.)* | 64.75% | 0.6968 |\
| **3B. DistilBERT (SST-2)** | Pretrained Transformer | 0.00s *(16.05s inf.)* | 81.75% | 0.7967 |\
\
### Key Takeaways\
* **Full-Document Coverage vs. Token Truncation:** TF-IDF + Logistic Regression achieved the highest accuracy (**86.00%**) because it processes full-length movie reviews (500\'96800+ words), whereas zero-shot DistilBERT (**81.75%**) truncates inputs beyond **512 tokens**.\
* **Domain Mismatch in Rule-Based Lexicons:** VADER (**64.75%**) struggles with long-form film critiques where negative plot vocabulary outweighs positive acting/directing reviews.\
* **Small-Dataset Deep Learning Trade-offs:** From-scratch RNN and Bi-LSTM models (~74% accuracy) require up to **35x longer training time** without matching linear n-gram baselines on 1,600 training samples.\
\
---\
\
## \uc0\u55357 \u57056 \u65039  Tech Stack & Dependencies\
\
* **Core Libraries:** `Python 3.10+`, `numpy`, `pandas`, `matplotlib`\
* **Classical NLP:** `nltk`, `spacy`, `scikit-learn`, `gensim`\
* **Deep Learning & Transformers:** `torch`, `transformers`, `bertopic`\
\
---\
\
## \uc0\u55357 \u56960  Getting Started\
\
1. **Clone the repository**\
   ```bash\
   git clone https://github.com\
   cd Natural_Language_Processing\
   ```\
\
2. **Install core dependencies**\
   ```bash\
   pip install nltk spacy scikit-learn torch transformers bertopic matplotlib pandas numpy openpyxl\
   ```\
\
3. **Launch Jupyter / VS Code**\
   Open any weekly notebook or `Assignment_The Evolution of NLP.ipynb` and run the cells sequentially.\
\
---\
\
## \uc0\u55357 \u56420  Author\
\
* **Anil Ghatge**\
* M.S. Program \'96 BITS Pilani\
}