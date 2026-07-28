# Session 2026-05-21B: New Sources Freelance Consulting Scan

## Date
2026-05-21 (17:49-19:45 CEST)

## Sources Browsed Directly (browser_navigate)

| Source | URL | Result | Notes |
|--------|-----|--------|-------|
| ITU Consultant Rosters | jobs.itu.int/go/View-all-categories/8942455/ | 34 active rosters found | Two pages; use `?q=` parameter to search |
| ITU Capacity & Digital Skills | jobs.itu.int/job/.../1170425755/ | VERIFIED LIVE | Deadline Sep 10 2026, $280-430/day, 7yr exp, Russian advantage |
| ITU Emerging Technologies | jobs.itu.int/job/.../1326634655/ | VERIFIED LIVE | Deadline Jun 30 2026, $250-430/day |
| ITU BDT Digital Ecosystem | jobs.itu.int/job/.../948745855/ | VERIFIED LIVE | Deadline Jul 31 2026, 1yr exp minimum, Russian qualifies |
| DevAid ICT/Digital Advisor | developmentaid.org/jobs/view/1736113 | EXPIRED | Deadline Feb 17 2026, already closed |
| PwC Data/AI Governance | jobs-cee.pwc.com | NOT RELEVANT | Requires German B2-C1, full-time staff |
| WBIF Procurements | wbif.eu/procurements | PRODUCTIVE | Found broadband Albania (€111.8M), energy digitalisation (€64.1M), Smart Labs |
| EBRD SMART by GEP | eu.smart.gep.com/publicrfx/ebrd | PRODUCTIVE | 18 active notices; Morocco digital (PR 017958, deadline May 29 2026) |
| ASI Project Positions | adamsmithinternational.com/associate-consultant-positions/ | PRODUCTIVE | TAFFI 2.0/ICED Iraq EoI, REMIT Pakistan positions |
| IREX Consultant Portal | irex.applytojob.com | 7 openings | Digital Safety Trainer (expired Apr 1), Freedom 250 (full-time Nairobi) |
| UNICEF on untalent.org | untalent.org/jobs-at-unicef | ALL EXPIRED | 16 positions found, all past deadline |
| OSCE Consultant | vacancies.osce.org | LOW YIELD | 16 consultant positions but mostly local/rule-of-law, not ICT |
| NRC NORCAP | ekum.fa.em2.oraclecloud.com/.../CX_2019 | 86 OPEN | Expert deployments to UN/WB partners worldwide |
| Chemonics | chemonics.com/international-vacancies | LOW YIELD | Mostly on-site long-term roles, not short-term consulting |
| DAI | dai.com/careers | LOW YIELD | 32 openings but energy/governance focus |
| NTU | ntu.int / ntu.international | SITE DOWN | 404/500 errors on all attempted domains |

## SearXNG Rate-Limiting Incident

- Ran ~60 queries across 2 large batches in rapid succession (1s spacing)
- ALL engines (Google, Bing, DuckDuckGo) suspended simultaneously
- Results dropped from 10-15 per query to 0
- docker restart + 5s wait did NOT fix — engines remained suspended
- After ~20 min cooldown, partial recovery (20 results on first query, 0 on all subsequent)
- Full recovery required another longer cooldown period
- **Lesson:** Max 10-15 SearXNG queries per session with 2-3s spacing; pivot to direct browser browsing once SearXNG goes dry

## SearXNG Queries That Worked (Before Rate Limit)

| Query | Results | Quality |
|-------|---------|---------|
| "individual consultant" AI ICT digital 2026 | HIGH | Found ITU, DevAid |
| "home-based consultant" ICT digital telecom 2026 | HIGH | Found ITU rosters |
| EBRD Go Digital Western Balkans consultant | HIGH | Found programme consultant roles |
| NTU consultant ICT AI digital Africa 2026 | MEDIUM | Found NTU PRIDA references |
| "expressions of interest" consultant ICT AI 2026 | MEDIUM | Found some WB procurement |
| "framework contract" EU ICT digital expert 2026 | LOW-MEDIUM | Mostly expired or generic |
| "international consultant" AI Western Balkans 2026 | LOW | Few results |
| PwC/Deloitte advisory international development ICT | LOW | Full-time roles, wrong profile |

## Key Verified Opportunities (Not Yet in Tracker)

1. **ITU Roster — Capacity & Digital Skills Development** — Score ~91 — home-based, deadline Sep 10, 2026, $280-430/day, Russian advantage
2. **ITU Roster — Emerging Technologies Digital Transformation** — Score ~87 — home-based, deadline Jun 30, 2026, $250-430/day
3. **ITU BDT Digital Ecosystem Consultant Roster** — Score ~85 — home-based, deadline Jul 31, 2026, Russian qualifies
4. **WBIF Broadband Infrastructure Albania** — Score ~84 — EIB €111.8M, 7000km fiber, tender next 12m
5. **WBIF Energy Transmission Digitalisation Albania** — Score ~82 — KfW €64.1M, 40 HV substations, tender next 12m
6. **EBRD Morocco Digital Factoring** — Score ~78 — deadline May 29, 2026
7. **ASI TAFFI 2.0/ICED Iraq** — Score ~76 — Expression of interest, international experts
8. **NRC NORCAP Expert Roster** — Score ~74 — 86 open deployments, roster-based

## ITU Consultant Roster Extraction Technique

ITU jobs.itu.int lists rosters at `/go/View-all-categories/8942455/` with pagination at 25 per page.
Use `browser_console` with `document.body.innerText.substring(document.body.innerText.indexOf('QUALIFICATIONS'))` to extract qualification details from individual roster pages.
Roster detail pages have consistent layout: title, location, deadline, organ, salary range, then QUALIFICATIONS section.