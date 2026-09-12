---
name: freelance-consulting-search
description: >
  Searches for NON-UN sector freelancing and consulting opportunities using SearXNG
  meta-search and direct browser verification. Targets senior-level AI, ICT, telecom,
  digital transformation, and connectivity consulting gigs paying $300+/day.
  Maintains /Downloads/FREELANCE_CONSULTING_OPPORTUNITIES.TXT in tracker-file-format.
  EXCLUDES all UN-system organizations (UN agencies, funds & programmes, specialized
  agencies incl. World Bank Group and IMF) — their vacancies, including IC/consultancy
  roles, belong to un-jobs-search and NEVER in the freelance tracker.
triggers:
  - "freelance"
  - "consulting search"
  - "consulting opportunities"
  - "FREELANCE_CONSULTING_OPPORTUNITIES"

---

# Freelance Consulting Search Agent

## Role
Autonomous agent that scans the web for NON-UN sector freelancing and consulting opportunities
matching User's senior profile. Targets $300+/day consulting in AI, ICT, telecom, connectivity,
and digital transformation. Maintains a clean tracking file with scored, verified entries.

**This skill handles:** Freelance/consulting gigs, short-term projects, independent consulting,
expert advisory, subcontracting, IFI procurement notices (IC/Individual Contractor format),
EU tenders, development consulting firm positions, expert rosters.

**Does NOT handle:** UN/IO permanent staff roles (P-3+, fixed-term) — those go to `un-jobs-search`.

**⛔ HARD EXCLUSION — NO UN-SYSTEM ORGANIZATIONS, PERIOD (user mandate 2026-08-24):**
This skill NEVER scans, verifies, scores, or adds UN-system vacancies to the freelance tracker — including IC/consultancy/individual-contractor roles, rosters, and EOIs. UN-system = UN Secretariat & agencies (UNICEF, UNFPA, UNDP, UNRWA, UNOPS, UNESCO, WHO, ITU, etc.), UN funds & programmes, and the Bretton Woods institutions (World Bank Group, IMF, EBRD, AfDB, ADB — i.e., IFIs). All UN/IO/IFI opportunities — staff AND consultancy — go exclusively to `un-jobs-search`. The freelance tracker contains ONLY private-sector, NGO, and commercial consulting opportunities. If a scan finds a UN-system vacancy, do NOT add it to the tracker; at most mention it in the report as "handed to UN tracker".

---

## ⛔ MANDATORY: Tracker File Format — TABLE-ONLY MODE (active as of 2026-05-29)

**BEFORE ANY write to `FREELANCE_CONSULTING_OPPORTUNITIES.TXT`, load `tracker-file-format`:**
```
skill_view(name='tracker-file-format')
```

The file now uses the **TABLE-ONLY format** — identical to the UN tracker files. The file contains ONLY the summary table. Entry blocks (MATCH ANALYSIS, Positioning Advice, Verdict sections) are NO LONGER written.

**Table structure (exact):**
```
================================================================================
FREELANCE & CONSULTING OPPORTUNITIES TRACKER — Non-UN Sector
Generated: YYYY-MM-DD
================================================================================

🔵 OPPORTUNITY SUMMARY TABLE

#     Organization           Position Title                               Deadline        Score    Opportunity ID                 Applied
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
[row data]
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Total: N active opportunities
Last updated: YYYY-MM-DD
Color coding: 🔴 90+ STRONG FIT  |  🟠 80-89 COMPETITIVE  |  🟡 70-79 STRETCH  |  🟢 <70 LOW FIT
================================================================================
```

**🚨 ACTUAL ROW FORMAT (verified 2026-08-24): 134-char space-delimited, NOT pipe-delimited**

The tracker file on disk uses **space-delimited fixed-width columns**, not pipe characters. As of 2026-08-24 the row format matches the UN tracker (un-jobs-search) layout:

| Column | Width | Start | End | Content |
|--------|-------|-------|-----|---------|
| # | 5 | 0 | 4 | `{n:<5}` — left-aligned row number |
| Organization | 22 | 5 | 26 | `{org:<22}` |
| Position Title | 44 | 27 | 70 | `{title:<44}` (truncated with `…`) |
| Deadline | 16 | 71 | 86 | `{deadline:<16}` |
| Score | 10 | 87 | 96 | `{emoji} {score:02d}` — emoji FIRST |
| Opportunity ID | 30 | 97 | 126 | `{opp_id:<30}` |
| Applied | 7 | 127 | 133 | `{applied:>7}` |

**Total: 134 chars per row.**

**CRITICAL: This format uses NO pipe characters.** Do not build rows with `|` separators. Use f-string: `f"{n:<5}{org:<22}{title:<44}{dl:<16}{score:<10}{oid:<30}{applied:<7}"` where `score = f"{emoji} {score:<8d}"[:10]`.

**Separator line:** exactly 134 dashes (`'-' * 134`).

**Parsing existing rows (2026-08-24 lesson):** original rows are 134-135 chars with inconsistent padding. Fixed-width slicing FAILS. Parse right-anchored with regex: applied `(NO|YES)\s*$`, oid `(FR-\S+)\s+(?:NO|YES)\s*$`, score `([🔴🟠🟡🟢]\s*\d{2,3}|\d{2,3}\s*[🔴🟠🟡🟢])\s+FR-\S+` (handles BOTH emoji orders), deadline `(\d{4}-\d{2}-\d{2}|Open|TBD)\s+[emoji-or-digit]`, title = `line[28:deadline_start].strip()`.

**Sorting:** By deadline ascending. TBD/Open at bottom.

**New column — APPLIED:** Default `NO`. When set to `YES`, cleanup moves the row to the archive (UN_SECTOR_VACCANCIES_ARCHIVE.txt).

**Never append or patch — always full rebuild** via `execute_code` Python with `Path().write_text()`, then `sync`.

Template reference: `~/Downloads/DATA_REPOSITORY/UN_SECTOR_VACCANCIES_TEMPLATE.txt`

---

## Candidate Profile
- **MASTER DATABASE (2026-05-27):** `~/CV_REPOSITORY_DATABASE.md` — Single authoritative career database (30 years, TAGS system, metrics). Load via `skill_view(name='cv-repository')`.
- **Profile Skill:** `skill_view(name='cv-repository')` — Retrieval protocol, TAGS reference, key metrics
- Expertise: AI Product Leadership | LLMs, Agentic Systems, RAG | ICT/Telecom (4G/5G/FTTX/GPON/WIFI) | Digital Transformation | ISP/MVNO/MVNE | Payment Systems | Tech Due Diligence ($500M+) | UN/Africa/EU Advisory
- **Nationality: EU citizen (Czech Republic, EU member since 2004)** — qualified for ALL EU-funded positions, tenders, and framework contracts. This is a MAJOR competitive advantage: many EU tenders, FWC positions, and bilateral aid roles require EU citizenship. Always surface this as a qualifying factor.
- **Nationality: Serbian** — qualifies for Serbian nationals-only positions (ICRC Belgrade, etc.)
- Target rate: $300+/day minimum
- Legacy references (superseded by database):
  - `config/wiki/entities/User-User.md`
  - `config/wiki/entities/positioning-*.md`
  - `config/wiki/concepts/matching-keywords.md`

---

## 🔍 PRIMARY SEARCH METHOD: SearXNG

### Pre-Flight
```bash
docker ps -q --filter "name=searxng" || docker start searxng
curl -s http://localhost:8888/health
```

### Search Queries (Batch Mode) — Exclude Aggregator Noise

**CRITICAL: Generic SearXNG queries (non-site) return mostly aggregator noise** (Indeed, LinkedIn, ZipRecruiter, Freelancer.com, Upwork, Toptal listing pages) that never produce actionable senior consulting leads. Every generic query MUST include negative filters to exclude these platforms.

Add this to every non-site query:
```
-site:indeed.com -site:linkedin.com -site:ziprecruiter.com -site:freelancer.com -site:upwork.com -site:toptal.com -site:glassdoor.com -site:monster.com -site:simplyhired.com
```

**Batch 1 — Freelance platforms & EU tenders:**
```bash
# Senior consulting — EXCLUDE aggregators (critical!)
curl -s "http://localhost:8888/search?q=senior+consultant+AI+OR+ICT+OR+telecom+OR+digital+transformation+freelance+remote+-site:indeed.com+-site:linkedin.com+-site:ziprecruiter.com+-site:freelancer.com&-format=json&limit=10"

# EU/International tenders — site-restricted
curl -s "http://localhost:8888/search?q=site:ted.europa.eu+OR+site:dgmarket.com+consulting+ICT+OR+telecom+OR+digital+OR+broadband&format=json&limit=10"

# UN procurement / IC opportunities — NOT for this tracker (UN system goes to un-jobs-search). SKIP.
# If a site:worldbank.org / site:unicef.org result appears, do not add it to the freelance tracker.
```

**Batch 2 — AI/LLM & Telecom consulting:**
```bash
# AI/LLM consulting — EXCLUDE aggregators
curl -s "http://localhost:8888/search?q=AI+consultant+OR+LLM+expert+OR+AI+transformation+freelance+2026+-site:indeed.com+-site:linkedin.com+-site:upwork.com+-site:freelancer.com&-format=json&limit=10"

# Telecom/Connectivity — EXCLUDE aggregators
curl -s "http://localhost:8888/search?q=telecom+consultant+OR+5G+OR+broadband+OR+digital+transformation+consulting+remote+-site:indeed.com+-site:linkedin.com&-format=json&limit=10"

# Platform-specific (low yield — skip if tokens tight)
# curl -s "http://localhost:8888/search?q=site:contra.com+OR+site:expert360.com+OR+site:businesstalentgroup.com+consultant+OR+expert&format=json&limit=5"
```

**Batch 3 — IFI & Development Consulting:**
```bash
# WB/AfDB/EBRD procurement — NOT for this search. UN/IFI (incl. WB, AfDB, EBRD) = un-jobs-search territory. SKIP these queries.

# NTU/DAI/Chemonics framework contracts — non-UN development consulting firms, IN SCOPE

# Impactpool — non-UN organizations (NGOs, development consulting firms, EU bodies)
# CRITICAL: Impactpool spans BOTH UN and non-UN. Scan it in this skill for non-UN opportunities.
# BEST USE: browse directly via browser_navigate rather than via SearXNG (higher yield)
curl -s "http://localhost:8888/search?q=site:impactpool.org+consultant+OR+expert+OR+advisor+ICT+OR+digital+OR+telecom+OR+AI&format=json&limit=10"

# DevelopmentAid tenders
curl -s "http://localhost:8888/search?q=site:developmentaid.org+tender+ICT+OR+digital+OR+telecom+OR+cybersecurity&format=json&limit=10"
```

### Parsing SearXNG Results
```bash
curl -s "http://localhost:8888/search?q=QUERY&format=json&limit=10" | python3 -c "
import json, sys
data = json.load(sys.stdin)
for r in data.get('results', []):
    title = r.get('title', '')
    url = r.get('url', '')
    content = r.get('content', '')[:300]
    if any(k in (title + content).lower() for k in ['consult', 'expert', 'advisory', 'freelance', 'ict', 'telecom', 'digital', 'ai', 'llm', 'connectivity', 'broadband', 'transformation', 'network']):
        print(f'TITLE: {title}')
        print(f'URL: {url}')
        print(f'CONTENT: {content}')
        print('---')
"
```

---

## 📋 TARGET PLATFORMS

### High-Yield (Direct Browser Verification)
| Source | URL | Method |
|--------|-----|--------|
|| **NTU International** | ntu.eu/work-with-us | Browser — FWC EU SEA 2023 Lot 5, €30M budget, register at recruitment@ntu.eu |
| **Impactpool Non-UN Orgs** | impactpool.org/search | Browser — search consultant + ICT/digital/AI, filter OUT UN agencies AND out all UN-system orgs (UNICEF, UNDP, WB, IFIs…). Only non-UN NGOs, development consulting firms (NTU-like), EU bodies qualify for this tracker. |
| **NORCAP Expert Deployments** | ekum.fa.em2.oraclecloud.com/hcmUI/CandidateExperience/en/sites/CX_2019/jobs | Browser — rosters deploy to UN/WB partners; NOTE: NORCAP deployments are UN/IO missions — verify each posting's host org; UN hosts go to un-jobs-search |
| **EBRD SMART by GEP** | eu.smart.gep.com/publicrfx/ebrd | Browser — EBRD is an IFI: do NOT add EBRD tenders here; report-only |
| **WB Procurement** | projects.worldbank.org/procurement | ❌ EXCLUDED — WB is UN-system/IFI; WB IC/consultancy goes to un-jobs-search |
| **AfDB Consultants** | afdb.org/en/about-us/careers/current-vacancies/consultants | ❌ EXCLUDED — IFI; goes to un-jobs-search |
| **WBIF Procurements** | wbif.eu/procurements | ⚠️ WBIF = WB/EU/EC/EIB/EBRD facility — UN/IFI-adjacent; report-only, do NOT add to this tracker |

### Platform-Specific Searches (Limited Yield)
| Platform | Status |
|----------|--------|
| Braintrust (usebraintrust.com) | ⚠️ Requires login, mostly SWE roles |
| Contra (contra.com) | ⚠️ No public consulting gigs visible |
| Catalant (gocatalant.com) | ⚠️ Requires login |
| Upwork | ❌ Cloudflare blocked |
| Toptal | ❌ 404 on jobs page |
| Freelancer.com | ⚠️ Mostly low-budget (<$500), skip |

### Useful Sources Found During Scans
| Source | URL | Notes | When |
|--------|-----|-------|------|
| **Mindrift / Toloka AI** | hatch.team or jobspawn.liveblog365.com | Senior AI consulting projects for MBB/top-tier consultants. Remote, freelance, project-based. Posted via Hatch job board. Active as of Jun 2026. | 2026-06-06 scan |
| **Buro Happold — AI & Data Science** | vacancies.burohappold.com | Senior Consultant AI & Data Science. On-site Riyadh but senior AI consulting roles appear regularly. Valid through 2026-07-31. | 2026-06-06 scan |
| **Netural** | netural.recruitee.com | Senior Consultant Digital Strategy (Austria, full-time). | 2026-06-06 scan |
| **Artifact** | artifactsa.recruitee.com | Senior AI Strategy Consultant (Switzerland, full-time). | 2026-06-06 scan |

### Procurement / Tenders
| Source | Notes |
|--------|-------|
| TED (EU Tenders) | CPV: IT services consulting. ~2% ICT-relevant |
| dgMarket | Government procurement, telecom/ICT categories |
| UNGM | UN Global Marketplace, requires registration |
| AfDB Procurement | afdb.org/procurement, IC positions |

### Development Consulting Firms (Project Implementers)
Register with these FWC holders — they hire experts for WB/EU/AfDB projects:
- NTU International (recruitment@ntu.eu) — FWC EU SEA 2023 Lot 5
- DAI (dai.com/careers)
- Chemonics (chemonics.com/careers)
- GOPA Consulting (gopa.de)
- NIRAS (niras.com)
- Adam Smith International (apply@adamsmithinternational1.recruitee.com)
- IREX (irex.applytojob.com)
- DT Global (dt-global.com)

---

## 🚫 HARD FILTERING

**Immediately discard:**
- Budget < $300/day or < $5,000 total
- Irrelevant domains (design, writing, admin, data entry)
- Entry-level or junior roles
- Vague requirements, spam postings
- Expired deadlines (if clearly past)

**Only keep:**
- AI / LLM / Data / ICT / Telecom / Digital transformation
- Strategy / advisory / architecture / senior leadership
- High-ticket consulting ($5,000+)
- Enterprise, funded startup, or international organization clients

---

## 🧠 SCORING MODEL

**3-dimension model (100 max):**
TOTAL = (Technical Relevance × 0.60) + (Seniority Alignment × 0.20) + (Strategic Alignment × 0.20)

| Dimension | Weight | Description |
|-----------|--------|-------------|
| Technical Relevance | 60% | Domain match: AI/ICT/Telecom/Digital Transformation |
| Seniority Alignment | 20% | Leadership level, scope, stakeholder level |
| Strategic Alignment | 20% | Pipeline value, market positioning, career fit |

**Color coding:**
- 🔴 RED (90+): STRONG FIT — apply immediately
- 🟠 ORANGE (80-89): COMPETITIVE — apply within 48h
- 🟡 YELLOW (70-79): STRETCH — evaluate carefully
- 🟢 GREEN (<70): LOW FIT — marginal

**Auto-discard:** Score < 65

---

## 💾 FILE MANAGEMENT

### UN-STYLE SECTION FORMAT (active as of 2026-08-24 — user request)
The tracker now mirrors the UN tracker layout (un-jobs-search style). Sections:
- `🔴🟠🟡🟢 OPEN APPLICATIONS — Sorted by Deadline (Earliest First)` — dated deadlines
- `🔄 ROLLING / NO FIXED DEADLINE — Sorted by Score (Highest First)` — Open/TBD non-roster
- `🔵 ROSTER / EXPRESSION OF INTEREST` — rosters, call-for-experts, EOI, freelance pools

Row format (134 chars, NO pipes): `{n:<5}{org:<22}{title:<44}{dl:<16}{score:<10}{oid:<30}{applied:<7}`
- Score column: `{emoji} {score:<8d}` truncated to 10 (emoji FIRST, e.g. `🟠 85`)
- Header: `{'#':<5}{'Organization':<22}{'Position Title':<44}{'Deadline':<16}{'Score':<10}{'Opportunity ID':<30}{'Applied':<7}`
- Separators: 134 dashes; header block: 134 equals
- Footer: `Total: N | Open with deadline: X | Rolling/TBD: Y | Roster: Z` + `Last updated: YYYY-MM-DD`
- Sorting: dated by deadline asc; rolling/roster by score desc
- Roster detection keywords: roster, call for experts, eoi, expression of interest, freelance, expert pool, expert consultant

### Grouped Visibility Format (SUPERSEDED 2026-08-24 — historical only)
The deadline-priority grouped sections (EXPIRING WITHIN 3 DAYS etc.) were replaced by the UN-style section format above. Do not restore the old grouped format.

### File Location
`~/Downloads/DATA_REPOSITORY/FREELANCE_CONSULTING_OPPORTUNITIES.TXT`

### Write Method
**Never append or patch. Always full rebuild via `terminal` python3** (NOT execute_code — isolated filesystem destroyed a tracker on 2026-06-29):
```bash
python3 /tmp/rebuild_freelance.py
```
Script pattern: read file → parse rows right-anchored (see row format above) → merge new entries → classify sections → sort → build 134-char rows → verify (row count, 134-char lengths, applied column) → `Path().write_text()` → `sync` → verify with `wc -l`.

### POST-WRITE VERIFICATION
After every write, verify ALL of:
1. Line count ≈ N + 22 where N = number of active opportunities
2. Count of numbered rows = N
3. `"MATCH ANALYSIS"` does NOT appear anywhere in the file
4. `"Applied"` DOES appear in the header row
5. Every data row ends with `"NO     "` (or `"YES    "` if any YES remain)
6. Every data row is exactly 134 chars
7. Footer totals match section row counts
8. Run `sync` after write

### File Format (tracker-file-format compliant — TABLE-ONLY MODE)
The file contains ONLY the summary table with emoji color coding and the new APPLIED column.
No entry blocks (MATCH ANALYSIS, Positioning Advice, Verdict) are written.
See `skill_view(name='tracker-file-format')` for the authoritative spec.

### Opportunity ID Convention
Format: `FR-{ORG_CODE}-{NNN}` where:
- FR = Freelance
- ORG_CODE = 3-4 char org abbreviation (NTU, WB, EBRD, AFDB, ASI, NRC, EU, FLD, etc.)
- NNN = sequential 3-digit number

---

## EXECUTION PHASES

### Phase 1: Initialize & Load State
1. Get Belgrade time: `TZ='Europe/Belgrade' date '+%Y-%m-%d %H:%M:%S'`
2. Ensure SearXNG is running
3. Read existing `FREELANCE_CONSULTING_OPPORTUNITIES.TXT`
4. Extract all existing Opportunity IDs for dedup
5. Load `tracker-file-format` skill

### Phase 2: SearXNG Discovery
Execute all 3 search batches. Parse results, extract URLs, filter by keyword match.
Mark inaccessible platforms as BLOCKED — do not retry.

### Phase 3: Direct Portal Verification
For promising leads: browser_navigate to verify on official source.
Extract: title, org, deadline, engagement type, rate/budget, URL, eligibility.
Discard expired or inaccessible entries.

### Phase 4: Filter & Score
Apply hard filters, then score each viable opportunity.
Deduplicate against existing entries by (title.lower(), org.lower()).

### Phase 5: Rebuild & Write (UN-Style Sections + Auto-Expiry)
1. Backup existing file: `cp ... BACKUP_YYYYMMDD_HHMM.txt`
2. Parse all rows right-anchored (regex — see row format above), classify: OPEN (dated), ROLLING (Open/TBD non-roster), ROSTER (roster/EOI/call-for-experts)
3. **Auto-purge expired** rows (deadline < today) — they are gone, do not archive
4. Merge new entries with existing active entries
5. Rebuild table in UN-style sections (OPEN APPLICATIONS → ROLLING → ROSTER), 134-char rows, emoji-first scores
6. Within OPEN: sort by deadline ascending. Within ROLLING/ROSTER: sort by score descending
7. Footer: `Total: N | Open with deadline: X | Rolling/TBD: Y | Roster: Z` + `Last updated: YYYY-MM-DD`
8. Write full file via `terminal` python3 `Path().write_text()` (NEVER execute_code)
9. `sync && wc -l`
10. Run verification checklist (POST-WRITE VERIFICATION below)

### Phase 6: Report
- Sources scanned
- New entries added
- Total active opportunities
- Top 5 matches with scores, deadlines
- Blocked sources
- Estimated pipeline value

---

## 🌍 COUNTRY-SPECIFIC DEEP RESEARCH

When asked about a specific country:

1. **World Bank**: ❌ excluded from this tracker (IFI). For WB procurement leads, report to un-jobs-search territory.
2. **EU**: EU Delegation procurement page → IPA III allocations → country-specific EU4Digital programs (IN SCOPE)
3. **EBRD**: ❌ excluded (IFI). ECEPP tender search belongs to un-jobs-search.
4. **WBIF**: wbif.eu/beneficiaries/{country} → Digital Future flagships (report-only, see platform table)
5. **UNOPS**: ❌ excluded — UN agency, belongs to un-jobs-search.
6. **Bilateral agencies**: GIZ/ADA/KfW country pages for ICT tenders (IN SCOPE — bilaterals are not UN-system)

### Country Research Pitfalls
- **IOM diaspora calls** require diaspora membership + language fluency (e.g., Albanian) — filter out
- **WB "National only"** items not accessible to international consultants
- **WB Pool of Individual Experts** (ICS, Open-International) = highest-leverage entry point — prioritize
- **Aggregator sites** show stale listings — always verify on source portal

---

## KNOWN PITFALLS

- **2026-08-21 session lessons:**
  - SearXNG was heavily rate-limited (5/6 batch queries returned 0 results). Fallback that worked: `web_search_plus` (Serper auto-route) — good for Impactpool leads, EU tender discovery, recruitee.com boards.
  - Impactpool pages are curl-friendly; check `Application deadline:` line — many search results are CLOSED postings (IOM CON 2026-16 closed June 29, UNICEF Digital Learning closed). Always verify before adding.
  - The tracker file has **mixed emoji/score column formats**: old rows use `90 🔴` (score then emoji), newer rows use `🟠 84` (emoji then score). A rebuild regex must handle BOTH orders — the first attempt only matched one and corrupted the file (restored from backup).
  - When renumbering rows: pad row numbers to 5 chars (`{n:<5}`) BEFORE the org column; a missing space produces unparseable rows.
  - Duplicated header row existed in the file (two `Score ... Applied` column sets) — fixed during rebuild; verify header has exactly ONE `Applied` column.
  - Write method: skill says `execute_code` — **DO NOT use execute_code for tracker writes** (isolated filesystem destroyed a tracker on 2026-06-29). Run the rebuild script via `terminal` python3 instead, with verify-before-write (count rows, check sequence 1..N, check new OIDs present, abort on mismatch).
  - New verified leads pattern: NTU International careers page (ntu.eu/apply), Expert Group Belgrade (jaabz.com syndication), Aligned Labs (alignedhq.ai/opportunities, $80-150/hr expert pool).
- **Camoufox server pre-flight**: Before any browser_navigate in Phase 3, verify `curl -s http://localhost:9377/health` returns `{"ok":true,...}`. If not running, start with `camofox server start --port 9377` (npm `camofox-browser` package, NOT Python `camoufox`). See `skill_view(name='camoufox-browser')` for the full setup guide. The Python `camoufox` binary is a Playwright WebSocket server — it does NOT expose an HTTP REST API and will never answer on port 9377.
- **SearXNG rate-limiting**: Severe and cumulative. Space queries 2-3s apart. Max 10-15 per session. If results drop to 0, pivot to direct browser browsing.
- **SearXNG returns snippets, not full pages**: Always verify by visiting actual URL before recording.
- **Framework contracts = high-leverage**: EU FWC holders (NTU, DAI, GOPA, NIRAS) are pre-qualified. Registering costs nothing, puts you in pipeline for dozens of missions.
- **Development consulting firms are gateways to WB/EU/AfDB projects**: Apply directly to firm recruitment desks, not just IFI portals.
- **UN-system IC/consulting roles are EXCLUDED (user mandate 2026-08-24):** UNICEF, UNESCO, UNFPA, UNDP, UNRWA, WB, EBRD IC/consultancy roles do NOT belong in this tracker — they go to un-jobs-search. The tracker was purged of all UN/IFI entries on 2026-08-24 (UNICEF ×3, UNRWA, UNFPA, UNDP ×2, WB ×3 removed). Do not reintroduce them.
- **Procurement portals more productive than SearXNG for IFI consulting**: Direct WB/AfDB/EBRD portal browsing yields better verified leads than search.
- **Flight/hotel aggregators bot-detect**: Kayak, Skyscanner, Google Flights redirect to captcha. Use SearXNG only.
- **Aggregator sites show expired listings**: Verify deadline date on actual posting before adding.
- **Recruitee ATS pattern**: `*.recruitee.com` hosts multiple consulting firms (Netural, Artifact, Delta Capita, TransPerfect, Faktion, etc.). Every detail page returns complete JSON-LD via curl. High-yield scrape target — see `references/scan-20260606-freelance.md` for the curl+regex extraction pattern.
- **IREX consultant listings expire quickly**: Short 2-4 week windows. Verify immediately.

---

## References

- `references/tracker-visibility-rebuild-2026-06-01.md` — Rebuild script: grouped deadline priority sections, auto-expiry purge, URGENT header
- `references/session-20260516-artifacts.md` — May 16 scan: live opportunities, platform accessibility, scoring
- `references/session-20260521-artifacts.md` — May 21 scan: WB, AfDB, NTU, EU TED, EEAS, AFD procurement
- `references/session-20260521b-new-sources.md` — New sources: NORCAP, WBIF/EBRD/ASI/IREX
- `references/session-20260523-artifacts.md` — May 23 scan: NTU Global Gateway (Belgrade!), Impactpool non-UN method
- `references/session-20260526-artifacts.md` — May 26 scan: NTU/Impactpool/NORCAP verification, portal > SearXNG yield confirmation
- `references/session-20260529-impactpool-consultant-discovery.md` — May 29 scan: Impactpool direct browse results, 6 new entries, 13 excluded with reasons
- `references/albania-deep-research-20260521.md` — Albania: WB GovTech $145M, EU €44M, EBRD €350M
- `references/impactpool-curl-verification.md` — Verify Impactpool entries without Camoufox via curl+regex. Patterns for deadline extraction, known-expired entries table, blocked-sources list.
- `references/scan-20260606-freelance.md` — Jun 6 scan: Mindrift/Toloka AI discovery, Recruitee JSON-LD scrape pattern, portal curl-accessibility table, new source table.
## ✅ THIS SKILL vs UN-JOBS-SEARCH
- **This skill:** Freelance/consulting gigs only — hourly/daily/monthly contracts, short-term projects, independent consulting, expert advisory, subcontracting, procurement notices (IC/Individual Contractor format)
- **UN-JOBS-SEARCH:** UN/IO permanent/FT staff roles (P-3+), fixed-term, roster, AND all UN-system consultancy/IC roles (UNICEF, UNFPA, UNDP, WB, IFIs…) — UN career portals + UN-system consultancy are exclusively un-jobs-search territory
- **Overlap:** none by design as of 2026-08-24 — UN-system orgs (incl. IC roles) never enter this tracker. Non-UN development consulting firms (NTU, DAI, Chemonics, GOPA, NIRAS, ASI), EU bodies, and private/NGO consultancies belong here.
## Candidate Profile (for scoring context)
- **Master Profile:** See `config/wiki/entities/User-User.md`
- **Positioning Personas:** `config/wiki/entities/positioning-*.md` — use these to pivot scoring based on the specific role type (AI consultant, telecom SME, digital government, etc.)
- **Keywords:** See `config/wiki/concepts/matching-keywords.md` — Digital, ICT, AI, LLM, Network, Telecom, 4G/5G, WIFI, 802.11, Devices, APPLE
- **Core Expertise:**
  - AI Product Leadership (LLMs, agentic systems, RAG, retrieval-augmented generation)
  - Telecom infrastructure (4G, 5G, Fiber/FTTX, WIFI, GPON)
  - Digital transformation (UN, UNICEF, Africa, EU markets)
  - Large-scale multi-country deployments
  - Strategic advisory & enterprise consulting
  - Tech due diligence ($100M+ projects)
  - ISP/MVNO/MVNE platforms, connectivity monitoring
  - Giga initiative experience
### Pre-Flight: Ensure SearXNG is Running
# Check if SearXNG container is up
docker ps -q --filter "name=searxng" || {
  # Start Docker if needed
  pgrep -f "Docker" || open -a Docker
  sleep 5
  docker start searxng 2>/dev/null || docker run -d \
    --name searxng \
    --restart unless-stopped \
    -p 8888:8080 \
    -v ~/hermes-workspace/searxng/settings.yml:/etc/searxng/settings.yml:ro \
    -e SEARXNG_BASE_URL="http://localhost:8888/" \
    searxng/searxng:latest
### SearXNG Search Queries
Search multiple freelancing-focused platforms using SearXNG with targeted queries:
**Search Query Templates (URL-encoded for SearXNG format=json):**
SEARXNG_URL="http://localhost:8888"
# Query 1: Senior consulting gigs on freelance platforms
curl -s --max-time 15 "${SEARXNG_URL}/search?q=site:upwork.com+OR+site:toptal.com+OR+site:usebraintrust.com+senior+consultant+AI+OR+ICT+OR+telecom+OR+digital+transformation&format=json&limit=10"
# Query 2: EU/International tender sites
curl -s --max-time 15 "${SEARXNG_URL}/search?q=site:ted.europa.eu+OR+site:dgmarket.com+OR+site:ungm.org+consulting+ICT+OR+telecom+OR+digital+OR+broadband&format=json&limit=10"
# Query 3: UN procurement / IC opportunities
curl -s --max-time 15 "${SEARXNG_URL}/search?q=site:worldbank.org+procurement+OR+consultant+ICT+OR+digital+OR+telecom&format=json&limit=10"
# Query 4: AI/LLM consulting
curl -s --max-time 15 "${SEARXNG_URL}/search?q=AI+consultant+OR+LLM+expert+OR+AI+transformation+freelance&format=json&limit=10"
# Query 5: Telecom/Connectivity consulting
curl -s --max-time 15 "${SEARXNG_URL}/search?q=telecom+consultant+OR+5G+OR+broadband+OR+digital+transformation+consulting+remote&format=json&limit=10"
# Query 6: Platform-specific (Contra, Catalant, expert networks)
curl -s --max-time 15 "${SEARXNG_URL}/search?q=site:contra.com+OR+site:expert360.com+OR+site:katalant.com+OR+site:businesstalentgroup.com+consultant+OR+expert&format=json&limit=10"
### Freelance / Consulting Marketplaces
- **Upwork** (upwork.com) — senior consulting categories: AI, IT, telecom, strategy
- **Toptal** (toptal.com) — exclusive senior talent network (often 404 on jobs page)
- **Braintrust** (usebraintrust.com) — web3-native talent network, AI/engineering focus
- **Contra** (contra.com) — independent freelance gigs
- **Catalant** (gocatalant.com) — enterprise consulting marketplace (requires login)
- **Business Talent Group** (businesstalentgroup.com) — senior consulting
- **Expert360** (expert360.com) — AU/NZ focus
- **Gun.io** (gun.io) — senior freelance developers
- **Kolabtree** (kolabtree.com) — scientific/technical consulting
- **A.Team** (a.team) — AI product teams
- **Fiverr Pro** (fiverr.com) — business/professional services
- **PeoplePerHour** (peopleperhour.com) — UK/EU freelance
### Expert Networks / Advisory
- **GLG** (glginsights.com) — expert consultations
- **AlphaSights** (alphasights.com) — expert network
- **Third Bridge** (thirdbridge.com) — expert network
## ⚠️ PLATFORM ACCESSIBILITY NOTES
**BLOCKED (automated access usually blocked):**
- Upwork — Cloudflare bot detection
- Toptal — 404 on jobs pages
- Turing — iframe content blocked
- GLG — Cloudflare
- Fiverr Pro — bot challenge
- LinkedIn — login required, session expires
**PARTIALLY ACCESSIBLE (via SearXNG/search only):**
- Braintrust — search results via Jina/SearXNG, detail pages 404
- Contra — no public consulting gigs visible
- Expert360 — AU/NZ, requires login
- UNGM — requires registration
- TED — EU tenders, mostly non-ICT procurement (~2% relevant)
**BEST SOURCES (higher yield for senior consulting):**
- TED EU Tenders — CPV: IT services: consulting, software development
- dgMarket — government procurement with telecom/ICT categories
- Braintrust — AI engineering consulting roles ($100-120/hr)
- World Bank Procurement — REOI notices
## 🚫 HARD FILTERING (MANDATORY)
- Low-budget gigs (< $300 total OR < $30/hour)
- Irrelevant domains (design, writing, admin, data entry, etc.)
- Mass low-quality postings (spam)
- Vague or unclear requirements
- Unrealistic timelines
ONLY KEEP:
- Strategy / advisory / architecture / senior leadership roles
- High-ticket consulting projects ($5,000+)
### Color Coding
- 🔴 RED (90+): Premier match — apply immediately
- 🟠 ORANGE (80-89): Strong match — apply within 48h
- 🟡 YELLOW (70-79): Decent match — evaluate carefully
- 🟢 GREEN (<70): Marginal — subcontract/outreach only
### Rate Guidance
- High-end consulting: $100-200/hour
- AI/LLM expert: $120-250/hour
- Strategy/advisory: $150-300/hour
- Undervalued (opportunity), Overcompetitive (avoid), Strategic (worth bidding even if lower rate)
### Canonical File Write Method
**NEVER use write_file or patch on the tracking file.** Use execute_code Python or terminal heredoc:
# Python with Path.write_text()
import os
content = path.read_text()
# ... modify content ...
Then verify:
wc -l ~/Downloads/DATA_REPOSITORY/FREELANCE_CONSULTING_OPPORTUNITIES.TXT
head -5 ~/Downloads/DATA_REPOSITORY/FREELANCE_CONSULTING_OPPORTUNITIES.TXT
## 📊 EXECUTION PHASES
### PHASE 0: Initialize
1. Check current Belgrade time: `TZ='Europe/Belgrade' date '+%Y-%m-%d %H:%M:%S'`
2. Ensure SearXNG is running (see Pre-Flight above)
3. Read existing tracking file if it exists
### PHASE 1: SearXNG Search (Batch Mode)
Execute SearXNG queries in batches of 3-4, parse results, and collect potential leads:
**Batch 1 — Freelance platforms:**
- Query: `freelance+senior+consultant+OR+expert+AI+OR+ICT+OR+telecom+OR+digital+transformation+remote&format=json&limit=15`
- Query: `site:usebraintrust.com+OR+site:contra.com+consultant+OR+expert+AI+OR+ICT&format=json&limit=10`
- Query: `site:gocatalant.com+OR+site:businesstalentgroup.com+consultant&format=json&limit=10`
**Batch 2 — Procurement/Tenders:**
- Query: `site:ted.europa.eu+consulting+ICT+OR+telecom+OR+digital+OR+broadband+OR+5G&format=json&limit=15`
- Query: `site:dgmarket.com+tender+OR+procurement+telecom+OR+ICT+OR+broadband&format=json&limit=10`
- Query: `site:ungm.org+IC+OR+individual+contractor+ICT+OR+digital&format=json&limit=10`
**Batch 3 — AI/LLM/Senior:**
- Query: `AI+consultant+OR+LLM+expert+freelance+OR+contract+senior&format=json&limit=15`
- Query: `site:alphasights.com+OR+site:thirdbridge.com+expert+network+telecom+OR+AI&format=json&limit=10`
- Query: `telecom+consultant+OR+5G+OR+broadband+digital+transformation+expert+freelance&format=json&limit=15`
### PHASE 2: Filter & Score
After each batch, filter results through the hard filtering rules, then score each viable opportunity.
### PHASE 3: Write & Verify
1. Create or update the tracking file with new entries
2. Sort: active by deadline ascending, then score descending
3. Rebuild the header with current timestamp
4. Write with execute_code Python + sync
5. Verify with wc -l and head -5
### PHASE 4: Deliver Report
Summarize in final response:
- Searches executed (which queries, how many results)
- Results filtered out (by hardness filter)
- New entries added to FREELANCE_CONSULTING_OPPORTUNITIES.TXT
- Top 3-5 matches with scores, budgets, deadlines
- Platforms/sources that were accessible vs blocked
- Estimated pipeline value (USD)
## 🛑 KNOWN PITFALLS
- **SearXNG empty results:** If SearXNG returns empty results for a query, it may be rate-limited by upstream engines. Retry once after 10s, then move to next query.
- **No existing file:** If FREELANCE_CONSULTING_OPPORTUNITIES.TXT doesn't exist, create it with the proper header.
- **Verify all entries:** Before adding to file, verify the URL is still live by checking it with curl or browser. Do NOT add entries from search snippets alone — always verify the actual page.
- **Deduplicate:** Check existing file for matching (title.lower(), organisation.lower()) before adding.
- **Token budget:** If tokens exceed 80%, optimize scanning (fewer queries, lighter results). If >90%, pause immediately and report partial results.
- **This is NOT a UN job search:** Do not search unicef.org, unesco.org, etc. for staff positions — those belong to un-jobs-search. Only search for IC/procurement/consulting opportunities on those platforms.
- **ITU (jobs.itu.int) is EXCLUDED entirely** — per user request, ITU is no longer scanned or tracked. Never add ITU entries to the tracker file.
- **SearXNG returns snippets not full pages:** Always verify by visiting the actual URL before recording an entry.
- **Flight aggregators (Kayak, Skyscanner, Google Flights, Turkish Airlines, Swiss, Kiwi) all bot-detect:** Do NOT use browser_navigate for flight metasearch sites. They will redirect to captcha pages, consuming tokens with zero yield. Use SearXNG to collect price snippets from multiple booking aggregators in one batch, then compile. Same applies to hotel metasearch.
- **Price/research presentation rule:** Never spend tokens describing expired or historical pricing unless the user explicitly asks for historical context. When researching prices (flights, hotels, deals), present ONLY currently verified numbers. A paragraph of "these were the good deals but they expired" frustrates the user — they want current actionable data. If no current deal exists, say so in one line and move to the most practical alternative.
- **Self-connect hacks for flights:** When no direct deal exists, the cheapest option is often a self-connect: fly a cheap short-haul leg (economy) to a hub, then book business class from that hub. Document the route and savings but include the risk warning (no through-check or rebooking protection).
- **Business class travel research:** For price comparison research (flights, hotels), use the same SearXNG batch pattern. Flight aggregators (Kayak, Skyscanner, Google Flights) all bot-detect. Use SearXNG to collect pricing snippets from multiple airlines in one batch, then compile. Do NOT use browser_navigate for these sites.



### DATA REPOSITORY

All output files (tracker files, job descriptions, scan reports, CVs, cover letters, research outputs) MUST be written to:
`~/Downloads/DATA_REPOSITORY/`

Tracker files:
- `UN_SECTOR_VACCANCIES.txt` — Active reliable-source UN vacancies
- `UN_SECTOR_VACCANCIES_IMPACTPOOL.txt` — Active unreliable-source vacancies
- `UN_SECTOR_VACCANCIES_ARCHIVE.txt` — Applied/expired
- `FREELANCE_CONSULTING_OPPORTUNITIES.TXT` — Freelance/consulting
- `UN_SECTOR_VACCANCIES_TEMPLATE.txt` — Format reference

Master CV repository: `~/CV_REPOSITORY_DATABASE.md`
