# Impactpool Verification via Curl (Camoufox Fallback)

When Camoufox is unavailable, verify Impactpool opportunities with `curl` + regex.
Impactpool is server-rendered — no JS needed for meta tags.

## Pattern: Check if a job is still open or expired

```bash
curl -s --max-time 15 "https://www.impactpool.org/jobs/{JOB_ID}" | python3 -c "
import sys, re
text = sys.stdin.read()
# Title
m = re.search(r'<title>(.*?)</title>', text)
if m: print(f'TITLE: {m.group(1)}')
# Deadline from meta description or page text
for m in re.finditer(r'deadline:\s*(.*?)</div>', text, re.I):
    print(f'DEADLINE: {m.group(1).strip()}')
# Also look for 'Closing Date' / ISO dates
for m in re.finditer(r'(\d{4}-\d{2}-\d{2})', text):
    print(f'ISO_DATE: {m.group(1)}')
for m in re.finditer(r'(\d{1,2}\s+(?:Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)[a-z]*\s+\d{4})', text, re.I):
    print(f'TXT_DATE: {m.group(1)}')
# Org from meta
m = re.search(r'<meta[^>]*description[^>]*content=\"([^\"]+)', text)
if m: print(f'DESC: {m.group(1)[:200]}')
# Extract org from structured data
m = re.search(r'\"organization\":\"([^\"]+)', text)
if m: print(f'ORG_JSON: {m.group(1)}')
"
```

## Known Results from 2026-06-06 Scan

| Job ID | Org | Deadline | Status |
|--------|-----|----------|--------|
| 1192654 | World Bank Group — E T Consultant | April 02, 2026 | ❌ EXPIRED |
| 966406 | WFP — Senior Digital Advisor A.I. | August 01, 2023 | ❌ EXPIRED (very old) |
| 1188591 | UNESCO — Sr Consultant AI Policy | 09-JAN-2026 | ❌ EXPIRED |
| 1173571 | AIIB — Digital Innovation Consultant | Sep 22, 2025 | ❌ EXPIRED |
| 1207308 | WHO — Digital Health and AI Advisor | April 24, 2026 | ❌ EXPIRED |

## Blocked Sources (Cloudflare / Login)

The following redirect to captcha/login or "Just a moment..." and are NOT accessible via curl:

- WBIF (wbif.eu/procurements)
- Expert360 (expert360.com)
- Untalent JS-rendered pages (curl gets "Just a quick check" wrapper)
- EBRD SMART GEP portal
- OSCE jobs portal (hosted externally)
- DevelopmentAid (requires login)