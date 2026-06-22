# Article Analyzer — Lightweight Python NLP Tool

A compact, recruiter-friendly Python project demonstrating practical text-analysis skills for news articles. Built for clarity and CodeGrade-friendly grading, this repository showcases string processing, regex, basic NLP heuristics, file I/O, and clear output formatting — all in a single, easy-to-run script.

Why this project is recruiter-worthy
- Demonstrates core developer skills: Python, regex, text processing, modular functions, and clear CLI output.
- Shows production-adjacent practices: fallback handling, defensive programming, and simple validation.
- Highlights ability to deliver measurable outputs (paragraph/sentence counts, average word length, most common words) useful in content pipelines, analytics, or product prototyping.

Key features
- Count occurrences of a specific word (case-insensitive, whole-word matching).
- Identify the most common alphanumeric word in the article.
- Compute average word length (excludes punctuation).
- Count paragraphs (robust to extra whitespace) and sentences (handles ., !, ?).
- Safe file ingestion with graceful fallback sample text.
- Clear, recruiter-friendly textual report printed to stdout.

Tech stack & skills
- Python 3.x
- Standard library only: re, typing
- Concepts: regex, tokenization, string manipulation, file handling, defensive programming, CLI-friendly output

Getting started (quick)
1. Clone the repo:
   git clone https://github.com/yeswadams/article_analyzer-python-.git
2. Run the main script:
   python pythonAssessment.py

The script attempts to read `news_article.txt` in the working directory. If the file is missing it falls back to a built-in sample article.

Example output
```
========================================
         TEXT ANALYSIS REPORT
========================================
Source: Fallback sample text (file missing)
----------------------------------------
Total Paragraphs:      3
Total Sentences:       5
Average Word Length:   5.01 characters
Most Common Word:      'the'
Frequency of 'Apple':  2
========================================
Verification: All checks passed successfully.
```

Core functions (what to look for)
- count_specific_word(text: str, search_word: str) -> int
  - Whole-word, case-insensitive counting via regex word boundaries.
- identify_most_common_word(text: str) -> Optional[str]
  - Lowercases tokens, counts alphanumeric tokens, returns highest frequency token.
- calculate_average_word_length(text: str) -> float
  - Tokenizes with \w+, sums lengths using a for loop, returns average.
- count_paragraphs(text: str) -> int
  - Splits on empty lines (handles whitespace-only lines); returns at least 1.
- count_sentences(text: str) -> int
  - Counts ., !, ? sequences and accounts for final non-terminated segment.

Why this is valuable for hiring managers
- Compact codebase you can review in under 5 minutes to assess code style and problem decomposition.
- Real task coverage: file ingestion, error handling, analytics output — all common in data and product engineering roles.
- Straightforward to extend (add stopwords, stemming, token filters, unit tests, CI).

Suggested next steps (to level it up)
- Add a requirements-free test suite (pytest) with unit tests for each function.
- Add CLI flags (argparse) for custom input file and search term.
- Add a small pre-commit + GitHub Actions workflow to run tests on push.
- Expand NLP: stopword removal, lemmatization (optional dependency), and CSV/JSON output modes.

Contributing
- Fork, add tests or features (CLI, outputs, unit tests), and create a PR. Keep changes small and focused.

License
- MIT (or choose your preferred permissive license)

Author / Contact
- yeswadams — https://github.com/yeswadams
- Include contact info or portfolio link here if you want to be contacted by recruiters.
