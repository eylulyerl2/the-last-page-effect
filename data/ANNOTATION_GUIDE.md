# Ending Type Annotation Guide

Ground-truth labels for `book_labels.csv`. Every book must be labeled using the
definitions below so that the labeling is consistent and reproducible.

## Labels

| Label | Definition | Example signals |
|---|---|---|
| `happy` | Main conflict resolved positively; protagonist ends in a clearly better state | reunion, victory, wedding, rescue |
| `sad` | Ends in loss, death, defeat or permanent separation with no meaningful consolation | death of protagonist/love interest, tragedy |
| `bittersweet` | Mixed outcome: significant loss AND significant gain/hope | sacrifice that saves others, growth through loss |
| `open` | Deliberately unresolved; the reader cannot determine the outcome | cliffhanger, ambiguous final scene |

## Columns

- **book_id** — Goodreads book_id from the UCSD dataset (fill after matching titles)
- **title** — book title (for human readability)
- **ending_type** — one of: happy / sad / bittersweet / open
- **confidence** — high / medium / low (low-confidence books may be excluded in a sensitivity analysis)
- **source** — how the label was determined: `read` (annotator read the book),
  `wikipedia` (plot summary), `curated_list` (e.g. published "saddest endings" lists)
- **notes** — anything ambiguous, e.g. disputed endings

## Rules

1. Label the ending of the **story**, not the reader's enjoyment.
2. For series, label the specific book, not the series as a whole.
3. If a book could be two categories, prefer `bittersweet` over forcing happy/sad,
   and record the ambiguity in `notes` with `confidence=medium` or `low`.
4. Aim for a roughly balanced set: ~25 books per category.
5. Only include books with `language_code = eng` and a high `ratings_count`
   in the UCSD dataset (threshold decided during data collection).
