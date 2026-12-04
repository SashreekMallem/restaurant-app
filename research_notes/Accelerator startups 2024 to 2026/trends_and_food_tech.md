# Accelerator startups, Dec 2023 – Dec 2026: big-picture trends + food, restaurant & hospitality deep-dive

Research date: 2026-12-04. Window: YC Winter 2024 (W24) through Fall 2026 (F26), plus the first Winter 2027 (W27) companies already listed, and other accelerators' 2024–2026 cohorts. Anything older is marked **[Background]**.

Companion file: `food_restaurant_hospitality.csv` in this folder (44 rows: 39 YC, 2 a16z speedrun, 2 Techstars, 1 Antler).

Note on a derived dataset used below: several counts come from my own tally of the community mirror of the YC directory, [yc-oss all.json](https://yc-oss.github.io/api/companies/all.json) (6,415 companies, downloaded 2026-12-04; 2,090 companies in W24–W27). It scrapes YC's public directory, so it uses each company's *current* description and tags (companies that pivoted or re-wrote copy in AI language are counted as they read today). Directory counts are lower than announced batch sizes because not every company is public. These tallies are labelled "[derived from YC directory mirror]".

---

## 1. How did YC change 2024–2026 (batches, sizes, deal, Demo Day, RFS, partner statements)?

### Takeaway
YC went from two batches to four a year (first Fall batch in late 2024, first Spring batch in April–June 2025), kept its $500K standard deal unchanged, brought Demo Day back in person (invite-only) from December 2024, and rewrote its Requests for Startups every season, swinging from "agents everywhere" (2025) toward hardware, defense, space and the physical AI buildout (2026). Batch sizes dipped to ~95–165 when the calendar split, then climbed back to ~190–235 in 2026.

### Cited Findings

**Four batches a year**
- Bloomberg reported in September 2024 that YC would go from two cohorts a year to four, adding Spring and Fall batches. — [Bloomberg, 2024-09-12](https://www.bloomberg.com/news/articles/2024-09-12/silicon-valley-s-y-combinator-to-double-number-of-cohorts-per-year)
- YC's Spring 2025 (X25) announcement (Dalton Caldwell, Jan 20, 2025) says YC completed its first-ever Fall batch the previous year. X25 ran April–June 2025, with applications due Feb 11, 2025, and an in-person Demo Day at the end. YC gave two reasons for more batches: timing is more likely to suit applicants, and AI-driven change is prompting more people to start companies, whom YC wants to fund quickly. — [YC blog](https://www.ycombinator.com/blog/announcing-yc-x25/)
- YC's site now says it "interviews and selects four batches of companies per year." — [Wikipedia: Y Combinator](https://en.wikipedia.org/wiki/Y_Combinator)
- Applications for W27 were open in late 2026 (YC's RFS page shows "applyBatchLong: Winter 2027", deadline "November 2"). — [ycombinator.com/rfs page data](https://www.ycombinator.com/rfs)
- TechCrunch warned in Sept 2024 that moving to four cohorts "isn't likely to ease" the perception risk created by the PearAI clone episode (see Q4). — [TechCrunch, 2024-09-30](https://techcrunch.com/2024/09/30/y-combinator-is-being-criticized-after-it-backed-an-ai-startup-that-admits-it-basically-cloned-another-ai-startup)

**Batch sizes (announced or press-reported, with directory counts for comparison)**

| Batch | Press / official size | Source | Directory count today [derived from YC directory mirror] |
|---|---|---|---|
| W24 | 260 companies from 27,000+ applications (<1% acceptance) | [YC blog, Garry Tan, 2024-04-03](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch) | 248 |
| S24 | n/a found | — | 248 |
| F24 (first Fall) | n/a found | — | 94 |
| W25 | 163 | [CO/AI](https://getcoai.com/news/nearly-50-of-y-combinators-spring-2025-batch-builds-ai-agents/) | 164 |
| X25 (first Spring) | 144 | [CO/AI](https://getcoai.com/news/nearly-50-of-y-combinators-spring-2025-batch-builds-ai-agents/) | 143 |
| S25 | "over 160" | [TechCrunch, 2025-09-15](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/) | 167 |
| F25 | "155+" (CB Insights, per search summary; page returned 403) | [CB Insights](https://cbinsights.com/research/y-combinator-fall2025/) | 146 |
| W26 | "nearly 190" | [TechCrunch, 2026-03-26](https://techcrunch.com/2026/03/26/16-of-the-most-interesting-startups-from-yc-w26-demo-day/) | 197 |
| X26 | n/a found | — | 191 |
| S26 | 235, "largest in its history", ~20% bigger than the prior batch | [Foundra](https://www.foundra.ai/key-reads/yc-s26-demo-day-agent-infrastructure-founder-strategy-2026) | 226 |
| F26 | 231 (directory tally, per search summary) | [agentjesse.ai](https://agentjesse.ai/lists/y-combinator-fall-2026-companies) | 239 |

- One secondary report said batch sizes were roughly halved, from about 256 to about 128 companies, when YC split the calendar. I found no YC statement confirming this. — [search summary of Founders Pack / AIM coverage](https://thefounderspack.beehiiv.com/p/y-combinator-s-new-era-four-batches-a-year-and-in-person-demo-days)
- [Background] In 2022 YC cut intake by 40%, from 414 to 250 companies. Geoff Ralston, looking back in 2026, said partners' concerns about giving each startup enough attention contributed to that cut. — [Wikipedia](https://en.wikipedia.org/wiki/Y_Combinator)

**Standard deal (no change found 2024–2026)**
- The standard deal is $500,000: $125,000 on a post-money SAFE for 7% plus $375,000 on an uncapped SAFE with an MFN clause. It was introduced in January 2022. — [Wikipedia](https://en.wikipedia.org/wiki/Y_Combinator); [YC deal page](https://ycombinator.com/deal); [YC blog](https://www.ycombinator.com/blog/ycs-500-000-standard-deal)
- A May 2026 TechCrunch piece still described the deal as 7% for $500,000. Separately, Sam Altman offered OpenAI API tokens to every startup in a YC batch, structured as an uncapped SAFE that converts at the next priced round. This was not a change to YC's deal. (Per search summary; article not fetched.) — [TechCrunch, 2026-05-20](https://techcrunch.com/2026/05/20/sam-altman-makes-mic-drop-offer-to-every-y-combinator-startup)
- Carta (Nov 2025) found the median equity sold for a $500K pre-seed is 7%, "in line" with YC. — [Carta](https://carta.com/data/linkedin-yc-deal-7-percent-500k-market-rate/)

**Demo Day changes**
- The W24 Demo Day was on Zoom, even though founders were in SF for the batch. — [search summary of Fast Company coverage](https://www.fastcompany.com/91088068/y-combinator-demo-day-winter-2024-batch)
- At the S24 Demo Day (Sept 2024), Garry Tan said it would be the last fully online one. The F24 Demo Day on Dec 4, 2024 would include an in-person element, with seats limited to decision-making investors who had put at least $50K into YC companies in the past two years. — [TechCrunch, 2024-09-25](https://techcrunch.com/2024/09/25/y-combinators-next-demo-day-will-include-in-person-seats-for-top-vcs-garry-tan-says/)
- YC called the Dec 2024 Demo Day "back to being in-person." It was invite-only with about 1,500 attendees, and an Alumni Demo Day served as a dress rehearsal. — [TechCrunch, 2024-12-01](https://techcrunch.com/2024/12/01/y-combinators-demo-day-is-back-in-person)
- For W26 (March 2026), YC posted each pitch video about 20 minutes after it was presented, with no livestream or in-person session for media. — [TechCrunch, 2026-03-26](https://techcrunch.com/2026/03/26/16-of-the-most-interesting-startups-from-yc-w26-demo-day/)
- [Context] YC held its first AI Startup School in SF in June 2025, with about 2,500 attendees and speakers including Elon Musk, Sam Altman and Satya Nadella. — [Wikipedia](https://en.wikipedia.org/wiki/Y_Combinator)
- [Context] In March 2024 Michael Seibel stepped down as managing director and Jared Friedman succeeded him. Garry Tan remains president and CEO. — [Wikipedia](https://en.wikipedia.org/wiki/Y_Combinator)

**What partners said about batch composition**
- W24: "at least 50%" of companies were building around AI. The vertical split was B2B SaaS/enterprise 65%, consumer 11%, healthcare 10%, fintech 8%, industrials 4%, govtech 1%, edtech 1%. 21% of companies had a woman founder. — [YC blog, Garry Tan](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)
- W25: Tan said the batch grew 10% per week in aggregate: "It's not just the number one or two companies -- the whole batch is growing 10% week on week... That's never happened before in early-stage venture." He said about a quarter of current YC startups have 95% of their code written by AI, and some companies reach up to $10M revenue with fewer than 10 people. About 80% of companies presenting were AI-focused, with a handful of robotics and semiconductor startups. — [CNBC via NBC New York, 2025-03-15](https://www.nbcnewyork.com/news/business/money-report/y-combinator-startups-are-fastest-growing-most-profitable-in-fund-history-because-of-ai/6188199/)
- Lightcone podcast "Vertical AI Agents Could Be 10X Bigger Than SaaS" (Nov 22, 2024; Tan, Hu, Taggar, Friedman). The thesis is that vertical agents capture labor budgets, not software budgets. Friedman floated $300B+ outcomes, and the hosts argued no single company can win every vertical. This is the intellectual frame behind the "AI employee for vertical X" companies, including the hotel and restaurant agents in Q5. — [podcast listing](https://podcast.app/vertical-ai-agents-could-be-10x-bigger-than-saas-e365591200); [Virtualization Review summary](https://virtualizationreview.com/articles/2024/12/05/the-future-of-ai-follow-the-money.aspx)
- I found no official YC partner figure of the form "X% of the batch is building agents" for any 2025 or 2026 batch. The agent shares below come from third parties.

**Requests for Startups (RFS) by period**
- The RFS format changed in 2024. Instead of a static list of broad sectors (2014–2023), YC now publishes seasonal editions of roughly 6–20 specific bets, each signed by a named partner (attributed to Dalton Caldwell). The edition-by-edition timeline below comes from a community analysis that cites ycombinator.com/rfs. It is a secondary source and should be checked against archived YC pages. — [HF dataset "yc-rfs-analysis-2026" (CC-BY)](https://huggingface.co/datasets/rdjarbeng/yc-rfs-analysis-2026)
  - **S24:** 20 specific categories, e.g., ML for robotics, new defense tech, stablecoin finance, end cancer, small fine-tuned models.
  - **W25:** 9 categories, post-election: GovTech, public safety, manufacture in USA, stablecoins 2.0, LLMs for chip design, "One Million Jobs 2.0".
  - **X25 (Spring 2025):** 14 categories, an "agent tsunami": browser automation, devtools for agents, B2A (software for agent customers), AI coding agents, secure AI app store. Separately, Business Insider/AOL reported that a YC RFS in this period sought "DOGE-related" government-efficiency startups plus 5 other themes. — [AOL/BI](https://www.aol.com/y-combinator-looking-doge-related-064121929.html)
  - **S25:** 14 categories with a consumer-AI tilt: voice AI, AI personal assistant, AI tutor, more design founders, healthcare AI. Education returned.
  - **F25:** 6 categories: "the first 10-person $100B company," video generation, retraining workers for the AI economy, multi-agent infrastructure. Press also lists LLMs taking over consulting-type work for government and AI-native enterprise software ("Cursor for HR, accounting"). — [search summary of AIM / Product Hunt coverage](https://analyticsindiamag.com/ai-news-updates/y-combinator-wants-to-fund-the-first-10-person-100-billion-company); [Product Hunt F25 RFS thread](https://www.producthunt.com/p/general/yc-just-dropped-their-new-rfs-for-f25-anyone-building-in-these-spaces)
  - **X26 (Spring 2026):** 8 categories: AI for product management, government AI, metal mill modernization, AI-native hedge funds, AI-powered agencies, stablecoins, AI-guided physical work, AI dev tools. — [Superframeworks](https://superframeworks.com/articles/yc-rfs-startup-ideas-indie-hackers-2026); [Product Hunt](https://www.producthunt.com/p/yc/y-combinator-offers-7-startups-ideas-they-want-to-fund-spring-2026?page=3) (the Product Hunt title says 7 ideas, which conflicts with 8)
  - **S26:** 15 named categories plus an overarching thesis, 7 of them "atoms-heavy." Partners and topics: AI for low-pesticide agriculture (Garry Tan), AI-native service companies (Gustaf Alströmer), AI personalized medicine (Ankit Gupta), company brain (Tom Blomfield), counter-swarm defense (Tyler Bosmeny), dynamic software interfaces (Gupta), electronics in space (Philip Johnston), hardware supply chain (Nicolas Dessaigne), industrial capabilities in space (Adi Oltean), inference chips for agent workflows (Diana Hu), SaaS challengers (Jared Friedman), software for agents (Aaron Epstein), startups selling to huge companies (Harshita Arora & Brad Flora), semiconductor supply chain 2.0 and the AI OS for companies (Diana Hu). — [HF dataset](https://huggingface.co/datasets/rdjarbeng/yc-rfs-analysis-2026); [UrbanGeekz: "15 startup ideas... Summer 2026"](https://urbangeekz.com/2026/05/y-combinator-reveals-15-startup-ideas-it-wants-founders-to-build-in-summer-2026/)
  - **F26:** A BigIdeasDB analysis counts 13 requests framed around AI moving into the physical world, and names "the operating system for physical work" as the best-evidenced one (per search summary). The RFS intro for a recent edition says it includes, for the first time, a request from a sitting U.S. Secretary of the Army. Sources disagree on whether that was the F25 or F26 edition. — [BigIdeasDB](https://bigideasdb.com/yc-request-for-startups-2026)
  - **W27 (current page, fetched directly):** 11 ideas. Ankit Gupta: startups in a world of abundant space access. Brad Flora: the $15-an-hour expert, Wall Street for the physical buildout, AI for the air-gapped economy. Diana Hu: robots made in America, vertical foundation models. Jared Friedman: LLMs that write well, data center supply chain. Gustaf Alströmer: Plaid for government benefits, AI for City Hall. Jon Xu: own your intelligence. None mention restaurants, food or hospitality. — [ycombinator.com/rfs](https://www.ycombinator.com/rfs); [FourWeekMBA summary](https://fourweekmba.com/ai-yc-names-11-startup-ideas-as-ai-bottlenecks-move-past-models/)
- [Background] The 2014 RFS had a "Food & Water" category, and 2018 added "Clean Meat" and "Cellular Agriculture." No 2024–2026 edition I found has a restaurant- or hospitality-specific request. The closest food-adjacent request is S26's "AI for Low-Pesticide Agriculture." — [HF dataset](https://huggingface.co/datasets/rdjarbeng/yc-rfs-analysis-2026)

### Inferences
- The four-batch calendar mostly redistributed volume rather than shrinking it. Summed directory counts are about 590 companies in 2024 (W24+S24+F24), about 620 in 2025 (W25+X25+S25+F25) and about 853 in 2026 (W26+X26+S26+F26) [derived from YC directory mirror]. On this count, 2026 is YC's highest-volume year in the window, consistent with Foundra calling S26 the largest single batch.
- The RFS arc runs from vertical and agentic software (2024–25) to physical infrastructure, hardware and defense (2026). Restaurant and hospitality founders were therefore never an explicit YC "ask." They were admitted under the generic "vertical AI agent / AI employee" thesis.

### Gaps
- No primary YC statement of batch size found for S24, F24, X26, or (officially) S26/F26. Directory counts are a proxy.
- Official RFS archive pages per batch load client-side, so I could not fetch them directly. Per-edition lists before W27 rely on secondary summaries.
- No YC statement on Demo Day format for F25, X26, S26 or F26 beyond the W26 note.
- Garry Tan's "~80% AI" CNBC quote: one secondary summary called the batch label ambiguous, but the article's date (March 2025) places it at W25.

---

## 2. What do published analyses say about category mix (AI, agents, voice, dev tools, robotics, defense, healthcare, consumer) and how did it shift?

### Takeaway
"AI" saturated YC batches early: at least 50% in W24 by YC's count, ~80% at W25 Demo Day, and 60–92% in 2025–26 depending on definition. The share explicitly building agents rose from roughly a third (W25) to about half (X25/S25). By 2026 the growth area moved down the stack to agent infrastructure and dev tools, and sideways into robotics, physical AI, defense and space. Consumer and healthcare shrank as shares of the batch. Voice AI peaked as a theme around S25.

### Cited Findings

**Third-party batch analyses (definitions differ; numbers are not directly comparable)**
- W24 (official): ≥50% building around AI; B2B 65%, consumer 11%, healthcare 10%, fintech 8%, industrials 4%. — [YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)
- W25: ~80% of presenting companies AI-focused (Tan). — [CNBC/NBC NY](https://www.nbcnewyork.com/news/business/money-report/y-combinator-startups-are-fastest-growing-most-profitable-in-fund-history-because-of-ai/6188199/). 58 of 163 (~36%) were building AI agents or agent tools. — [CO/AI](https://getcoai.com/news/nearly-50-of-y-combinators-spring-2025-batch-builds-ai-agents/)
- X25: 67 of 144 (~47%, "nearly 50%") were building AI agents or tools to build them. — [CO/AI](https://getcoai.com/news/nearly-50-of-y-combinators-spring-2025-batch-builds-ai-agents/)
- S25: nearly 50% agents, with 14 companies on agent infrastructure (CB Insights, per search summary; page returned 403). — [CB Insights](https://www.cbinsights.com/research/y-combinator-summer2025). A Substack profile counted 127 AI/ML companies of 153, about 30 explicitly agents, and 38 dev tools/infra. — [Catalaize](https://catalaize.substack.com/p/y-combinator-s25-batch-profile-and). TechCrunch described most S25 products as AI-centric, shifting toward agents, their infrastructure, voice AI, and AI-economy monetization (ads/marketing). — [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/)
- F25: 92% of 155+ companies incorporate AI into their core offering (CB Insights, per search summary). — [CB Insights](https://cbinsights.com/research/y-combinator-fall2025/)
- W26: estimates range from ~60% AI to 78% "AI agent companies." One analysis puts 41.5% in agent infrastructure (auth, testing, monitoring), 64% B2B, and robotics/physical AI rising from 6.6% to 18.1% of the batch (per search summaries; low-authority blogs). — [BuildMVPFast](https://www.buildmvpfast.com/blog/yc-w26-batch-agent-infrastructure-boom); [AgentMarketCap](https://agentmarketcap.ai/blog/2026/04/08/yc-w26-batch-78-percent-ai-agent-companies-early-stage-funding)
- X26 (Spring 2026) Demo Day themes were defense tech, robotics, AI infrastructure, developer tools and AI agents. — [TechCrunch, 2026-06-18](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-YCs-demo-day-according-to-VCs/)
- S26 (235 companies): 52% B2B, 5.5% consumer, ~60% AI ("up from ~40% two years earlier"). Fintech was 6.8%, down from 10.2% in the prior batch. Industrials including robotics were 23%, up from 12.8%. Infrastructure and dev tools rose from ~25% to over 40% across the last seven batches. The shift is "from building agents to building agent infrastructure" (Inkbox, Archal, Glen, Egoist Machines, Agentcard, Understudy Labs). — [Foundra](https://www.foundra.ai/key-reads/yc-s26-demo-day-agent-infrastructure-founder-strategy-2026)
- S26-dominated sample (n=208, pulled 2026-08-11, one primary theme per company): vertical B2B/AI apps 15.9%, AI infra & data 15.4%, robotics & physical AI 15.4%, dev tools & agent tooling 11.5%, fintech 11.1%, healthcare & bio 9.1%, security & compliance 3.8%, consumer 2.4%. 69.7% AI-tagged, 71.2% SF-based, 70.2% teams of three or fewer (median team size 2). Restaurants and hotels appear only as example verticals inside "other vertical B2B." — [Pinggy](https://pinggy.io/blog/what_yc_is_funding_in_2026/)
- F26 (231 companies): 165 AI-tagged (71%), or 194 (84%) counting description mentions; Robotics tagged on 23 companies, Hardware on 26 (per search summary). — [agentjesse.ai](https://agentjesse.ai/lists/y-combinator-fall-2026-companies)

**My keyword tally across all batches** [derived from YC directory mirror](https://yc-oss.github.io/api/companies/all.json). Regex over one-liner, long description and tags, case-insensitive. "AI" = ai/llm/agent/gpt/machine learning/generative; "agent" = agent(s)/agentic/AI employee/teammate/worker/autonomous; "robotics" = robot/humanoid/physical AI/embodied; "defense" = defense/military/drone/missile/national security. Industry shares use YC's own industry field. Directional only.

| Batch | n | AI kw % | agent kw % | voice % | robotics % | defense % | Healthcare ind % | B2B ind % | Consumer ind % | Dev Tools tag % |
|---|---|---|---|---|---|---|---|---|---|---|
| W24 | 248 | 83.9 | 30.6 | 5.2 | 2.4 | 1.6 | 12.1 | 62.5 | 11.3 | 12.1 |
| S24 | 248 | 84.7 | 32.7 | 4.4 | 7.3 | 2.4 | 8.9 | 64.9 | 6.9 | 12.9 |
| F24 | 94 | 86.2 | 34.0 | 7.4 | 2.1 | 4.3 | 10.6 | 58.5 | 11.7 | 18.1 |
| W25 | 164 | 83.5 | 37.8 | 8.5 | 6.7 | 3.7 | 6.7 | 62.2 | 6.1 | 11.0 |
| X25 | 143 | 89.5 | 41.3 | 7.0 | 6.3 | 0.7 | 7.0 | 67.8 | 4.2 | 14.0 |
| S25 | 167 | 89.8 | 47.3 | 9.6 | 7.2 | 2.4 | 6.6 | 67.7 | 6.6 | 13.8 |
| F25 | 146 | 88.4 | 46.6 | 4.1 | 6.8 | 4.1 | 8.2 | 61.6 | 10.3 | 11.0 |
| W26 | 197 | 81.7 | 45.2 | 5.1 | 10.7 | 5.1 | 8.1 | 62.9 | 5.1 | 4.1 |
| X26 | 191 | 81.7 | 53.4 | 5.2 | 10.5 | 5.2 | 8.9 | 60.7 | 4.2 | 5.8 |
| S26 | 226 | 86.3 | 41.6 | 3.5 | 17.3 | 6.2 | 9.3 | 52.7 | 3.5 | 9.3 |
| F26 | 239 | 90.4 | 53.1 | 4.2 | 12.6 | 8.4 | 6.7 | 51.5 | 7.5 | 13.8 |

**Other accelerators: model and mix changes**
- **a16z speedrun:** up to $1M per company, $500K for 10% via SAFE with the rest tied to a later round, per third-party listings (an a16z Games page says $750K; a16z says terms can vary). SR005 ran Jul–Oct 2025 in LA with about 60 companies. SR006 started Jan 26, 2026 in SF, with 19,000+ applicants and a 0.4% acceptance rate per one listing. SR007 ran Jul 27 – Oct 11, 2026. Speedrun says it has deployed $180M+ into 150+ startups since 2023. — [search summary incl. a16z SR007 page](https://a16z.com/applications-for-a16z-speedrun-sr007-are-now-open/); [startupintros SR006](https://startupintros.com/news/2026-04-14-a16z-speedrun-sr006); [speedrun FAQ](https://speedrun.a16z.com/faq). The speedrun site lists 79 companies in Residency 007. — [speedrun.a16z.com/companies](https://speedrun.a16z.com/companies). A third-party scraped list of 240 companies across SR001–SR006 (SR001 25, SR002 25, SR003 31, SR004 41, SR005 58, SR006 60) puts 144 in "AI" and 38 in "games studio." This shows the program shifting from games and entertainment toward AI B2B. The list is unverified; I used only company-level facts from it and confirmed food companies on speedrun's own site. — [GitHub gist](https://gist.github.com/Humiris/8042d454fbff0e0fef0e02b1c9071ae1)
- **Techstars:** From the Fall 2025 cohort, Techstars invests $220K: $200K on an uncapped MFN SAFE plus $20K via a post-money CEA for 5% common, up from $120K and explicitly "closer to YC." Sources disagree on the total equity (5%, 6% or 7%). — [Techstars terms](https://www.techstars.com/investment-terms); [Innovation Village](https://innovation-village.com/techstars-now-offers-220k-to-startups-bringing-its-deal-closer-to-yc). CEO Maëlle Gavet stepped down in May 2024 and David Cohen returned. In Aug 2024 Techstars cut 17% of staff, ended its JPMorgan-backed programs, and Cohen said it had "overbuilt and over hired." Program closures included Lagos. — [TechCrunch 2024-08-07](https://techcrunch.com/2024/08/07/techstars-is-laying-off-17-percent-ending-jp-morgan-backed-programs); [Launchbase Africa](https://launchbaseafrica.com/?p=7281)
- **Antler:** Moved to larger, AI-skewed checks. The "Disrupt" AI residency offers $250K for 10% via SAFE, up to $400K total. Nordics (Jul 2025): €200K first ticket plus €300K pre-committed matching. UK: up to £500K in the first 9 months. Singapore (Jan 2026): up to $400K. Antler is onboarding fewer companies per cohort but running cohorts quarterly, and in one Jan 2026 India cohort about 7 of 11 companies were AI/deeptech. — [Antler Disrupt](https://www.antler.co/blog/the-antler-disrupt-deal); [Antler Nordics](https://www.antler.co/blog/antler-nordics-investment-terms); [Antler UK](https://www.antler.co/blog/uk-new-terms); [YourStory 2026-01](https://yourstory.com/2026/01/antler-doubling-checks-speed-amidst-flurry-ai-companies-india)
- **Entrepreneur First:** Runs cohorts in London, Bangalore and SF, focused on deep tech and AI (aggregator). No 2025–26 terms found. — [Foundra EF profile](https://www.foundra.ai/accelerators/entrepreneur-first)

### Inferences
- Third-party and keyword tallies agree on direction even though levels differ. The agent share roughly rose from ~30–36% (W24–W25) to ~45–53% (late 2025–2026). Robotics/physical AI grew 3–7x from W24 to S26. Defense went from ~2% to ~6–8%. YC's "consumer" industry share fell from ~11% (W24) to ~3.5–7.5%. Healthcare fell from 12% (W24) to about 7–9%. Voice AI was most prominent in W25–S25, matching S25's "Voice AI" RFS.
- Among YC companies, "dev tools" share in my tally dips in W26–X26 even as third parties report infra/dev tools above 40%. This is likely a tagging artifact (newer companies use "AI/Infrastructure" rather than the "Developer Tools" tag). Treat the dev-tools column with caution.
- Food, restaurant and hospitality is a thin slice: 39 of 2,090 YC directory companies in W24–W27 (~1.9%, see Q5). Restaurant-operator-facing companies are only 8 of those 39.

### Gaps
- CB Insights reports (S25, F25) returned 403, so their figures are from search summaries.
- No consistent, methodology-matched series across all 11 batches exists in published sources. My regex tally is the only same-method series, and it uses today's descriptions.
- No published category mix found for EF or Antler cohorts.

---

## 3. Which companies from these cohorts are the notable breakouts?

### Takeaway
The clearest breakouts came from the 2024 batches: Legora (W24, legal AI, ~$5.6B valuation), Starcloud (S24, orbital data centers, YC's fastest unicorn), Corgi (S24, AI-native insurance), Emergent (S24, AI app builder) and Blacksmith (W24, CI runners). From 2025 batches, the biggest rounds are mid-sized Series As: Wafer, AfterQuery, HarperFast, Mastra, Flai and Luminal. Base rates remain harsh: Series A conversion for young YC companies is about half the pre-2021 norm.

### Cited Findings

**Unicorns / largest rounds**
- **Starcloud (S24), data centers in space:** YC announced it as its fastest unicorn to date on Mar 30, 2026, after a $170M Series A at $1.1B led by Benchmark and EQT Ventures, 17 months after Demo Day. — [Wikipedia: YC](https://en.wikipedia.org/wiki/Y_Combinator); [HPCwire](https://www.hpcwire.com/off-the-wire/starcloud-raises-170m-series-a-at-1-1b-valuation-led-by-benchmark-and-eqt-ventures/). Later valuations conflict: $2.0B (May 2026 listing), $2.2B (Apr 2026, QuantLogix), and $250M at $2.3B (Aug 2026, Wikipedia). — [Wikipedia: Starcloud](https://en.wikipedia.org/wiki/Starcloud); [QuantLogix](https://quantlogix.ai/private-company/starcloud). Dealroom lists $444M total funding. — [Dealroom S24](https://dealroom.co/lists/y-combinator-s24-startups/)
- **Legora (W24, formerly Leya), agentic AI workspace for legal review and drafting:** Dealroom lists $1.4B total funding and a $5–10B valuation (Apr 2026). Tracxn reports a $550M Series D on Mar 9, 2026 and a $5.6B valuation. — [Dealroom W24](https://dealroom.co/lists/y-combinator-w24-startups/); [Dealroom Legora](https://dealroom.co/companies/legora-1/); [Tracxn](https://tracxn.com/d/companies/legora/__juHzepRwgdvzHYcHLPFyBBeftwIAYiCwhSQTy4a-BmY/funding-and-investors)
- **Corgi (S24), AI-built insurance for tech companies:** $374M total (Dealroom, unicorn flag). $160M Series B in May 2026, described as a unicorn. — [Dealroom S24](https://dealroom.co/lists/y-combinator-s24-startups/); [Wikipedia: Corgi](https://en.wikipedia.org/wiki/Corgi_(insurance_company))
- **Emergent (S24), agentic AI that builds production apps from prompts:** $230M total (Dealroom, unicorn flag). One headline reports $130M at a $1.5B valuation in Jul 2026 (single unconfirmed source). — [Dealroom S24](https://dealroom.co/lists/y-combinator-s24-startups/)
- **Blacksmith (W24), bare-metal GitHub Actions runners:** $125M total, flagged unicorn by Dealroom. — [Dealroom W24](https://dealroom.co/lists/y-combinator-w24-startups/)
- **Model ML (W24), AI for PE firms and investment banks:** $87M total (Dealroom). A less formal source reports a $250M Series B at $1.5B, which conflicts with Dealroom's total. — [Dealroom W24](https://dealroom.co/lists/y-combinator-w24-startups/); [AGI Hunt](https://agihunt.info/en/p/1a1ea66f9a1b5171dca5f6919e3)
- Other W24 leaders by funding: Reducto ($108M, document ingestion for LLMs), Greptile ($80M, AI code review), Gumloop ($71M, AI workflow automation), Artisan ($47M, AI "digital workers"), Delve ($35M, AI compliance). The top 50 W24 companies raised $2.4B combined. — [Dealroom W24](https://dealroom.co/lists/y-combinator-w24-startups/)
- Other S24 leaders: David AI ($75M, AI data marketplace), Conveo ($56M, AI qualitative research), Ultra ($50M, warehouse robots), Wordware ($32M), Coval ($31M, voice/chat agent evals), Mem0 ($24M, AI memory layer). The top 50 S24 companies raised $1.8B combined. — [Dealroom S24](https://dealroom.co/lists/y-combinator-s24-startups/)
- W25 leaders: HarperFast ($47M, AI-native commercial insurance brokerage), Mastra ($35M, TypeScript agent framework), Solidroad ($33M), AfterQuery ($30M, flagged unicorn by Dealroom), Spott ($24M), Browser Use ($17M, websites usable by AI agents). The top 50 raised $392M. — [Dealroom W25](https://dealroom.co/lists/y-combinator-w25-startups/). Conflict: another source says AfterQuery's $30M Series A (Apr 2026, Altos) valued it at $300M, not ≥$1B. — [Botmemo](https://botmemo.com/yc-ai-startups-w25-s25-batch-analysis)
- S25 leaders: Wafer ($44M; $40M Series A co-led by Marathon and Chemistry, AI inference optimization), Flai ($38M, AI voice recruiting screener), Luminal ($35M), Halluminate ($30M, RL environments), F2 AI ($24M), Kernel ($22M, browser infra for agents). The top 50 raised $374M. — [Dealroom S25](https://dealroom.co/lists/y-combinator-s25-startups/)
- One aggregator says 58 AI startups from W25 and S25 raised $586.8M in outside rounds through Oct 2026, and that 7 W25 and 3 S25 AI startups reached Series A. — [Botmemo](https://botmemo.com/yc-ai-startups-w25-s25-batch-analysis)

**Demo Day standouts with traction (founder-reported)**
- S25: RealRoots (AI matchmaker for female friendship), $782K in the prior month from 9,000 paying clients. Pingo AI (AI language tutor), $250K monthly revenue and 70% monthly growth. Solva (insurance claims AI), $245K ARR 10 weeks after launch. Autumn ("Stripe for AI" billing), used by 40 YC startups. Keystone's 20-year-old founder reportedly turned down a seven-figure acquisition. GetASAP raised from General Catalyst at one of the batch's highest valuations. Perseus Defense (counter-drone mini-missiles) was invited to demo for multiple US military branches. — [TechCrunch 2025-09-15](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/)
- X26: 9 Mothers (AI counter-drone), $1.6M in sales, a contract expected to grow to $35M, valuation "upward of $200M" per a VC. Ploy (website/marketing automation, from Webflow's ex-CTO) raised a $27M seed led by First Round and YC. At least two X26 startups were valued at $175M+. — [TechCrunch 2026-06-18](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-YCs-demo-day-according-to-VCs/)
- W26 picks (no traction given) include Asimov (humanoid training data), Button Computer (wearable AI), Milliray (drone radar), Terranox AI (uranium exploration). — [TechCrunch 2026-03-26](https://techcrunch.com/2026/03/26/16-of-the-most-interesting-startups-from-yc-w26-demo-day/)

**Base rates and outcomes**
- Rebel Fund data: in 2025, 4.2% of young YC companies raised a first Series A within a year of Demo Day and 7.3% within two years. That is up from lows of 1.5% and 3.0% but about half the pre-2021 norm, which the author attributes to the market rather than founder quality. — [Venture Curator, 2026-11-20](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations)
- Directory status today [derived from YC directory mirror]: W24 has 31 inactive and 15 acquired of 248 listed. S24 has 11 inactive and 8 acquired of 248. W25 has 3 inactive and 6 acquired of 164.
- [Background] One 2024 analysis estimates ~4–5.5% of YC startups become unicorns, versus ~2.5% for seed-stage startups generally (search summary; secondary). — [Failory](https://www.failory.com/startups/y-combinator-unicorns)

### Inferences
- The breakouts cluster in horizontal B2B (legal, insurance, dev infrastructure, data for AI labs) and frontier hardware (space compute). None of the breakouts is in food, restaurant or hospitality. The largest food-adjacent round found is Marble's $5.5M seed (Q5).
- 2024 cohorts had 18–24 months to compound, which explains why unicorns come from W24/S24. 2025–26 cohorts should be judged on seed and Series A velocity, not valuations.

### Gaps
- No verified ARR figures for most breakouts. Dealroom totals lag recent rounds and the unicorn flags conflict (AfterQuery).
- Outside YC, I did not find a reliable list of speedrun, Techstars, EF or Antler 2024–26 breakouts within the tool budget.
- I could not confirm whether Corgi, Emergent and Legora became unicorns before or after specific dates. Sources conflict on several valuation figures.

---

## 4. Which failures, pivots or criticisms were prominent?

### Takeaway
The prominent criticisms were thin "AI wrapper" and copycat startups (PearAI's fork of Continue, with YC already funding two other AI code editors), an ethics backlash (Optifye's factory-worker surveillance demo, which YC quietly deleted), sameness across batches (dozens of agents and agent-infrastructure plays), and the worry that more, faster batches dilute partner attention and quality. A Series A drought for YC graduates is the quieter structural problem.

### Cited Findings
- **PearAI (F24) copycat controversy (Sept 2024):** Critics said PearAI was a near-copy of the open-source AI editor Continue. The founder initially applied a closed license and reportedly said ChatGPT wrote it. Critics noted YC had already funded two other AI code editors, Void and Melty. TechCrunch said moving to four cohorts "isn't likely to ease this perception, or this risk." — [TechCrunch, 2024-09-30](https://techcrunch.com/2024/09/30/y-combinator-is-being-criticized-after-it-backed-an-ai-startup-that-admits-it-basically-cloned-another-ai-startup); [HN thread](https://news.ycombinator.com/item?id=41707495)
- **Optifye.ai (W25) surveillance backlash (Feb 2025):** A demo of AI monitoring garment-factory workers was called "dystopian," and YC deleted its congratulatory post on X and LinkedIn. — [SF Standard, 2025-02-25](https://sfstandard.com/2025/02/25/ycombinator-startups-surveillance-backlash-garrytan/)
- **"AI wrappers" and duplicate funding (opinion):** One blog claims a 140-company batch with 54% "AI wrappers" makes duplicate funding inevitable. This is an unverified opinion piece. — [thereallo.dev "Y Combinator Is Dead"](https://thereallo.dev/blog/y-combinator-is-dead)
- **"Identity crisis" coverage:** Fast Company ran a Feb 2025 piece on YC's identity crisis, but the article returned 403 and I could not read it. — [Fast Company](https://www.fastcompany.com/91279425/y-combinator-startup-accelerator-identity-crisis)
- **Crowding and sameness:** Analysts describe 2026 batches as shifting en masse from building agents to building agent infrastructure (identity, memory, payments, verification). They say agent infrastructure "barely existed as a category two batches ago." — [Foundra](https://www.foundra.ai/key-reads/yc-s26-demo-day-agent-infrastructure-founder-strategy-2026); [Pinggy](https://pinggy.io/blog/what_yc_is_funding_in_2026/)
- **Valuation inflation at Demo Day:** X26 had at least two startups valued at $175M+ and premiums for repeat founders. — [TechCrunch 2026-06-18](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-YCs-demo-day-according-to-VCs/). A headline claims "$40M seed valuations" for W26 (low-authority blog). — [AgentMarketCap](https://agentmarketcap.ai/blog/2026/04/08/yc-w26-batch-78-percent-ai-agent-companies-early-stage-funding)
- **Series A drought:** YC Series A rates "fell off a cliff" starting about five years ago and remain about half the pre-2021 norm. — [Venture Curator / Rebel Fund](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations)
- **Batch size and attention:** [Background] Ralston said partner-attention concerns drove the 2022 intake cut. — [Wikipedia](https://en.wikipedia.org/wiki/Y_Combinator). S26 at 235 companies was the largest batch ever. — [Foundra](https://www.foundra.ai/key-reads/yc-s26-demo-day-agent-infrastructure-founder-strategy-2026)
- **Techstars retrenchment:** 17% layoffs, ended JPMorgan-backed programs, and the "overbuilt and over hired" admission (Aug 2024). — [TechCrunch](https://techcrunch.com/2024/08/07/techstars-is-laying-off-17-percent-ending-jp-morgan-backed-programs)
- **Food and hospitality failures in the window:** BiteSight (W24, video-first food delivery) and Lilac Labs (S24, drive-thru voice AI) are listed as Inactive. Kirana AI (X25, grocery-store AI manager) is listed as Acquired. — [YC: BiteSight](https://www.ycombinator.com/companies/bitesight); [YC: Lilac Labs](https://www.ycombinator.com/companies/lilac-labs); [YC: Kirana AI](https://www.ycombinator.com/companies/kirana-ai)

### Inferences
- The copycat problem is structural. YC's thesis ("vertical AI agents for every industry") plus four batches a year all but guarantees several near-identical companies per vertical. Restaurant/hotel voice agents and food-distributor order-entry agents (Q5) are concrete examples.
- Consumer food-delivery and drive-thru plays from 2024 died quickly, while B2B back-office and voice plays kept raising. This suggests investors rewarded labor-replacement B2B over consumer marketplaces in this vertical.

### Gaps
- Fast Company "identity crisis" article inaccessible (403).
- No source directly ties PearAI or Optifye to a YC decision to change batch size or vetting.
- No published list of YC 2024–26 shutdowns or pivots. Directory "Inactive" status is the only systematic proxy.

---

## 5. Food, restaurant & hospitality deep-dive

### Takeaway
I found 44 food/restaurant/hospitality startups in 2024–2026 accelerator cohorts: 39 YC, 2 a16z speedrun, 2 Techstars and 1 Antler (full list in the CSV). About half the YC ones (19 of 39) come from 2026 batches, so the vertical is accelerating. Activity concentrates in three crowded wedges: AI voice/phone and guest-messaging agents for restaurants and hotels; "autonomous hotel/restaurant OS" plays; and order-entry agents for food distributors. Kitchen automation, food safety compliance, restaurant hiring and finance, catering and franchise ops remain thinly covered.

### Cited Findings

**How I built the list.** I filtered the YC directory mirror for W24–W27 companies with Food/Restaurant/Hospitality/Grocery tags, the "Food and Beverage" industry, or food/restaurant/hotel/grocery/CPG/short-term-rental keywords in descriptions, then reviewed each by hand. [derived from YC directory mirror](https://yc-oss.github.io/api/companies/all.json). I cross-checked against YC's own industry pages. YC's "Restaurant Tech" page lists only 4 in-window companies (TryNearby S26, Marble S26, Certus AI S25, Forge Rewards W24). Its "Food Tech" page lists 3 (Shire Intelligence F26, burnt S25, Forge Rewards W24). — [YC Restaurant Tech](https://www.ycombinator.com/companies/industry/Restaurant%20Tech); [YC Food Tech](https://www.ycombinator.com/companies/industry/food-tech). For other accelerators I searched speedrun's site, press, and Techstars/Antler news.

**YC companies by segment** (all sourced to YC company pages in the CSV unless noted)

*Restaurant operators (8 YC + 1 speedrun):*
- **Forge Rewards (W24):** "Starbucks app for restaurants" (branded loyalty/ordering app). No other public detail. — [YC](https://www.ycombinator.com/companies/forge-rewards)
- **BiteSight (W24):** Consumer video-first food delivery ("TikTok meets DoorDash"). Now Inactive. — [YC](https://www.ycombinator.com/companies/bitesight)
- **Lilac Labs (S24):** Drive-thru voice ordering for QSRs. It pitched ~$100K value per location and noted 200,000 US drive-thrus handling 6B visits a year. Now Inactive. — [YC](https://www.ycombinator.com/companies/lilac-labs)
- **Certus AI (S25):** Voice AI that replaces the restaurant phone line: orders, deliveries, reservations, upsells, complaints, in English, Spanish, French and more. Integrates with Toast, Square, Clover, Uber Eats and DoorDash. It claims restaurants lose up to $100K a year per location to missed calls. — [YC](https://www.ycombinator.com/companies/certus-ai). It serves independents through multi-location franchises; no funding or metrics disclosed. — [Digital Journal, 2025-11-12](https://www.digitaljournal.com/article/y-combinator-backed-voice-ai-startup-certus-ai-aims-to-replace-restaurant-phone-lines/)
- **Elyra (X26, Stockholm):** AI reservation system. Agents answer every call and email, and a table-placement optimizer fills seats. It claims restaurants miss 40% of calls and lose $100K+ a year. — [YC](https://www.ycombinator.com/companies/elyra). ~$500K seed from YC per Tracxn. — [Tracxn](https://tracxn.com/d/companies/elyra/__4dv7ChHqE1VFU4d4MhL0mNTmQCr7joJpjNfFl7wR6t8/funding-and-investors)
- **Marble (S26, NYC):** AI back-of-house OS for restaurants, cafes and bars. Voice and computer-vision inventory counts, item-level demand forecasts (it claims 97% accuracy), and an agent called "Remy" that drafts orders and schedules using sales, reservations, events and weather. It also handles invoice reconciliation and menu engineering. — [YC](https://www.ycombinator.com/companies/joinmarble). It raised a $5.5M seed led by Contrary (Nov 17, 2026) with YC, Sweetgreen co-founder Jonathan Neman, and angels tied to OpenAI, DoorDash and Momofuku. It is "on track to cross $1M ARR" and says counts are 70–80% faster (self-reported). — [Dealroom news](https://dealroom.co/news/173475-restaurant-ai-startup-marble-raises-5-5m-seed-round/)
- **TryNearby (S26, LA):** Restaurants pay a monthly subscription for booked visits from local creators who film and post reviews. 100+ restaurants and thousands of creators in Southern California. — [YC](https://www.ycombinator.com/companies/trynearby)
- **Shire Intelligence (F26, Myrtle Beach SC):** "Self-driving restaurant" OS. Uses existing cameras to spot guests ready to order and tables to clear and to direct staff. Also a POS with payments and agents for scheduling, inventory and ordering. Tagline: "automate everything in restaurants except hospitality." — [YC](https://www.ycombinator.com/companies/shire-intelligence)
- **Kintow (a16z speedrun SR005, NYC):** "AI accounting firm for restaurants." AI-assisted bookkeepers pull data from point solutions into the GL. Founded 2024, 4 employees. — [speedrun](https://speedrun.a16z.com/companies/kintow). It is also described as a GM copilot with voice inventory counting, and about $225K raised per a third-party database. — [HNGRY](https://www.hngry.tv/articles/kintow-empowers-gms-with-intelligent-copilots-bucking-ai-agent-hype/); [StartupHub](https://www.startuphub.ai/startups/kintow)

*Hotels & hospitality (10 YC + Antler + Techstars):*
- **Conduit (W24):** AI agent platform for hospitality operations covering guest inquiries, bookings, upsells and internal ops. YC page: 1000+ brands in 120+ countries. Company site: 300+ brands (Marriott, Hilton, Nobu, Fairmont), 50M+ conversations, $3B+ reservation value. The figures conflict and are company claims. — [YC](https://www.ycombinator.com/companies/conduit-ai); [Conduit](https://conduit.ai/company)
- **Flowtel (W25):** AI voice agents for hotels, from booking to room service. — [YC](https://www.ycombinator.com/companies/flowtel)
- **Riviera (W25):** AI phone receptionist for hotels covering front desk, in-room dining orders and reservations, 24/7 in any language. — [YC](https://www.ycombinator.com/companies/riviera)
- **Bystreet (W25):** Global hotel ownership and contact data. Users named include Marriott, Choice, Wyndham and Hotel Equities. — [YC](https://www.ycombinator.com/companies/bystreet)
- **Anana (X25):** AI workspace for hotel commercial (revenue, sales, marketing) teams. — [YC](https://www.ycombinator.com/companies/anana)
- **Codyco (F25, Germany):** AI answers hotel groups' missed calls and writes bookings into the PMS. Claims €5,000 in extra bookings in 4 weeks for a 53-room hotel, and says hotels lose 5% of calls even with call centers. — [YC](https://www.ycombinator.com/companies/codyco)
- **Lance (W26):** Hotel AI workforce: voice agent, group-sales email agent, labor scheduling, work orders, daily briefings. Built on computer-use agents. $5M seed (Apr 28, 2026) with YC and SV Angel. 50+ hotels across Marriott/Hilton/Hyatt brands and "hundreds of thousands of calls." — [YC](https://www.ycombinator.com/companies/lance); [Lance blog](https://lance.live/blogs/announcing-our-seed-round). Another report says $3.7M. — [TechFront360](https://techfront360.com/yc-backed-lance-raises-3-7m-as-ai-agents-move-into-hospitality-infrastructure/)
- **Axelrod (S26):** "Hotels that run themselves." Autonomous front- and back-of-house software with zero integrations, used by Michelin Key and Marriott hotels on 3 continents. — [YC](https://www.ycombinator.com/companies/axelrod)
- **Zaplar (S26, Stockholm):** Agentic hotel OS replacing PMS, POS and booking engine. — [YC](https://www.ycombinator.com/companies/zaplar). SEK 3M angel funding (low-authority blog). — [Yespress](https://yespress.io/zaplar-yc-s26)
- **Vibe Robotics (W27, already listed):** Hotel housekeeping robots. Vibe 01 folds a hand towel autonomously in 23.8s after a few hundred demonstrations; piloting at a Hilton and working with Marriott, Hilton and IHG brands. — [YC](https://www.ycombinator.com/companies/vibe-robotics)
- **Inntelo AI (Antler UK):** AI hotel concierge over WhatsApp and phone that turns messages into tasks. ~£506K pre-seed (Jul 2025) led by Haatch and British Business Investments; Antler wrote £120K at inception. — [UKTN](https://www.uktechnews.info/2025/07/14/inntelo-ai-secures-506k-preseed-investment-led-by-haatch-and-british-business-investments/); [BeBeez](https://bebeez.eu/2025/07/14/hospitality-tech-startup-inntelo-ai-raises-over-500000-in-pre-seed-round/)
- **Cantaloupe AI (Techstars Workforce Development Accelerator 2025, New Orleans):** AI voice-interview pre-screening of hospitality job applicants. — [Biz New Orleans](https://bizneworleans.com/new-orleans-ai-company-revolutionizes-hospitality-hiring/); [Techstars](https://www.techstars.com/newsroom/transforming-the-future-of-work-techstars-announces-2025-workforce)

*Short-term rentals (3 YC):*
- **ProhostAI (S24):** AI property manager for Airbnb hosts. — [YC](https://www.ycombinator.com/companies/prohostai)
- **Trellis (X26):** Agents run vacation-rental ops end-to-end. 100+ property managers and 20,000+ listings; one customer runs day-to-day ops with no human. — [YC](https://www.ycombinator.com/companies/trellistech)
- **Atlia (S26):** AI-native STR property manager charging about half traditional fees. — [YC](https://www.ycombinator.com/companies/atlia)

*Food distribution & supply chain (4 YC + 1 speedrun + 1 Techstars):*
- **burnt (S25):** Agentic OS for food distributors. Agent "Ozai" turns emails, calls, WhatsApp and faxes into ERP orders. $3.8M seed led by Steph Curry's PennyJar Capital (Sept 2025). Company says 97% of orders run end-to-end without people and 90% of order-entry staff moved into sales. — [TechCrunch 2025-09-25](https://techcrunch.com/2025/09/25/steph-currys-vc-firm-just-backed-an-ai-startup-that-wants-to-fix-food-supply-chains/); [FoodNavigator-USA](https://www.foodnavigator-usa.com/Article/2025/10/01/burnt-raises-38m-to-modernize-the-food-supply-chain-with-agentic-ai/)
- **Stockline (S25):** AI-native ERP for food wholesalers, starting with order entry. — [YC](https://www.ycombinator.com/companies/stockline)
- **GETASAP (S25):** Fast (8-hour/same-day) produce and wholesale distribution plus AI reefer freight brokerage. The YC page says customers are US restaurants and retailers; TechCrunch says Southeast Asian retailers. ~$3.45M pre-seed led by General Catalyst. — [YC](https://www.ycombinator.com/companies/getasap); [TechCrunch](https://techcrunch.com/2025/09/15/the-9-most-sought-after-startups-from-yc-demo-day/); [Seedtable](https://seedtable.com/companies/getasap/funding-rounds/pre-seed-2025-07)
- **Asakana (F26):** Enters restaurants' email, text and WeChat orders into food distributors' ERPs. Live at its first customer with 95% less entry time; its $4B parent group is rolling it out; claims cMRR growing 41% week over week. — [YC](https://www.ycombinator.com/companies/asakana)
- **Anchr (speedrun SR005, NYC):** "AI operating system for food distributors" covering order intake, procurement, inventory and support. Founded 2025. — [speedrun](https://speedrun.a16z.com/companies/anchr)
- **Backhouse (Techstars Fall 2025, specific program unconfirmed):** Foodservice equipment marketplace for hospitality operators. — [Backbone CV](https://backbonecv.com/meet-the-startups-joining-techstars-fall-2025-accelerator-programs/)

*Grocery & food retail (4 YC):* BetterBasket (W24, AI pricing/promotion agents for grocers; ~$500K pre-seed per aggregators). Kirana AI (X25, on-prem GPU "AI store manager" for grocery stores; Acquired). Theseus Robotics (F26, supermarket humanoids that pick e-grocery orders and restock overnight). Trepo (F26, consumer agentic grocery shopper with a kitchen device). — [YC BetterBasket](https://www.ycombinator.com/companies/betterbasket); [Extruct](https://www.extruct.ai/hub/betterbasket-ai-funding/); [YC Kirana AI](https://www.ycombinator.com/companies/kirana-ai); [YC Theseus](https://www.ycombinator.com/companies/theseus-robotics); [YC Trepo](https://www.ycombinator.com/companies/trepo)

*Food & beverage / CPG brand tools (7 YC):*
- Scout/cpgscout (W24): sales insights from retailer portals, SPINS and NielsenIQ.
- Spherecast (S24): AI supply-chain manager "Agnes" for consumer goods; ~$500K per Tracxn.
- MarkIt (F25): import compliance for food and cosmetics.
- Corvera (W26): AI sales agent for CPG brands. CLEAN Cause case study: a $20M yerba mate brand covering 21,000 stores via 46 distributors with 4 reps ran 5,000 queries in 40 days and surfaced $250K of opportunities.
- Menza (W26): AI analyst for consumer brands.
- Foresight (X26): consumer simulations for CPG research.
- Derya (S26): AI procurement and distribution brokers, including for F&B companies.
- Sources: [YC Scout](https://www.ycombinator.com/companies/cpgscout); [YC Spherecast](https://www.ycombinator.com/companies/spherecast); [Tracxn Spherecast](https://tracxn.com/d/companies/spherecast/__fVoGvIbnhu0pmX26wZgPiOzkiJh30lT6de1yeREHjFQ); [YC MarkIt](https://www.ycombinator.com/companies/markit); [YC Corvera](https://www.ycombinator.com/companies/corvera); [YC Menza](https://www.ycombinator.com/companies/menza); [YC Foresight](https://www.ycombinator.com/companies/foresight); [YC Derya](https://www.ycombinator.com/companies/derya)

*Consumer food & agri-food (3 YC):* Vaya (F24, rank/log/share places app tagged Food). Mirabelle (W26, Paris, personal home robot chef). Lux Foods (F26, engineered compact fruiting plants grown on sugar with 90% less light, starting with cherry tomatoes). — [YC Vaya](https://www.ycombinator.com/companies/vaya); [YC Mirabelle](https://www.ycombinator.com/companies/mirabelle); [YC Lux Foods](https://www.ycombinator.com/companies/lux-foods)

**Adjacent horizontals (not in CSV; they mention restaurants or hotels but are not built for them):**
- Sira (S25): scheduling, payroll and HR for hourly/deskless teams; AI calls workers to fill shifts. — [YC](https://www.ycombinator.com/companies/sira)
- Booko (W26): dynamic pricing for businesses selling bookable time slots; ~20% revenue uplift claimed. — [YC](https://www.ycombinator.com/companies/booko)
- Getcho (F24): same-day delivery orchestration for stores and brands via Uber Direct, DoorDash Drive and others; customers include 67 Wine. — [YC](https://www.ycombinator.com/companies/getcho)
- Handled (S24): finance/ops AI for consumer brands. — [YC](https://www.ycombinator.com/companies/handled)
- VOYGR (W26): place-intelligence API for agents ("the chef left, wait times doubled"). — [YC](https://www.ycombinator.com/companies/voygr)
- Allowance (X26): agent payment credentials for ordering food and booking reservations. — [YC](https://www.ycombinator.com/companies/allowance)
- Pickle (W25) and Text.ai/Alfi (X25): consumer agents that book restaurants. — [YC Pickle](https://www.ycombinator.com/companies/pickle-2); [YC Text.ai](https://www.ycombinator.com/companies/text-ai)
- OpenVector (S26): camera-vision workers that can update a POS. — [YC](https://www.ycombinator.com/companies/openvector)
- Travel (not hospitality operators): Rove (W24), Triply (W24), Stardrift (S24), Jinko (F26). — [YC Rove](https://www.ycombinator.com/companies/rove)
- On speedrun's SR007 page, travel/consumer-brand companies (Maestro, Mirai, Baro, Saru, Truli) exist but none is clearly food or hotel-operator focused. — [speedrun companies](https://speedrun.a16z.com/companies)

**Competitive context outside accelerators (for crowdedness):**
- Restaurant phone AI already has Slang AI (claims 2,000+ locations), Loman (founded 2024, pizza/QSR traction; seed reported as $3.5M, while a Restaurant Dive headline says $35M), Hostie, Kea, ConverseNow, Presto, Bookline, Maitre-D AI and RestoHost. Many of these claims come from vendors. — [search summary incl. Slang vs Hostie](https://www.slang.ai/slang-vs-hostie); [Restaurant Dive](https://www.restaurantdive.com/press-release/20250826-loman-ai-raises-35-million-to-transform-restaurant-operations-with-voice/); [CB Insights Loman competitors](https://www.cbinsights.com/company/lomanai/alternatives-competitors); [Futurism](https://futurism.com/the-byte/restaurants-hiring-ai-phone-calls)
- Non-accelerator hotel AI agents raised in 2026: Dextr AI ($6.7M seed led by Elevation Capital, Sept 2026) and Otel AI (€2.0M pre-seed led by Playfair, Apr 2026). — [Whalesbook](https://www.whalesbook.com/news/English/startupsvc/Dextr-AI-Raises-dollar67-Million-Seed-Round-to-Automate-Hotels/6ab654085aacb956d0806967); [Seedtable Otel AI](https://seedtable.com/companies/otel-ai/funding-rounds/pre-seed-2026-04)
- [Background] Older YC restaurant tech: Presto (S10, public), DoorDash (S13), Canary Technologies (S18, hotel tech), Superorder (S19), Cuboh (S19), Avocado (W21, AI POS), Atlas (S21), OfOne (W23, drive-thru AI, acquired), Chow Central/500chow (S23). [Background] Techstars × Ecolab Farm to Fork (2023) included Tavolo (restaurant analytics/marketing) and xBlock (restaurant AI assistant). — [YC Restaurant Tech](https://www.ycombinator.com/companies/industry/Restaurant%20Tech); [Food Industry Executive](https://foodindustryexecutive.com/2023/07/techstars-and-ecolab-unveil-startups-for-farm-to-fork-cohort-driving-innovation-in-the-food-technology-industry/)

**Counts** [derived from the CSV / YC directory mirror]:
- YC food/restaurant/hospitality companies by batch: W24 5, S24 3, F24 1, W25 3, X25 2, S25 4, F25 2, W26 4, X26 3, S26 6, F26 5, W27 1.
- By segment: restaurant operators 8, hotels 10, STR 3, food distribution 4, grocery 4, CPG/F&B brand tools 7, consumer/agri-food 3.

### Inferences
**Crowded:**
1. **Phone, voice and messaging agents for restaurants and hotels.** In accelerators: Certus, Elyra and Lilac Labs (dead) for restaurants; Conduit, Flowtel, Riviera, Codyco, Lance and Inntelo for hotels. Outside them, at least 9 restaurant voice vendors plus funded hotel agents like Dextr and Otel. Differentiation is shifting to POS/PMS integrations, multilingual support, and bundling with reservations (Elyra) or ops (Lance).
2. **"Autonomous OS" for hotels and restaurants.** Lance, Axelrod and Zaplar for hotels; Shire and Marble for restaurants. All arrived in 2026 batches, each pitching full-stack replacement of PMS/POS and point tools. This mirrors the S26 RFS "AI OS for companies."
3. **Food-distributor order entry.** burnt (S25), Stockline (S25), Asakana (F26) and Anchr (speedrun SR005) all attack the same job (unstructured orders into ERPs) within about 15 months.
4. **Short-term-rental operations agents.** ProhostAI, Trellis and Atlia in YC, plus an existing STR software ecosystem.

**Under-served (no or one accelerator company found in the window; absence in my sources, not proof of absence):**
- Food safety, HACCP, inspections and allergen compliance for operators. Only MarkIt, which covers import labeling for CPG.
- Commercial-kitchen automation and robotics for restaurants. None found; robotics went to the home (Mirabelle), supermarkets (Theseus) and hotel housekeeping (Vibe).
- Restaurant hiring and labor marketplaces. Only Cantaloupe AI (Techstars) and horizontal Sira.
- Restaurant accounting and finance. Only Kintow.
- Catering, private events and group dining. None, though Pavoot (X26) does corporate events generally.
- Multi-unit and franchise analytics. Partially Shire and Marble.
- Buy-side procurement and equipment for restaurants. Marble's ordering agent and Backhouse's equipment marketplace.
- Restaurant marketing and local discovery for AI search. TryNearby; horizontal tools like Theo (F26) and Cheers (S24) target SMBs but not restaurants specifically.
- Drive-thru and QSR voice ordering. Lilac Labs went inactive, likely because incumbents such as Presto, SoundHound and ConverseNow and long enterprise sales cycles dominate; the cause is unconfirmed.

**Other patterns:**
- Business models are almost all B2B SaaS or agent subscriptions with undisclosed pricing. Exceptions are tech-enabled services (Kintow accounting, Atlia property management), a marketplace/subscription (TryNearby), distribution margin (GETASAP), and hardware (Mirabelle, Theseus, Vibe, Kirana).
- Traction claims concentrate on missed-call revenue recovery (Certus, Elyra, Codyco), labor removal (burnt, Asakana, Trellis) and hotel-brand logos (Conduit, Lance, Axelrod, Vibe). Verified revenue is rare. The best-documented items are Marble's ~$1M ARR trajectory and $5.5M seed, burnt's $3.8M seed, and Lance's $5M seed.

### Gaps
- Pricing is not public for essentially every company in the list.
- Funding rounds not found for Conduit, Certus AI, Forge Rewards, Flowtel, Riviera, Codyco, Axelrod, Trellis, Atlia, Shire and Asakana.
- No public description for Forge Rewards beyond its one-liner.
- Kirana AI's acquirer is not disclosed in the directory.
- GETASAP's customer base is described inconsistently (US restaurants vs. SE Asian retailers).
- EF: no food or hospitality cohort companies found. Antler: only Inntelo found. Techstars: only Cantaloupe AI (confirmed) and Backhouse (program unconfirmed). No dedicated Techstars food program cohort for 2024–26 found.
- Speedrun's pre-SR007 company list came partly from a third-party gist. Kintow and Anchr were confirmed on speedrun's own site; other SR001–SR006 food companies could be missing.
- I did not search The Spoon, Nation's Restaurant News or Restaurant Business archives systematically, so press coverage of these startups may exist beyond what is cited.
- The YC directory mirror may lag YC's live directory, and companies not listed publicly are invisible to this method.
