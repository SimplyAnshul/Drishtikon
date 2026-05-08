# Drishtikon

Drishtikon is a full-stack news analysis platform that turns a topic or social media link into a structured, multi-source view. It aggregates articles, labels source bias, extracts factual claims, groups consensus, and generates a neutral summary for quick comparison.

## Features

### Backend

- Multi-provider news aggregation (NewsData, GNews, Currents, NewsAPI) with deduplication.
- Bias labeling per source (LEFT/CENTER/RIGHT/UNKNOWN) with optional spectrum balancing.
- LLM claim extraction from article title + description with safe fallbacks.
- Consensus grouping using embeddings (sentence-transformers) with deterministic fallback.
- Neutral multi-source summary with time-budgeted fallbacks.
- Evidence-based verification summary for top claim groups (optional).
- Social link intake: detects YouTube, Instagram, TikTok, X/Twitter, Facebook, Reddit, LinkedIn URLs; extracts a factual claim or metadata; derives search queries; uses Supadata when configured and falls back to oEmbed/web metadata.
- Cached trending feed (General, War, Geopolitics).
- Admin API usage statistics endpoint.

### Frontend

- Analysis-first UI: summary, consensus chart, claim groups, and source list.
- Bias distribution bar, coverage details, and freshness indicator.
- Dark mode with persisted preference.
- Copy summary and export to PDF.
- Optional authentication and saved-articles library via Firebase.

## Tech Stack

### Frontend

- React 19 + Vite + TypeScript
- Tailwind CSS
- Axios
- React Router DOM

### Backend

- FastAPI
- Uvicorn
- python-dotenv
- Requests
- Pydantic

### ML

- sentence-transformers
- Pinecone (vector store)

## Architecture Overview

1) Frontend sends a query to `GET /search`.
2) Backend aggregates news from multiple providers, labels bias, and extracts claims.
3) Claims are grouped for consensus; a neutral summary is generated.
4) Response includes analytics and metadata for UI rendering.
5) If a social link is detected, the backend extracts a claim/metadata and derives the search query.

## Project Structure

```text
drishtikon/
|
|-- backend/
|   |-- .env
|   |-- app/
|   |   |-- main.py
|   |   |-- core/
|   |   |   |-- bias.py
|   |   |   |-- llm.py
|   |   |   |-- config.py
|   |   |   `-- vector_math.py
|   |   |-- routes/
|   |   |   |-- admin.py
|   |   |   |-- health.py
|   |   |   |-- search.py
|   |   |   `-- trending.py
|   |   `-- services/
|   |       |-- claim_extractor.py
|   |       |-- consensus.py
|   |       |-- embeddings.py
|   |       |-- news_aggregator.py
|   |       |-- social_claim_extractor.py
|   |       |-- summarizer.py
|   |       |-- vector_store.py
|   |       `-- verifier.py
|   |-- requirements.txt
|   |-- requirements-ml.txt
|   `-- run.py
|
|-- frontend/
|   |-- src/
|   |   |-- pages/
|   |   |   |-- Home.tsx
|   |   |   |-- Analysis.tsx
|   |   |   |-- Trending.tsx
|   |   |   |-- Login.tsx
|   |   |   |-- Profile.tsx
|   |   |   `-- AdminApiUsage.tsx
|   |   |-- components/
|   |   |   |-- Navbar.tsx
|   |   |   |-- ArticleCard.tsx
|   |   |   |-- SummaryCard.tsx
|   |   |   |-- ConsensusCard.tsx
|   |   |   |-- ClaimGroup.tsx
|   |   |   |-- BiasBar.tsx
|   |   |   `-- CoverageDetails.tsx
|   |   |-- lib/
|   |   |   |-- api.ts
|   |   |   |-- auth-context.tsx
|   |   |   |-- auth-store.ts
|   |   |   |-- firebase.ts
|   |   |   `-- saved-articles.ts
|   |   |-- App.tsx
|   |   `-- main.tsx
|   |-- index.html
|   |-- package.json
|   `-- tailwind.config.js
|
`-- README.md
```

## Setup

### 1) Backend environment variables

Create `backend/.env`.

Required for news aggregation (at least one provider key):

```env
NEWSDATA_API_KEY=your_key_here
GNEWS_API_KEY=your_key_here
CURRENTS_API_KEY=your_key_here
NEWSAPI_API_KEY=your_key_here
```

LLM features (claim extraction and summary):

```env
GROQ_API_KEY=your_key_here
GROQ_MODEL=llama-3.1-8b-instant
```

Optional settings:

```env
FRONTEND_ORIGIN=http://localhost:5173
UVICORN_RELOAD=false
NEWSDATA_BASE_URL=https://newsdata.io/api/1
NEWSDATA_TIMEOUT_SECONDS=10
NEWSDATA_PAGE_SIZE=10
NEWSDATA_DAILY_LIMIT=0
GNEWS_DAILY_LIMIT=100
CURRENTS_DAILY_LIMIT=600
NEWSAPI_DAILY_LIMIT=100
ADMIN_STATS_TOKEN=your_admin_token
SUPADATA_API_KEY=your_supadata_key_here
SUPADATA_BASE_URL=https://api.supadata.ai/v1
SUPADATA_TIMEOUT_SECONDS=20
SUPADATA_POLL_RETRIES=6
SUPADATA_TRANSCRIPT_MODE=auto
ENABLE_SEARCH_CACHE=true
SEARCH_CACHE_TTL_SECONDS=180
SEARCH_CACHE_MAX_ENTRIES=20
CLAIM_EXTRACTION_WORKERS=4
CLAIMS_ARTICLE_LIMIT=8
ANALYSIS_ARTICLE_LIMIT=15
SEARCH_SIZE_PER_PROVIDER=16
PROVIDER_TIMEOUT_SECONDS=5
SEARCH_LATENCY_BUDGET_SECONDS=9.5
SEARCH_MAX_QUERY_VARIANTS=2
SOCIAL_EXTRACTION_TIMEOUT_SECONDS=6.0
CLAIM_EXTRACTION_TIMEOUT_SECONDS=3.0
SUMMARY_TIMEOUT_SECONDS=2.5
CONSENSUS_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
WARMUP_EMBEDDINGS_ON_STARTUP=false
REQUIRE_FULL_SPECTRUM=false
CONSENSUS_CLAIMS_PER_ARTICLE=3
CONSENSUS_SIMILARITY_THRESHOLD=0.75
ENABLE_VERIFIER=true
VERIFICATION_LABEL=Verified Consensus
VERIFICATION_CLAIM_LIMIT=8
VERIFICATION_CACHE_TTL_SECONDS=900
VERIFICATION_EVIDENCE_LIMIT=3
VERIFICATION_SIMILARITY_THRESHOLD=0.58
VERIFIER_FAIL_OPEN=true
ENABLE_PINECONE=false
PINECONE_API_KEY=your_pinecone_key_here
PINECONE_INDEX_NAME=drishtikon-claims
PINECONE_NAMESPACE=claims
PINECONE_CLOUD=aws
PINECONE_REGION=us-east-1
PINECONE_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
PINECONE_EMBEDDING_DIMENSION=384
PINECONE_TOP_K=5
PINECONE_MATCH_THRESHOLD=0.82
PINECONE_QUERY_CLAIM_LIMIT=8
```

Important caps and performance notes:

- `NEWSDATA_PAGE_SIZE` is capped at 12 to reduce API credits.
- `CLAIMS_ARTICLE_LIMIT` is capped at 15 to control LLM latency and cost.
- `CONSENSUS_CLAIMS_PER_ARTICLE` is capped at 3 to keep consensus fast.
- `SEARCH_LATENCY_BUDGET_SECONDS` enforces a hard response-time budget.

### 2) Run the backend

```bash
cd backend
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python run.py
```

Optional ML dependencies (embeddings + Pinecone support):

```bash
pip install -r requirements-ml.txt
```

Backend URL: `http://localhost:8000`
Health check: `http://localhost:8000/health`

### 3) Frontend environment variables (optional)

Create `frontend/.env.local` when needed.

API base URL override:

```env
VITE_API_BASE_URL=http://localhost:8000
```

Firebase auth + saved articles:

```env
VITE_FIREBASE_API_KEY=your_key_here
VITE_FIREBASE_AUTH_DOMAIN=your_key_here
VITE_FIREBASE_PROJECT_ID=your_key_here
VITE_FIREBASE_STORAGE_BUCKET=your_key_here
VITE_FIREBASE_MESSAGING_SENDER_ID=your_key_here
VITE_FIREBASE_APP_ID=your_key_here
```

### 4) Run the frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

## API Endpoints

### `GET /health`

```json
{ "status": "ok" }
```

### `GET /search?q=<topic>`

- Accepts a plain topic string or a social media URL/text.
- When a social link is detected, the response includes `is_social_media_claim` and `social_media_data`.

Example:

```text
http://localhost:8000/search?q=india
```

Response highlights:

- `articles[]` with `bias`, `claims`, `provider`, and `image_url`.
- `summary`, `claim_groups`, `consensus`, and `verification`.
- `consensus_report` for reliability details.
- `coverage`, `providers`, and `performance` metadata.
- `pinecone` status when enabled.

### `GET /trending`

Returns cached sections: `general`, `war`, `geopolitics`.

### `GET /admin/api-usage`

- Requires header `x-admin-token` matching `ADMIN_STATS_TOKEN`.
- Returns provider key usage stats for NewsData, GNews, Currents, and NewsAPI.

## Roadmap

- Deepfake detection pipeline for media-based claims (planned).
- LLM fallback for unknown-source bias labeling.
- Claim deduplication and stronger cross-source matching.
- Topic normalization and source scoring improvements.
