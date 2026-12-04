# Y Combinator 2025 batches (W25, X25, S25, F25): every company, categories, AI share, themes and standouts

Companion file: `yc_2025_batches.csv` (same folder). **620 data rows written** (plus 1 header row): W25 = 164, X25 = 143, S25 = 167, F25 = 146. The CSV parses cleanly with Python's `csv` module in strict mode. Every row has 12 columns, and there are no duplicates by company name + batch. Every row links to its YC directory page.

Abbreviations: YC = Y Combinator; W25/X25/S25/F25 = Winter/Spring/Summer/Fall 2025.

## 1. How many companies were in each batch, and what does each one do?

### Takeaway
The YC public directory lists **164 W25, 143 X25, 167 S25 and 146 F25 companies (620 in total)**. These counts closely match press and tracker figures (about 160, 144, "over 160", and 145–148). All 620 companies are in the CSV with tagline, a plain-English description, category, location, website, status and YC URL. The batches ran roughly Jan–Mar, Apr–Jun, Jul–Sep and Oct–Dec 2025.

### Cited Findings
- The community-maintained yc-oss mirror of the YC directory (last updated 2026-12-04T12:07Z) lists these counts: Winter 2025 = 164, Spring 2025 = 143, Summer 2025 = 167, Fall 2025 = 146. Sources: [yc-oss meta](https://yc-oss.github.io/api/meta.json), [W25](https://yc-oss.github.io/api/batches/winter-2025.json), [X25](https://yc-oss.github.io/api/batches/spring-2025.json), [S25](https://yc-oss.github.io/api/batches/summer-2025.json), [F25](https://yc-oss.github.io/api/batches/fall-2025.json).
- The per-batch files and `all.json` contain exactly the same slugs for each 2025 batch: nothing appears in one and not the other. — [yc-oss all.json](https://yc-oss.github.io/api/companies/all.json)
- **W25:** TechCrunch said Demo Day showcased "160 startups" — [TechCrunch, 13 Mar 2025](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day). Crustdata's tracker lists 164 — [Crustdata W25](https://crustdata.com/tools/yc-companies/batch/w25/raised-most). YC said the batch would run January to March 2025 — [YC blog](https://www.ycombinator.com/blog/yc-winter-2025-applications).
- **X25 (YC's first Spring batch):**
  - YC said it would run "in the April to June timeframe", with an in-person Demo Day at the end — [YC blog, Announcing YC Spring 2025](https://www.ycombinator.com/blog/announcing-yc-x25/).
  - Trackers cite 144 companies and 307 founders — [RoundFunded](https://www.roundfunded.com/en/yc-startups/spring-2025). Crustdata lists 143 — [Crustdata X25](https://crustdata.com/tools/yc-companies/batch/x25/raised-most).
  - Demo Day was a Wednesday shortly before 13 Jun 2025 (i.e. 11 Jun) — [TechCrunch, 13 Jun 2025](https://techcrunch.com/2025/06/13/11-startups-from-yc-demo-day-that-investors-are-talking-about).
- **S25:** "Over 160 startups" presented, with Demo Day in the week before 15 Sep 2025 — [TechCrunch, 15 Sep 2025](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day). Crustdata tracks 166 — [Crustdata S25](https://crustdata.com/tools/yc-companies/batch/s25/raised-most).
- **F25:** Crustdata lists 146 — [Crustdata F25](https://crustdata.com/tools/yc-companies/batch/f25/raised-most). Other trackers say 145 or 148 — [RoundFunded F25](https://www.roundfunded.com/ja/yc-startups/fall-2025). An October 2025 preview said F25 Demo Day was scheduled for early December 2025 — [Creators' AI](https://thecreatorsai.com/p/yc-ai-startup-f25-batch-review).
- Spot-checks of YC directory pages matched the dataset:
  - Egress Health: W25, status "Acquired", same tagline — [YC](https://www.ycombinator.com/companies/egress-health).
  - Operand: W25, New York, no tagline or description on the page — [YC](https://www.ycombinator.com/companies/operand).
  - Efference: F25, tagline "Helping robots see like humans do". The dataset had no text for it, so the CSV was filled from the YC page — [YC](https://www.ycombinator.com/companies/efference).
- Two different W25 companies are both named "Candor" (government-funding AI vs. insider-risk security). The CSV disambiguates them as "Candor (usecandor.ai)" and "Candor (candor.security)" — [YC candor](https://www.ycombinator.com/companies/candor), [YC candor-security](https://www.ycombinator.com/companies/candor-security).
- Renaming and pivoting is common. Using the `former_names` field, I counted companies with a substantively different former name: 40% of W25, 43% of X25, 36% of S25 and 36% of F25 — [yc-oss all.json](https://yc-oss.github.io/api/companies/all.json). Six companies named in Demo Day press now appear under new names:

  | Batch | Name in press | Current name | Current focus (where it changed) |
  |---|---|---|---|
  | X25 | Anvil (SEO for LLMs) | Acolite | AI insurance broker for construction |
  | X25 | The LLM Data Company | Paper Instruments | — |
  | S25 | Keystone | Proliferate | — |
  | W25 | NextByte | Tweeks.io | — |
  | W25 | GradeWiz (AI grading) | 10x Dental | AI sales for dental practices |

  "Abundant", named in TechCrunch's W25 coverage, is listed in YC's directory as **Fall 2024**, so it is excluded.

### Inferences
- The dataset counts are a few companies above the Demo Day press counts for W25 and S25 (164 vs ~160; 167 vs "over 160"). The likely cause is directory listing versus presenting, not missing data. For X25 the dataset is one below the 144 cited by trackers. That one company may have been delisted or hidden, so I could not identify it.
- `cohort_start` values in the CSV are best estimates: W25 = 2025-01 and X25 = 2025-04 (both stated by YC); S25 = 2025-07 and F25 = 2025-10 (inferred from Demo Day timing and YC's later "July to September" Summer schedule).

### Gaps
- YC has not published official per-batch totals, and the directory only shows companies that are listed publicly. Hidden or removed companies, such as the possible 144th X25 company, cannot be recovered from public data.
- No primary YC source gives exact start dates for S25 or F25.
- I found no TechCrunch or other mainstream "most notable startups" recap for F25 Demo Day (early Dec 2025). A search returned none.
- Some descriptions are thin because the company's YC listing is a placeholder:
  - **Operand:** no description, even though Crustdata reports a $27.9M Series A — [Crustdata W25](https://crustdata.com/tools/yc-companies/batch/w25/raised-most).
  - **Prox (F25):** "Coming soon".
  - **Bidflow (S25):** "More coming soon".
  - **Nozomio, Digipals, Liquid Compute, Atum Works, Prism, Theta, Costream, Sherpa Labs, Agentin AI:** tagline only.
- Lakonia (F25) has no website in the data. 14 companies have no location (shown as "Unknown" or "Remote").

## 2. What is each company's category, location, website and status?

### Takeaway
Across 2025, the largest groups are B2B/vertical-AI software (21%), developer tools (13%) and AI infrastructure & models (13%). Fintech & insurance, hardware/robotics and healthcare follow, at 9–11% each. More than four in five companies are in the US: 57–67% in San Francisco and 11–17% in NYC. By early Dec 2026, 95% are Active, 16 are Acquired and 14 are Inactive.

### Cited Findings
Each company's category comes from its YC industry, sub-industry and tags plus keyword rules, then was reviewed by hand (121 manual corrections). Food, grocery and hospitality companies were forced into the Food category. Underlying data: [yc-oss batch files](https://yc-oss.github.io/api/meta.json); per-company pages at `https://www.ycombinator.com/companies/<slug>`. Percentages are of each batch's count.

| Category | W25 (164) | X25 (143) | S25 (167) | F25 (146) | Total (620) |
|---|---|---|---|---|---|
| B2B software & vertical AI | 38 (23%) | 24 (17%) | 38 (23%) | 33 (23%) | 133 |
| Developer tools | 17 (10%) | 24 (17%) | 22 (13%) | 19 (13%) | 82 |
| AI infrastructure & models | 20 (12%) | 22 (15%) | 24 (14%) | 15 (10%) | 81 |
| Fintech & insurance | 18 (11%) | 12 (8%) | 17 (10%) | 19 (13%) | 66 |
| Hardware, robotics & manufacturing | 16 (10%) | 16 (11%) | 13 (8%) | 14 (10%) | 59 |
| Healthcare & biotech | 17 (10%) | 13 (9%) | 13 (8%) | 14 (10%) | 57 |
| Consumer & social | 5 (3%) | 5 (3%) | 8 (5%) | 10 (7%) | 28 |
| Defense, aerospace & government | 11 (7%) | 3 (2%) | 5 (3%) | 4 (3%) | 23 |
| Security | 2 (1%) | 8 (6%) | 4 (2%) | 4 (3%) | 18 |
| Real estate & construction | 2 (1%) | 3 (2%) | 5 (3%) | 7 (5%) | 17 |
| Education | 5 (3%) | 4 (3%) | 5 (3%) | 1 (1%) | 15 |
| Commerce & marketplaces | 5 (3%) | 1 (1%) | 4 (2%) | 2 (1%) | 12 |
| Logistics & supply chain | 2 (1%) | 4 (3%) | 5 (3%) | 1 (1%) | 12 |
| Food, restaurant & hospitality | 3 (2%) | 2 (1%) | 4 (2%) | 2 (1%) | 11 |
| Climate & energy | 2 (1%) | 2 (1%) | 0 (0%) | 1 (1%) | 5 |
| Other | 1 (1%) | 0 | 0 | 0 | 1 |

**Status from the YC directory:**

| Batch | Active | Acquired | Inactive |
|---|---|---|---|
| W25 | 155 | 6 (AthenaHQ, Bud, Egress Health, TensorPool, Woz, ZeroEntropy) | 3 (Altrina, Olive, Sublingual) |
| X25 | 134 | 6 (BitPatrol, Blaxel, cubic, Galen AI, Kirana AI, Propolis) | 3 (Caucus, Kanava AI, Percival) |
| S25 | 160 | 3 (Metis, Nexa Labs, Opennote) | 4 (Acrely, Closera, Nuntius, TectoAI) |
| F25 | 141 | 1 (Remedy) | 4 (Coasts, Dome, Rovr, Sylvian) |

Source: [yc-oss batch files](https://yc-oss.github.io/api/meta.json).

**Locations** (first-listed HQ — [yc-oss](https://yc-oss.github.io/api/meta.json)):

| Batch | San Francisco | New York City | Whole US | Notable non-US |
|---|---|---|---|---|
| W25 | 101 (62%) | 18 (11%) | 133 (81%) | UK 6, Germany 4, Sweden 3, Canada 3 |
| X25 | 81 (57%) | 22 (15%) | 116 (81%) | London 12, Paris 4 |
| S25 | 112 (67%) | 28 (17%) | 152 (91%) | — |
| F25 | 92 (63%) | 17 (12%) | 121 (83%) | London 5, Bengaluru 3, Stockholm 3 |

Median team size is 3–4 people in every batch.

**Acquirers that could be confirmed:**
- Blaxel (X25; sandboxes and infrastructure for AI agents) was acquired by Baseten, announced Sep 2026 — [The Next Web](https://thenextweb.com/news/baseten-acquires-blaxel-ai-agent-sandboxes), [Baseten blog](https://www.baseten.co/blog/blaxel-is-joining-baseten-to-build-the-future-of-agentic-cloud/).
- cubic (X25; AI code review) was reportedly acquired by Cohere. This rests on a single aggregator — [Seedtable](https://seedtable.com/exits/cubic).

**Restaurant, food and hospitality subset** (relevant to this repository's restaurant focus):

| Batch | Company | What it does |
|---|---|---|
| S25 | **Certus AI** | Replaces the restaurant phone line with voice AI. Says restaurants lose up to $100k per location per year from missed calls and lost orders — [YC](https://www.ycombinator.com/companies/certus-ai) |
| S25 | **Stockline** | AI-native ERP for food wholesalers, starting with order entry — [YC](https://www.ycombinator.com/companies/stockline) |
| S25 | **burnt** | Agentic operating system for the food supply chain; its agent "Ozai" handles order management at food distributors — [YC](https://www.ycombinator.com/companies/burnt) |
| S25 | **GETASAP** | AI-native fresh-produce distribution and logistics — [YC](https://www.ycombinator.com/companies/getasap) |
| X25 | **Kirana AI** | Full-stack AI store manager, starting with grocery stores. Acquired — [YC](https://www.ycombinator.com/companies/kirana-ai) |
| W25 | **Flowtel** | AI voice agents and operating system for hotels — [YC](https://www.ycombinator.com/companies/flowtel) |
| W25 | **Riviera** | AI hotel phone receptionist — [YC](https://www.ycombinator.com/companies/riviera) |
| W25 | **Bystreet** | Hotel ownership and decision-maker data for hospitality firms — [YC](https://www.ycombinator.com/companies/bystreet) |
| X25 | **Anana** | AI workspace for hospitality commercial teams — [YC](https://www.ycombinator.com/companies/anana) |
| F25 | **Codyco** | AI handles missed hotel calls and books directly into the PMS — [YC](https://www.ycombinator.com/companies/codyco) |
| F25 | **MarkIt** | Regulatory and label compliance for cosmetics and food products entering the US. Borderline food classification — [YC](https://www.ycombinator.com/companies/markit) |

Adjacent cases:
- **Rebolt (W25)** pitched at Demo Day as AI agents automating restaurant inventory and supplier communication, and was reportedly in pricing talks with Burger King's parent company — [TechCrunch](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day). Its YC listing now describes agentic AI for aircraft maintenance — [YC](https://www.ycombinator.com/companies/rebolt).
- **Lua (F25)** sells agents to e-commerce companies, hotels and restaurants — [YC](https://www.ycombinator.com/companies/lua-global-inc).

### Inferences
- "B2B software & vertical AI" is a catch-all. Most of it is narrow agent products for one function or industry: sales, legal, recruiting, home services, auto dealers and so on.
- Restaurant-specific companies are rare: only Certus AI out of 620 targets restaurants directly today. The food opportunities YC funded are mostly back-of-house and supply-chain tools (wholesaler ERP, distributor ordering, produce logistics) plus phone and voice automation, not consumer ordering apps.
- W25 had an unusually high defense/space share (7%): lunar landers, satellite defense, reusable satellites, autonomous patrol boats, aviation AI.

### Gaps
- Category assignment is judgement-based. Borderline cases include Tinfoil (security vs. AI infrastructure), Better Auth (security vs. developer tools), Rebolt (aerospace vs. food, since it pivoted), Nexa Labs (cattle-monitoring hardware vs. food) and MarkIt (food vs. B2B compliance).
- "Acquired" is YC's self-reported status. The acquirer and terms were not verified for AthenaHQ, Bud, Egress Health, TensorPool, Woz, ZeroEntropy, Galen AI, Kirana AI, Propolis, BitPatrol, Metis, Nexa Labs, Opennote or Remedy. The Egress Health YC page gives no deal details — [YC](https://www.ycombinator.com/companies/egress-health). A search did not surface any coverage of these deals.

## 3. What share is AI-centric (and AI agents), B2B vs consumer, and what themes dominate?

### Takeaway
About **90% of the 620 companies are AI-centric**:

| Batch | AI-centric | Agent products (share of whole batch) | B2B | Consumer |
|---|---|---|---|---|
| W25 | 84% | 34% | 91% | 9% |
| X25 | 92% | 41% | 91% | 9% |
| S25 | 93% | 45% | 90% | 10% |
| F25 | 90% | 43% | 84% | 16% |

The dominant themes are:
- vertical AI agents replacing back-office work, especially finance and accounting, insurance, healthcare admin and legal
- infrastructure for agents (sandboxes, browsers, inboxes, memory, auth, MCP)
- data and RL environments sold to frontier labs
- voice agents
- a steady deep-tech and defense minority

### Cited Findings
**How I measured AI share** (from the [yc-oss data](https://yc-oss.github.io/api/meta.json)):
- A company is `is_ai = yes` if YC tags include AI/ML tags, or its description mentions AI, LLMs, models or agents. I then reviewed every "no" by hand; 13 were changed to "yes".
- Result: W25 138/164 (84.1%), X25 131/143 (91.6%), S25 155/167 (92.8%), F25 132/146 (90.4%). Total 556/620 (89.7%).

**AI agents:** AI companies whose description mentions agents or agentic products, as a share of the whole batch: W25 56 (34.1%), X25 58 (40.6%), S25 75 (44.9%), F25 62 (42.5%) — same source.

**B2B vs consumer:** a company counts as consumer if YC's industry is Consumer or a consumer sub-industry or tag applies. Consumer share is 9.1% (W25), 9.1% (X25), 9.6% (S25) and 16.4% (F25); the rest are B2B — same source.

**Press figures for comparison:**
- **W25:** A YC partner said about a quarter of the then-current cohort had codebases that were 95% AI-generated — [TechCrunch](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day). Garry Tan said the W25 batch grew about 10% per week in aggregate during the batch — [CNBC via NBC](https://www.nbcnewyork.com/news/business/money-report/y-combinator-startups-are-fastest-growing-most-profitable-in-fund-history-because-of-ai/6188199/).
- **X25:** "Nearly every" presenting startup had some AI focus, and about half a dozen pitched as "Cursor for X" — [TechCrunch](https://techcrunch.com/2025/06/13/11-startups-from-yc-demo-day-that-investors-are-talking-about). CO/AI counted about 70 X25 companies building AI agents — [CO/AI](https://getcoai.com/news/y-combinators-spring-cohort-features-70-ai-agent-startups/).
- **S25:** "The majority" presented AI-centric products — [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day). CB Insights counted 165+ companies and said coding agents showed the strongest revenue traction among AI agent types — [CB Insights S25](https://www.cbinsights.com/research/y-combinator-summer2025).
- **F25:** CB Insights reported 92% of companies incorporating AI into their core offering, and 13 startups building infrastructure to launch and scale AI agents — [CB Insights F25](https://cbinsights.com/research/y-combinator-fall2025/). I read this via search snippet; the page returned HTTP 403 when fetched.

**Theme counts** come from keyword matches on each company's tagline and description, so they are approximate and a company can match several themes — [yc-oss](https://yc-oss.github.io/api/meta.json):

| Theme | W25 | X25 | S25 | F25 |
|---|---|---|---|---|
| Finance & accounting back office (accounting, tax, audit, AP, ERP) | 17% | 22% | 23% | 23% |
| Sales, GTM & marketing automation | 14% | 14% | 17% | 14% |
| Compliance & governance | 10% | 8% | 11% | 8% |
| Voice AI & phone agents | 9% | 9% | 14% | 8% |
| RL environments, training data & evals | 9% | 9% | 10% | 9% |
| Infrastructure for AI agents | 5% | 8% | 10% | 8% |
| Coding agents & AI software engineering | 5% | 11% | 4% | 6% |
| Insurance | 5% | 9% | 5% | 5% |
| Healthcare admin (RCM, billing, prior auth) | 8% | 8% | 4% | 6% |
| Robotics & physical AI | 7% | 7% | 8% | 7% |
| Data centers, GPUs & inference | 2% | 7% | 5% | 2% |
| Stablecoins, crypto & prediction markets | 4% | 6% | 2% | 8% |
| Video & film generation | 5% | 1% | 5% | 7% |

The F25 prediction-market companies are Dome, Evie and Selfin.

### Inferences
- **W25** was the most diverse and least AI-saturated batch (84%). It had the most defense, space and hard-tech (Defense/aerospace 7%) and early "agent infrastructure" bets such as Browser Use and Mastra.
- **X25** leaned hardest into developer tools (17%), security (6%) and compute and data centers (Sygaldry, Aravolta, ParaQuery, Atum Works). "Cursor for X" pitches were common.
- **S25** was the most agent-heavy (45%) and voice-heavy batch (14%). It had the most infrastructure for agents (AgentMail, Dedalus, Kernel, Manufact) and AI-performance plays (Luminal, Wafer, Magnitude).
- **F25** had the highest consumer share (16%), driven by AI video, filmmaking and games (Koyal, Flick, Fifth Door, Narrative, Pixley). It also had the most prediction-market startups and the most real-estate/construction companies (5%).
- Across all four batches, "AI employees" for specific back-office functions dominate. Finance and accounting is the single most common vertical theme, at about 1 in 5 companies.

### Gaps
- `is_ai`, agent and B2B/consumer flags are rule-based with manual review, not company-confirmed. Hardware companies that only implicitly use ML (e.g. autonomous drones or boats) were generally flagged "no" unless their text mentions AI.
- Theme percentages come from regex matching and can over- or under-count. They indicate relative emphasis only.
- No primary YC statistic on AI share per batch was found. Press figures are partial and use different definitions.

## 4. Which companies are most notable per batch, and what do they do?

### Takeaway
Standouts fall into four groups:
- **fast-revenue consumer or fintech products:** Axiom, RealRoots, Pingo
- **big later rounds:** Sygaldry $139M, Luminal $25M Series A, Harper ~$47M, Mastra $35M total, Halluminate and AfterQuery $30M
- **acquisitions:** Blaxel by Baseten, cubic reportedly by Cohere, plus 14 others marked Acquired by YC
- **agent-infrastructure breakouts:** Browser Use, Mastra, AgentMail, Autumn

Funding figures marked "(Crustdata)" come from a third-party aggregator and are unverified.

### Cited Findings

#### W25 (Winter 2025)
- **Browser Use**: open-source library that lets AI agents control web browsers. Raised a $17M seed led by Felicis — [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m). Its YC listing claims 110k+ GitHub stars — [YC](https://www.ycombinator.com/companies/browser-use).
- **Axiom**: trading platform for decentralized finance (memecoins, perpetuals, yield). Reported $100M revenue within months of its early-access launch — [The Block](https://theblock.co/post/355676/axiom-exchange-hits-100-million-in-revenue-just-four-months-after-launch). Its YC listing claims $10M MRR and $5M monthly net profit — [YC](https://www.ycombinator.com/companies/axiom).
- **Harper**: AI-native commercial insurance brokerage. Raised about $47M (Series A plus seed) led by Emergence in Feb 2026 — [TechCrunch](https://techcrunch.com/2026/02/25/ai-insurance-brokerage-harper-raises-45m-series-a-and-seed/).
- **Mastra**: open-source TypeScript/JavaScript framework for building AI agents, from the Gatsby team. Raised a $13M seed (Oct 2025) and a $22M Series A led by Spark Capital (Apr 2026), $35M in total — [Mastra blog](https://mastra.ai/blog/series-a).
- **AfterQuery**: data lab curating training data for frontier model labs. $30M Series B, Sep 2026 (Crustdata) — [Crustdata](https://crustdata.com/tools/yc-companies/batch/w25/raised-most).
- **Solidroad**: AI agents that train and QA customer-experience reps. $25M Series A, Apr 2026 (Crustdata) — same source.
- **Operand**: no public description. $27.9M Series A, Nov 2026 (Crustdata) — same source.
- **SalesPatriot**: AI for distribution, OEM and procurement supply chains. $20M round, Nov 2026 (Crustdata) — same source.
- **Spott** (Leuven, Belgium; 50 staff, the largest W25 team): AI-native ATS/CRM for recruiting firms. $21M Series A (Crustdata) — same source.
- **Mundo AI**: data and evals for perceptual (audio and video) AI. $20M Series A (Crustdata) — same source.
- **HUD**: platform and marketplace for RL environments and post-training data. $14M Series A (Crustdata) — same source.
- **Weave**: measures how AI changes engineering-team output and cost. $13.5M Series A (Crustdata) — same source.
- **Proception**: dexterous robotic hands for humanoids. $11M seed (Crustdata) — same source.
- **Red Barn Robotics**: autonomous weeding robot. Claims to be 15x faster than a human at a quarter of the cost, with $5M in signed LOIs — [TechCrunch](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day).
- **Splash**: autonomous patrol boats for national security — [TechCrunch](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day).
- **Misprint**: "Robinhood for Pokémon cards", a bid/ask marketplace for collectibles — same TechCrunch article.
- **Pickle**: shown at Demo Day as AI clones that lip-sync on Zoom, with 1,500+ paying users — same TechCrunch article. Its listing now reads "personal AI agent network for Asia", so it pivoted — [YC](https://www.ycombinator.com/companies/pickle-2).
- **Rebolt**: pitched restaurant-inventory agents (see Q2); now agentic AI for aircraft maintenance — [YC](https://www.ycombinator.com/companies/rebolt).
- **Optifye.ai** (New Delhi): AI cameras that monitor factory-worker productivity. Drew a social-media controversy — [TechCrunch](https://techcrunch.com/2025/03/13/10-startups-to-watch-from-y-combinators-w25-demo-day).
- **Artificial Societies**: simulations or foundation model of human societies to predict reactions — same TechCrunch article.
- **Acquired per YC:**
  - AthenaHQ (AI search/GEO optimization)
  - Bud (general computer-using agent)
  - Egress Health (dental revenue-cycle agents)
  - TensorPool (GPU training orchestration)
  - Woz (Claude Code plugin coding agent)
  - ZeroEntropy (task-specific retrieval models)

  Source: [yc-oss W25](https://yc-oss.github.io/api/batches/winter-2025.json).

#### X25 (Spring 2025)
- **Sygaldry Technologies**: quantum-accelerated AI servers, led by Rigetti founder Chad Rigetti. Raised $139M in total, including a $105M Series A led by Breakthrough Energy Ventures — [The Next Web](https://thenextweb.com/news/sygaldry-139m-quantum-accelerated-ai-servers-rigetti), [Quantum Insider](https://thequantuminsider.com/2026/04/14/sygaldry-raises-139-million-to-build-quantum-computers-for-ai/).
- **Naïve**: AI research lab building infrastructure for "autonomous companies". $28.5M Series A (Crustdata) — [Crustdata](https://crustdata.com/tools/yc-companies/batch/x25/raised-most).
- **Lucis** (Paris): "Function Health for Europe", AI-interpreted blood testing. $20M Series A (Crustdata) — same source.
- **Foundation Industries**: low-volume, high-mix manufacturing of components for hard-tech companies. $25M seed (Crustdata) — same source.
- **Auctor**: agentic operating system for enterprise-software implementation and system integrators. $20M Series A (Crustdata) — same source. TechCrunch said SAP, ServiceNow, AWS and Box had reached out — [TechCrunch](https://techcrunch.com/2025/06/13/11-startups-from-yc-demo-day-that-investors-are-talking-about).
- **Casco**: autonomous security testing of apps, APIs, cloud and AI systems. $13M Series A (Crustdata) — [Crustdata](https://crustdata.com/tools/yc-companies/batch/x25/raised-most).
- **Vybe**: "Lovable for internal apps". One investor called it a "clear winner" — [TechCrunch](https://techcrunch.com/2025/06/13/11-startups-from-yc-demo-day-that-investors-are-talking-about). $10M seed (Crustdata).
- **QFEX**: 24/7 exchange for US equities, commodities and FX. $9.5M seed (Crustdata).
- **Theorem**: trains models that speed up formal program verification. $6M seed (Crustdata).
- **Eloquent AI**: AI operators and customer service for financial services. Raised a "large seed round" (amount not disclosed) — [TechCrunch](https://techcrunch.com/2025/06/13/11-startups-from-yc-demo-day-that-investors-are-talking-about).
- **Den**: called one of the hottest companies in the batch as a "Cursor for knowledge workers" — same TechCrunch article. Its tagline now reads "Make real life a video game", so it pivoted — [YC](https://www.ycombinator.com/companies/den).
- **Sim** (formerly Sim Studio): open-source AI agent builder. Customers include the US Department of Defense — same TechCrunch article.
- **Atum Works**: 3D-stacked chips and nanomanufacturing — same TechCrunch article.
- **Scalar Field**: AI financial terminal, now an "agentic trading desk" — same TechCrunch article.
- **Cactus**: AI front office for trades businesses (call answering and booking) — same TechCrunch article.
- **Acolite** (formerly Anvil): pitched "SEO for LLMs" at Demo Day; now an AI insurance brokerage for construction — [YC](https://www.ycombinator.com/companies/acolite).
- **Paper Instruments** (formerly The LLM Data Company): pitched AI-evaluation and RL tooling with Perplexity as a customer; now post-trains open models for knowledge work — [YC](https://www.ycombinator.com/companies/paper-instruments).
- **Blaxel**: infrastructure and sandboxes for autonomous agents. Acquired by Baseten (Sep 2026) — [The Next Web](https://thenextweb.com/news/baseten-acquires-blaxel-ai-agent-sandboxes).
- **cubic** (London): AI code review. Reportedly acquired by Cohere (single source) — [Seedtable](https://seedtable.com/exits/cubic).
- **Other acquisitions per YC:** Galen AI (personal health agent), Kirana AI (grocery store AI manager), Propolis (browser-agent QA), BitPatrol (credential-leak detection) — [yc-oss X25](https://yc-oss.github.io/api/batches/spring-2025.json).

#### S25 (Summer 2025)
- **Luminal**: ML compiler and inference cloud that generates fast GPU code. Raised a $5.3M seed (Nov 2025) — [TechCrunch](https://techcrunch.com/2025/11/17/luminal-raises-5-3-million-to-build-a-better-gpu-code-framework/). Then a $25M Series A led by Standard Capital — [DCD](https://datacenterdynamics.com/en/news/ai-cloud-startup-luminal-secures-25m-in-series-a-funding).
- **Wafer**: AI agents that optimize GPU kernels, plus fast serverless inference. $40M Series A (Crustdata) — [Crustdata](https://crustdata.com/tools/yc-companies/batch/s25/raised-most).
- **Halluminate**: benchmarks and RL environments for knowledge-work AI, starting with finance. $30M Series A (Crustdata) — same source.
- **Flai**: AI phone assistants for car dealerships. $27M Series A, $38M total (Crustdata) — same source.
- **F2**: AI platform for private credit, private equity and commercial-banking diligence. $29M total (Crustdata) — same source.
- **Nox Metals** (Detroit): AI-powered metals supplier building automated factories. Has 73 staff, the largest S25 team — [YC](https://www.ycombinator.com/companies/nox-metals). $11.5M seed (Crustdata).
- **idler**: evals and environments for frontier labs. $9M seed (Crustdata).
- **Autumn** (London): open-source billing and pricing infrastructure over Stripe for AI startups. Used by hundreds of AI apps and 40 YC startups — [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day).
- **Dedalus Labs**: persistent compute and deployment infrastructure for AI agents — same TechCrunch article.
- **Design Arena**: crowdsourced benchmark of AI-generated design. Some large AI labs are customers — same TechCrunch article.
- **GETASAP**: tech-enabled distributor delivering supplies to Southeast Asian retailers within 8 hours, now fresh-produce logistics. Revenue in the "millions", a General Catalyst round, and reportedly one of the batch's highest valuations — same TechCrunch article.
- **Proliferate** (formerly Keystone): pitched an AI engineer that fixes production bugs, with Lovable as a client, and turned down a seven-figure acquisition offer — same TechCrunch article. Now an open-source platform for working with agents — [YC](https://www.ycombinator.com/companies/proliferate).
- **RealRoots**: AI-matched in-person friendships for women. $782k revenue in the month before Demo Day from 9,000 paying clients — [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day).
- **Solva**: AI for insurance claims. $245k ARR 10 weeks after launch — same TechCrunch article. $6M seed (Crustdata).
- **Pingo**: AI conversation-practice language tutor. Claims 70% monthly growth and $250k monthly revenue — same TechCrunch article.
- **Perseus Defense**: low-cost, mass-manufactured counter-drone interceptors. Invited to demonstrate to multiple US military branches — same TechCrunch article.
- **AgentMail**: email inbox API for AI agents. $6M seed (Crustdata) — [Crustdata](https://crustdata.com/tools/yc-companies/batch/s25/raised-most).
- **Manufact** (formerly mcp-use): cloud platform for MCP servers and Claude/ChatGPT plugins. $6.3M seed (Crustdata).
- **Channel3**: database of every product on the internet. $6M seed (Crustdata).
- **Blank Bio**: RNA foundation models to improve clinical-trial success. $7.2M seed (Crustdata).
- **Certus AI**: voice AI for restaurant phone lines (see Q2) — [YC](https://www.ycombinator.com/companies/certus-ai).
- **Acquired per YC:** Metis (agent reliability infrastructure), Nexa Labs (implantable cattle-monitoring chips), Opennote (AI notebook) — [yc-oss S25](https://yc-oss.github.io/api/batches/summer-2025.json).

#### F25 (Fall 2025)
All funding figures here are from [Crustdata F25](https://crustdata.com/tools/yc-companies/batch/f25/raised-most) unless noted.
- **Autonomous Technologies Group**: "superintelligent" AI financial advisor with 0% advisory fee. $15M pre-seed.
- **Multifactor**: zero-trust authentication, authorization and auditing so people can securely share accounts with AI agents. $15M seed.
- **Sava Trust Company**: modern trust company and trust-administration platform. $10M seed.
- **Brickanta** (Stockholm): hundreds of construction-specific AI agents for tenders, procurement and project analysis. $8M seed.
- **Unsiloed AI**: vision models and an API that turn unstructured documents into LLM-ready data. $7.5M seed.
- **Hyperspell**: "company brain", a permissioned context graph for AI agents. $7.1M seed.
- **Bolna AI** (Bengaluru): voice-AI orchestration for Indian enterprises. $6.3M seed.
- **Flick**: end-to-end AI short-film production. $6M seed.
- **Cortex AI**: large real-world robot and egocentric datasets for embodied AI. $6M seed.
- **Lua**: agent platform for mid-market companies. $5.8M seed.
- **Hypercubic**: agentic AI for mainframe operations and modernization. $5.3M seed.
- **Deeptrace**: AI agents that investigate and resolve production alerts. $5M seed.
- **DiligenceSquared**: automated market due diligence for investors. $5M seed.
- **Uplane** (26 staff): replaces marketing agencies by generating ads and landing pages and steering ad spend. $4.5M seed.
- **Nexus**: lets non-technical teams build AI agents without code. $4.3M seed.
- **Structured AI**: AI QA/QC of construction drawing sets for architects and engineers. $4.2M seed.
- **Denki**: AI internal and SOX audit. $4.1M seed.
- **Clicks Health**: back-office agents for healthcare revenue-cycle management. $4M seed.
- **Koyal**: agentic AI filmmaking platform — named among F25 companies in [Creators' AI](https://thecreatorsai.com/p/yc-ai-startup-f25-batch-review).
- **Icarus** (50 staff, the largest F25 team): autonomous, solar-powered stratospheric aircraft for military surveillance and communications — [YC](https://www.ycombinator.com/companies/icarus).
- **Acquired per YC:** Remedy (AI agents for pharmacies) — [yc-oss F25](https://yc-oss.github.io/api/batches/fall-2025.json).

### Inferences
- Within about a year, the largest follow-on rounds concentrate in four areas:
  - AI compute and performance (Sygaldry, Luminal, Wafer)
  - frontier-lab data and RL environments (AfterQuery, Halluminate, HUD, Mundo, idler)
  - agent developer platforms (Mastra, Naïve)
  - AI-native regulated services (Harper in insurance, F2 in private markets)
- Early exits are mostly small acqui-hires of 1–13 person teams. Agent infrastructure is the most visible acquisition target (Blaxel to Baseten; Metis; Bud).
- Pivots after Demo Day are frequent: Pickle, Den, Rebolt, Anvil→Acolite, GradeWiz→10x Dental. Demo Day press descriptions often no longer match what a company does today; the CSV reflects current YC listings.

### Gaps
- Crustdata funding figures (most W25, X25, S25 and F25 round amounts above) were not checked against company press releases. Exceptions are Browser Use, Harper, Mastra, Sygaldry and Luminal, which were confirmed via press.
- No TechCrunch-style Demo Day "standouts" list was found for F25, so F25 notability rests mainly on aggregator funding data and team size.
- Revenue figures (Axiom, RealRoots, Pingo, Solva) are company-reported at or around Demo Day and not independently audited. Axiom's figures vary by source and revenue definition — [The Block](https://theblock.co/post/355676/axiom-exchange-hits-100-million-in-revenue-just-four-months-after-launch).
- Acquirers for most YC-"Acquired" companies were not found.

**Method note:** Data was downloaded on 2026-12-04 from the yc-oss JSON mirror of YC's public directory and saved under a scratch directory. A Python script (run with `-I`) built the CSV.
- `what_they_do` takes the first descriptive sentence or two of YC's long description, after removing founder bios, hiring lines, emails and URLs, capped at 300 characters. It falls back to the tagline when there is no description.
- 18 descriptions were hand-written from YC listing text where the automatic extract lacked context or was a placeholder.
