# TextGuard-AI

**Plagiarism detection built on classic data structures: hashing, winnowing, a bit-array filter and a min-heap, with a TF-IDF similarity check alongside.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

Comparing every phrase of one document against every phrase of another gets expensive as documents grow. TextGuard-AI hashes overlapping word groups, keeps a small set of fingerprints for the source document, and looks up the suspect document against them. The app is labelled **TextGuard Ultra** in the UI.

**Contents:** [Screenshots](#screenshots) · [Features](#features) · [How it works](#how-it-works) · [Data structures](#data-structures-and-complexity) · [Getting started](#getting-started) · [Examples](#example-results) · [Limitations](#limitations)

## Screenshots

**Input:** the source and suspect documents, with detection settings in the sidebar.

![Input screen with source and suspect text](docs/screenshots/01-input.png)

**Report:** scores, top repeated matches and the verdict for the texts above.

![Report showing scores, top five matches and a critical verdict](docs/screenshots/02-results.png)

## Features

- **Two inputs:** paste text or upload `.txt` files for the source and the suspect document.
- **Verbatim match score:** the share of source fingerprints that also appear in the suspect text.
- **Lexical similarity score:** TF-IDF cosine similarity, which ignores word order (shown as *Semantic Overlap*).
- **Top 5 repeated matches:** ranked by frequency with a min-heap.
- **Tunable detection:** shingle size `N` (2–10 words) and winnowing window `W` (2–10) from the sidebar.
- **Verdict:** a single summary of both scores.

## How it works

```mermaid
flowchart TD
    A[Source text] --> P1[Lowercase, strip punctuation, tokenize]
    B[Suspect text] --> P2[Lowercase, strip punctuation, tokenize]
    P1 --> S1[N-word shingles and polynomial hash]
    P2 --> S2[N-word shingles and polynomial hash]
    S1 --> W[Winnowing: minimum hash per window]
    W --> F[Fingerprint set and bit-array filter]
    S2 --> L[Look up each suspect hash]
    F --> L
    L --> H[Min-heap: top 5 matches]
    L --> V[Verbatim score]
    A --> T[TF-IDF cosine similarity]
    B --> T
    V --> R[Verdict]
    T --> R
```

1. **Preprocessing:** text is lowercased, punctuation is removed and the result is split into words.
2. **Shingling and hashing:** every run of `N` consecutive words is hashed with a polynomial (Rabin-Karp style) hash, base 131, modulo 1,000,000,007.
3. **Winnowing:** from each window of `W` consecutive source hashes, only the minimum is kept as a fingerprint.
4. **Filtering:** fingerprints are marked in a 1,000,000-slot bit array. Suspect hashes that miss it are rejected immediately; the rest are confirmed against the fingerprint set.
5. **Ranking:** a min-heap of size 5 keeps the most frequent matches.
6. **Scoring:**

| Verdict | Condition (checked in order) |
|---|---|
| Critical | Verbatim match above 25% |
| Warning | TF-IDF similarity above 60% |
| Authentic | Otherwise |

## Data structures and complexity

Here `n` is the number of words in a document, `L` the length of a shingle in characters, `M` the number of distinct matches and `K = 5`.

| Step | Structure / algorithm | Time |
|---|---|---|
| Shingle hashing | Polynomial hash, hash map from value to phrase | O(n · L) |
| Fingerprint selection | Sliding-window minimum (winnowing) | O(n · W) |
| Membership test | Bit array, then hash set | O(1) average per lookup |
| Top-K ranking | Min-heap | O(M log K) |

## Getting started

**Prerequisites:** Python 3.10 or newer.

```bash
git clone https://github.com/kanav-rvce/TextGuard-AI.git
cd TextGuard-AI

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

pip install -r requirements.txt
streamlit run textguard_app.py
```

The app opens at `http://localhost:8501`. Start it with `streamlit run`, not `python textguard_app.py`.

## Example results

Source text:

> Plagiarism detection compares a suspect document with a source document. Hashing converts each group of words into a number so that matches can be found quickly. Winnowing keeps only a few of these numbers as fingerprints.

Results with the default settings (`N = 4`, `W = 4`):

| Suspect text | Verbatim | TF-IDF | Verdict |
|---|---|---|---|
| Exact copy of the source | 100.0% | 100.0% | Critical |
| One sentence copied, one original sentence added | 38.5% | 31.7% | Critical |
| Same ideas, reworded and reordered | 0.0% | 47.6% | Authentic |
| Unrelated topic | 0.0% | 0.0% | Authentic |

The third row shows the main weakness: rewording is not caught.

## Tech stack

| Purpose | Technology |
|---|---|
| Web interface | Streamlit |
| Core engine | Python (`heapq`, `re`, sets and dictionaries) |
| Bit array | NumPy |
| Lexical similarity | scikit-learn (`TfidfVectorizer`, cosine similarity) |

## Project structure

```
TextGuard-AI/
├── textguard_app.py    # Detection engine, style helpers and Streamlit UI
├── requirements.txt    # Python dependencies
├── .streamlit/         # Theme configuration
├── docs/screenshots/   # Images used in this README
└── README.md
```

## Limitations

- **Paraphrasing:** TF-IDF compares shared words, not meaning, so synonyms and heavy rewording can pass as authentic.
- **Score direction:** the verbatim score is relative to the source. A short passage copied from a long source gets a low score.
- **Winnowing is one-sided:** only the source is fingerprinted; every suspect shingle is looked up.
- **Filter:** the bit array uses a single hash function rather than the several of a full Bloom filter, and in pure Python adds little speed over the set lookup. *Bloom Efficiency* is the count of lookups it rejected.
- **Hashing:** each shingle is hashed from scratch, not with a rolling update.
- **Input:** pairwise comparison of plain text only; UTF-8 is expected, and the TF-IDF stop-word list is English.
- **Thresholds** are illustrative and have not been evaluated on a labelled dataset. Treat results as a prompt for human review.

## Future work

Multiple hash functions for the filter, a true rolling hash, highlighting of matched passages, PDF and DOCX input, comparison against a corpus, embedding-based similarity for paraphrases, and automated tests.
