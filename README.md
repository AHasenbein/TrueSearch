# TrueSearch

An LLM pipeline for pulling quantitative evidence out of scientific literature, with every extracted value tied back to the sentence it came from.

I built it for Nori Power, where we needed numbers like pyrolysis temperatures, biochar yields, feedstock prices and how much sargassum washes up in Florida, scattered across a large and inconsistent literature. Reading them by hand did not scale, and plain LLM summaries could not be trusted because there was no way to check where a number came from.

## Approach

- **Provenance first.** The model must return strict JSON (`metric`, `value`, `confidence_score`, `source_snippet`, optional `section`), validated with Zod. Each value carries the sentence the model says it copied from the source, and the prompt tells it to omit anything the text does not state.
- **Human in the loop.** Paper extractions are stored with a validation status, and the review UI shows each value beside its snippet so it can be approved, edited or rejected.
- **High-recall retrieval.** A metric query is expanded by an LLM into 5 to 8 variants with aliases and unit variants (with a deterministic fallback if no model is available), then run against Semantic Scholar, Crossref and targeted web sources, de-duplicated by DOI and title.
- **Deterministic normalization.** Prices and quantities are converted to USD per metric ton and tons by rule-based parsing with static FX rates, with no LLM involved. Each conversion records its own confidence and warnings, and summaries are weighted by extraction confidence × normalization confidence.
- **Resilience.** Gemini is the primary model, with automatic fallback to OpenRouter on rate-limit or quota errors.

## Limitations

- There is no benchmark of extraction accuracy yet (no labeled set measuring precision and recall against hand-extracted values). Human review is the current safeguard.
- The server does not yet check that `source_snippet` actually appears in the document text. That check would be cheap to add and would catch fabricated snippets automatically.
- Metric-search summaries are computed directly from model extractions and do not pass through the review queue.
- In metric search, papers are read from their title and abstract, and web sources from scraped HTML. Full-text extraction requires parsing a local PDF through GROBID.
- Normalization covers price and mass units with fixed exchange rates, and other metric families are stored as extracted.

## Architecture

1. **Ingestion (dual engine)**  
   - Primary: Semantic Scholar + Crossref search endpoints (`POST /api/ingest/semantic-scholar`, `POST /api/ingest/crossref`).  
   - Fallback: static HTML scrape (`POST /api/ingest/scrape`).

2. **Parsing**  
   - HTML: Cheerio-based article text extraction.  
   - PDF: GROBID full text (`POST /api/papers/:id/parse` with `mode: "grobid_pdf"` and `pdfPath`).

3. **AI extraction**  
   - Strict JSON array with `metric`, `value`, `confidence_score`, `source_snippet`, optional `section`.  
   - `POST /api/papers/:id/extract` uses **Google AI Studio (Gemini)** when `GOOGLE_AI_API_KEY` is set (see [AI Studio keys](https://aistudio.google.com/apikey)), default `GOOGLE_GEMINI_MODEL=gemini-2.0-flash`. If Google returns rate limits / quota errors, the server **falls back to [OpenRouter](https://openrouter.ai/)** when `OPENROUTER_API_KEY` is set. You can use only Google, only OpenRouter, or both for resilience.

4. **Storage**  
   - MongoDB collections `papers` and `extractions` with validation status.

5. **Dashboard**  
   - React + Tailwind (`web/`): table + side panel, Approve / Save edit / Reject.

6. **Metric search + aggregation**
   - `POST /api/search/runs` starts a staged search pipeline (query expansion -> literature discovery -> targeted web discovery -> extraction -> normalization).
   - `GET /api/search/runs/:id` returns live run state, including step statuses and source outcomes.
   - `GET /api/search/runs/:id/stream` streams progress events (SSE).
   - `POST /api/search/metric` remains as a compatibility shim that runs and returns a completed snapshot.
   - Price values are normalized to USD per metric ton when possible, with warnings/confidence when assumptions are needed.
   - Summary includes weighted average, min/max, normalized count, and weighted confidence.

## Quickstart

```bash
cp .env.example .env
# add GOOGLE_AI_API_KEY and/or OPENROUTER_API_KEY to .env
# add MONGODB_URI if you use MongoDB Atlas (otherwise default is local mongodb://127.0.0.1:27017/truesearch)
# Put `.env` in the **repo root** (same folder as `package.json`), not only inside `server/`.
docker compose up -d mongo grobid   # optional grobid until you parse PDFs
npm install
npm run dev
```

- API: `http://127.0.0.1:8787`  
- UI: `http://127.0.0.1:5173` (proxies `/api` to the server in dev)

### Example API flow

```bash
curl -s -X POST http://127.0.0.1:8787/api/ingest/semantic-scholar \
  -H 'Content-Type: application/json' \
  -d '{"query":"sargassum pyrolysis","limit":3}' | jq '.papers[0]._id'

# replace PAPER_ID
curl -s -X POST http://127.0.0.1:8787/api/papers/PAPER_ID/parse -H 'Content-Type: application/json' -d '{}'
curl -s -X POST http://127.0.0.1:8787/api/papers/PAPER_ID/extract -H 'Content-Type: application/json' -d '{}'
```

For PDFs, download the file locally then:

```bash
curl -s -X POST http://127.0.0.1:8787/api/papers/PAPER_ID/parse \
  -H 'Content-Type: application/json' \
  -d '{"mode":"grobid_pdf","pdfPath":"/absolute/path/to/paper.pdf"}'
```

### Metric search endpoint

```bash
curl -s -X POST http://127.0.0.1:8787/api/search/runs \
  -H 'Content-Type: application/json' \
  -d '{
    "metricQuery":"amount of sargassum that washes up in florida in tons",
    "maxPapers": 28,
    "webLimit": 12
  }'
```

Then poll:

```bash
curl -s http://127.0.0.1:8787/api/search/runs/RUN_ID
```

Run response includes:
- `steps[]` with status/message
- `sources[]` with red/green-compatible outcomes (`matched`, `no_match`, `failed`)
- `expandedQueries` used for higher-recall retrieval
- `normalizedSummary` for weighted aggregate

### Metric-search environment knobs

- `DEFAULT_METRIC_SEARCH_LIMIT` default batch size for `/api/search/metric`
- `DEFAULT_WEB_SEARCH_LIMIT` max targeted web candidates per run
- `PRICE_NORMALIZE_STRICT=true|false` strict mode requires explicit currency + unit
- `FX_USD_PER_*` static conversion rates used for deterministic currency normalization

## License

MIT. See [LICENSE](LICENSE).
