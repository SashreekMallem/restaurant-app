# Y Combinator 2024 batches: Winter 2024 (W24), Summer 2024 (S24), Fall 2024 (F24)

Research date: 2026-12-04. Companion dataset: `yc_2024_batches.csv` in this folder.

**CSV rows written: 590** (W24 = 248, S24 = 248, F24 = 94), plus 1 header row. Verified: the file parses as RFC-4180 CSV in UTF-8 with exactly 12 columns per row. There are 0 duplicates by company name and batch, every source_url is unique, and the per-batch row counts match the totals below.

How the dataset was built: all rows come from the community-maintained yc-oss mirror of YC's public company directory. The mirror was last updated 2026-12-04T12:07Z ([yc-oss meta](https://yc-oss.github.io/api/meta.json)), and the batch files are [W24](https://yc-oss.github.io/api/batches/winter-2024.json), [S24](https://yc-oss.github.io/api/batches/summer-2024.json) and [F24](https://yc-oss.github.io/api/batches/fall-2024.json). These batch files match the 2024 records in `companies/all.json` exactly (590 IDs, no differences). The columns were filled as follows:
- **company, one_liner, location, website, status, source_url:** taken directly from the YC directory record.
- **what_they_do:** the first 1–2 sentences of YC's long_description, cleaned and capped at 300 characters. 27 rows were rewritten by hand because the source text was a team bio, marketing fluff or empty.
- **category and is_ai:** assigned by keyword and taxonomy rules over YC's industry, subindustry, tags and tagline. All 590 rows were then reviewed by hand, and about 135 category or AI flags were corrected.

---

## 1. How many companies were in each batch, and what does each one do?

### Takeaway
YC's public directory currently lists 248 W24, 248 S24 and 94 F24 companies, 590 in total. These are slightly below the official intake counts: YC said 260 for W24, and TechCrunch said 95 for F24. The gap is most likely companies that have since hidden or removed their directory profiles. Every listed company is in the CSV with its tagline and a plain-English description.

### Cited Findings
**W24**
- 248 W24 companies are in the YC directory today — [yc-oss W24 file](https://yc-oss.github.io/api/batches/winter-2024.json). Crustdata, a third-party tracker, also counts 248 — [Crustdata W24](https://crustdata.com/tools/yc-companies/batch/w24).
- YC's own count is 260 companies, selected from more than 27,000 applications, an acceptance rate under 1% — [YC blog: Meet the W24 batch](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch).
- About 243 W24 startups pitched at Demo Day — [Wing VC](https://www.wing.vc/content/yc-w24-demo-day-the-implications-for-enterprise-tech); [Fast Company](https://www.fastcompany.com/91088068/y-combinator-demo-day-winter-2024-batch).
- W24 Demo Day coverage was published on 2024-04-03 — [TechCrunch](https://techcrunch.com/2024/04/03/y-combinator-winter-2024-demo-day-ai-startups-standouts/).

**S24**
- 248 S24 companies are in the directory — [yc-oss S24 file](https://yc-oss.github.io/api/batches/summer-2024.json); [Crustdata S24](https://crustdata.com/tools/yc-companies/batch/s24).
- I found no official YC count for S24. Other figures conflict:
  - Sifted reported that 11 of "the 223 companies accepted" were European — [Sifted](https://sifted.eu/articles/european-startups-ycombinator-s24).
  - Wing counted 243 startups at S24 Demo Day — [Wing VC S24](https://wing.vc/content/y-combinator-demo-day-2024-ai-agents).
- YC moved the summer batch a month later, so S24 ran from July to September 2024 — [YC blog](https://www.ycombinator.com/blog/apply-ycs24). The S24 Demo Days were covered on 2024-09-25 and 2024-09-26 — [TechCrunch Day 1](https://techcrunch.com/2024/09/25/13-companies-from-yc-demo-day-1-that-are-worth-paying-attention-to); [TechCrunch Day 2](https://techcrunch.com/2024/09/26/9-startups-that-stood-out-on-yc-demo-day-2/).

**F24**
- 94 F24 companies are in the directory — [yc-oss F24 file](https://yc-oss.github.io/api/batches/fall-2024.json); [Crustdata F24](https://crustdata.com/tools/yc-companies/batch/f24).
- TechCrunch put the batch at 95 companies — [TechCrunch](https://techcrunch.com/2024/12/07/the-four-startups-from-ycs-fall-batch-that-enterprises-should-pay-attention-to).
- F24 was YC's first fall batch. It "begins in San Francisco on Sunday, 9/29", Demo Day was in early December, and YC said the batch was "likely to have fewer companies than our Summer and Winter batches" — [YC blog: Fall 2024](https://www.ycombinator.com/blog/yc-fall-2024).

**Dataset values**
- cohort_start in the CSV: W24 = 2024-01 (the default), S24 = 2024-07 (per YC's July–September statement) and F24 = 2024-09 (per YC's 9/29 kickoff).

### Inferences
- The directory undercounts official intake by about 12 companies for W24 and 1 for F24. It cannot be reconciled for S24 because there is no official figure. The missing companies are probably ones that hid or deleted their profiles, which is common after a shutdown, stealth pivot or acqui-hire.
- Many descriptions reflect pivots made after the batch. The directory's former_names field shows renames such as:

| Then | Now |
|---|---|
| Lumen Orbit | Starcloud |
| Exa Laboratories | Zettascale Computing |
| Leya | Legora |
| PearAI | Streamable |
| Manicode / Codebuff | Freebuff |
| Unriddle | Anara |
| Passage | Lore |
| Danswer | Onyx |
| RevisionDojo | General Learning |

  The CSV therefore describes what each company does today (December 2026), not its Demo Day pitch.

### Gaps
- I could not identify the roughly 12 W24 companies and 1 F24 company that are in YC's official counts but missing from the directory. YC does not publish its historical batch rosters.
- No official S24 intake count was found.
- 3 companies have no tagline (Fractal Labs, Overeasy, Propaya).
- 27 have no long description, so what_they_do falls back to the tagline or an explanatory note.
- 8 have no website: Mango Health, Celest, Abel, Fileforge, Arcane, Flyflow, Storia AI and Lilac Labs.
- The W24 cohort_start of 2024-01 was not separately confirmed against an official kickoff date.

---

## 2. Category, location, website and status of each company

### Takeaway
About 20% of companies fall in "B2B software & vertical AI", the largest category. Healthcare & biotech, fintech & insurance, and developer tools each make up 12–14%. Roughly 84–88% of each batch is US-based, with San Francisco alone at 55–61%. As of December 2026, 87.6% of the 590 companies are listed Active, 7.8% Inactive and 4.6% Acquired.

### Cited Findings
**Category breakdown.** Each company has exactly one category, assigned by me using the rules described above. Counts are from the CSV, and all underlying data is from the YC directory via [yc-oss](https://yc-oss.github.io/api/batches/winter-2024.json).

| Category | W24 | S24 | F24 | All 2024 |
|---|---|---|---|---|
| AI infrastructure & models | 22 (9%) | 22 (9%) | 13 (14%) | 57 (10%) |
| Developer tools | 32 (13%) | 23 (9%) | 17 (18%) | 72 (12%) |
| B2B software & vertical AI | 50 (20%) | 52 (21%) | 17 (18%) | 119 (20%) |
| Fintech & insurance | 31 (12%) | 34 (14%) | 11 (12%) | 76 (13%) |
| Healthcare & biotech | 40 (16%) | 28 (11%) | 13 (14%) | 81 (14%) |
| Consumer & social | 21 (8%) | 13 (5%) | 4 (4%) | 38 (6%) |
| Commerce & marketplaces | 4 (2%) | 7 (3%) | 1 (1%) | 12 (2%) |
| Hardware, robotics & manufacturing | 10 (4%) | 23 (9%) | 4 (4%) | 37 (6%) |
| Climate & energy | 3 (1%) | 8 (3%) | 1 (1%) | 12 (2%) |
| Defense, aerospace & government | 7 (3%) | 10 (4%) | 4 (4%) | 21 (4%) |
| Security | 6 (2%) | 4 (2%) | 1 (1%) | 11 (2%) |
| Education | 3 (1%) | 3 (1%) | 2 (2%) | 8 (1%) |
| Real estate & construction | 6 (2%) | 9 (4%) | 4 (4%) | 19 (3%) |
| Food, restaurant & hospitality | 6 (2%) | 2 (1%) | 1 (1%) | 9 (2%) |
| Logistics & supply chain | 6 (2%) | 10 (4%) | 1 (1%) | 17 (3%) |
| Other | 1 (0%) | 0 (0%) | 0 (0%) | 1 (0%) |
| **Total** | **248** | **248** | **94** | **590** |

**YC's own top-level industry tags**, as listed in the directory — [yc-oss](https://yc-oss.github.io/api/batches/summer-2024.json):

| YC industry | W24 | S24 | F24 |
|---|---|---|---|
| B2B | 155 | 161 | 55 |
| Healthcare | 30 | 22 | 10 |
| Consumer | 28 | 17 | 11 |
| Fintech | 18 | 13 | 7 |
| Industrials | 10 | 26 | 5 |
| Real Estate & Construction | 3 | 4 | 4 |
| Education | 3 | 1 | 1 |
| Government | 1 | 4 | 1 |

At intake, YC's own W24 vertical split was: B2B SaaS/Enterprise 65%, Consumer 11%, Healthcare 10%, Fintech 8%, Industrials 4%, Govtech 1% and Edtech 1% — [YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch).

**Food, restaurant & hospitality** (relevant to this project). Nine companies:
- **W24:** Scout (CPGScout), AI sales insights for consumer-products brands using retailer and syndicated data such as SPINS and NielsenIQ.
- **W24:** Conduit (formerly HostAI), an AI agent platform for hospitality operations.
- **W24:** BetterBasket, AI pricing and promotion agents for grocery retailers.
- **W24:** Triply, AI-powered quoting, booking and payment infrastructure for travel agencies, tour operators and hotels in emerging markets.
- **W24:** BiteSight, a video-first food-delivery app, now Inactive.
- **W24:** Forge Rewards, a "Starbucks app for restaurants".
- **S24:** ProhostAI, an AI property manager for Airbnb and short-term-rental hosts.
- **S24:** Lilac Labs, voice AI that takes drive-thru orders for QSRs, now Inactive.
- **F24:** Vaya, an app to rank, log and share places, which YC classifies under Food & Beverage.

Source: [yc-oss data](https://yc-oss.github.io/api/batches/winter-2024.json); individual pages such as [Lilac Labs](https://www.ycombinator.com/companies/lilac-labs).

**Location**, taken from each company's first listed location, with HQ shown as city and country:

| | W24 | S24 | F24 |
|---|---|---|---|
| San Francisco | 149 (60.1%) | 152 (61.3%) | 52 (55.3%) |
| New York City | 42 (16.9%) | 30 (12.1%) | 21 (22.3%) |
| All US | 208 (83.9%) | 206 (83.1%) | 83 (88.3%) |
| Outside the US | 28 (11.3%) | 33 (13.3%) | 11 (11.7%) |
| Remote or not listed | 12 | 9 | 0 |

Non-US HQs by country:
- **W24:** UK 8, India 5, Canada 4, France 4, Germany 3, and one each in Sweden, Brazil, Jordan and Kenya.
- **S24:** UK 15, France 5, Germany 4, Canada 3, India 3, and one each in Sweden, Argentina and Turkey.
- **F24:** Germany 4, France 2, UK 2, and one each in Israel, Hong Kong and Singapore.

Source: [yc-oss](https://yc-oss.github.io/api/batches/fall-2024.json).

**Status in the YC directory today:**

| Status | W24 | S24 | F24 |
|---|---|---|---|
| Active | 202 | 229 | 86 |
| Inactive | 31 | 11 | 4 |
| Acquired | 15 | 8 | 4 |

Source: [yc-oss](https://yc-oss.github.io/api/batches/winter-2024.json). Crustdata's "active" counts (W24 204, S24 230, F24 86, as of 2026-11-30) are close to these — [Crustdata W24](https://crustdata.com/tools/yc-companies/batch/w24).

**Companies YC lists as Acquired:**
- **W24:** Onyx, Verse Therapy, Lucite, StarJar, Speck, Consul, Resonance, Browser Buddy, Trieve, floatingpoint, Focal, Sample, Lumetric, Arcane, Senso.
- **S24:** Central, Remade, Thyme, Sepal AI, Hey Revia, Anglera, Midship, Conductor.
- **F24:** AutoComputer, Curo, Gander, HumanLayer.

Source: [yc-oss](https://yc-oss.github.io/api/batches/summer-2024.json).

Press confirms three of the acquisitions:

| Company (batch) | Acquirer | Date | Source |
|---|---|---|---|
| Trieve (W24) | Mintlify | July 2025 | [Mintlify blog](https://www.mintlify.com/blog/mintlify-acquires-trieve-to-improve-rag-search-in-documentation) |
| Sepal AI (S24) | Mercor | Feb 2026 | [Orrick](https://www.orrick.com/en/News/2026/02/Mercor-Acquires-Sepal-AI) |
| HumanLayer (F24) | Factory | Nov 2026 | [The New Stack](https://thenewstack.io/factory-acquires-humanlayer-agents) |

**Inactive companies** include W24's K-Scale Labs (open-source humanoid robots), Tesseral, Quary and Firebender, and S24's deepsilicon, Lilac Labs and Baseline AI — [yc-oss](https://yc-oss.github.io/api/batches/winter-2024.json).

**Team size**, from the YC directory today:

| | W24 | S24 | F24 |
|---|---|---|---|
| Median | 5 | 4 | 3 |
| Mean | 13.1 | 9.4 | 6.4 |
| Companies with 20+ people | 28 | 18 | 7 |
| Companies with 50+ people | 7 | 4 | 0 |

Source: [yc-oss](https://yc-oss.github.io/api/batches/winter-2024.json).

### Inferences
- The Inactive share rises with age: 12.5% for W24, 4.4% for S24 and 4.3% for F24. This is consistent with normal post-YC attrition. YC's directory status likely lags reality, so true failure rates are probably higher.
- Both W24 and S24 are heavily B2B. S24 has noticeably more hardware, robotics and industrial companies than W24 (YC "Industrials": 26 vs 10).

### Gaps
- **Categories are my classification.** Borderline calls:
  - Rove (hotel and dining miles) was placed in Consumer rather than hospitality.
  - Triply and ProhostAI were placed in hospitality.
  - AI-chip makers (Zettascale, deepsilicon) were placed in Hardware.
  - Starcloud (orbital data centers) was placed in Defense/aerospace.
  - Fitness and health coaching apps follow YC's subindustry tag.
- **Locations:** 10 rows have no location ("Unknown") and 6 list only "Remote".
- **Acquirers:** for most "Acquired" companies, including Onyx, Central and Conductor, I found no press confirmation of the acquirer. The status relies on YC's directory alone. A March 2025 TechCrunch piece describes Onyx as independent — [TechCrunch](https://www.techcrunch.com/2025/03/12/why-onyx-thinks-its-open-source-solution-will-win-enterprise-search/) — and no later deal was found.

---

## 3. AI share, B2B vs consumer, and dominant themes

### Takeaway
On current product descriptions, 83.5% of W24, 86.7% of S24 and 86.2% of F24 companies are AI-centric (85.3% overall). About 87–91% of each batch sells to businesses. AI agents ("AI employees") are the dominant theme throughout. Coding and dev tools, voice AI and vertical AI for healthcare, finance and legal follow. S24 shows a jump in robotics, defense, space and data-center/compute companies. F24 skews further toward agent infrastructure, evals and observability.

### Cited Findings
**AI share in the CSV**, where is_ai = yes means the core product is built on AI/ML: W24 207 of 248 (83.5%), S24 215 of 248 (86.7%), F24 81 of 94 (86.2%) — derived from [yc-oss](https://yc-oss.github.io/api/batches/winter-2024.json) descriptions and tags. Of the 590 companies, 361 carry YC's "AI" tag.

**Batch-time AI estimates** are lower for W24 and S24, and the sources conflict:
- **W24:**
  - YC said "at least 50%" of W24 companies were building around AI — [YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch).
  - TechCrunch counted 86 W24 startups listed as AI in YC's directory at Demo Day, roughly double W23 — [TechCrunch](https://techcrunch.com/2024/04/03/y-combinator-winter-2024-demo-day-ai-startups-standouts/).
- **S24:** A newsletter estimated 77% of S24 was "building in AI", up from 70% in W24 and 57% in S23 — [Stealth Startup Spy #154](https://stealthstartupspy.substack.com/p/stealth-startup-spy-154-y-combinator); [#169](https://stealthstartupspy.substack.com/p/stealth-startup-spy-169-y-combinator).
- **F24:** TechCrunch calculated that about 87% of the 95 F24 startups were AI companies — [TechCrunch](https://techcrunch.com/2024/12/07/the-four-startups-from-ycs-fall-batch-that-enterprises-should-pay-attention-to).

**B2B vs consumer.** I counted a company as consumer-facing if its YC industry is Consumer, its category is Consumer & social, or it carries a "Consumer" tag without "B2B".

| | Consumer-facing | Business-facing |
|---|---|---|
| W24 | 32 (12.9%) | 216 (87.1%) |
| S24 | 22 (8.9%) | 226 (91.1%) |
| F24 | 12 (12.8%) | 82 (87.2%) |

Other sources give similar splits:
- Wing found 75% (182 of 243) of W24 Demo Day companies were B2B-tagged — [Wing VC](https://www.wing.vc/content/yc-w24-demo-day-the-implications-for-enterprise-tech).
- YC's own W24 split had Consumer at 11% — [YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch).

**Theme frequency.** This is the share of companies whose tagline or the first 400 characters of their description match a theme's keywords. A company can match several themes. Data: [yc-oss](https://yc-oss.github.io/api/batches/summer-2024.json).

| Theme | W24 | S24 | F24 |
|---|---|---|---|
| AI agents / "AI employees" | 28.6% | 28.2% | 34.0% |
| AI coding / software-engineering agents & QA | 16.1% | 10.5% | 13.8% |
| Voice AI / phone & call automation | 10.5% | 7.7% | 10.6% |
| Sales & marketing automation | 10.5% | 6.9% | 9.6% |
| LLM/agent evals, observability, guardrails, training data | 5.2% | 6.9% | 11.7% |
| Finance back-office / accounting / compliance | 6.0% | 8.5% | 7.4% |
| Healthcare admin (RCM, prior auth, intake, scribes) | 6.0% | 5.6% | 5.3% |
| Legal AI | 2.8% | 4.8% | 6.4% |
| Robotics & physical AI | 2.4% | 6.0% | 1.1% |
| Data centers & AI compute | 3.2% | 5.2% | 2.1% |
| Defense, space & drones | 1.6% | 3.2% | 3.2% |

**What press and VCs said about themes:**
- **S24:** Wing named AI agents, voice AI agents, AI copilots and AI devtools as core S24 themes — [Wing VC](https://wing.vc/content/y-combinator-demo-day-2024-ai-agents). Robotics increased, with more robotics-tagged companies in S24 than in any prior batch — [Stealth Startup Spy](https://stealthstartupspy.substack.com/p/stealth-startup-spy-169-y-combinator).
- **F24:** TechCrunch noted a focus on customer-service AI and AI agents. It highlighted four startups that help enterprises monitor AI for errors: HumanLayer, Raycaster, Galini and CTGT — [TechCrunch](https://techcrunch.com/2024/12/07/the-four-startups-from-ycs-fall-batch-that-enterprises-should-pay-attention-to).
- **W24:** TechCrunch framed Demo Day as confirmation of an AI bubble — [TechCrunch](https://techcrunch.com/2024/04/03/ycs-winter-2024-demo-day-confirms-that-we-are-indeed-in-an-ai-bubble/).

### Inferences
- The gap between batch-time AI estimates (50–77% for W24 and S24) and current-description shares (84–87%) suggests many 2024 companies pivoted toward or re-branded around AI after Demo Day. Treat the CSV's is_ai field as "AI-centric today", not "AI-centric at Demo Day".
- The trend from W24 to F24 runs from AI apps (copilots, voice agents, vertical AI) toward the tooling layer for agents: evals, observability, guardrails, sandboxes, memory and context. F24 has the highest share of AI-infrastructure and developer-tools companies (32% combined vs 22% for W24 and 18% for S24).

### Gaps
- is_ai and the themes are keyword-based on current descriptions. A company that only mentions AI in passing may be flagged yes, though I manually corrected obvious false positives and negatives.
- No official YC AI-share figure exists for S24 or F24.

---

## 4. Notable companies (15–25 per batch)

### Takeaway
The breakout companies of 2024 are W24's Legora (legal AI, about $8.8B valuation by Oct 2026) and Model ML (finance AI, $1.5B), and S24's Starcloud (orbital data centers, $2.3B), Corgi (AI-native insurance carrier, unicorn) and Emergent (vibe coding, $1.5B). F24 is younger and smaller, led by telli (voice AI), Archil (storage for AI) and Sphinx (bank compliance AI).

### Cited Findings
**W24 (ordered roughly by scale or prominence)**
- **Legora** (formerly Leya), Stockholm.
  - **What it does:** An "agentic operating system for legal work", AI for law firms. YC lists a team of 900.
  - **Funding:** $550M Series D led by Accel at a $5.55B valuation in March 2026 — [TechCrunch](https://techcrunch.com/2026/03/10/legora-reaches-5-55-billion-valuation-as-ai-legaltech-boom-endures/). Reported to have raised again at an $8.8B valuation in October 2026 — [Bloomberg Government](https://news.bgov.com/artificial-intelligence/legal-ai-startup-legora-raises-funds-at-8-8-billion-valuation).
  - **Conflict:** Crustdata only lists a $50M Series D extension (April 2026) as its latest round — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **Model ML**, London.
  - **What it does:** AI agents for bankers, consultants and investors.
  - **Funding:** $250M Series B at a $1.5B valuation in November 2026, co-led by General Atlantic and QED, after a $75M Series A in November 2025 — [tech.eu](https://tech.eu/2026/11/17/model-ml-hits-15b-valuation-with-250m-raise-just-18-months-after-emerging-from-stealth/).
  - **Team:** 180 per YC — [YC](https://www.ycombinator.com/companies/model-ml).
- **Reducto**, San Francisco.
  - **What it does:** Document-parsing and ingestion platform for AI.
  - **Funding:** $24.5M Series A led by Benchmark, then a $75M Series B led by a16z (October 2025), for $108M in total. The company says it has processed over a billion pages — [Reducto](https://reducto.ai/blog/reducto-series-b-funding).
- **Artisan**, San Francisco.
  - **What it does:** "AI employees", starting with the Ava AI sales agent. Known for its "Stop Hiring Humans" billboards.
  - **Funding:** $25M Series A in April 2025 — [TechCrunch](https://techcrunch.com/2025/04/09/artisan-the-stop-hiring-humans-ai-agent-startup-raises-25m-and-is-still-hiring-humans).
- **Greptile**, San Francisco.
  - **What it does:** AI code-review agent.
  - **Funding:** $25M round led by Benchmark in September 2025 — [SiliconANGLE](https://siliconangle.com/2025/09/23/greptile-bags-25m-funding-take-coderabbit-graphite-ai-code-validation/). TechCrunch had earlier reported a roughly $180M valuation in talks — [TechCrunch](https://techcrunch.com/2025/07/18/benchmark-in-talks-to-lead-series-a-for-greptile-valuing-ai-code-reviewer-at-180m-sources-say).
- **Gumloop** (formerly AgentHub), San Francisco.
  - **What it does:** No-code AI agent and workflow builder. Customers cited include Shopify, Ramp, Gusto and Instacart.
  - **Funding:** $50M Series B led by Benchmark in March 2026 — [TechCrunch](https://techcrunch.com/2026/03/12/gumloop-lands-50m-from-benchmark-to-turn-every-employee-into-an-ai-agent-builder/).
- **Garage**, NYC.
  - **What it does:** AI-powered marketplace where local governments and essential-services businesses buy and sell mission-critical assets.
  - **Funding:** Crustdata lists a $41M Series B in November 2026 — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **Ubicloud**: an open-source alternative to AWS. Crustdata lists a $49.6M round in October 2026 — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **Blacksmith**: runs GitHub Actions CI faster and cheaper on gaming CPUs. Crustdata lists a $66M raise in the last 12 months — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **Retell AI**, San Francisco: AI phone agents for contact centers, with a team of 50 per YC — [YC](https://www.ycombinator.com/companies/retell-ai).
- **Datacurve**, San Francisco.
  - **What it does:** Expert coding datasets for training and evaluating LLMs, sourced via a gamified bounty platform for engineers.
  - **Recognition:** TechCrunch Demo Day standout — [TechCrunch](https://techcrunch.com/2024/04/03/y-combinator-winter-2024-demo-day-ai-startups-standouts/). YC marks it Growth stage with a team of 25 — [YC](https://www.ycombinator.com/companies/datacurve).
- **Other TechCrunch W24 Demo Day standouts** — [TechCrunch](https://techcrunch.com/2024/04/03/y-combinator-winter-2024-demo-day-ai-startups-standouts/):
  - **Hazel:** AI for government contracting and procurement.
  - **Andy AI:** an AI scribe for home-health nurses.
  - **Precip:** AI precipitation forecasting.
  - **Maia:** an AI relationship app for couples.
- **Trellis AI**: AI to speed patients' access to medication. Team of 55, and among W24's most active hirers at 17 roles — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **Astro Mechanica**: supersonic jet engines and aircraft. Team of 52, with 29 open roles — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **PointOne** (AI time-tracking for law firms), **Centralize** (relationship intelligence for enterprise sales) and **Zep AI** (context and memory layer for agents): the fastest 6-month headcount growth in W24, at +100% to +107% — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w24).
- **FurtherAI**: an "AI workforce" for insurers. YC marks it Growth stage with a team of 36 — [YC](https://www.ycombinator.com/companies/furtherai).
- **Trieve**: search, RAG and recommendations API, acquired by Mintlify in July 2025 — [Mintlify](https://www.mintlify.com/blog/mintlify-acquires-trieve-to-improve-rag-search-in-documentation).
- **K-Scale Labs**: open-source humanoid robots, now listed Inactive — [YC](https://www.ycombinator.com/companies/k-scale-labs).

**S24**
- **Starcloud** (formerly Lumen Orbit), Redmond/Seattle.
  - **What it does:** Building data centers in orbit. It was a Demo Day pick for "data centers in space" — [TechCrunch](https://techcrunch.com/2024/09/25/13-companies-from-yc-demo-day-1-that-are-worth-paying-attention-to).
  - **Funding:** $170M Series A at $1.1B led by Benchmark and EQT in March 2026, described in its announcement as YC's fastest-ever unicorn, 17 months after the batch — [TechCrunch](https://techcrunch.com/2026/03/30/starcloud-raises-170-million-series-ato-build-data-centers-in-space); [Business Wire](https://www.businesswire.com/news/home/20260330024111/en/). A $250M extension at a $2.3B valuation followed in August 2026 — [SiliconANGLE](https://siliconangle.com/2026/08/21/starcloud-raises-250m-to-build-ai-data-centers-in-orbit/).
- **Corgi**, San Francisco.
  - **What it does:** AI-native, full-stack insurance carrier for startups. YC lists a team of 450.
  - **Funding:**
    - $108M at a $630M valuation in January 2026 — [Axios](https://www.axios.com/pro/fintech-deals/2026/01/08/startup-insurer-corgi-108-million-630-million-valuation).
    - $160M Series B at $1.3B led by TCV — [Corgi](https://www.corgi.insure/press-releases/series-b).
    - $106M at $2.6B in late May 2026 — [Tech Funding News](https://techfundingnews.com/yc-unicorn-corgi-doubles-valuation-to-2-6b-in-three-weeks-with-106m-raise-to-modernise-commercial-insurance/).
  - **Unconfirmed:** reports of a later $4–5B valuation.
- **Emergent**, San Francisco and India.
  - **What it does:** AI app builder ("vibe coding").
  - **Funding:** $130M Series C at a $1.5B valuation in July 2026 — [TechCrunch](https://techcrunch.com/2026/07/15/indian-ai-coding-startup-emergent-becomes-a-unicorn-just-over-a-year-after-launch/). This followed a $70M Series B at $300M in January 2026 — [SiliconANGLE](https://siliconangle.com/2026/01/20/vibe-coding-startup-emergent-triples-valuation-70m-funding-round/).
- **Mem0** (formerly Embedchain): memory layer for AI agents. Raised $24M across seed and Series A in October 2025 — [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps).
- **Conveo**, London: AI-run consumer research. Team of 90 and 16 open roles — [Crustdata S24](https://crustdata.com/tools/yc-companies/batch/s24).
- **TechCrunch S24 Demo Day picks** — [TechCrunch Day 2](https://techcrunch.com/2024/09/26/9-startups-that-stood-out-on-yc-demo-day-2/):
  - **Silurian:** weather and Earth foundation models, built by ex-Microsoft Aurora researchers.
  - **Exa Laboratories** (now Zettascale Computing): energy-efficient AI chips, reporting about 28x H100 efficiency in early tests.
  - **Entangl:** AI that finds and fixes data-center engineering issues, with deals with AWS and Vodafone.
  - **Kopra Bio:** an immuno-oncology viral therapy.
  - **Theseus:** drones that navigate without GPS.
  - **XTraffic:** AI traffic lights.
  - **Oway:** shared freight.
- **More TechCrunch S24 picks** — [TechCrunch Day 1](https://techcrunch.com/2024/09/25/13-companies-from-yc-demo-day-1-that-are-worth-paying-attention-to):
  - **Hamming AI:** testing for voice agents.
  - **Azalea Robotics:** airport baggage robots.
  - **Spaceium:** in-space refueling.
  - **SchemeFlow:** AI construction-approval reports.
- **Coval**: simulation and evals for voice and chat agents, team of 25. **Codes Health**: AI medical-record retrieval, team of 45, +103% headcount growth. **Plume**: renewables deployment, +140% headcount growth — [Crustdata S24](https://crustdata.com/tools/yc-companies/batch/s24).
- **David AI**: audio datasets for AI labs. Among S24's most active hirers, with 17 roles — [Crustdata S24](https://crustdata.com/tools/yc-companies/batch/s24).
- **Domu** (AI collections agents, team of 50), **ClaimSorted** (insurance-claims TPA, 50) and **TaxGPT** (45): S24's largest teams after Corgi and Conveo — [yc-oss](https://yc-oss.github.io/api/batches/summer-2024.json).
- **Sepal AI**: training data and evals for frontier labs, acquired by Mercor in February 2026 — [Orrick](https://www.orrick.com/en/News/2026/02/Mercor-Acquires-Sepal-AI).
- **YC "Growth"-stage S24 companies:** Parahelp (AI support agents), Diode Computers (AI circuit-board design) and Weave Robotics (home robot "Isaac", team of 26) — [yc-oss](https://yc-oss.github.io/api/batches/summer-2024.json).

**F24**
- **telli**, Berlin: AI voice agents for customer-facing operations. Raised a $15M seed in July 2026 ($18.6M total) and has a team of 45 — [Crustdata F24](https://crustdata.com/tools/yc-companies/batch/f24).
- **Archil**: high-performance file system that connects AI to data. Raised an $11M Series A in April 2026 ($18.2M total) and is the only F24 company YC marks Growth stage — [Crustdata F24](https://crustdata.com/tools/yc-companies/batch/f24).
- **Sphinx**: AI compliance analysts for banks and fintechs. Raised a $7.1M seed in February 2026 — [Crustdata F24](https://crustdata.com/tools/yc-companies/batch/f24).
- **Crustdata**: real-time B2B company and people data APIs. Raised a $6M seed in October 2025 ($12M total) — [Crustdata F24](https://crustdata.com/tools/yc-companies/batch/f24). This figure comes from Crustdata's own site.
- **TechCrunch F24 enterprise picks** — [TechCrunch](https://techcrunch.com/2024/12/07/the-four-startups-from-ycs-fall-batch-that-enterprises-should-pay-attention-to):
  - **CTGT:** AI hallucination and model auditing, tested with Fortune 10 companies; +117% 6-month headcount growth per [Crustdata](https://crustdata.com/tools/yc-companies/batch/f24).
  - **Galini:** compliance guardrails for AI apps.
  - **Raycaster:** a research agent for enterprise sales.
  - **HumanLayer:** an API for agents to get human approval; it later pivoted to a coding-agent IDE and was acquired by Factory — [The New Stack](https://thenewstack.io/factory-acquires-humanlayer-agents).
- **Largest F24 teams** — [yc-oss](https://yc-oss.github.io/api/batches/fall-2024.json):
  - **General Learning** (formerly RevisionDojo): AI tutors for students, team of 35.
  - **Beglaubigt.de / Openlaw:** German legal back-office, team of 30.
  - **Ember:** AI revenue-cycle management, team of 25.
  - **CollectWise:** AI debt collection, team of 22.
  - **Metreecs:** AI retail demand forecasting, Paris, team of 20.
- **Agent tooling** — [yc-oss](https://yc-oss.github.io/api/batches/fall-2024.json):
  - **Cekura:** voice and chat agent testing.
  - **Revyl:** verification infrastructure for coding agents.
  - **Freebuff** (formerly Codebuff/Manicode): free coding agent.
  - **Lingo.dev:** localization engineering.
  - **Capy:** agent swarms for engineering.
  - **Laminar:** enterprise systems delivery, +138% 12-month growth per [Crustdata](https://crustdata.com/tools/yc-companies/batch/f24).
- **Streamable** (formerly PearAI, an AI code editor): now builds tools for IRL live-streamers — [yc-oss](https://yc-oss.github.io/api/batches/fall-2024.json).

### Inferences
- Three of the four biggest outcomes — Legora, Corgi and Model ML — are vertical AI in regulated industries (legal, insurance, finance). The fourth, Starcloud, is deep-tech infrastructure. Generic horizontal AI apps are less represented among breakouts.
- Benchmark appears repeatedly as lead investor: Reducto, Greptile, Gumloop and Starcloud.

### Gaps
- Funding data was not collected for all 590 companies. The notable lists rely on press I could verify, Crustdata (a third-party aggregator using LinkedIn-style data, which can lag or differ from press), and YC directory fields (team size, Growth stage).
- Valuation figures for Legora (October 2026) and Corgi (after May 2026) are reported but not reconciled across sources.
- I found no press for the Ubicloud ($49.6M), Blacksmith ($66M) or Garage ($41M) rounds beyond Crustdata.
- I found no 2025–26 funding press for Retell AI, Datacurve, Coval, Parahelp or Unsloth.
