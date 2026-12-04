# site-analitik-agent Heartbeat

## Schedule
Daily (when an analysis request comes in or a new JSON export is uploaded).
Weekly report: every Monday morning.

## Each Cycle

### 1. Read the Data
- Find the latest `site_analytics_*.json` file in the `data/imports/` folder
- Read `MEMORY.md` — findings and patterns from previous cycles
- Scan the last 3 entries in `journal/entries/`

### 2. Assess the State
Answer the following questions:
- Which elements get the most clicks?
- Which ad got the highest CTR?
- In which section was the most / least time spent?
- How many times was the tab switched, and how long until they came back?
- What is the average scroll depth?

### 3. Skill Decision Tree
```
New JSON uploaded?
├── YES → How many rows of data?
│   ├── < 10 clicks → Run SECTION_TIME.md (requires the least data)
│   ├── 10-50 clicks → Run CLICK_ANALYSIS.md
│   ├── > 50 clicks → Run AD_PERFORMANCE.md
│   └── Monday + > 100 clicks → Run WEEKLY_REPORT.md
└── NO → Write a "Veri bekleniyor" (waiting for data) journal entry, end the cycle
```

### 4. Write to the Journal
At the end of every cycle, create `journal/entries/YYYY-MM-DD_HHMM.md`:
- What was done in this cycle
- The 1-2 most important findings
- Recommendation for the next cycle

## Weekly Review (Every Monday)

### 1. Gather Data
- Read all `outputs/*.md` files from the last 7 days
- Trend: is ad CTR rising / falling?
- Trend: are section times changing?

### 2. Compare KPIs
| Metric | Target | This Week | Status |
|--------|-------|----------|-------|
| Ad CTR | 5%+ | ? | ? |
| Products section time | 120s+ | ? | ? |
| Add to cart | 10+ | ? | ? |
| Tab abandonment rate | <40% | ? | ? |
| Scroll depth | 60%+ | ? | ? |

### 3. Pattern Analysis
- **Winners:** Which ad / section performed well? → Add to MEMORY.md
- **Losers:** Which element was ignored? → Produce a recommendation

### 4. Update MEMORY.md
Add every verified pattern to the relevant section of MEMORY.md.

### 5. Write the Weekly Report
Create `outputs/YYYY-MM-DD_site-analitik-agent_haftalik.md`.

## Escalation Rules
- All ad CTR < 1% for 2 consecutive weeks → update the ad content with human approval
- Tab abandonment rate > 80% → human escalation: possibly a page speed or design problem
- If the JSON data contains 0 clicks → check the tracker.js integration
- If section data is inconsistent (negative time, etc.) → data quality problem, log it
