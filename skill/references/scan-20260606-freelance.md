# Freelance Consulting Scan — 2026-06-06

11 SearXNG queries executed. 1 new entry, 3 expired removed.

## New Sources Discovered

| Source | URL | Type | Notes |
|--------|-----|------|-------|
| **Mindrift / Toloka AI** | hatch.team | Freelance AI project | Active via Hatch job board (Next.js), updated 2026-05-30. Senior Consultant for MBB/top-tier. Remote, individual contributor, analytical design focus. |
| **Buro Happold — AI & Data Science** | vacancies.burohappold.com | Senior Consultant | Riyadh, Saudi Arabia. Valid through 2026-07-31. Smart cities / AI focus. Full-time. |
| **Netural** | netural.recruitee.com | Senior Consultant Digital Strategy | Linz, Austria. Full-time. Digital strategy + AI. Posted 2026-02-11. |
| **Artifact** | artifactsa.recruitee.com | Senior AI Strategy Consultant | Zürich, Switzerland. Full-time. Requires German + English fluency. Posted 2025-10-14 — may already be expired. |
| **Recruitee host** | *.recruitee.com | ATS platform | Multiple consulting firms use it (Netural, Artifact, Delta Capita, TransPerfect, Faktion, Datashift, Machine Learning Reply). Full JSON-LD available via curl — good scrape target for future scans. |

## Portal Accessibility Notes

| Portal | Curl | Notes |
|--------|------|-------|
| Impactpool.org | ✅ curl works | Deadlines extracted via regex. ALL entries found this session were expired (dates in 2023-2026). |
| expertise-france.gestmax.fr | ✅ curl works | Full JSON-LD + deadline parsing possible. Open Data AI Expert expired 2026-06-01. |
| untalent.org | ❌ Cloudflare | "Just a quick check" JS challenge. |
| wbif.eu | ❌ Cloudflare | Returns "Just a moment..." |
| expert360.com | ❌ Cloudflare | Returns "Just a moment..." |
| dgmarket.com | ✅ curl works | Most results were 2024-2025 expired. Market landing pages are useless — need specific tender IDs. |
| worldbank.org blogs | ✅ curl works | Returns blog posts only, no active procurement notices. |
| outvise.com | ✅ curl works | Marketplace profile page only. No public job listings visible. |

## Recruitee — High-Yield Scrape Pattern

Multiple consulting firms use Recruitee as their ATS. Each `*.recruitee.com/o/<slug>` page returns full JSON-LD with title, datePosted, validThrough, employmentType, description, jobLocation. This is the most reliable curl-accessible ATS for consulting roles.

Command pattern:
```bash
curl -s "https://<org>.recruitee.com/o/<slug>" | python3 -c "
import sys, re, json
text = sys.stdin.read()
m = re.search(r'application/ld\+json\">(.*?)</script>', text, re.DOTALL)
if m:
    data = json.loads(m.group(1))
    print(f'TITLE: {data.get(\"title\",\"\")}')
    print(f'POSTED: {data.get(\"datePosted\",\"\")}')
    print(f'VALID: {data.get(\"validThrough\",\"\")}')
    print(f'TYPE: {data.get(\"employmentType\",\"\")}')
"
```

## Excluded Sources This Session

| Source | Reason |
|--------|--------|
| Impactpool (all 6 consultant listings) | All expired — WFP Senior Digital (Aug 2023), UNESCO AI Policy (Jan 2026), AIIB Digital (Sep 2025), WHO Digital Health (Apr 2026), WB E T Consultant (Apr 2026) |
| TED EU Tenders | ICT-relevant ~2% as documented. All results were category pages or expired. |
| dgMarket | All ICT tenders 2024-2025, expired. |
| World Bank procurement | Only policies, blogs, procurement plans — no individual consultant openings. |
| NTU/DAI/Chemonics/NIRAS frameworks | All returned general pages, not active assignments. |
| Expertise France (2 entries) | Both expired (1 Jun, 18 Mar). |
| OECD framework contracts | PDF only, no actionable openings. |
| DIGIT-TM III Framework | Informational blog post, not a job ad. |
| AI/LLM consulting queries | All returned aggregators (ZipRecruiter, Indeed, Glassdoor, Jobsite, Naukri). Negative filters effective but SearXNG sources exhausted quickly. |