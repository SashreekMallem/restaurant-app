# Founder case studies: 56 startups from YC, a16z speedrun, PearX, Antler and EF cohorts (Dec 2023 – Dec 2026)

Scope: 20 breakouts, 10 pivots or failures, 11 food/restaurant/hospitality companies and 15 randomly sampled "median" YC companies. Each case covers who founded it, why, the stage at acceptance, why it was likely picked and what happened next. Research date: 2026-12-04. Companion CSV: `founder_case_studies.csv` (same folder, one row per company).

Conventions:
- "YC page" means the company's public page at ycombinator.com/companies/<slug>, read as a normal visitor on 2026-12-04. It includes the founder bios, the Launch YC posts and the news links YC shows.
- Lines marked **(Inference)** are my reasoning, not sourced fact.
- Founder details are limited to public professional background. I left out ages, relationships between founders and other personal attributes. Where founders publicly cite a family-run business as their industry experience, I record it only as domain exposure.
- Funding and valuation figures from aggregators (Tracxn, Seedtable, FundedIQ, Standout and similar) are flagged as unverified.

---

## 1. Breakouts: who founded them, why, at what stage, and why they were likely picked

### Takeaway
Most breakouts paired an unfair founder advantage with early evidence. The advantages were domain insiders, repeat founders with exits, deep technical pedigree, or viral open-source pull. The evidence ranged from near-$1M ARR (Legora) and $6M annualized premiums (Harper) to booked launches and LOIs (Starcloud) or tens of thousands of GitHub stars (Browser Use, Mastra). Many breakouts pivoted or renamed before or after the batch, including Greptile, Reducto, Gumloop, Wafer and Harper. Valuations reached $1B or more for Legora, Starcloud, Corgi, Emergent, Blacksmith and Model ML, all from 2024 cohorts.

### Cited Findings

#### Legora (YC W24, Stockholm; formerly Leya): legal AI
- **What / customer:** Agentic AI workspace for legal research, review and drafting, sold to law firms and in-house teams (Cleary Gottlieb, Linklaters, White & Case, Barclays). — [YC page](https://www.ycombinator.com/companies/legora)
- **Founders:** Max Junestrand (CEO) studied machine learning and business at KTH and SSE. He worked on growth at two YC startups, at McKinsey and in VC, and as a developer at Abios and Ericsson. Sigge Labor is a Hyper Island graduate and full-stack developer at startups. — [YC page](https://www.ycombinator.com/companies/legora). A third co-founder, August Erséus, is listed by Contrary. — [Contrary Research](https://research.contrary.com/company/legora)
- **Origin:** Labor and Erséus tried legal NLP with Google BERT in 2020 and shelved it. GPT-3-era models revived the idea in 2023, and they recruited Junestrand as CEO. He cold-messaged lawyers on LinkedIn, offering to pay their hourly rate over lunch in exchange for learning how they worked. — [Contrary Research](https://research.contrary.com/company/legora); [A Product Market Fit Show ep. notes](https://www.buzzsprout.com/1889238/episodes/18374914-he-got-rejected-from-yc-then-grew-to-1-8b-in-under-2-years-max-junestrand-founder-of-legora)
- **Stage at acceptance:** YC rejected them after an interview in May 2023 ("completely roasted"). They reapplied with a reshaped team, more legal depth and a term sheet at twice YC's valuation terms, and were accepted in August 2023 per the show notes. They had a non-paying design partner, the largest Nordic law firm, and about €50K of angel money. — [PMF Show notes](https://www.buzzsprout.com/1889238/episodes/18374914-he-got-rejected-from-yc-then-grew-to-1-8b-in-under-2-years-max-junestrand-founder-of-legora). The first product was described as a "GPT wrapper," a private ChatGPT alternative with better retrieval. They borrowed against the YC money to hire four engineers. — [Contrary Research](https://research.contrary.com/company/legora)
- **Why accepted (evidence):** Junestrand on the second interview: "I think they saw the fire and they were like, right, guys are serious." By the end of the batch they had nearly $1M ARR, 100% pilot conversion and ~55% demo-to-close. — [PMF Show notes](https://www.buzzsprout.com/1889238/episodes/18374914-he-got-rejected-from-yc-then-grew-to-1-8b-in-under-2-years-max-junestrand-founder-of-legora); [Contrary Research](https://research.contrary.com/company/legora)
- **(Inference)** The reapplication turned "founders with an idea" into "founders with a lighthouse customer and outside price validation." The second interview tested momentum, not the idea.
- **Outcome:** $10M seed (Benchmark, May 2024), $25M Series A (Redpoint, Jul 2024), $80M Series B (ICONIQ/General Catalyst, May 2025), $150M Series C at $1.8B (Oct 2025), and a $600M Series D at $5.6B (Mar–Apr 2026, Accel). — [Contrary Research](https://research.contrary.com/company/legora). The YC page claims $200M+ ARR, 2,100+ customers and 900+ staff. — [YC page](https://www.ycombinator.com/companies/legora). Bloomberg headline, Oct 2026: "Legora Hits $8.8 Billion Valuation." — [Bloomberg (via YC news list)](https://www.bloomberg.com/news/articles/2026-10-21/legal-ai-startup-legora-raises-funds-at-8-8-billion-valuation). Status: active.

#### Starcloud (YC S24, Redmond/Seattle; formerly Lumen Orbit): data centers in space
- **What / customer:** GPU compute in orbit, first for other satellites (on-orbit inference on SAR data), later for AI training. — [YC page](https://www.ycombinator.com/companies/starcloud)
- **Founders:** Philip Johnston (CEO) is a second-time founder. He did McKinsey satellite work for national space agencies, holds a Harvard MPA, a Wharton MBA and a Columbia MA in applied math/theoretical physics, and is a CFA. Ezra Feilden (CTO) has a decade in satellite design at Airbus Defence & Space (SSTL) and Oxford Space Systems, plus an Imperial PhD. Adi Oltean came from SpaceX and Microsoft. — [YC page](https://www.ycombinator.com/companies/starcloud). Johnston co-founded Opontia, which was acquired at end-2023. Oltean was independently thinking about the idea and joined about a month after launch. — [TechCrunch, Dec 2024](https://techcrunch.com/2024/12/11/200-vcs-wanted-to-get-into-lumen-orbits-11m-seed-round)
- **Origin:** The co-founders came up with the idea while working in the space industry. Johnston: "Instead of paying $140 million for electricity, you can pay $10 million for a launch and solar." — [TechCrunch, Dec 2024](https://techcrunch.com/2024/12/11/200-vcs-wanted-to-get-into-lumen-orbits-11m-seed-round)
- **Stage at acceptance:** Founded January 2024. A $2.4M pre-seed led by Nebular (with Sequoia and others) closed in March 2024, before S24. — [TechCrunch, Oct 2024](https://techcrunch.com/2024/10/24/lumen-orbit-closed-one-of-the-biggest-rounds-from-y-combinators-last-cohort). Its Sept 2024 Launch YC post lists booked launches for May 2025 and H2 2026, a payload facility in Redmond, a first spacecraft in build, and "high-value LOIs for H100 compute time in space." There was no revenue. — [YC page](https://www.ycombinator.com/companies/starcloud)
- **Why accepted (evidence):** VCs described "a significant amount of attention" and an extremely competitive seed. — [TechCrunch, Oct 2024](https://techcrunch.com/2024/10/24/lumen-orbit-closed-one-of-the-biggest-rounds-from-y-combinators-last-cohort). More than 200 VCs reached out, and the $11M seed at a $40M valuation (NFX lead) closed within days. — [TechCrunch, Dec 2024](https://techcrunch.com/2024/12/11/200-vcs-wanted-to-get-into-lumen-orbits-11m-seed-round)
- **(Inference)** This was a pre-revenue "hard tech plus credentialed team plus contrarian macro thesis" pick, around AI power demand and falling launch costs. Satellite-engineering credibility (Airbus, SpaceX) made a sci-fi pitch fundable.
- **Outcome:** Renamed Starcloud with +$10M (Feb 2025). — [GeekWire](https://www.geekwire.com/2025/lumen-orbit-starcloud-10m-space-data-centers/). Launched Starcloud-1 with an Nvidia H100 in Nov 2025. — [YC page](https://www.ycombinator.com/companies/starcloud). $170M Series A at $1.1B (Mar 2026). — [GeekWire](https://www.geekwire.com/2026/orbital-ai-seattle-area-startup-starcloud-hits-1-1b-valuation-to-build-space-based-data-centers/). Later valuations conflict ($2.0–2.3B). — [Wikipedia: Starcloud](https://en.wikipedia.org/wiki/Starcloud). Status: active, pre-scale revenue.

#### Corgi (YC S24, San Francisco): AI-native insurance carrier for startups
- **What / customer:** Full-stack insurance carrier (D&O, CGL, Tech E&O, cyber and more) for startups. It underwrites its own policies rather than brokering. — [YC page](https://www.ycombinator.com/companies/corgi)
- **Founders:** Nico Laqua (CEO/CTO; Columbia; previously Basket Entertainment) and Emily Yuan (COO; Stanford CS). The source says their prior games venture earned Forbes 30 Under 30. — [Silicon Valley Investclub interview](https://siliconvalleyinvestclub.com/de/2026/07/28/interview-with-emily-yuan-co-founder-coo-of-corgi-the-ai-unicorn-reinventing-insurance/)
- **Origin / pivots:** Founded in 2024 after a bad insurance experience at their previous company. They started as a broker distributing other carriers' policies. Yuan: "we realized that there's not any automation or nice quoting portal." They then moved to a full-stack carrier holding balance-sheet risk. — [Investclub](https://siliconvalleyinvestclub.com/de/2026/07/28/interview-with-emily-yuan-co-founder-coo-of-corgi-the-ai-unicorn-reinventing-insurance/)
- **Stage at acceptance:** Not public. The July 2024 Launch YC post already described a carrier offering instant quotes. — [YC page](https://www.ycombinator.com/companies/corgi)
- **Why accepted (evidence):** No partner or founder statement found.
- **(Inference)** YC's own batches were a captive first market of startups that all need D&O and E&O cover. Repeat founders with consumer-app distribution skill and a regulated, capital-heavy wedge fit YC's interest in "AI-native full-stack" financial companies.
- **Outcome:** $108M at $630M (Jan 2026). — [Axios](https://www.axios.com/pro/fintech-deals/2026/01/08/startup-insurer-corgi-108-million-630-million-valuation). Unicorn by May 2026, and valuation doubled to $2.6B within weeks. — [Forbes, May 5](https://www.forbes.com/sites/richardnieva/2026/05/05/corgi-ai-unicorn/); [Forbes, May 28](https://www.forbes.com/sites/richardnieva/2026/05/28/corgi-doubles-valuation/). Run-rate revenue was about $40M at end-2025 per an interview source, with a $450M year-end projection. — [Investclub](https://siliconvalleyinvestclub.com/de/2026/07/28/interview-with-emily-yuan-co-founder-coo-of-corgi-the-ai-unicorn-reinventing-insurance/). It runs a 24-hour café in SF as marketing. — [Mercury News](https://www.mercurynews.com/2026/04/28/this-bay-area-cafe-is-open-24-hours-a-day-its-owners-want-you-to-buy-ai-insurance/). A skeptical Substack post is titled "a $2.6 billion disaster in the making?" (opinion, not verified). — [Reticulating](https://reticulating.substack.com/p/ycombinators-corgi-insurance-a-26). Status: active, 450 staff per YC.

#### Emergent (YC S24, Bengaluru/SF): AI app builder ("vibe coding")
- **What / customer:** Autonomous coding agents that build, test and deploy full-stack apps from prompts, for non-technical builders and SMBs. — [YC page](https://www.ycombinator.com/companies/emergent)
- **Founders:** Mukund Jha (CEO) is ex-Google and an ex-Dunzo co-founder and CTO. Madhav Jha (CTO) holds a Penn State theoretical CS PhD, was a Sandia von Neumann postdoc and was on the founding research team of Amazon SageMaker. — [YC page](https://www.ycombinator.com/companies/emergent); [TechCrunch, Sept 2025](https://techcrunch.com/2025/09/24/emergent-raises-23m-from-lightspeed-to-let-consumers-build-apps/)
- **Origin:** In late 2023 the founders spent time with people at AI labs and concluded that AI coding would take off given labs' investment in coding data. Mukund: "We had a strong belief in powerful agents coming online." — [TechCrunch, Sept 2025](https://techcrunch.com/2025/09/24/emergent-raises-23m-from-lightspeed-to-let-consumers-build-apps/)
- **Stage at acceptance:** Founded 2024 and in YC S24, but the public app-builder product launched only in mid-2025. — [Indian Startup Times](https://www.indianstartuptimes.com/startup-deep-dive/emergent-deep-dive/); [YC page](https://www.ycombinator.com/companies/emergent). What it pitched at S24 is not confirmed in sources I could read (see Gaps).
- **Why accepted (evidence):** None found.
- **(Inference)** A proven operator who scaled engineering at a large Indian startup, paired with a research-pedigree CTO. YC funded the team a year before the product found its form.
- **Outcome:** $23M Series A (Lightspeed, Sept 2025). — [TechCrunch](https://techcrunch.com/2025/09/24/emergent-raises-23m-from-lightspeed-to-let-consumers-build-apps/). $70M Series B at ~$300M (Jan 2026), then $130M Series C at $1.5B (Jul 2026, Creaegis lead). Run-rate ~$120M and 200K+ paying customers. — [TechCrunch, Jul 2026](https://techcrunch.com/2026/07/15/indian-ai-coding-startup-emergent-becomes-a-unicorn-just-over-a-year-after-launch/). Status: active.

#### Blacksmith (YC W24): faster, cheaper GitHub Actions CI runners
- **What / customer:** CI compute on high-performance gaming CPUs for engineering teams (Mercury, Supabase, Clerk). — [YC page](https://www.ycombinator.com/companies/blacksmith); [TechCrunch, Aug 2026](https://techcrunch.com/2026/08/12/blacksmiths-valuation-jumps-10x-to-550m-as-ai-coding-fuels-software-validation/)
- **Founders:** Aditya Jayaprakash (CEO) worked on search infra and ads at Faire (YC W17), has a Waterloo CS degree and a University of Alberta master's. Aditya Maru and Aayush Shah were systems engineers on disaster recovery and replication at Cockroach Labs. All three met at Waterloo. — [YC page](https://www.ycombinator.com/companies/blacksmith)
- **Origin:** CI time grows "quadratically" with org size, and hyperscaler CI is marked up on old hardware. — [YC page Launch post](https://www.ycombinator.com/companies/blacksmith). Their own first-person story isn't public beyond this.
- **Stage at acceptance:** Founded 2024. Launched publicly in March 2024 during the batch. — [YC page](https://www.ycombinator.com/companies/blacksmith)
- **Why accepted (evidence):** None found.
- **(Inference)** Infra engineers from a database company attacking a bill every software company pays, with clear 2x/0.5x metrics. This is a classic "experts selling picks and shovels" YC pick.
- **Outcome:** Series A $10M at $60M. Series B $45M led by Peak XV at $550M (Aug 2026). $10M run-rate with 10 employees, then "tens of millions," and 5,000+ customers. — [TechCrunch, Aug 2026](https://techcrunch.com/2026/08/12/blacksmiths-valuation-jumps-10x-to-550m-as-ai-coding-fuels-software-validation/). Fortune headline, Oct 2026: "hits $1 billion valuation." — [Fortune (via YC news list)](https://fortune.com/2026/10/21/exclusive-ai-code-testing-startup-blacksmith-hits-1-billion-valuation-as-ai-written-code-surges/). Status: active.

#### Reducto (YC W24; formerly Remembrall): document parsing for LLMs
- **What / customer:** Vision plus VLM pipelines that turn PDFs and spreadsheets into LLM-ready data, for AI companies (Harvey, Scale AI, Vanta, Mercor) and enterprises. — [YC page](https://www.ycombinator.com/companies/reducto); [Reducto Series B post](https://reducto.ai/blog/reducto-series-b-funding)
- **Founders:** Raunak Chowdhuri studied CS at MIT and scaled a computational-chemistry consulting company to $200K ARR. Adit Abraham studied CS at MIT, was a Google PM and did MIT Media Lab research. They also cite NVIDIA experience. — [YC page](https://www.ycombinator.com/companies/reducto)
- **Origin (own words):** "We started building Reducto after struggling with document ingestion while consulting for teams integrating LLMs into their applications." — [YC page, Jan 2024 Launch post](https://www.ycombinator.com/companies/reducto)
- **Stage at acceptance:** Pivoted (formerly "Remembrall," per the YC directory). — [YC OSS dataset W24](https://yc-oss.github.io/api/batches/winter-2024.json). Launched in January 2024. By August 2024 they claimed customers from startups to Fortune 10. — [YC page](https://www.ycombinator.com/companies/reducto)
- **(Inference)** The pain was found while consulting, a strong "earned insight" signal, plus MIT ML credentials.
- **Outcome:** Seed (Oct 2024), $24.5M Series A led by Benchmark (Apr 2025), and $75M Series B led by a16z ($108M total). Over 1B pages processed. — [Reducto blog](https://reducto.ai/blog/reducto-series-b-funding); [Fortune](https://fortune.com/2025/04/25/exclusive-reducto-ai-document-parsing-startup-raises-24-5-million-series-a-led-by-benchmark/). Status: active.

#### Greptile (YC W24; formerly Onboard AI): AI code review
- **Founders:** Daksh Gupta (CEO), Soohoon Choi (CTO) and Vaishant Kameswaran (Georgia Tech CS). — [YC page](https://www.ycombinator.com/companies/greptile)
- **Origin / stage:** It started as "Onboard AI," then launched in March 2024 as an "AI expert that understands large codebases." Teams at 250+ companies, including Stripe and Amazon, used it for codebase Q&A. It later narrowed to PR review. — [YC page](https://www.ycombinator.com/companies/greptile); [YC OSS W24](https://yc-oss.github.io/api/batches/winter-2024.json)
- **(Inference)** Usage-led pick: real developer usage before Demo Day, then a pivot to the one use case (code review) that became urgent as AI-written code exploded.
- **Outcome:** $4M seed (Jun 2024). — [TechCrunch](https://techcrunch.com/2024/06/06/greptile-raises-4m-to-build-an-ai-code-base-expert/). $25M Series A led by Benchmark (Sept 2025), at 500M+ lines reviewed per month. — [Greptile blog](https://www.greptile.com/blog/series-a). Series B announced Oct 2026 (terms not read). — [Greptile blog](https://www.greptile.com/blog/series-b). Status: active.

#### Gumloop (YC W24; formerly AgentHub): no-code AI agent builder
- **Founders:** Max Brodeur-Urbas (ex-Microsoft SWE) and Rahul Behal (ex-AWS developer). — [TechCrunch, Jan 2025](https://techcrunch.com/2025/01/10/gumloop-founded-in-a-bedroom-in-vancouver-lets-users-automate-tasks-with-drag-and-drop-modules/)
- **Origin:** "We started the company in a bedroom in Vancouver as a side project." It began as a wrapper for open-source Auto-GPT to help non-technical people in a Discord server. — [TechCrunch](https://techcrunch.com/2025/01/10/gumloop-founded-in-a-bedroom-in-vancouver-lets-users-automate-tasks-with-drag-and-drop-modules/)
- **Stage at acceptance:** Launched as AgentHub on Launch YC in October 2023, before the W24 batch, with a working drag-and-drop product and 45+ templates. — [YC page](https://www.ycombinator.com/companies/gumloop)
- **(Inference)** Live product plus community pull; the founders shipped before asking.
- **Outcome:** $3.1M seed (First Round, Jul 2024). — [Gumloop blog](https://blog.gumloop.com/seed-round/). $17M Series A (Nexus, Jan 2025): "Our plan is to be a 10-person, billion-dollar company." — [TechCrunch](https://techcrunch.com/2025/01/10/gumloop-founded-in-a-bedroom-in-vancouver-lets-users-automate-tasks-with-drag-and-drop-modules/). $50M from Benchmark (Mar 2026). — [TechCrunch](https://techcrunch.com/2026/03/12/gumloop-lands-50m-from-benchmark-to-turn-every-employee-into-an-ai-agent-builder/). Status: active, 44 staff per YC.

#### Model ML (YC W24, London): AI for banks, PE and consultants
- **Founders:** Chaz Englander founded Fat Llama (YC S17, acquired by Hygglo). Arnie Englander founded Fancy (YC S20, acquired by Gopuff). Both are 2x YC founders. — [YC page](https://www.ycombinator.com/companies/model-ml)
- **Origin / stage:** Not public in the sources I read. It was in stealth until Feb 2025, when it emerged with $12M. — [tech.eu](https://tech.eu/2025/02/07/model-ml-emerges-from-stealth-with-12m-funding/)
- **(Inference)** A pure repeat-founder pick: two prior YC exits.
- **Outcome:** $75M (Nov 2025, Bloomberg headline). — [Bloomberg (via YC news list)](https://www.bloomberg.com/news/articles/2025-11-24/ai-startup-raises-75-million-to-take-junior-bankers-grunt-work). $250M Series B at $1.5B, co-led by General Atlantic and QED ($350M total), with ARR up 12x YoY in Q3 2026. — [tech.eu, Nov 2026](https://tech.eu/2026/11/17/model-ml-hits-15b-valuation-with-250m-raise-just-18-months-after-emerging-from-stealth/). Status: active, 180 staff per YC.

#### Harper (Antler Spring 2024 residency, then YC W25): AI-native commercial insurance brokerage
- **What / customer:** A licensed, largely autonomous brokerage for SMBs, including daycares, manufacturers, dealerships and local bars and restaurants. — [TechCrunch, Feb 2026](https://techcrunch.com/2026/02/25/ai-insurance-brokerage-harper-raises-45m-series-a-and-seed/)
- **Founders:** Dakotah Rice (CEO) studied at Brown and worked at Goldman, Carlyle and Coatue. He dropped out of HBS and founded Poolit, which wound down. Tushar Nair (CTO) worked at Goldman and was Poolit's CTO. — [YC page](https://www.ycombinator.com/companies/harper); [Antler founder story](https://www.antler.co/portfolio/founder-stories/harper)
- **Origin:** After shutting Poolit ("In hindsight, I should have shut it down a year earlier"), Rice's exposure to a family-owned insurance brokerage shaped the choice of industry. — [TechCrunch](https://techcrunch.com/2026/02/25/ai-insurance-brokerage-harper-raises-45m-series-a-and-seed/). At Antler (Spring 2024) they first tried outsourced sales for existing agencies. Brokerages resisted, so they built their own AI-native brokerage. — [Antler](https://www.antler.co/portfolio/founder-stories/harper)
- **Stage at acceptance (YC):** Revenue. "Since acquiring our first customers in October, we've already grown to write over $6M in annualized premiums across 35 states" (Feb 2025 Launch post). — [YC page](https://www.ycombinator.com/companies/harper). The YC directory also lists "Tatch" as a former name, unexplained in sources. — [YC OSS W25](https://yc-oss.github.io/api/batches/winter-2025.json)
- **(Inference)** Two accelerators in a row. Antler supplied the idea-finding and first pivot. YC got a company already writing premium, a low-risk pick.
- **Outcome:** $46.8M combined seed and Series A (Feb 2026, Emergence lead; YC, Peak XV). More than 5,000 customers. — [TechCrunch](https://techcrunch.com/2026/02/25/ai-insurance-brokerage-harper-raises-45m-series-a-and-seed/). Status: active.

#### Browser Use (YC W25, ETH Zurich origin): browser automation for AI agents
- **Founders:** Magnus Müller (CEO) is a repeat founder and "scraping hobbyist" with ETH Zurich data-science studies and process-automation R&D experience. Gregor Žunič (CTO) holds an ETH data-science master's and a physics bachelor's. — [YC page](https://www.ycombinator.com/companies/browser-use)
- **Origin:** They met in 2024 during their master's and started via ETH's Student Project House. They built a demo in five weeks and open-sourced it. — [TechCrunch, Mar 2025](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/). "We started this project 3 months ago because it simply wasn't possible to use the Browser with any LLM." — [YC page, Jan 2025 Launch](https://www.ycombinator.com/companies/browser-use)
- **Stage at acceptance:** Open-source prototype with fast GitHub growth, 25K stars by the end of Jan 2025. — [YC page](https://www.ycombinator.com/companies/browser-use)
- **(Inference)** Distribution-first pick. Open-source velocity proved developer demand before revenue.
- **Outcome:** $17M seed led by Felicis. It went viral as a tool behind Manus. — [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/); [TechCrunch, Mar 12](https://techcrunch.com/2025/03/12/browser-use-one-of-the-tools-powering-manus-is-also-going-viral/). 110K+ GitHub stars per the YC page. Status: active.

#### Mastra (YC W25): TypeScript agent framework from the Gatsby team
- **Founders:** Sam Bhagwat co-founded Gatsby.js (scaled to $5M ARR and sold to Netlify), was an early engineer at Zenefits and PlanGrid, and went to Stanford. Abhi Aiyer was a principal engineer at Netlify and built Gatsby Cloud infra. Shane Thomas was head of product at Gatsby. — [YC page](https://www.ycombinator.com/companies/mastra)
- **Origin:** "We noticed our friends building AI applications getting stuck debugging prompts... In October, we started building Mastra." — [YC page, Feb 2025 Launch](https://www.ycombinator.com/companies/mastra). They left an NYC AI hackathon asking why people wrote Python notebooks instead of shipping TypeScript agents. — [Mastra blog](https://mastra.ai/blog/series-a)
- **Stage at acceptance:** Started Oct 2024. During the batch it went viral on HN, from 1,500 to 7,500 GitHub stars in a week. — [YC page](https://www.ycombinator.com/companies/mastra)
- **(Inference)** Repeat open-source founders with an exit, plus a framework-war timing bet.
- **Outcome:** $22M Series A led by Spark ($35M total; Apr 2026). Customers include Brex, Indeed and Marsh McLennan. — [Mastra blog](https://mastra.ai/blog/series-a). Status: active.

#### Wafer (YC S25; formerly Herdora): AI that optimizes GPU kernels and inference
- **Founders:** Emilio Andere (Argonne, UChicago SAND Lab, Elicit; UChicago math) and Steven Arellano (Two Sigma, Google, Sei Labs; UChicago CS+econ). — [YC page](https://www.ycombinator.com/companies/wafer)
- **Origin:** "The best GPU engineers work at Nvidia and OpenAI for $2M+ packages. The rest of us are stuck with PyTorch code that uses <50% of our hardware." — [YC page, Jul 2025 Launch](https://www.ycombinator.com/companies/wafer)
- **Stage at acceptance:** Pilot program, pre-revenue, under the earlier name Herdora. — [YC page](https://www.ycombinator.com/companies/wafer)
- **Outcome:** Shifted from "Cursor for CUDA" to selling optimized inference (Wafer Pass, Apr 2026). — [YC page](https://www.ycombinator.com/companies/wafer). The Information headline (Sept 2026): "Lands Acquisition Offers and $200 Million-Plus Valuation." — [The Information](https://www.theinformation.com/newsletters/ai-agenda/wafer-inference-provider-uses-non-nvidia-chips-lands-acquisition-offers-200-million-plus-valuation). Dealroom lists $44M raised (not re-verified). — [Dealroom S25](https://dealroom.co/lists/y-combinator-s25-startups/). Status: active.

#### RealRoots (YC S25): in-person friendship matching for women
- **Founders:** Dorothy Li (CEO; Stanford business graduate; founding team at Cambly) and Tara Kappel (CPO; early product/data lead at Brilliant). — [YC page](https://www.ycombinator.com/companies/realroots)
- **Origin:** "I started working on RealRoots because this was the product I desperately needed." — [YC page](https://www.ycombinator.com/companies/realroots)
- **Outcome / traction:** At Demo Day, $782K revenue in the prior month from 9,000 paying clients (founder claim). TechCrunch noted the AI part "might be performative." — [TechCrunch, Sept 2025](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/). Status: active. No later round found.
- **(Inference)** A consumer pick justified by paid demand, not AI novelty.

#### Pingo (YC S25; formerly Pingo AI): AI speaking tutor for language learning
- **Founders:** Michael Xing (CEO; previously built consumer products with hundreds of thousands of users) and Morrie Schonfeld (COO; a published author in Chinese per his bio, with 7+ years of language learning). — [YC page](https://www.ycombinator.com/companies/pingo)
- **Stage at acceptance:** Revenue. "As of July, we've grown to 300K+ users and $200K MRR since launching in January." — [YC page, Aug 2025 Launch](https://www.ycombinator.com/companies/pingo). Demo Day claim: $250K monthly revenue and 70% monthly growth. — [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/)
- **Outcome:** Active. No later round found.

#### Ploy (YC X26 / Spring 2026): AI agents that run a company's website and marketing
- **Founder:** Bryant Chou was co-founder and CTO of Vungle (2011–13) and co-founder and CTO of Webflow (2013–2025). — [YC page](https://www.ycombinator.com/companies/ploy)
- **Origin:** "After 12 years as the cofounder and CTO at Webflow ... Agents have changed what's possible, which is why I'm building again." — [YC page, Jun 2026 Launch](https://www.ycombinator.com/companies/ploy)
- **Why accepted (evidence):** VCs cited founder pedigree. $27M seed led by First Round and YC. — [TechCrunch, Jun 2026](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-YCs-demo-day-according-to-VCs/)
- **(Inference)** The directory's original placeholder name, "[Placeholder] Bryant Chou NewCo," shows YC backed the founder before the company existed. — [YC OSS X26](https://yc-oss.github.io/api/batches/spring-2026.json)

#### 9 Mothers (YC X26, Austin): low-cost counter-drone systems
- **Founders:** Russell Smith (CEO) founded Rainforest QA (YC S12) and was its CTO for a decade. Roman Khomenko was a data scientist at Rainforest QA. Bogdan Pyzh (COO) led EMEA practice at Leviathan Security and co-founded Octal Security. — [YC page](https://www.ycombinator.com/companies/9-mothers-corporation)
- **Origin:** "We were watching people die in the Russia-Ukraine conflict, and ended up researching the state of the union on defeating suicide drones. It was insanely bad." — [YC page Launch](https://www.ycombinator.com/companies/9-mothers-corporation)
- **Stage:** Revenue. $1.6M of systems sold to the Department of War before Demo Day. — [YC page](https://www.ycombinator.com/companies/9-mothers-corporation). One VC put valuation "upward of $200M," and one contract is expected to grow to $35M. — [TechCrunch](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-YCs-demo-day-according-to-VCs/)
- **Outcome:** Army field test at Fort Bragg (Aug 2026). — [Axios](https://www.axios.com/2026/08/26/sandhills-army-forterra-9mothers-drones-autonomy). Status: active.

#### Hedra (a16z speedrun SR002): generative video and characters, now multimodal/physical-AI infrastructure
- **Founder:** Michael Lingelbach, a former Stanford PhD student in visual RL and robotics simulation under Jiajun Wu and Fei-Fei Li. — [speedrun page](https://speedrun.a16z.com/companies/hedra)
- **Stage at acceptance:** Per search-result excerpts of a16z's announcement, he was "only a few months" into his founder journey when he joined SR002, and a16z knew him "over a period of several years." — [a16z: Investing in Hedra](https://a16z.com/announcement/investing-in-hedra/). The first video model shipped in June 2024 and a $10M seed followed (Index, Abstract, a16z speedrun). — [SiliconANGLE](https://siliconangle.com/2025/05/15/ai-video-platform-hedra-raises-32m-build-digital-character-foundation-models/)
- **Outcome:** $32M Series A led by a16z Infra (May 2025), at a reported ~$200M valuation. — [TechCrunch](https://techcrunch.com/2025/05/15/hedra-the-app-used-to-make-talking-baby-podcasts-raises-32m-from-a16z). Its speedrun profile now describes "a research and infrastructure company for multimodal and physical AI," a repositioning from consumer video. — [speedrun page](https://speedrun.a16z.com/companies/hedra)

#### FLORA (a16z speedrun SR004, NYC): node-based AI creative canvas
- **Founders:** Weber Wong (CEO; ex-Menlo Ventures investor, ex-Evercore banker, NYU ITP grad student) and Alex Li. — [speedrun page](https://speedrun.a16z.com/companies/flora)
- **Origin:** "Before starting FLORA to solve my own problems as a creative, I was a graduate student at NYU ITP." — [speedrun page](https://speedrun.a16z.com/companies/flora). The alpha began as a student project at ITP. — [TechCrunch, Jan 2026](https://techcrunch.com/2026/01/27/node-based-design-tool-flora-raises-42m-from-redpoint-ventures/)
- **Outcome:** $42M Series A led by Redpoint ($52M total). Users include designers at Pentagram, Alibaba, Brex and Lionsgate. — [TechCrunch](https://techcrunch.com/2026/01/27/node-based-design-tool-flora-raises-42m-from-redpoint-ventures/)

#### Andera (PearX S24): AI-native internal audit
- **Founders:** Aryo Patel (CEO) and Tinah Hong. Founder details come from a profile aggregator and are unverified. — [Lightspeed](https://lsvp.com/?p=18046)
- **Outcome:** $37M Series A led by Lightspeed (Jun 2026), with Pear backing at pre-seed and seed. — [Axios](https://axios.com/pro/fintech-deals/2026/06/17/andera-37m-ai-audit-lightspeed); [Pear VC PearX page](https://pear.vc/topics/pearx/). Origin and stage at PearX are not public in sources I found.

### Inferences
- Four advantage types recur: (1) repeat founders with exits (Model ML, Mastra, Ploy, 9 Mothers, Starcloud); (2) deep technical pedigree matched to the problem (Blacksmith's database engineers, Starcloud's satellite engineers, Reducto's MIT ML team); (3) open-source distribution (Browser Use, Mastra, Gumloop); and (4) proof of revenue or usage at application (Legora, Harper, Pingo, RealRoots, 9 Mothers).
- Pre-revenue picks were the frontier or hard-tech bets (Starcloud, Wafer, Emergent pre-product). They were backed on team plus thesis, with outside capital validating the thesis (Starcloud's pre-seed, Legora's term sheet).
- Pivots and renames are the norm among breakouts, not the exception (Reducto, Greptile, Gumloop, Wafer, Harper, Corgi broker-to-carrier, Hedra). Accelerators appear to bet on teams that iterate fast more than on the first idea.

### Gaps
- No YC partner quotes explaining specific acceptances were found. Evidence of "why" is mostly founder testimony and investor reactions at Demo Day.
- What Emergent pitched in S24 (before the mid-2025 app-builder launch) is unconfirmed. One search summary suggested a testing-automation product, but I could not verify it.
- I found no reliable 2024–26 Entrepreneur First breakout. EF's 2026 coverage names mostly older portfolio companies (Cleo, Tractable, PolyAI). — [TechFundingNews](https://techfundingnews.com/entrepreneurs-first-200m-pre-idea-founders/)
- Speedrun cohort dates (SR002, SR004) were not verified against a16z's own calendar.

---

## 2. Pivots and failures: what went wrong and what founders did next

### Takeaway
Failures in this window rarely end with a public post-mortem. YC's directory quietly flips to "Inactive" or "Acquired," and founder bios move to new companies. The clearest public stories are reputational blow-ups (PearAI, Optifye), hardware capital crunches (K-Scale Labs), consumer food apps that ended in acqui-hire-style exits (BiteSight) and crowded early AI-infra categories (Lantern, Tesseral). Several "failures" were really pivots that worked (Melty to Conductor, acquired by Meta; EcoTrove to TrueMeter).

### Cited Findings

#### PearAI (YC F24): AI code editor, now listed as "Streamable"
- **Founders / background:** Duke Pan left a ~$270K Coinbase job. Nang Ang co-founded. — [TechCrunch, Sept 2024](https://techcrunch.com/2024/09/30/y-combinator-is-being-criticized-after-it-backed-an-ai-startup-that-admits-it-basically-cloned-another-ai-startup)
- **What happened:** It launched as a fork of VSCode and of Continue, a YC-backed open-source editor. It was first released under a closed "Pear Enterprise License" that Pan said ChatGPT wrote, then relicensed to Apache. Pan: "we screwed up, critically." Garry Tan defended the founders. Critics noted YC had already funded two AI code editors, Void and Melty. — [TechCrunch](https://techcrunch.com/2024/09/30/y-combinator-is-being-criticized-after-it-backed-an-ai-startup-that-admits-it-basically-cloned-another-ai-startup)
- **Stage at acceptance:** Proof of concept on GitHub. No users or revenue reported. — [TechCrunch, Dec 2024](https://techcrunch.com/2024/12/20/after-causing-outrage-on-the-first-day-of-y-combinator-ai-code-editor-pearai-lands-1m-seed)
- **Outcome:** Raised $1.25M including YC's $375K. It dropped the standalone editor for a "framework" bundling AI coding tools. Ang: "We definitely did have a lot of mistakes with licensing." — [TechCrunch, Dec 2024](https://techcrunch.com/2024/12/20/after-causing-outrage-on-the-first-day-of-y-combinator-ai-code-editor-pearai-lands-1m-seed). Product updates continued into May 2025 per a third-party tracker. — [EveryDev](https://www.everydev.ai/developers/pearai). The F24 YC page now shows **"Streamable"** (former name PearAI), founders Nang Ang and Manav Bokinala, and cloud streaming servers for IRL streamers. — [YC page](https://www.ycombinator.com/companies/streamable)
- **(Inference)** YC funded a founder pair with distribution (both YouTubers) into a category it had already funded twice. The AI-editor bet failed, and the YC entity appears to have moved to an unrelated product.

#### Optifye.ai (YC W25, New Delhi): computer-vision productivity monitoring in factories
- **Founders:** Vivaan Baid and Kushal Mohta are Duke CS graduates. Their families run manufacturing companies, which they cite as access to shop floors. Mohta previously raised a gear-line's efficiency by 105%. — [YC page](https://www.ycombinator.com/companies/optifye-ai)
- **What happened:** A Feb 2025 demo showed a supervisor calling out worker "No. 17." Critics called it "dystopian," and YC deleted the video from X. — [SF Standard](https://sfstandard.com/2025/02/25/ycombinator-startups-surveillance-backlash-garrytan/)
- **Outcome:** Still active. It claims to work with 5 of the 10 largest Indian auto-component makers, with a team of 12. — [YC page](https://www.ycombinator.com/companies/optifye-ai)
- **(Inference)** Domain access, meaning family-run factories as design partners, was the "why accepted." The backlash hurt the brand but not the B2B business.

#### BiteSight (YC W24, NYC): "TikTok meets DoorDash" video food-delivery app
- **Founders:** Lucious McDaniel IV (CEO) was a General Atlantic analyst covering restaurant tech, built a $1M ARR product while moonlighting at a YC startup, and built a nonprofit treasury tool. Zac Schulwolf (CTO) was a UT Austin Turing Scholar with an MS in CS and time-series transformer research. — [YC page](https://www.ycombinator.com/companies/bitesight)
- **Origin:** "Lucious quit his job as a restaurant tech investor in New York, and together, we started cooking on ideas around our shared love of food." — [YC page, Feb 2024 Launch](https://www.ycombinator.com/companies/bitesight)
- **Stage at acceptance:** Launched in San Francisco in Feb 2024 during the batch. Pre-revenue consumer app. — [YC page](https://www.ycombinator.com/companies/bitesight)
- **Outcome:** YC lists it as Inactive. — [YC page](https://www.ycombinator.com/companies/bitesight). Qatar's Snoonu acquired it on 19 Oct 2026 (terms undisclosed). It had 150K+ US downloads, reached #2 in Food & Drink, had 100K waitlisted users and raised $1.5M from YC, SurgePoint and executives. Co-founder Bernardo Burboa Quiroga is named. The founders join Snoonu. — [Qatar Living](https://www.qatarliving.com/en/article/snoonu-acquires-us-social-commerce-startup-bitesight-to-bring-content-driven-food-discovery-to-the-gulf); [Dealroom](https://dealroom.co/news/163914-qatars-snoonu-buys-yc-backed-bitesight-to-add-video-food-discovery/)
- **(Inference)** Consumer pull existed, but running a delivery marketplace against DoorDash and Uber Eats is capital-heavy. The exit is closer to a soft landing than a win.

#### Lilac Labs (YC S24): voice AI for drive-thru order taking
- **Founders:** Tony Kam (ex-Tesla; Berkeley EECS) and Shelden Shi (Berkeley CS and Cognitive Science). — [YC page](https://www.ycombinator.com/companies/lilac-labs)
- **Origin / pitch:** Cited California's April 2024 fast-food minimum-wage rise from $16 to $20 and "$100,000+ in labor savings" per drive-thru. — [YC page, Jul 2024 Launch](https://www.ycombinator.com/companies/lilac-labs)
- **Stage at acceptance:** Pre-revenue. In July 2024 it was "offering free pilots" and seeking franchisee intros. — [YC page Launch](https://www.ycombinator.com/companies/lilac-labs)
- **Outcome:** YC status Inactive. Both founders' YC bios now say they are co-founder/CEO and CTO "at OpenTag." — [YC page](https://www.ycombinator.com/companies/lilac-labs). Funding is reported inconsistently: a $500K pre-seed (ChoppingBlock) versus a $4.2M Khosla-backed seed (Standout). Both are unverified. — [ChoppingBlock](https://www.choppingblock.ai/companies/lilac-labs); [Standout](https://standout.work/companies/084556cf-23da-420d-a374-821113460cd4)
- **(Inference)** Drive-thru voice depends on enterprise QSR chains with long pilots and well-funded incumbents. That is a hard wedge for a two-person team without restaurant-operator relationships.

#### Kirana AI (YC X25, NYC): AI "store manager" for independent grocers
- **Founders:** Nicholas Sleeper (CEO; former SWE at PredictionStrike; worked summers in a long-running family-owned grocery store) and Prateek Pinisetti (CTO; ex-Optiver SWE). They met at Harvard. — [YC page](https://www.ycombinator.com/companies/kirana-ai)
- **Product / stage:** On-premise GPU watching cameras for theft, slip hazards and out-of-stocks. Launched May 2025. — [YC page](https://www.ycombinator.com/companies/kirana-ai)
- **Outcome:** YC lists it as **Acquired**. The acquirer is undisclosed, and I found no press. — [YC page](https://www.ycombinator.com/companies/kirana-ai)

#### K-Scale Labs (YC W24): open-source humanoid robots
- **Founders:** Benjamin Bolte (AI researcher at OpenAI, formerly Tesla, Meta, Google and Amazon) and Matthew Freed (MechE + AI). — [YC page](https://www.ycombinator.com/companies/k-scale-labs)
- **Outcome:** Shut down in late 2025, refunded K-Bot preorder deposits and open-sourced its IP. "We never closed our Series A," per its ex-COO, who blames over-reliance on AI to fix hardware, a missing supply chain and slipping locomotion ("It was always the robot walks next week"). — [The Robot Report](https://www.therobotreport.com/6-lessons-learned-watching-a-robotics-startup-die-from-the-inside/); [Mike Kalil](https://mikekalil.com/blog/k-scale-labs-shuts-down/). A secondary source says cash fell to $400K by Oct 2024. — [Failory](https://newsletter.failory.com/p/the-open-source-robot)
- **(Inference)** An elite AI-research founder in a capital-intensive hardware category. YC's ~$500K could not bridge to a Series A.

#### Lantern (YC W24): Postgres vector database extension
- **Founders:** Di Qi (previously worked at YC and Facebook; Princeton CS) and Narek Galstyan (early Timescale engineer; Princeton; UC Berkeley PhD student). — [YC page](https://www.ycombinator.com/companies/lantern-2)
- **Outcome:** YC status Inactive. I found no shutdown announcement. — [YC page](https://www.ycombinator.com/companies/lantern-2)
- **(Inference)** A crowded commodity category: pgvector plus hosted Postgres vendors.

#### Tesseral (YC W24; formerly SSOReady, Codomain Data, Okapi): open-source B2B auth
- **Founders:** Ned O'Leary (CEO) and Ulysse Carion (CTO; built Segment's permissions and identity system; Gem; editor of IETF RFC 8927). — [YC page](https://www.ycombinator.com/companies/tesseral)
- **Path:** At least three names. SSOReady launched Oct 2024, and Tesseral launched in May 2025 with a $3.3M seed. — [YC page](https://www.ycombinator.com/companies/tesseral); [SiliconANGLE](https://siliconangle.com/2025/05/06/tesseral-launches-3-3m-simplify-b2b-authentication-software-developers/)
- **Outcome:** YC status Inactive. No public shutdown notice found.

#### Conductor (YC S24; formerly Melty, BookMe, Chorus): pivot that ended in an acquisition
- **Founders:** Charlie Holtz (led growth at Replicate; Point72 quant dev; Brown cognitive neuroscience) and Jackson de Campos (Netflix ML infrastructure). — [YC page](https://www.ycombinator.com/companies/conductor)
- **Stage at acceptance / pivot:** Melty was 28 days old at its Sept 2024 launch. In August 2025 they relaunched as Conductor, which runs parallel Claude Code agents: "Back in June, we started doing most of our dev work through Claude Code." — [YC page](https://www.ycombinator.com/companies/conductor)
- **Outcome:** Series A (Mar 2026). — [Conductor blog](https://www.conductor.build/blog/series-a). Meta acquired it in Nov 2026 (Axios exclusive). — [Axios](https://www.axios.com/2026/11/04/meta-acquires-ai-coding-startup-conductor)
- **(Inference)** Melty was one of the AI editors cited against PearAI. Both fell into the "AI editor" crowd, but Melty's team re-found a wedge (agent orchestration) and exited.

#### TrueMeter (PearX W25; formerly EcoTrove): flat-rate energy, pivoted from consumers to businesses
- **Founders:** Ozge Islegen-Wojdyla (energy markets, Instacart) and Ali Sarilgan (enterprise, consulting). Both attended Stanford. — [Pear VC](https://pear.vc/true-meter-seed-round/)
- **Stage and pivot:** Entered PearX with about 100 paying residential customers, all of its revenue. In week 2 they proposed scrapping it, and in week 3 they pivoted to brick-and-mortar businesses after restaurants and shops asked to use it. "With consumers, we were creating the wrong incentives." — [Pear VC](https://pear.vc/true-meter-seed-round/)
- **Outcome:** $4M seed led by Ulu Ventures (Sept 2025; >$5.5M total). — [Pear VC](https://pear.vc/true-meter-seed-round/)

### Inferences
- The accelerators in this window tolerated, and arguably rewarded, fast pivots. Conductor, TrueMeter and Harper (Section 1) restarted from near-zero revenue and still raised.
- Failure modes cluster around: (a) categories where YC already had several near-identical bets (AI editors, vector DBs, auth); (b) capital-heavy hardware without a revenue bridge (K-Scale); and (c) consumer marketplaces in food (BiteSight) and enterprise-QSR sales (Lilac).
- Public post-mortems are rare. "Inactive" plus founder-bio changes is the main signal. That biases any narrative toward survivors (see Section 4).

### Gaps
- No primary shutdown statements found for Lantern, Tesseral, Lilac Labs or TectoAI.
- Kirana AI's acquirer and terms are undisclosed.
- PearAI's current state is ambiguous. The YC entity shows Streamable, while a third-party tracker shows PearAI product releases into 2025. I could not reconcile these.

---

## 3. Food, restaurant and hospitality companies: founders, origins and traction

### Takeaway
Almost every funded food/hospitality company in this window is B2B labor replacement for operators. The products are voice agents on the phone line, order-entry agents for food distributors and back-of-house inventory/forecasting. The founders are overwhelmingly industry insiders: people who grew up in or worked in restaurants, seafood or fish wholesale, hotels, or restaurant-tech investing. The strongest traction is in distributor order entry (burnt) and restaurant back-of-house (Marble, 150+ restaurants in under four months). Consumer food apps in the set (BiteSight, Section 2) did not reach venture scale.

### Cited Findings

#### Marble (YC S26, NYC; formerly Truffle/Remy): autonomous back-of-house for restaurants
- **What / customer:** Voice and computer-vision inventory counts, item-level demand forecasting, and agents for ordering, invoice reconciliation, scheduling, prep and menu engineering. Sold to restaurants, cafés and bars. — [YC page](https://www.ycombinator.com/companies/joinmarble)
- **Founders:** Aakar Khanna (CEO) grew up managing the back office of a family-run multi-unit QSR business. He was a Goldman Sachs IB analyst covering restaurants and F&B, an early BizOps hire at AtoB (YC S20), and Head of Strategy & Ops at Kouper, with a Michigan Ross degree and CS minor. Arjun Chaliha (CTO) is a second-time founder (a peer-tutoring marketplace) and was a senior SWE leading AI/ML for Bloomberg electronic trading, with a CFA and Michigan CS. The two have worked together since freshman year at Michigan. — [YC page and Launch post](https://www.ycombinator.com/companies/joinmarble)
- **Origin:** Khanna "grew up managing the back office for his family's multi-unit quick service restaurants, where he saw the problem up close." — [YC page Launch](https://www.ycombinator.com/companies/joinmarble)
- **Stage at acceptance:** Founded 2026. By the July 2026 Launch post it was "live and scaling rapidly across multi-unit operations in the US and Canada." Named customers include A&W Restaurants, The Kati Roll Company and Sophie's Cuban. It claimed 40% less food waste and 30+ manager hours saved weekly. — [YC page](https://www.ycombinator.com/companies/joinmarble)
- **Outcome:** $5.5M seed led by Contrary (17 Nov 2026), with YC, Robinhood Ventures and Restive Ventures. Angels include Sweetgreen co-founder Jonathan Neman. 150+ restaurants signed in under four months. — [Unite.ai](https://unite.ai/marble-draws-5-5m-in-seed-funding-after-signing-150-plus-restaurants); [Dealroom](https://dealroom.co/news/173475-restaurant-ai-startup-marble-raises-5-5m-seed-round/). Headline: "on track to cross $1M ARR five months after founding." — [ARR Club](https://www.arr.club/signal/marble-is-on-track-to-cross-1m-arr-five-months-after-founding-raising-5-5m-seed)
- **(Inference)** The textbook YC food pick: an operator-insider CEO, a strong technical co-founder, two renames while searching (Truffle, Remy) and paying multi-unit customers by Demo Day. The most relevant case for a restaurant-app builder.

#### burnt (YC S25): agentic OS for food distributors
- **Founders:** Joseph Jacob (CEO) has spent his career in the food supply chain. He worked on the floor of an Indian shrimp processor, managed large seafood imports and worked at Rekki, a B2B restaurant–supplier marketplace. His family has worked along the seafood supply chain for generations. Rhea Karimpanal is CPO. Chandru Shanmugasundaram (CTO) built backends for restaurant applications, among others. — [TechCrunch](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/); [YC page](https://www.ycombinator.com/companies/burnt)
- **Origin (own words):** "everything was tracked on Excel sheets and a 20-year-old ERP system." After two failed software rollouts: "That's when I realized I wanted to build software for this industry, not just work in it." — [TechCrunch](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/)
- **Stage at acceptance:** Founded 2023, and its first agent, Ozai, launched in January (2025). By the August 2025 Launch it served "large distributors across meat, seafood, and specialty ingredients," with "97% of their orders now run end-to-end without people." — [YC page](https://www.ycombinator.com/companies/burnt); [TechCrunch](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/)
- **Why accepted (evidence):** Jacob says many VCs "lacked conviction in the market despite its size." — [TechCrunch](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/)
- **Outcome:** $3.8M seed led by Penny Jar Capital (Stephen Curry-backed), with Scribble and Formation. More than $10M in monthly orders processed, six-figure revenue, and a UK food conglomerate implementing it. — [TechCrunch](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/). Status: active.

#### Lance (YC W26): AI agents that run hotel operations
- **Founders:** Caleb Chan (CEO) was Head of Product and founding engineer at Silicon Valley Commerce (nine-figure exit) and held product roles at Google and Salesforce on voice and agents. Gavin Brennen (COO) worked on AI agents at Domo and at SmartSuite and Zeus. Gatik Trivedi (CTO) founded and exited MedTec Innovate, did Stanford speech research and worked at Knowtex (YC S22). — [YC page](https://www.ycombinator.com/companies/lance)
- **Origin:** "The hospitality industry doesn't have a hospitality problem. It has an interface problem." — [Lance seed post](https://lance.live/blogs/announcing-our-seed-round)
- **Stage at acceptance:** Founded 2026. At the Feb 2026 Launch it was already "working with some of the leading hotel groups in the US." — [YC page](https://www.ycombinator.com/companies/lance)
- **Outcome:** $5M seed (28 Apr 2026) with YC and SV Angel. 50+ hotels across Marriott, Hilton and Hyatt brands, and "hundreds of thousands of calls." — [Lance blog](https://lance.live/blogs/announcing-our-seed-round); [YC page](https://www.ycombinator.com/companies/lance)
- **(Inference)** A voice/agent-experienced team with exits picked a vertical (hotels) where computer-use agents can drive legacy PMS software.

#### Certus AI (YC S25): voice AI for the restaurant phone line
- **Founders:** Gurveer Singh (CEO) worked the phones in a family restaurant business that grew from 1 to 11 locations, then co-founded a restaurant-growth startup with Adam Gamieldien (CRO). Isaac Nichols (CTO) was a founding engineer at Hive AI and built a hospitality management system. — [YC page](https://www.ycombinator.com/companies/certus-ai)
- **Origin (own words):** At the growth startup, "clients still lost money because no one answered the phone. That's what led me to build Certus." — [YC page](https://www.ycombinator.com/companies/certus-ai). "Restaurants fight for every dollar, yet we were losing money just because no one could pick up fast enough." — [Digital Journal](https://www.digitaljournal.com/article/y-combinator-backed-voice-ai-startup-certus-ai-aims-to-replace-restaurant-phone-lines)
- **Stage at acceptance:** Integrations with Toast, Square, Clover, Uber Eats and DoorDash. The July 2025 Launch asked for restaurant-group intros and gave no customer counts. — [YC page](https://www.ycombinator.com/companies/certus-ai)
- **Outcome:** Active, with 8 staff. Funding beyond YC not disclosed. Customers range from independents to multi-location franchises. — [Digital Journal](https://www.digitaljournal.com/article/y-combinator-backed-voice-ai-startup-certus-ai-aims-to-replace-restaurant-phone-lines)

#### Conduit (YC W24; formerly HostAI): AI agent platform for hospitality operations
- **Founders:** Cole Rubin (CEO; vacation-rental manager and real-estate developer) and Punn Kam (CTO; ex-Google, proptech, trading/market-making). — [YC page](https://www.ycombinator.com/companies/conduit-ai)
- **Origin / stage at acceptance:** It launched in Feb 2024 as HostAI, "the operating system for vacation rentals," built from Rubin's own operator pain. — [YC page](https://www.ycombinator.com/companies/conduit-ai)
- **Pivot:** Relaunched in April 2025 as Conduit, conversational agents for housing and hospitality, with a $3.1M seed. Rubin's post names YC's Pete Koomen. The lead investor is reported inconsistently (Pi Labs per Seedtable). — [PhocusWire](https://www.phocuswire.com/hostai-conduit-strs-artificial-intelligence-investment); [Seedtable](https://seedtable.com/companies/conduit-4/funding-rounds/seed-2025-04)
- **Outcome:** Claims 1,000+ hospitality brands in 120+ countries (YC page); the company site says 300+ (conflicting company claims). — [YC page](https://www.ycombinator.com/companies/conduit-ai); [conduit.ai](https://conduit.ai/company)

#### Flowtel (YC W25; formerly Casixty): AI voice agents and "hospitality OS" for hotels
- **Founders:** Eylon Miz (CEO) and co-founder Yoav. They grew open-source projects (react-agent, pezzo.ai) to thousands of GitHub stars. — [YC page](https://www.ycombinator.com/companies/flowtel)
- **Stage at acceptance / pivot:** Its W25 Launch (Feb 2025) was **Casixty**, "Your Reddit Marketing Agent for Technical Audiences," and the YC directory lists Casixty as Flowtel's former name. — [YC page](https://www.ycombinator.com/companies/flowtel); [YC OSS W25](https://yc-oss.github.io/api/batches/winter-2025.json)
- **Outcome:** Now hotel voice agents. A $3M seed and a "Lila" front-desk agent (May 2026) are reported only by low-authority sources. — [LAVX News](https://news.lavx.hu/article/flowtel-s-3m-seed-round-signals-a-new-phase-for-ai-in-hospitality-operations)
- **(Inference)** Accepted on team and open-source growth skills, then pivoted from dev-marketing into hospitality voice. This is a "team, not idea" acceptance.

#### Elyra (YC X26 / Spring 2026, Stockholm): AI reservation system for restaurants
- **Founders:** Felix Odeberg Glasenapp (CEO; KTH Engineering Physics) and Alan Mando (Business, WU Vienna). — [YC page](https://www.ycombinator.com/companies/elyra)
- **Origin:** "Built Elyra after seeing restaurants lose hundreds of thousands in bookings to missed calls and slow email replies." The founders "spent weeks inside restaurants, taking phone calls, standing at the waiters stand." — [YC page](https://www.ycombinator.com/companies/elyra)
- **Stage at acceptance:** "We launched with a single restaurant and within weeks they hit record occupancy... Today we power top restaurants groups." — [YC page](https://www.ycombinator.com/companies/elyra)
- **Outcome:** ~$500K from YC per Tracxn (unverified). Team of 8. — [Tracxn](https://tracxn.com/d/companies/elyra/__4dv7ChHqE1VFU4d4MhL0mNTmQCr7joJpjNfFl7wR6t8/funding-and-investors); [YC page](https://www.ycombinator.com/companies/elyra)

#### Stockline (YC S25, Paris/SF): AI-native ERP for food wholesalers
- **Founders:** Mariem Ould Ismail (CEO; Polytechnique applied-math master's; left MIT) and Moncef Djafri (CTO; Polytechnique; left Stanford). — [YC page](https://www.ycombinator.com/companies/stockline)
- **Origin (own words):** "My father is a fish wholesaler. In high school, I spent my summers helping him and saw him waste hours every day on manual paperwork." Orders arrive "through WhatsApp, SMS, email, or phone calls — and get retyped manually into their ERP." — [YC page](https://www.ycombinator.com/companies/stockline)
- **Stage at acceptance:** The July 2025 Launch asked for wholesaler intros. No customers were named. — [YC page](https://www.ycombinator.com/companies/stockline)
- **Outcome:** Active, team of 2. No funding found.
- **(Inference)** burnt and Stockline were in the same batch (S25) with nearly the same wedge (distributor order entry). YC tolerates direct overlap inside one batch.

#### Kintow (a16z speedrun SR005, NYC): AI accounting firm for restaurants
- **Founders:** Ivan Romero (CEO) launched Uber Eats in dozens of southeastern US cities, founded the Atlanta café Con Leche, was the first product hire at Blank Street (built its membership program) and the first product hire at Nash. Avi Chad-Friedman (CTO) led ML engineering at Audible and worked at Sidecar Health and LeaseLock. — [speedrun page](https://speedrun.a16z.com/companies/kintow)
- **Origin / product:** In March 2025 it was described as a "hyper-intelligent copilot" for hospitality GMs. — [Hngry](https://www.hngry.tv/articles/kintow-empowers-gms-with-intelligent-copilots-bucking-ai-agent-hype/). It is now a tech-enabled bookkeeping firm that pulls point-solution data into the GL. — [speedrun page](https://speedrun.a16z.com/companies/kintow)
- **Outcome:** 4 employees. Funding beyond speedrun not found.
- **(Inference)** An operator founder (Uber Eats launches, café owner) moving from a "GM copilot" to the paid, recurring service restaurants already buy (bookkeeping).

#### Anchr (a16z speedrun SR005, NYC): AI operating system for food distributors
- **Founders:** Smayan Mehra (Duke CS&E; vision models at Apple; AI products at LiveRamp) and Tzar Taraporvala (no public bio found). — [speedrun page](https://speedrun.a16z.com/companies/anchr)
- **Product / stage:** Agents for order intake, procurement, inventory and support on distributors' existing systems. Founded 2025, 5 employees. — [speedrun page](https://speedrun.a16z.com/companies/anchr). Origin story not public.

#### Inntelo AI (Antler UK): AI concierge for hotels
- **Founder:** Asif Alidina (CEO) has 10+ years in hotel housekeeping and facilities management. — [UKTN](https://www.uktechnews.info/2025/07/14/inntelo-ai-secures-506k-preseed-investment-led-by-haatch-and-british-business-investments/)
- **Origin:** Hotel tech is built "without real operational insight." "Hospitality's AI transformation must be led from within the industry." — [UKTN](https://www.uktechnews.info/2025/07/14/inntelo-ai-secures-506k-preseed-investment-led-by-haatch-and-british-business-investments/)
- **Stage / outcome:** Antler invested £120K at inception. A £506K pre-seed followed (Jul 2025, led by Haatch and British Business Investments). Radisson- and Wyndham-branded properties in the UK, UAE and Europe use it. — [UKTN](https://www.uktechnews.info/2025/07/14/inntelo-ai-secures-506k-preseed-investment-led-by-haatch-and-british-business-investments/)

### Inferences
- **Insider founders are the dominant pattern.** Marble (family QSR plus restaurant banking), burnt (seafood supply chain), Stockline (fish wholesale), Certus (restaurant growing to 11 locations), Kintow (Uber Eats launches plus café owner), Inntelo (hotel housekeeping) and Conduit (vacation-rental operator) all lead with lived operator pain. Accelerators appear to treat that as the "unfair advantage" in a low-tech-adoption industry.
- **Wedges are narrow, labor-replacing and measurable:** missed calls ($100K/yr per location is a recurring pitch number in Certus and Elyra), order entry (97% automated at burnt) and inventory counts (70–90% faster at Marble).
- **The same wedge gets funded repeatedly:** restaurant/hotel phone voice (Certus, Elyra, Flowtel, Lance, Conduit, Inntelo) and distributor order entry (burnt, Stockline, Anchr, plus Asakana in F26 per sibling notes). A newcomer needs a sharper angle than "AI answers the phone."
- **Hotels attract more funded voice/ops agents than restaurants.** Possibly this is because hotels have higher ticket sizes and enterprise brands as customers.

### Gaps
- Restaurant Business's Marble article returned 403. Marble ARR is only a headline claim ("on track to cross $1M ARR").
- No public revenue for Certus, Elyra, Stockline, Flowtel, Kintow or Anchr.
- Flowtel's $3M seed comes only from a low-authority source.

---

## 4. Median companies: a random sample of YC companies, to correct for survivorship

### Takeaway
A seeded random draw of 15 YC companies across W24–S26 looks very different from the breakout list. Most are 2–4-person B2B AI tools with credible but unspectacular founder résumés. Few have public funding beyond YC, and one is already acquired (Central, by Mercury) and one inactive (TectoAI). Where traction is public, it was modest at launch: pilots, "dozens" of customers or a single design partner.

### Cited Findings

#### Method and case-set selection
- I downloaded the yc-oss community dataset (last updated 2026-12-04T12:07Z) and ran a Python random draw with seed 20261204. The draw excluded named breakout/failure/food cases and "top company" flags, and took 2 from W24, S24, W25, S25 and W26, and 1 from F24, X25, F25, X26 and S26. — [yc-oss meta](https://yc-oss.github.io/api/meta.json); [batch files, e.g. W24](https://yc-oss.github.io/api/batches/winter-2024.json)
- Each company's details come from its YC page (founder bios and Launch YC posts), plus one search for funding where noted.

#### xPay (YC W24, Bengaluru): international billing ops, sales tax and payments for SaaS
- Founders: Aniket Gupta (previously DisruptX Labs dev studio and ingig, a live-streaming platform for musicians) and Rakshit Bansal (tech lead at Observe.AI and Flipkart). Origin not public. Status: active, team of 3. — [YC page](https://www.ycombinator.com/companies/xpay)

#### Bilanc (YC W24): AI engineering-management and productivity analytics
- Solo founder Samuel Akinwunmi. The Jan 2025 Launch describes summarizing PRs, ticket refinement and AI-drafted performance reviews. Status: active, team of 3. No funding found. — [YC page](https://www.ycombinator.com/companies/bilanc)

#### Central (YC S24): payroll, benefits and compliance done by AI and humans for startups
- Founders: Josh Wymer (12th employee at Mixpanel; Meta), Pranav Kashyap (payments/tax products at Stripe; Mixpanel; McKinsey; Sequoia; IIT Bombay; Wharton MBA) and Nilay Modi. — [YC page](https://www.ycombinator.com/companies/central)
- Stage: Launched July 2024. By Sept 2025, "200+ YC companies have already made the switch." — [YC page](https://www.ycombinator.com/companies/central). $8.6M from First Round and YC. — [Central](https://centralhq.com/first)
- Outcome: YC lists it as Acquired. A competitor's blog says Mercury bought it, and an aggregator dates the deal 2 Apr 2026 (unverified). — [Warp](https://www.warp.co/payroll-provider-acquired); [AI Market Watch](https://www.ai-market-watch.com/company/central)
- **(Inference)** Selling to fellow YC companies, as Corgi also did, is a fast but capped distribution channel. It can end in an early sale.

#### Plume (YC S24, Paris): AI geospatial site selection for renewable-energy projects
- Founders: Marc W. (CEO) and Edouard Labarthe (COO). Bios are minimal. Profiled by pv magazine France (Aug 2025). Status: active, team of 9. — [YC page](https://www.ycombinator.com/companies/plume); [pv magazine](https://www.pv-magazine.fr/2025/08/25/lacteur-de-la-semaine-plume-facilite-lacces-des-developpeurs-au-foncier/)

#### Durate (YC F24; formerly Docflow): automated physician scheduling
- Founders: Michael Mounajjed and Benjamin Liu, both Rice CS. Origin: "We saw this first-hand with our parents and siblings who are doctors." It started at Harvard's psychiatry residency program. Status: active, team of 3. — [YC page](https://www.ycombinator.com/companies/durate)

#### Caseflood.ai (YC W25, Miami): AI intake and client-update staff for law firms
- Founders per the Launch: Ethan Hilton previously ran a legal-leads business at five-figure MRR and studied AI and business at CMU before leaving. Ayushman was Chief Data Scientist at a large Indian startup and holds a CMU MS in AI. Tolen worked on UX. The YC page now lists only Hilton. Status: active, team of 2. — [YC page](https://www.ycombinator.com/companies/caseflood-ai)

#### Toothy AI (YC W25): AI insurance verification and billing for dental clinics
- Founders: Johnny Chen (second-time founder; grew an AI cold-email product to $1M ARR; Ford R&D), Matt Kerrigan (co-founded Salezilla; ML at a startup acquired by Nordstrom) and Tejas Konduru. Launch claim: early customers cut back-office teams 50–75%. — [YC page](https://www.ycombinator.com/companies/toothy-ai)
- Funding: Seed in March 2025, with Pioneer Fund named. Amounts conflict ($130K–$500K). — [Preqin](https://www.preqin.com/data/profile/asset/toothy-ai/738773); [Caplight](https://www.caplight.com/company/toothy). Team of 15.

#### Synthio Labs (YC X25): voice/agentic AI for pharma go-to-market teams
- Founders: Supreet Deshpande (led GenAI for life sciences at McKinsey; ZS), Sahitya Sridhar (Audible AI) and Rajashekar Vasantha (AWS AI research; NYU CDS). — [YC page](https://www.ycombinator.com/companies/synthio-labs)
- Outcome: $5M (Nov 2025). — [Inc42](https://inc42.com/buzz/synthio-labs-bags-5-mn-to-provide-voice-ai-to-life-sciences-industry/). Team of 29.

#### Flywheel AI (YC S25, Singapore/SF): retrofit teleoperation for excavators, data for autonomy
- Founders: Jash Mota (CEO) and Mahimana Bhatt (ML pipelines at Motional, per the Launch post). — [YC page](https://www.ycombinator.com/companies/flywheel-ai). Launch HN (Sept 2025). — [Hacker News](https://news.ycombinator.com/item?id=45362914)
- Funding: ~$500K pre-seed per FundedIQ (unverified). — [FundedIQ](https://fundediq.co/flywheel-ai-useflywheel-ai-funding/). Team of 2.

#### TectoAI (YC S25): governance platform, an "HR system," for AI agents
- Founders: Niosha Afsharikia, PhD (10+ years of regulated AI deployments, including government products) and Roksana Baleshzar (6+ years building ML features in Gmail at Google). — [YC page](https://www.ycombinator.com/companies/tectoai)
- Outcome: YC status **Inactive** about 15 months after the batch. No public explanation found.

#### hillclimb (YC F25): RL environments and expert data for frontier labs
- Founders: Jun Park (previously DeepMind, professional Valorant player, Georgia Tech) and Ibrakhim Ustelbay. Pitch: "the world's densest cluster of IMO medalists" building math RL environments. Status: active, team of 4. — [YC page](https://www.ycombinator.com/companies/hillclimb)

#### Confluence Labs (YC W26): AI for data-sparse scientific domains
- Founders: Brent Burdick (self-taught engineer and researcher) and Niranjan Baskaran (ISEF math research awards). Launch claim: state of the art on ARC-AGI-2 (97.9% at ~$12/task, public eval), with an open-sourced solver. Status: active, team of 2. — [YC page](https://www.ycombinator.com/companies/confluence-labs)

#### shortkit (YC W26): SDK for TikTok-style short-video feeds in any app
- Founders: Neil Bhammar (employee #1 who scaled a SaaS/transportation-tech company to Series B) and Michael Seleman (6 years building YouTube Shorts infrastructure). Status: active, team of 3. — [YC page](https://www.ycombinator.com/companies/shortkit)

#### Aster (YC X26): autonomous "neolab" running thousands of research agents
- Founder: Emmett Bicker, a former RL researcher at Magic (frontier coding-model lab). He left in January 2026 to start it. Launch claim: a ProteinGym record in 30 minutes. Status: active, team of 2. — [YC page](https://www.ycombinator.com/companies/asterlab)

#### Inkbox (YC S26): email, phone, iMessage and WhatsApp identities for AI agents
- Founders: Ray Liao (MIT CS PhD; co-founder/CTO of Empallo, a virtual cardiology clinic), Dima Vremenko (ML research at Harvard Medical School) and Alex Wilcox (ML engineering; Northeastern MS CS). — [YC page](https://www.ycombinator.com/companies/inkbox)
- Origin (own words): "A few months ago we were building web-automation agents. Every time an agent needed to log into a portal, it had to receive a confirmation email or get a 2FA code." This was a pivot from their earlier product. — [YC page](https://www.ycombinator.com/companies/inkbox)

### Inferences
- Median founders are credentialed (MIT, CMU, Rice, Google, Stripe, McKinsey, DeepMind) but rarely have a prior exit or traction comparable to the breakouts. Pedigree plus a plausible AI wedge seems sufficient to get in. It does not predict a follow-on round.
- Public follow-on funding was found for only 4 of 15 (Central, Synthio, Toothy, Flywheel), and two of those figures are unverified. That is consistent with the low Series A conversion reported from Rebel Fund data (4.2% of young YC companies raised a Series A within one year of Demo Day in 2025). — [Venture Curator](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations) (cited via sibling notes; not re-read)
- Several median companies are themselves pivots (Durate from Docflow; Inkbox from web-automation agents). Pivoting is universal, not a breakout trait.

### Gaps
- Funding status for most median companies is unknown. Absence of press does not mean absence of funding.
- Batches from 2026 (W26–S26) are too young to judge outcomes.

---

## 5. Reading between the lines: cross-case patterns in who gets picked

### Takeaway
Across all 56 cases, the most reliable signals at acceptance were (1) earned insight from the industry or a previous job, (2) a repeat founder or exceptional technical match to the problem, and (3) any hard evidence of pull: revenue, LOIs, design partners or open-source adoption. Ideas changed constantly. The YC directory shows renames for well over half of companies in every batch since W24 (many are trivial variants), and many breakouts are second or third ideas. For a restaurant-app founder, the funded pattern is an operator-insider plus engineer team selling a narrow, measurable labor-saving workflow to multi-unit operators, with paying locations before Demo Day.

### Cited Findings
- YC directory status as of 2026-12-04: W24, 248 companies (202 active, 31 inactive, 15 acquired); S24, 248 (229/11/8); F24, 94 (86/4/4); W25, 164 (155/3/6); X25, 143 (134/3/6); S25, 167 (160/4/3); F25, 146 (141/4/1); W26, 197 (192/5/0); X26, 191 (187/2/2); S26, 226 (225/1/0); F26, 239 (all active). Companies with at least one listed former name: 164 of 248 in W24, and 75–103 per batch in 2025–26. Former names include trivial variants, so this overstates real pivots. — [yc-oss batch files](https://yc-oss.github.io/api/batches/winter-2024.json) (my count with a local script)
- **Evidence-at-acceptance examples:** Legora nearly reached $1M ARR by the end of its batch. — [PMF Show](https://www.buzzsprout.com/1889238/episodes/18374914-he-got-rejected-from-yc-then-grew-to-1-8b-in-under-2-years-max-junestrand-founder-of-legora). Harper wrote $6M in annualized premiums. — [YC page](https://www.ycombinator.com/companies/harper). Starcloud had booked launches plus LOIs. — [YC page](https://www.ycombinator.com/companies/starcloud). Browser Use had 25K stars in 3 months. — [YC page](https://www.ycombinator.com/companies/browser-use). Pingo had $200K MRR. — [YC page](https://www.ycombinator.com/companies/pingo). 9 Mothers had $1.6M in sales. — [YC page](https://www.ycombinator.com/companies/9-mothers-corporation). TrueMeter had 100 paying consumers. — [Pear VC](https://pear.vc/true-meter-seed-round/). Marble had multi-unit customers. — [YC page](https://www.ycombinator.com/companies/joinmarble)
- **Founder-only picks:** Ploy's directory entry began as "[Placeholder] Bryant Chou NewCo." — [yc-oss X26](https://yc-oss.github.io/api/batches/spring-2026.json). Model ML's founders are two prior YC exits. — [YC page](https://www.ycombinator.com/companies/model-ml)
- **Rejection then reapplication works:** Legora was rejected in May 2023 and accepted on the second try with a design partner and an outside term sheet. — [PMF Show](https://www.buzzsprout.com/1889238/episodes/18374914-he-got-rejected-from-yc-then-grew-to-1-8b-in-under-2-years-max-junestrand-founder-of-legora)
- **Stacking accelerators is common:** Harper went from Antler to YC. — [Antler](https://www.antler.co/portfolio/founder-stories/harper); [TechCrunch](https://techcrunch.com/2026/02/25/ai-insurance-brokerage-harper-raises-45m-series-a-and-seed/). Browser Use went from ETH Student Project House to YC. — [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m/). Hedra went from speedrun to an a16z Series A. — [TechCrunch](https://techcrunch.com/2025/05/15/hedra-the-app-used-to-make-talking-baby-podcasts-raises-32m-from-a16z)
- **Overlap inside batches is tolerated:** Melty, Void and PearAI were all AI code editors. — [TechCrunch](https://techcrunch.com/2024/09/30/y-combinator-is-being-criticized-after-it-backed-an-ai-startup-that-admits-it-basically-cloned-another-ai-startup). burnt and Stockline were both distributor order-entry companies in S25. — [YC: burnt](https://www.ycombinator.com/companies/burnt); [YC: Stockline](https://www.ycombinator.com/companies/stockline)

### Inferences
- **What "why accepted" usually means:** partners seem to be underwriting the founders' rate of learning and their unfair access (customers, data, distribution) more than the idea. The idea is expected to change, given how often names and products change.
- **For a restaurant app specifically:**
  - The funded profile is a team with (a) direct restaurant-operations exposure, (b) a strong engineer and (c) a workflow with an obvious dollar metric: missed calls, food waste, labor hours or order-entry headcount.
  - Paying multi-unit customers at application make the strongest case (Marble).
  - Consumer food discovery and delivery (BiteSight) got users but not a venture outcome.
  - Drive-thru voice for big QSR chains (Lilac Labs) was a hard enterprise sale for a small team.
- **Survivorship correction:** For every Legora there are median companies with 2–3 people, no public round and an uncertain future, and some go inactive within ~15 months (TectoAI). Breakout founder traits are necessary but nowhere near sufficient.

### Gaps
- No systematic data links the stage at acceptance to outcomes. The pattern above comes from 56 hand-picked and randomly sampled cases.
- Partner-side reasoning (interview notes, partner essays on specific companies) is largely absent from public sources.
- Coverage of non-YC accelerators is thin. I found few public founder stories for 2024–26 Techstars, EF and Antler companies, and Techstars cases were omitted for lack of sourced detail.
