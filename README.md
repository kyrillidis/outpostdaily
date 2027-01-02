# Outpost

![Built with Node.js](https://img.shields.io/badge/Node.js-20+-brightgreen)
![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-black)

An autonomous daily briefing on **cybersecurity, modern warfare technology, geodata and geopolitics**, built only from open sources. Every headline links to its source; AI is used only to write short summaries and one "learn today" concept per domain.

**Live site:** [outpostdaily.com](https://www.outpostdaily.com)

Going live (Search Console, AdSense, newsletter): see [docs/LAUNCH.md](docs/LAUNCH.md) and run `node src/launch.mjs`.

## Quick Start

Prerequisites: Node.js 20+

```bash
# Clone the repository
git clone https://github.com/kyrillidis/outpostdaily.git
cd outpostdaily

# Install dependencies
npm install

# Build the static site into dist/
npm run build

# Preview locally
npx serve dist
# or: python3 -m http.server 3000 -d dist

# Run unit tests
npm test
```

To fetch fresh source feeds and compile a new edition locally:
```bash
# AI summaries require OPENAI_API_KEY; without it, feed snippets are used automatically
OPENAI_API_KEY="sk-..." npm run daily
```

## How it works

```mermaid
flowchart TD
  subgraph Ingestion ["1. Data Ingestion (GitHub Actions daily cron)"]
    A1["30+ RSS/Atom Feeds<br/>(Cyber, Warfare, Geopolitics)"]
    A2["CISA KEV Catalog"]
    A3["NVD Vulnerabilities"]
  end

  subgraph Processing ["2. Processing & Summarization"]
    B1["Keyword Relevance Filter"]
    B2["Cross-Outlet De-duplication"]
    B3["14-Day Memory Cache<br/>(data/cache.json)"]
    B4["OpenAI API (gpt-6-luna)<br/>Batched single call for novel items<br/>Strict number verification guards"]
  end

  subgraph Storage ["3. Versioned Edition Store"]
    C1["data/editions/YYYY-MM-DD.json"]
  end

  subgraph Builder ["4. Static Generator (src/render.mjs)"]
    D1["HTML Template<br/>(src/template.html)"]
    D2["Hashed Assets<br/>(app.[hash].css / js)"]
    D3["Crawlable Section Pages & Archive"]
    D4["Full-description RSS 2.0 Feed<br/>(dist/feed.xml)"]
    D5["Prioritized Sitemap<br/>(dist/sitemap.xml)"]
  end

  subgraph Distribution ["5. Delivery (Vercel CDN)"]
    E1["Edge Network Distribution<br/>(Immutable asset caching & stale-while-revalidate)"]
  end

  A1 & A2 & A3 --> B1 --> B2 --> B3 --> B4 --> C1
  C1 --> Builder
  D1 & D2 --> Builder
  Builder --> D3 & D4 & D5 --> Distribution
```

```
GitHub Actions (daily cron)
  └─ npm test        invariants: SEO, accessibility, CSP, image hygiene, size budgets, no secrets
  └─ npm run fetch   RSS/Atom feeds + CISA KEV + NVD  ->  data/editions/<date>.json   (+ ONE small AI call)
  └─ npm run build   data/editions/*.json + src/template.html  ->  dist/   (no network, no AI)
  └─ git push        commits data/
  └─ vercel deploy   publishes dist/ (needs the VERCEL_TOKEN secret)
```

The site build is pure, so an outage at a feed or at the AI provider can never break a deploy. If the AI call fails or no key is set, the edition still publishes using each feed's own snippet.

## Breaking watch (every 5 minutes)

`.github/workflows/breaking.yml` runs `src/breaking.mjs`, which reads the X accounts in `config/breaking.json` through a configured X search provider (one call per group with a ten-minute overlap), fast security RSS feeds, the ransomware.live victim feed and public forum listings. New items go to `data/breaking.json` (72-hour window) and appear on `/breaking/` and in a strip on the home page. The workflow commits and deploys only when something new arrived. Forum and leak-site entries are shown as **Unverified** claims: headline and link only, no leaked data.

For the X groups only, set `BLIPBIRD_API_KEY` in the environment running `node src/breaking.mjs`. This selects paid search per returned post, including overlaps and backfills. For scheduled runs, map the same secret to the collection step in your own workflow. Unset it to restore `TWITTERAPI_KEY` selection (the old service has shut down). Leave both unset to collect the other feeds alone.

Article thumbnails on stories are downloaded and resized at fetch time into `public/img/news/` (self-hosted, credited to the outlet).

## Data additions

- `data/editions/<date>.json` gains `analysis: { headline, paragraphs: [<=3], takeaways: [<=3] }` (same AI call; numbers guarded; reused when the call is skipped; absent if the model's text fails the guard).
- `data/darkweb.json` = `{ updated, items: [{ id, kind, source, url, published, headline, claim, context, advice: [2], verified: false }] }`, newest first, 14 days, max 40. Written by `src/darkweb.mjs` (one batched call for new forum/ransomware/darkweb-X claims; `url` is the original claim link; without a key `headline`/`claim` = title, `context` empty, `advice` []).

## Keeping AI usage minimal

- Feeds, ranking, de-duplication across outlets, and the CVE table are plain code — no AI.
- One batched call per day, only for items not already summarised (`data/cache.json`, 14-day memory). No new items → no call.
- Input is the headline plus 260 characters per item (~26 items); output is capped at 6,000 tokens at low reasoning effort. A typical run uses about 4,500 tokens, well under a cent per day.
- Default model is `gpt-6-luna`. Change it with the repository variable `OPENAI_MODEL` (Settings → Secrets and variables → Actions → Variables) — no code change.

## Accuracy guards

- Links, dates and sources come from the feeds; the model never writes a URL.
- The model is told to use only the supplied headline and snippet. Any number in its output that is not in the source text causes that AI text to be discarded in favour of the snippet.
- Stories covered by several outlets are merged and show every outlet.
- Feeds that fail are listed on the **Today & Learn** page instead of being hidden.

## Design and content

The look is documented in [`DESIGN.md`](DESIGN.md) and the product rules in [`PRODUCT.md`](PRODUCT.md).

| Where | What |
| --- | --- |
| `src/assets/app.css`, `app.js` | the whole stylesheet and the small, optional client script (hashed into `dist/assets/` at build) |
| `src/template.html` | the page shell; `src/render.mjs` fills it and writes every route, the sitemap and the RSS feed |
| `config/images.json` + `public/img/` | credited photographs shown behind the logo and header, one per page (public domain, CC0 or CC BY only) |
| `config/glossary.json` | plain-language definitions; also feeds each page's "Key terms" panel |
| `src/pages/*.html` | About, Methodology, Privacy and the Glossary introduction |

## Data sources and their terms

Every external source is listed, with its licence or terms and what Outpost may do with it, in [`docs/DATA-SOURCES.md`](docs/DATA-SOURCES.md). In short: news feeds and X posts are rewritten into short items that link to the original; the Dark web page also uses [RansomLook](https://www.ransomlook.io/) listings and [Have I Been Pwned](https://haveibeenpwned.com/) breaches (both CC BY 4.0, credited on the page). Sources whose terms forbid commercial or automated use (ransomware.live, darkwebinformer.com) are excluded through `excludeSources` in `config/breaking.json`; remove a name from that list only after a written agreement. Leak-site and forum screenshots are never collected or hosted.

## Adding sources

Edit `config/sources.json` (feeds, grouped by `cyber` / `warfare` / `geo`; general outlets get `"filter": true` so only items matching the `relevance` pattern are kept) or `config/toolbox.json` (OSINT tool links shown on the Toolbox page). The toolbox is seeded with well-known OSINT resources; to mirror the [OSINT4All](https://start.me/p/L1rEYQ/osint4all) start.me page, export it from start.me and add its links to `toolbox.json`.

## License

MIT
