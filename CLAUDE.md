# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

EPFL Course Recommender is a Streamlit application that helps EPFL students find relevant courses by matching job descriptions against the EPFL course catalog. It uses semantic search (sentence embeddings + BM25) and cross-encoder reranking to recommend courses from specific degree programs.

## Architecture

### Data Pipeline (3-stage process)

1. **URL Collection** (`scraper/scraper_urls.py`)
   - Scrapes study plan pages to extract course URLs
   - Filters for coursebook links containing 'fr'
   - Outputs: `data/urls_cours_2026.txt`

2. **Content Extraction** (`scraper/scraper_content.py`)
   - Fetches detailed course information from each URL
   - Extracts: title, content, study plan metadata (level, section, mandatory/optional)
   - Outputs: `data/cours_data_2026.json` (failures logged in `data/failed_urls_2026.txt`)

3. **Indexing** (`core/indexer.py`)
   - Reads `data/cours_data_2026.json` (`INPUT_FILE`, `core/indexer.py:11`)
   - Generates embeddings using `all-MiniLM-L6-v2` (same model as `core/database.py`)
   - Stores in ChromaDB at `<repo root>/epfl_cours_db`
   - Collection name: `cours_epfl`
   - Batch processing: 50 courses at a time

### Production deployment (Railway)

- Railway **Build Command**: `pip install -r requirements.txt && python -m core.indexer`
  (set in the Railway dashboard, not in the repo). The prod DB is therefore rebuilt at
  every build from **`data/cours_data_2026.json`** — this is the file that must be committed
  to update the site.
- `data/cours_data_final.json` is only a fallback: `core/database.py` reads it
  (`DATA_FILE`) when `epfl_cours_db/` does not exist at app start. Keep it **identical**
  to `cours_data_2026.json` (copy it after every rescrape).
- `epfl_cours_db/` is gitignored; it is never deployed through git.
- Start command (`Procfile`): `streamlit run streamlit_app.py`.

### Search Architecture (`app.py`)

The search uses a **hybrid retrieval + reranking** approach:

1. **Candidate Retrieval** (top_k * 2):
   - Dense retrieval: Semantic search via ChromaDB vector similarity
   - Sparse retrieval: BM25 keyword matching
   - Candidates merged via set union

2. **Program Filtering**:
   - Filters candidates by degree program (Bachelor/Master) and section
   - Matches against study plan metadata from scraped data
   - Determines if course is mandatory or optional for the program

3. **Reranking**:
   - CrossEncoder (`cross-encoder/ms-marco-MiniLM-L-6-v2`) scores (query, document) pairs
   - Returns top_k results sorted by reranker score

### Key Data Structures

**Course metadata** (stored in ChromaDB as JSON string):
```python
[
  {
    "level": "Bachelor" | "Master" | "Autre",
    "section": "Informatique" | "Génie civil" | ...,
    "isMandatory": True | False
  }
]
```

**PROGRAMMES dictionary** in app.py:
- Maps UI labels to (section_aliases, level) tuples
- Section aliases handle multilingual variations (e.g., "Informatique", "Computer Science")
- Used for filtering search results by degree program

## Running the Application

### Setup
```bash
# Activate virtual environment
venv\Scripts\activate  # Windows
source venv/bin/activate  # Unix

# Install dependencies (if not installed)
pip install streamlit sentence-transformers chromadb rank_bm25
```

### Running the app
```bash
streamlit run app.py
```

### Rebuilding the database

1. `scraper/scraper_urls.py` crawls from `START_URL` (https://edu.epfl.ch/) and discovers all study plans automatically
2. Run the pipeline:
```bash
cd scraper
python scraper_urls.py     # Generates data/urls_cours_2026.txt
python scraper_content.py  # Generates data/cours_data_2026.json
cd ..
cp data/cours_data_2026.json data/cours_data_final.json  # keep the fallback identical
python -m core.indexer     # Rebuilds ChromaDB locally (same command as Railway's build)
```

Note: `core/indexer.py` resolves its paths from `__file__`, so it works from any cwd.
To update production: commit `data/cours_data_2026.json` (and the identical `cours_data_final.json`) and push.

## Important Implementation Details

### Filtering Logic
- The filtering in `search_courses()` checks if ANY study plan in a course's metadata matches the target program
- Courses can appear in multiple programs (e.g., shared courses across sections)
- "🌐 Tout explorer" bypasses filtering (target_aliases = None)

### Metadata Handling
- Course metadata is stored as JSON string in ChromaDB (limitation: can't store nested dicts directly)
- Must use `json.loads()` when retrieving: `json.loads(meta.get('metadata', '[]'))`

### BM25 Implementation
- BM25 index is built from all documents at startup (cached via `@st.cache_resource`)
- Tokenization: Simple whitespace split (`doc.split()`)
- Search uses same tokenization: `query.split()`

### Score Display
- Reranker scores are unbounded (can be negative)
- UI converts to percentage using sigmoid: `1 / (1 + exp(-(score + 6)))`

## Known issues

- **Scraper truncates section names that wrap onto two lines.** On edu.epfl.ch the accordion
  title is sometimes `Management<br><span>technologie et entrepreneuriat 2026-2027 Master semestre 2</span>`.
  `scraper_content.py:54` computes `section_name = full_text.replace(span_text, "")`, which drops
  everything inside the `<span>`, so the Master "Management, technologie et entrepreneuriat" (MTE)
  is stored as **"Management"** (299 courses). Workaround: `SECTION_LANGUAGE_MAPPING` in
  `core/utils.py` maps MTE to `'Management'`. **If the scraper is fixed, fix that mapping too**
  (and re-index), otherwise MTE returns no courses. Other wrapped plan names may be truncated
  the same way (not audited).

## File Organization

```
.
├── app.py                    # Main Streamlit application
├── core/
│   ├── indexer.py           # ChromaDB indexing (Railway build step)
│   └── database.py          # Runtime DB loading + fallback init
├── scraper/
│   ├── scraper_urls.py      # URL collection
│   └── scraper_content.py   # Content extraction
├── data/
│   ├── urls_cours_2026.txt   # Collected course URLs
│   ├── cours_data_2026.json  # Scraped course data (SOURCE for Railway build)
│   └── cours_data_final.json # Fallback copy, keep identical
└── epfl_cours_db/           # ChromaDB storage (gitignored)
```

## Models Used

- **Embedder**: `all-MiniLM-L6-v2` (`core/indexer.py:42`, `core/database.py:70`; must stay identical in both)
- **Reranker**: `cross-encoder/ms-marco-MiniLM-L-6-v2` (cross-encoder for ranking)
- **BM25**: `rank_bm25.BM25Okapi` (keyword-based retrieval)

All models run on CPU (`device='cpu'`).
