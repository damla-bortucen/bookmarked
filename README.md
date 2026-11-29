<p align="center">
  <img alt="header" src="https://shieldcn.dev/header/grid.svg?title=BookMarked&subtitle=Find+your+next+read+by+describing+it.&size=wide&border=false&bg=f7f4ef&titleColor=292522&subtitleColor=716a63&font=serif" />
</p>

<p align="center">
  <a href="https://github.com/damla-bortucen/bookmarked/actions/workflows/ci.yml">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/ci/damla-bortucen/bookmarked.svg?workflow=ci.yml&branch=main&variant=secondary&size=sm&mode=dark" />
      <img alt="CI status" src="https://shieldcn.dev/github/ci/damla-bortucen/bookmarked.svg?workflow=ci.yml&branch=main&variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/damla-bortucen/bookmarked/commits">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/last-commit/damla-bortucen/bookmarked.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="Last commit" src="https://shieldcn.dev/github/last-commit/damla-bortucen/bookmarked.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/python-3.12-blue.svg?logo=python&variant=secondary&size=sm&mode=dark" />
    <img alt="Python 3.12" src="https://shieldcn.dev/badge/python-3.12-blue.svg?logo=python&variant=secondary&size=sm&mode=light" />
  </picture>
  <a href="https://github.com/damla-bortucen/bookmarked/blob/main/LICENSE">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/license/damla-bortucen/bookmarked.svg?variant=secondary&size=sm&mode=dark" />
      <img alt="License: MIT" src="https://shieldcn.dev/github/license/damla-bortucen/bookmarked.svg?variant=secondary&size=sm&mode=light" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://bookmarked-qktw.onrender.com"><strong>BookMarked</strong></a>
  &nbsp;·&nbsp;
  <a href="#setup">Run it locally</a>
  <br />
  <sub>Free hosting: outside UK daytime, the first load can take a minute.</sub>
</p>

## About

A semantic book recommendation engine. Describe the book you want in plain language -
*"a book to teach children about nature"* and it returns matching books by comparing
your phrasing against ~60k book descriptions in vector space. Or pick up to three books
you already love and get recommendations from the average of their vectors.

Built on the [Hardcover](https://hardcover.app) catalogue, stored in **Postgres +
pgvector**, served by **FastAPI + HTMX**.

https://github.com/user-attachments/assets/23bdfb9d-5306-4927-9473-6dbcee93bdd4

---

## Tech stack

| Layer | Stack |
| --- | --- |
| **Data & search** | Postgres + [pgvector](https://github.com/pgvector/pgvector) (books and embeddings in one table, HNSW index) · OpenAI `text-embedding-3-small` (512 dimensions) · [Hardcover](https://hardcover.app) GraphQL API (source catalogue) |
| **Backend** | Python 3.12 · FastAPI + Uvicorn · psycopg 3 (connection pool, named-parameter SQL) |
| **Frontend** | HTMX + Jinja2 (server-rendered fragments, no SPA) · Tailwind CSS (standalone CLI, no Node) |
| **Infrastructure** | Render (hosting) · Neon (managed Postgres) · GitHub Actions (tests, gated deploys, weekly catalogue refresh) |

---

## Architecture

```
Hardcover GraphQL API  ──▶  books (Postgres + pgvector)  ──▶  FastAPI + HTMX
```

One table holds every book and its embedding - no separate vector store. The
measurements behind these choices are in [NOTES.md](NOTES.md).

**Ingest** - [`data_ingest/hardcover.py`](data_ingest/hardcover.py) pages the full
Hardcover catalogue, keeping ~60k books with a description and **at least 25 readers**.
It upserts on Hardcover's ID, so re-running refreshes rows instead of duplicating them,
and splits Hardcover's tags into `genres`, `moods` and `content_warnings` arrays.

**Embed** - [`data_ingest/embeddings.py`](data_ingest/embeddings.py) represents each
book as `title / authors / description` and embeds it with `text-embedding-3-small` at
**512 dimensions**, down from the native 1536.

**Search** - [`app/recommender.py`](app/recommender.py) runs every search as **two
stages in one query** (SQL in [`app/queries.py`](app/queries.py)):

```sql
-- stage 1: nearest neighbours, via the HNSW index
WITH candidates AS (
    SELECT ..., 1 - (embedding <=> %(vec)s::vector) AS similarity
    FROM books
    WHERE (%(genre)s::text IS NULL OR genres @> ARRAY[%(genre)s]::text[])
    ORDER BY embedding <=> %(vec)s::vector
    LIMIT 200
)
-- stage 2: re-rank those 200 by meaning *and* readership
SELECT * FROM candidates
ORDER BY similarity + %(weight)s * ln(1 + users_count) DESC
LIMIT 8;
```

Reader counts span 25 → 18,341, so without the `ln()` popularity would swamp similarity
entirely; the log compresses that range into a nudge. Filtering in stage 1 means a genre
or mood narrows the candidate pool rather than shrinking the final eight.

**Find by books** averages the picked books' stored vectors and searches with the result,
excluding the picks from their own results.

**Web app** - [`app/main.py`](app/main.py) serves Jinja templates through FastAPI. Routes
return HTML fragments that [HTMX](https://htmx.org/) swaps into the page, so there's no
JavaScript bundle or SPA - just a Tailwind build for the CSS. Search by description with
optional genre and mood filters, or pick up to three books from a title typeahead;
results render as a cover gallery.

---

## Production

- **Gated deploys** - [`ci.yml`](.github/workflows/ci.yml) runs the tests on every pull
  request and on `main`, and the deploy job `needs` them. Render's auto-deploy is off
  ([`render.yaml`](render.yaml)), so a failing suite means no deploy at all, rather than
  a red build next to a broken live site. The tests run against the real database, and
  one checks that the 512-dimension setting agrees in all three places it's defined.
- **Weekly catalogue refresh** - [`refresh-catalogue.yml`](.github/workflows/refresh-catalogue.yml)
  re-runs ingest and embed every Sunday: a full re-fetch rather than an incremental
  sync, about 7 minutes end to end. A second job resets GitHub's 60-day inactivity
  timer, which would otherwise switch the schedules off.
- **No daytime cold starts** - Render's free tier sleeps after 15 idle minutes.
  An external pinger ([cron-job.org](https://cron-job.org)) hits the site every 5 minutes
  during UK daytime, which fits inside the free hours. It started life as a GitHub
  Actions schedule, but GitHub's cron is best-effort and ran 2 of ~150 daytime slots on
  its first day, hours apart. Keeping the app alive exposed a
  second problem: Neon drops idle database connections, and the long-running process
  held on to dead ones. The connection pool now checks each connection before use.

---

## Setup

You need Python 3.12, a Postgres with the `vector` extension, an OpenAI API key and a
[Hardcover](https://hardcover.app) API token.

<details>
<summary><strong>Run it locally</strong></summary>

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Create `.env` in the project root

```
DATABASE_URL=postgresql://user@localhost:5432/books
OPENAI_API_KEY=sk-...
HARDCOVER_TOKEN=...
```

Hardcover's token already includes the `Bearer ` prefix - don't add a second one, or you
get "Unable to verify token", which reads like an expired key.

To run the scheduled workflows on a fork, add the same three values as repository
secrets.

### 3. Create the table, load the catalogue, build the indexes

```bash
psql "$DATABASE_URL" -f db/schema.sql
python -m data_ingest.hardcover     # ~60k books, rate-limited to 60 req/min
python -m data_ingest.embeddings    # batches of 200; safe to interrupt and resume
psql "$DATABASE_URL" -f db/indexes.sql
```

Indexes come after the load: indexing 60k rows once is far cheaper than 60k incremental
updates, and a missing index only makes queries slow, never wrong.

### 4. Build the stylesheet and run

`static/css/tailwind.css` is generated and not committed, so a fresh clone has no CSS
until you build it. Get the Tailwind **v4.3.1** standalone CLI (the version pinned in
`render.yaml`) for your OS - swap `macos-arm64` for `macos-x64` or `linux-x64`:

```bash
curl -sSLo tailwindcss \
  https://github.com/tailwindlabs/tailwindcss/releases/download/v4.3.1/tailwindcss-macos-arm64
chmod +x tailwindcss
./tailwindcss -i static/css/input.css -o static/css/tailwind.css
uvicorn app.main:app --reload
```

While editing templates, run the build with `--watch` in a second terminal - Tailwind
only emits the classes it finds when it runs.

</details>

---

## Roadmap

- **Content-warning filter**: let readers exclude books by warning. The tags are already
  stored as an array, beside the genre and mood filters.
- **A personal TBR shelf**: save books to a reading list. The first feature that needs
  user accounts and writes; today the web app only reads.
- **API**: JSON endpoints for search and find-by-books, so other apps can use the
  recommender. The engine in `recommender.py` has no web dependency and already returns
  plain rows.

---

## Acknowledgements

Started from ["Build a Semantic Book Recommender with LLMs"](https://www.youtube.com/watch?v=Q7mS1VHm3Yw);
the data source, storage layer, and web app have since been rebuilt.

---

## License

MIT - see [LICENSE](LICENSE).
