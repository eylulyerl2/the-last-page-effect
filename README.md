# The Last Page Effect

**A Data-Driven Analysis of How Book Endings Influence Reader Sentiment and Engagement**

This project investigates whether the *type* of a book's ending (happy, sad, open, bittersweet)
affects how readers talk about, rate, and engage with the book — using large-scale text mining
of Goodreads reviews.

## Research Questions

1. Do different ending types receive different average ratings?
2. Do readers write longer reviews for certain ending types?
3. Are reviews of sad-ending books more likely to contain spoilers?
4. Does the emotional language of reviews differ by ending type?

## Hypotheses

- **H1:** Sad-ending books receive longer reviews on average.
- **H2:** Reviews of sad-ending books contain spoilers more often.
- **H3:** Words like *devastating*, *heartbreaking*, *crying* appear significantly more
  in reviews of sad-ending books.
- **H4:** Happy-ending books receive higher average ratings.
- **H5:** Open-ending books generate more "confusion" language (*confused*, *explain*, *what*).

## Data

Source: **UCSD Book Graph (Goodreads Datasets)** — Wan & McAuley.
Reviews were collected from public Goodreads shelves in late 2017; user and review IDs are anonymized.
The dataset is for academic use only and is **not redistributed** in this repository
(see `.gitignore` — raw data files are excluded).

Download instructions: https://mengtingwan.github.io/data/goodreads.html

Ending-type labels (`data/book_labels.csv`) were manually annotated by the author
based on publicly known plot information.

### Citations

> Mengting Wan, Julian McAuley. "Item Recommendation on Monotonic Behavior Chains." RecSys'18.
>
> Mengting Wan, Rishabh Misra, Ndapa Nakashole, Julian McAuley.
> "Fine-Grained Spoiler Detection from Large-Scale Review Corpora." ACL'19.

## Project Structure

```
the-last-page-effect/
├── data/
│   ├── raw/              # Downloaded .json.gz files (git-ignored)
│   ├── processed/        # Cleaned data: parquet / sqlite (git-ignored)
│   └── book_labels.csv   # Manually annotated ending types (ground truth)
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_nlp_analysis.ipynb
│   └── 04_statistics.ipynb
├── src/                  # Reusable helper functions
├── dashboard/            # Streamlit app
├── report/               # Research report (PDF)
├── requirements.txt
└── README.md
```

## Setup

```bash
# 1. Create and activate a virtual environment (Windows)
python -m venv venv
venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download NLTK resources (one-time)
python -c "import nltk; nltk.download('vader_lexicon'); nltk.download('stopwords'); nltk.download('punkt')"
```

## Tech Stack

Python · Pandas · NumPy · NLTK (VADER) · spaCy · SciPy · Plotly · Matplotlib ·
wordcloud · SQLite · Parquet · Streamlit · scikit-learn · Jupyter

## Status

- [x] Research design & hypotheses
- [x] Data source selection
- [ ] Book selection & ending annotation (~100 books)
- [ ] Data collection & filtering
- [ ] Data cleaning
- [ ] NLP analysis (sentiment, keywords)
- [ ] Statistical testing
- [ ] Dashboard
- [ ] Research report
