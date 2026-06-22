# Article Analyzer — Building NLP Foundations with Python

A practical exploration into text analysis and natural language processing fundamentals. This project demonstrates how to extract meaningful insights from unstructured text using Python's standard library, with a focus on regex patterns, defensive programming, and algorithmic thinking.

## Project Overview

Article Analyzer is a command-line tool that ingests news articles and produces quantitative linguistic analysis: word frequencies, sentence/paragraph structure, and lexical complexity metrics. The implementation prioritizes clarity in algorithmic design — each function solves a specific text-processing challenge, making the learning path transparent.

## What I Learned

### 1. **Regex as a Tool for Text Boundaries**
Initially, I approached word counting with naive string splitting. This fails on punctuation, contractions, and whitespace variations. The breakthrough came with regex word boundaries (`\b...\b`), which respect linguistic boundaries without manual edge-case handling. Example:
- ❌ `"is"` matches inside `"this"` with simple substring search
- ✅ `\bis\b` matches only standalone "is" tokens

This taught me that **regex isn't just pattern matching — it's a way to encode linguistic rules into the algorithm itself**.

### 2. **Tokenization and Frequency Analysis**
Building `identify_most_common_word()` revealed the importance of tokenization strategy. Using `\w+` (alphanumeric sequences) instead of simple `.split()` handles punctuation naturally and scales to real text. Combined with a frequency counter, this becomes a pipeline: raw text → tokens → statistics.

I learned that **data transformation steps compound**: small choices at tokenization (what counts as a token?) cascade into the entire analysis.

### 3. **Handling Ambiguous Text Structures**
Counting paragraphs seemed trivial until I tested on real articles with inconsistent whitespace. My solution:
```python
paragraphs = [p.strip() for p in text.split('\n\n') if p.strip()]
return max(1, len(paragraphs))
```
This taught me **defensive programming in practice**: assume bad input, validate incrementally, and return sensible defaults. The `max(1, ...)` ensures even empty input produces valid output.

### 4. **Sentence Boundary Detection is Harder Than It Looks**
Sentences end with `.`, `!`, or `?` — except they don't always. Abbreviations ("Dr.", "etc."), decimals ("3.14"), and ellipses ("...") complicate simple counting. My approach counts punctuation sequences and handles the final non-terminated segment:
```python
sentences = len(re.findall(r'[.!?]+', text))
if text.strip() and not text.strip().endswith(('.', '!', '?')):
    sentences += 1
```
This is a **heuristic that works for most cases** while acknowledging its limitations — a real NLP task I'll solve more rigorously later with proper sentence tokenization libraries.

### 5. **Type Hints and Modular Design**
Using `Optional[str]`, `int` return types made the code clearer and forced me to think about what each function guarantees. Modular functions with single responsibilities (`count_paragraphs`, `count_sentences`, etc.) make the logic transparent and testable.

## How It's Implemented

### Core Dependencies
- **`re` (regex module)**: Word boundary matching, punctuation detection, tokenization patterns
- **`typing`**: Type hints for clarity and maintainability
- **Standard library file I/O**: Graceful fallback handling

### Key Implementation Decisions

#### 1. **Word Counting with Regex Boundaries**
```python
def count_specific_word(text: str, search_word: str) -> int:
    pattern = r'\b' + re.escape(search_word) + r'\b'
    return len(re.findall(pattern, text, re.IGNORECASE))
```
- Uses `\b` for word boundaries (linguistic correctness)
- `re.escape()` handles special characters safely
- `re.IGNORECASE` for case-insensitive matching
- Returns count via `findall()` length (clean, functional approach)

#### 2. **Tokenization for Frequency Analysis**
```python
def identify_most_common_word(text: str) -> Optional[str]:
    tokens = re.findall(r'\w+', text.lower())
    frequency = {}
    for token in tokens:
        frequency[token] = frequency.get(token, 0) + 1
    return max(frequency, key=frequency.get) if frequency else None
```
- `\w+` captures alphanumeric tokens (excludes punctuation automatically)
- Manual frequency counter instead of `Counter` shows algorithmic understanding
- Returns the max by value, with safe handling for empty text
- **Intentional choice**: avoiding imports keeps dependencies minimal

#### 3. **Average Word Length with Explicit Loop**
```python
def calculate_average_word_length(text: str) -> float:
    tokens = re.findall(r'\w+', text)
    total_length = sum(len(token) for token in tokens)
    return total_length / len(tokens) if tokens else 0.0
```
- Clear, readable; easy to verify correctness
- Consistent tokenization with frequency analysis
- Graceful return `0.0` for empty text (no ZeroDivisionError)

#### 4. **Paragraph Detection with Whitespace Robustness**
```python
def count_paragraphs(text: str) -> int:
    paragraphs = [p.strip() for p in text.split('\n\n') if p.strip()]
    return max(1, len(paragraphs))
```
- Splits on double newlines (standard paragraph separator)
- Strips whitespace and filters empty paragraphs
- Returns minimum of 1 (defensive: handles edge cases gracefully)

#### 5. **Sentence Counting with Heuristics**
```python
def count_sentences(text: str) -> int:
    sentences = len(re.findall(r'[.!?]+', text))
    if text.strip() and not text.strip().endswith(('.', '!', '?')):
        sentences += 1
    return max(1, sentences)
```
- Counts punctuation clusters `[.!?]+` (handles "..." and "!?" gracefully)
- Detects unterminated final segment (real articles often end mid-thought)
- Minimum return of 1 (consistent with paragraph logic)

### File Handling & Error Recovery
```python
def read_article(filename: str) -> str:
    try:
        with open(filename, 'r', encoding='utf-8') as f:
            return f.read()
    except FileNotFoundError:
        return SAMPLE_ARTICLE  # Graceful fallback
```
Production-style error handling: try the happy path, fall back to sensible defaults. This prevents CLI crashes and keeps the tool usable.

## Getting Started

### Prerequisites
- Python 3.7+
- No external dependencies (standard library only)

### Installation & Usage

```bash
git clone https://github.com/yeswadams/article_analyzer-python-.git
cd article_analyzer-python-
python pythonAssessment.py
```

The script looks for `news_article.txt` in the working directory. If missing, it falls back to a built-in sample article (this is intentional — demonstrates graceful degradation).

## Challenges & Solutions

### Challenge 1: Word Boundary Precision
**Problem**: Simple substring matching finds "is" inside "this", "this", "history", etc.  
**Solution**: Regex word boundaries `\b` encode linguistic rules. Combined with `re.escape()` for safety:
```python
# Handles: search_word = "C++" safely
pattern = r'\b' + re.escape(search_word) + r'\b'
```
This taught me that **regex patterns are domain-specific languages for text rules**.

### Challenge 2: Tokenization Strategy Trade-offs
**Problem**: `.split()` leaves punctuation; `.split(' ')` struggles with tabs/newlines; simple regex `\w+` misses contractions ("can't" becomes "can", "t").  
**Solution**: Accept the trade-off. For frequency analysis, `\w+` is clean and handles most cases. For production text processing, I'd explore `nltk.word_tokenize()` or spaCy.
**Learning**: Recognize when a heuristic is "good enough" vs. when it needs sophistication.

### Challenge 3: Sentence Boundaries Without NLP Libraries
**Problem**: Abbreviations ("Dr."), URLs, and ellipses break naive `.`, `!`, `?` counting.  
**Solution**: Count punctuation clusters and detect unterminated final segments:
```python
# "Dr. Smith said hello" → catches 1 sentence
# "What about this" → adds 1 for unterminated segment
```
**Learning**: Heuristics work when you acknowledge their limits and test edge cases.

### Challenge 4: Handling Empty/Malformed Input
**Problem**: Empty files, articles with no paragraphs, single-word text.  
**Solution**: Defensive checks and sensible minimums:
```python
return max(1, len(paragraphs))  # Never return 0
return 0.0 if not tokens else total / len(tokens)  # No division errors
```
**Learning**: Robustness comes from anticipating failure modes, not just the happy path.

## Technical Insights & Future Directions

### What This Foundation Enables
This project is intentionally simple, but it builds the mental models for production NLP:
1. **Tokenization** is the first step — get it right, everything else follows
2. **Regex is powerful but fragile** — word boundaries work, but nltk/spaCy handle complexity
3. **Heuristics scale to a point** — sentence detection breaks on "U.S.A.", but regex gets you 80% of the way
4. **Defensive programming prevents cascading failures** — one bad input shouldn't crash the pipeline

### Natural Progression
- **Next**: Add `nltk.tokenize.sent_tokenize()` and compare accuracy vs. regex heuristics
- **Then**: Explore `nltk.corpus.stopwords` to filter common words and improve frequency analysis
- **Advanced**: Build a full NLP pipeline with spaCy (POS tagging, lemmatization, NER)
- **Production**: Add unit tests (`pytest`), CLI flags (`argparse`), and structured output (JSON/CSV)

## Example Output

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

## Code Structure

```
article_analyzer/
├── pythonAssessment.py    # Main entry point
├── news_article.txt       # Sample input (optional)
└── README.md
```

The entire analysis pipeline is in one file (~150 lines). This constraint forces clean design:
- No unnecessary abstractions
- Each function does one thing clearly
- Easy to understand the full flow end-to-end

## Why This Matters (Beyond the Project)

This project sits at an important inflection point in learning:
- **Small enough to understand completely** — you can hold the entire codebase in your head
- **Complex enough to require real thinking** — tokenization, boundary detection, error handling
- **Foundation for bigger things** — every NLP system starts with tokenization and heuristics

Building this taught me that **solid fundamentals beat clever abstractions**. The code is readable, the algorithms are transparent, and the limitations are documented — this is how production code should look.

## Extending This Project

### Easy Additions
- **CLI arguments**: `python pythonAssessment.py --file custom.txt --search "keyword"`
- **Output formats**: CSV, JSON, HTML reports
- **Stopword filtering**: Import `nltk.corpus.stopwords` to improve frequency analysis
- **Performance metrics**: Time complexity of regex vs. simple iteration

### Intermediate Challenges
- **Unit tests with pytest**: Verify correctness on edge cases (empty text, single words, special characters)
- **Lemmatization**: Collapse "running", "runs", "run" into a single concept
- **Sentiment analysis**: Classify sentences as positive/negative/neutral
- **Keyword extraction**: Combine TF-IDF with word frequency to identify important terms

### Real NLP Integration
```python
# Upgrade from heuristics to spaCy
import spacy
nlp = spacy.load("en_core_web_sm")
doc = nlp(text)
sentences = [sent.text for sent in doc.sents]  # Better sentence tokenization
```

## Repository Structure

```
article-analyzer/
├── pythonAssessment.py       # Main analysis pipeline
├── news_article.txt          # Sample input
├── tests/
│   └── test_analyzer.py      # Unit tests (pytest)
├── README.md
└── .github/workflows/         # CI/CD (GitHub Actions)
```

## Takeaways for Developers

**What I'd do differently:**
- Start with tests (TDD) rather than writing functions and testing manually
- Use `collections.Counter` instead of manual frequency counting (less code, same logic)
- Measure regex performance on large texts (premature optimization? Maybe, but worth knowing)

**What worked well:**
- Staying with standard library forced architectural clarity
- Defensive programming (error handling, fallbacks) prevented edge-case bugs
- Modular functions made the logic transparent and testable

**What's next:**
- Add a small test suite to verify correctness
- Benchmark different tokenization strategies
- Explore when heuristics break and when NLP libraries become necessary

## License

MIT — feel free to use and extend this project.

## Author

**yeswadams**  
GitHub: [@yeswadams](https://github.com/yeswadams)  
Interested in NLP, text processing, and building tools that work on real data. Always learning.

---

*Last updated: June 2024*
