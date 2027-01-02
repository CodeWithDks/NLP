# NLP

Natural Language Processing notes, experiments, and hands-on Jupyter notebooks.

## Repository Structure

### `Text-preprocessing/`

Core text preparation and normalization notebooks and mini projects:

- `1_Text_Cleaning.ipynb` — Cleaning raw text by removing noise, unwanted characters, and formatting artifacts
- `2_Sentence_Segmentation.ipynb` — Splitting text into individual sentences
- `3_Tokenization.ipynb` — Breaking text into smaller units such as words or subwords
- `4_Stopword_Removal.ipynb` — Filtering out high-frequency, low-signal words
- `5_Stemming.ipynb` — Reducing inflected or derived words to a root form via rule-based heuristics
- `6_Lemmatization.ipynb` — Mapping words to their dictionary base form (lemma) using morphological/lexical context
- `7_Text_Normalization.ipynb` — Standardizing casing, punctuation, numbers, and variant forms
- `8_Regular_Expressions.ipynb` — Pattern matching, extraction, and text manipulation with regex
- `Mini_Project.ipynb` — Customer Review Text Preprocessor combining regex cleaning, tokenization, negation-preserving stopword filtering, and POS-tagged lemmatization

### `Linguistic-foundations/`

Core linguistic analysis, grammatical structure notebooks, and pipeline mini projects:

- `1_Morphology.ipynb` — Exploring word formation, morphemes, affixes, and inflectional/derivational structure
- `2_Syntax.ipynb` — Analyzing sentence structure, constituency, and grammatical rules
- `3_Semantics.ipynb` — Examining meaning representation, lexical semantics, and logical interpretation
- `4_Part_of_Speech_(POS)_Tagging.ipynb` — Assigning grammatical categories (nouns, verbs, adjectives, etc.) to tokens in context
- `5_Named_Entity_Recognition.ipynb` — Identifying and classifying real-world entities such as people, organizations, and locations
- `6_Dependency_Parsing.ipynb` — Modeling grammatical relationships and head-dependent links between words
- `7_Chunking_(Shallow Parsing).ipynb` — Grouping tokens into non-overlapping syntactic phrases such as noun or verb chunks
- `8_Word_Sense_Disambiguation_(WSD).ipynb` — Determining the intended sense of polysemous words based on surrounding context
- `Mini_Project.ipynb` — End-to-end Customer Support Ticket & Review Analyzer integrating text cleaning, tokenization, morphology/lemmatization, POS/NER/chunking/dependency parsing, Word Sense Disambiguation, and semantic routing

### `Text-representation-and-language-modeling/`

Vectorization, statistical text representation, feature-weighting, and embedding notebooks:

- `1_One_Hot_Encoding.ipynb` — Representing tokens and vocabulary terms as sparse binary indicator vectors
- `2_Bag_of_Words.ipynb` — Converting documents into fixed-length term-frequency vectors ignoring word order
- `3_N_grams.ipynb` — Capturing local word sequences and multi-token context (unigrams, bigrams, trigrams)
- `4_TF_IDF.ipynb` — Weighting terms by corpus-level rarity to highlight discriminative words across documents
- `5_Word_Embeddings.ipynb` — Mapping tokens into dense continuous vector spaces that capture semantic similarity
- `6_Word2Vec.ipynb` — Learning distributed word embeddings using CBOW and Skip-gram architectures
- `7_GloVe.ipynb` — Learning word vectors from global co-occurrence statistics using GloVe
- `8_Sentence_Embeddings.ipynb` — Representing entire sentences as dense vectors for semantic similarity
- `9_NGram_Language_Models.ipynb` — Estimating sequence probabilities and next-word predictions using N-gram language models
- `Mini_Project_FAQ_Search.ipynb` — Semantic FAQ search mini project matching user queries to relevant answers

### `Traditional-NLP-and-machine-learning/`

Classical machine learning and probabilistic NLP notebooks:

- `1_Naive_Bayes.ipynb` — Probabilistic text classification using Naive Bayes models
- `2_Text_Classification.ipynb` — End-to-end supervised text classification pipeline and evaluation
- `3_NLP_Evaluation_Metrics.ipynb` — Evaluating NLP models using accuracy, precision, recall, F1-score, and confusion matrices
- `4_Sentiment_Analysis.ipynb` — Classifying text polarity (positive, negative, neutral) using traditional NLP and machine learning techniques
- `5_Text_Similarity.ipynb` — Measuring similarity between text documents using metrics such as cosine similarity and Jaccard similarity
- `6_Keyword_Extraction.ipynb` — Extracting salient keywords and keyphrases from text using statistical and ML approaches
- `7_HMM.ipynb` — Modeling sequential observations and latent states with Hidden Markov Models (HMM)
## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/CodeWithDks/NLP.git](https://github.com/CodeWithDks/NLP.git)
   cd NLP