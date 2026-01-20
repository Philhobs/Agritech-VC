# Researcher-to-startup “Company Likelihood” Engine

## Concept
A system that scores professors/labs by their probability of spawning a startup or licensing event in the next 12–24 months, using:

- publication momentum
- collaboration network centrality
- patent activity
- topical “hotness”
- institutional and co-author proximity to known founders

## APIs to Use (and What Each Contributes)

### Research + Works Graph
- **CORE API (Science & Math)**
  - Use: OA papers + metadata enrichment.
  - Note: CORE is free but rate-limited; registered orgs can get faster rates.

- **arXiv API (Science & Math)**
  - Use: early signals before journal publication (timing edge).

- **Crossref (Books)**
  - Use: DOI metadata, references, publisher/journal signals (good for linking entities).

### Patents (huge predictive signal)
- **PatentsView (Patent)**
  - Use: patent filings, assignees, inventor networks, tech classes.
  - Restriction: 45 requests/min per API key.

### Company formation / validation
- **OpenCorporates (Open Data)**
  - Use: detect incorporation events, director links (where coverage is good).

- **UK Companies House (Government)**
  - Use: strong UK incorporation validation (helpful for UK labs/spinouts).

### News / narrative
- **GNews / The Guardian (News)**
  - Use: detect “seed round”, “licensing deal”, “spinout launched”, “grant awarded” mentions.

### Strongly Recommended Extra API (not in the list)
- **OpenAlex (works/authors/institutions/citations, great for H-index & graphs)**
  - Why: built for H-index proxies, co-author graphs, institution links.
  - Restriction: API keys become required starting Feb 13, 2026; free key gives 100,000 credits/day (testing without key is tiny).

## Concrete Plan of Action (Very Practical MVP)

### Step 1: Pick a narrow wedge
Example wedge: “ETH/EPFL/UZH life-science labs likely to spin out within 18 months”.

### Step 2: Build the entity graph (the core asset)
Use OpenAlex (recommended) or CORE+Crossref if you refuse OpenAlex:

- Author ↔ works ↔ institution ↔ co-authors

Compute:
- publication velocity (last 12 months vs prior)
- citation acceleration (trend)
- co-author network size / centrality

### Step 3: Add patents
Query PatentsView for:
- lab PI name variants
- institution assignee
- co-inventor graph

Features:
- “first patent filed recently”
- “patent family growth”
- “new assignee entity appears”

### Step 4: Add company formation
Match inventor/author names to incorporations (OpenCorporates + Companies House for UK).

Even if matching is imperfect, this becomes training labels later.

### Step 5: Add “market pull”
News queries for PI/lab keywords + “startup / seed / licensing / spinout”.

Score narrative signals.

### Step 6: Output
For each PI/lab:
- “Spinout likelihood: 0–100”
- Top 5 drivers (patent spike, hot topic, new coauthor cluster, etc.)
- “Watchlist events”: new patent filed, new preprint, new grant mention.

## Monetization
Sell as a B2B intelligence tool:
- corporate venture (Roche/Novartis-style)
- university tech transfer offices
- deep tech funds

Pricing model: per seat + premium “alerts”.

## Reality Check
This is realistic if you accept:
- name disambiguation is hard (you’ll need heuristics)
- “ground truth” is sparse (start rule-based, then learn)
- you’ll need one strong backbone dataset (OpenAlex is the cleanest path)
