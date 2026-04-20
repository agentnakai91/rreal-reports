# Sunday Snapshot — Step-by-Step Instructions

## Overview
A weekly PDF report comparing the current week vs the previous week across all 12 Rreal Tacos locations.
Generated every Monday morning. Sent to Miguel for review via email before distribution.

---

## Report Structure

### Page 1 — Data Tables
- **Header:** Sunday logo + "Snapshot" subtitle
- **KPI Cards (top row):** 6 cards — N Ratings, Avg Rating, Atmosphere, Value for Money, Service, Food & Drinks
  - Each shows current week value + % change vs previous week
- **Top table:** Current week (e.g. Apr 13–19) — ranked by Global Satisfaction ↓
- **Bottom table:** Previous week (e.g. Apr 6–12) — ranked by Global Satisfaction ↓
- **Columns:** Venue Name | N Ratings | Global Satisfaction | Service | Food and Drinks | Value for Money | Atmosphere

### Page 2 — Weekly Insights
- **Key Takeaways** (5 bullets auto-generated)
- **Top 3 Performing Locations** (green cards)
- **3 Areas for Improvement** (red cards — locations with most red scores)

---

## Data Source: Sunday Metabase Dashboard

**Login:** dashboard.sunday.cloud
- Email: miguel@rrealtacos.com
- Password: Tesla2025!
- Session saved: scripts/sunday_auth.json

**Reviews page URL:**
```
https://dashboard.sunday.cloud/venues/08ee445c-4d53-4465-9c6d-efb28545ea26/data-analytics/reviews
```

**Metabase embed token:** Captured by navigating to the reviews page (intercepted from network requests to m.sunday.cloud).
- Token expires every ~1 hour
- Saved to: scripts/sunday_embed_token.json

---

## Step-by-Step Data Pull

### Step 1 — Get Fresh Embed Token
Navigate to the reviews page using saved session cookies (scripts/sunday_auth.json).
Intercept the Metabase iframe request to m.sunday.cloud to capture the embed token.

Script: `scripts/sunday_scraper.py` (run with no args — handles token refresh automatically)

### Step 2 — Pull KPI Cards (Current Week)
Use Metabase API with `period=YYYY-MM-DD~YYYY-MM-DD` filter.

**Date range for current week:** Monday–Sunday of the most recent completed week
**Date range for previous week:** Monday–Sunday of the week before that

KPI card IDs (Dashboard 49):
| Metric | Dashcard ID | Card ID |
|--------|-------------|---------|
| Global Rating | 535 | 425 |
| Service | 536 | 429 |
| Food & Drinks | 537 | 426 |
| Atmosphere | 538 | 427 |
| Value for Money | 539 | 428 |
| N Ratings | 578 | 446 |
| Per Location (all sub-metrics) | 543 | 432 |
| Global Rating - details (per location weekly) | 569 | 444 |

API call example:
```
GET https://m.sunday.cloud/api/embed/dashboard/{token}/dashcard/543/card/432?period=2026-04-13~2026-04-19
```

### Step 3 — Calculate KPI Values
**DO NOT use the raw Metabase aggregate values** — they differ slightly from the Sunday dashboard UI.

Instead, calculate **weighted averages** from the per-location data:
```python
weighted_avg = sum(location['metric'] * location['n']) / sum(location['n'])
```

This matches exactly what Sunday shows in the "Previous 14 days → Previous" tab.

### Step 4 — Pull Per-Location Data
Query DC 543 / Card 432 with the date filter for EACH week separately.
- Current week: `period=YYYY-MM-DD~YYYY-MM-DD`
- Previous week: `period=YYYY-MM-DD~YYYY-MM-DD`

**IMPORTANT:** Always exclude Zocalo — Rreal Tacos locations only.
**IMPORTANT:** Both tables must have DIFFERENT data — never duplicate.

### Step 5 — Sort
Both tables ranked by Global Satisfaction descending.

---

## Color Rules (match Sunday dashboard exactly)
| Score | Color | Hex |
|-------|-------|-----|
| ≥ 4.50 | Green | #9ACD62 |
| 4.01 – 4.49 | Yellow | #FFD966 |
| ≤ 4.00 | Red/Pink | #F28B8B |

**4.0 exactly = RED** (not yellow)

---

## Scripts
- `scripts/sunday_scraper.py` — pulls all data, saves to `scripts/sunday_snapshot_data.json`
- `scripts/generate_sunday_snapshot.py` — generates HTML/PDF/PNG from data file
- `scripts/sunday_auth.json` — browser session cookies
- `scripts/sunday_embed_token.json` — cached Metabase token
- `scripts/sunday_snapshot_data.json` — output data file

---

## Output
- `dashboard/sunday_snapshot_YYYY-MM-DD.pdf`
- `dashboard/sunday_snapshot_YYYY-MM-DD.png`
- `dashboard/sunday_snapshot_YYYY-MM-DD.html`

---

## Delivery
1. Generate report
2. **Send to Miguel via WhatsApp first** for review (when media sends are working)
3. Wait for Miguel's approval
4. Send via email from agentnakai91@gmail.com → miguel@rrealtacos.com
5. Miguel will instruct who else to forward to

---

## Known Issues & Fixes Applied
- **2026-04-20:** Fixed per-location data to use date-filtered weekly data (not all-time averages)
- **2026-04-20:** Fixed KPI values to use weighted averages from per-location data
- **2026-04-20:** Fixed color threshold — 4.0 = red, not yellow
- **2026-04-20:** Zocalo permanently excluded from all tables
- **2026-04-20:** WhatsApp media sends broken for self-chat — use email for review until fixed
