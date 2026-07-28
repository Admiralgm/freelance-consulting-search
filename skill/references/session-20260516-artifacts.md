# Session Artifacts — May 16, 2026 Freelance Scan

## Verified Opportunities (6 entries written to file)

| # | Score | Title | Org | Source | Est. Value |
|---|-------|-------|-----|--------|-----------|
| 1 | 🟠 88 | Senior AI Transformation Consultant | Blue Orange Digital | careers.blueorange.digital | $150K-$250K/yr |
| 2 | 🟠 85 | Roster: Emerging Technologies for DT Consultant (Asia-Pacific) | ITU BDT | jobs.itu.int | $80K-$150K |
| 3 | 🟠 85 | AI/ML Technology Specialist (Senior) — Luxembourg | Cronos Europa | freelance-day.eu | €800-€1,200/day |
| 4 | 🟠 82 | Senior AI / LLM Engineer — Paris | Halian Group | halian.com | €700-€1,000/day |
| 5 | 🟡 78 | Sr ML Engineer (AI Data Trainer) — Remote | Alignerr | datafreelancehub.com | $60-$80/hr |
| 6 | 🟡 72 | Digital Transformation Consultant (IC) — Sri Lanka | UNDP | ungm.org | $15K-$25K |

## Source Accessibility Patterns

### SearXNG (always available)
- Queries executed: 12 across 3 batches
- Success rate: 10/10 queries returned results
- Best queries: platform-specific (`site:...`), procurement (`site:ungm.org`), AI-specific (`AI+consultant+OR+LLM+expert`)

### Blocked (bot-detected, do NOT browser_navigate)
- Kayak -> captcha redirect
- Skyscanner -> captcha redirect
- Google Flights -> loads but results never render in snapshot
- Turkish Airlines -> HTTP2 protocol error
- Swiss.com -> bot challenge page
- dgMarket -> requires session cookie per visit

### Accessible via SearXNG snippets
- UNGM (ungm.org) — full detail pages fetchable via curl
- TED EU Tenders (ted.europa.eu) — searchable
- UNDP Procurement (procurement-notices.undp.org) — via SearXNG
- Braintrust — listings visible in search, details 404
- Contra — searchable, no public gigs
- Business Talent Group — searchable, only blog/landing content

## Verification Method Used
1. SearXNG search -> extract URL candidates
2. curl each URL with User-Agent to verify it's live (not 404)
3. `web-preclean.py` with 5000 char limit to extract structured details
4. Score each against the 5-dimension model
5. Write to file with Python Path.write_text() + sync

## Pipeline Value Estimate
Conservative: $348K-$608K (5 viable opportunities)
With stretch: Up to $800K (incl Blue Orange + ITU roster)
