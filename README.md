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

## Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/CodeWithDks/NLP.git](https://github.com/CodeWithDks/NLP.git)
   cd NLP