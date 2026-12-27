# Analysing natural language processing questions on Stack Overflow

Our team analysed over 27,000 Stack Overflow questions with accepted answers to find out where developers struggled with natural language processing (NLP). Implementation issues were the largest category, with 5,525 questions.

We used keyword patterns to identify familiar problems and compared two methods for discovering topics in a sample of 5,000 posts. Latent Dirichlet Allocation (LDA) allowed a question to cover multiple topics. K-means assigned each question to a single group.

## Project outcome

The saved collection and analysis notebooks contain 27,783 posts. The [group report](Assignment2_NLP_Report.pdf) lists 27,196 entries and provides the following summary. The repository does not explain the difference in counts.

- **27,196** Stack Overflow posts with accepted answers;
- posts from **January 1, 2010 to October 1, 2024**;
- **65** NLP-related collection tags;
- **1,142** distinct tags after collection;
- an average of **738 views** per question;
- a median accepted-answer time of **42 minutes**;
- `bert` as the most common secondary tag, appearing on **3,381** questions.

The project found that implementation questions dominate the knowledge base. Regex categorization identified:

| Category | Posts |
| --- | ---: |
| Implementation issues | 5,525 |
| Understanding issues | 582 |
| Text similarity | 680 |
| Tokenization | 233 |
| Stemming/lemmatization | 55 |
| Language identification | 36 |
| NLTK | 1,533 |
| spaCy | 1,247 |
| Hugging Face/Transformers | 713 |
| Gensim | 678 |
| Word2Vec | 650 |
| FastText | 135 |
| LDA/topic modeling | 189 |

LDA and K-means were each evaluated with 20 topics/clusters on a 5,000-post sample. LDA produced overlapping themes, which better represented documents containing several ideas, while K-means produced cleaner exclusive groupings. The final recommendation is a hybrid organizational strategy: regex for known categories and unsupervised models for broader thematic discovery.

## Approach

### 1. Data collection

`Data_Collection.ipynb` uses Stack Exchange API v2.3 to collect questions across 65 tags covering:

- core NLP tasks;
- libraries such as NLTK, spaCy, Gensim, and Hugging Face;
- classical methods such as TF-IDF and stemming;
- modern topics such as BERT, transformers, large language models, and Llama.

The collector retains questions with an answer accepted by the person who asked the question. For each post, the pipeline stores:

- title;
- question description;
- tags;
- accepted answer;
- view count;
- creation date;
- score;
- question ID;
- source tag used during collection.

The collector handles pagination, API back-off responses, per-tag iteration, checkpoint CSV files, duplicate removal, and final Parquet export.

### 2. Text preprocessing

`Assignment_2.ipynb`:

- removes HTML with Beautiful Soup;
- removes code snippets, URLs, punctuation, symbols, and numeric tokens;
- merges the title, description, and accepted answer while retaining section markers;
- lowercases text;
- removes NLTK English stopwords;
- tokenizes and lemmatizes text with NLTK.

The cleaned text is used for visualization, keyword matching, vectorization, and topic discovery.

### 3. Exploratory analysis

The project creates:

- a word cloud of common NLP terms;
- yearly post counts and average views;
- a bar chart of regex category frequencies;
- model-selection plots for LDA and K-means;
- a t-SNE comparison of LDA topics and K-means clusters.

The time-series analysis found that NLP post volume rose steadily and peaked around 2020, while average views per post declined as the amount of available content increased.

### 4. Regex categorization

Regular expressions inspect question titles and add Boolean category columns for:

- intent, such as implementation or conceptual understanding;
- tasks, such as similarity, tokenization, and language identification;
- libraries and models, such as spaCy, NLTK, BERT, Word2Vec, FastText, and LDA.

One post may belong to several regex categories.

### 5. LDA and K-means

The unsupervised pipeline uses:

- `CountVectorizer` for LDA;
- TF-IDF with normalization for K-means;
- perplexity and topic coherence for LDA evaluation;
- silhouette score, Davies-Bouldin index, Calinski-Harabasz index, and inertia for K-means evaluation;
- t-SNE for two-dimensional comparison.

The metrics did not identify one universally best cluster count. Twenty topics/clusters were selected as a practical balance and to make the LDA and K-means outputs directly comparable.

## Repository contents

| File | Purpose |
| --- | --- |
| `Assignment2_NLP_Report.pdf` | Final report with collection design, analysis, results, and references |
| `Data_Collection.ipynb` | Stack Exchange API collection, checkpointing, deduplication, and Parquet export |
| `Assignment_2.ipynb` | Preprocessing, visualization, regex categories, LDA, K-means, evaluation, and t-SNE |

## Running the project

### Requirements

Use Python 3 with:

```text
pandas
numpy
requests
python-dotenv
pyarrow
beautifulsoup4
nltk
scikit-learn
matplotlib
seaborn
wordcloud
```

Download the required NLTK resources before preprocessing:

```python
import nltk
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("wordnet")
```

### Data collection

1. Create a `.env` file containing `API_KEY=<your Stack Exchange API key>`.
2. Run `Data_Collection.ipynb`.
3. The notebook writes tag-level checkpoint files under `nlp_stackoverflow_data/`.
4. It combines and deduplicates those files into `nlp_stackoverflow_all_combined.parquet`.

Collection can take multiple sessions because of API quotas and back-off limits.

### Analysis

Place `nlp_stackoverflow_all_combined.parquet` beside `Assignment_2.ipynb`, then run the analysis notebook from top to bottom.

The dataset is not committed to this repository, so it must be generated with the collection notebook or supplied separately.

## Limitations

- Accepted answers are community-validated, not guaranteed to be current or objectively correct.
- Keyword rules miss semantically similar questions phrased in unexpected ways.
- K-means forces each post into one cluster even when it covers several subjects.
- LDA topics require manual interpretation and may overlap substantially.
- The collection reflects Stack Overflow participation and its historical biases.
- Topic results depend on preprocessing, sampling, vocabulary limits, and chosen model parameters.

## Contributors

- Adithya Chandrakanth Patil
- Chandra Sekar Putta
- Kshitij Desai

Completed for Applied Natural Language Processing at the University of Adelaide, April 2025.
