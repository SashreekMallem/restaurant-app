# US venture-firm-run accelerators, Dec 2023 – Dec 2026: a16z speedrun, PearX, AI Grant, Alchemist, South Park Commons, Neo, HF0

Companion data file: `us_vc_accelerators.csv` in this folder. It has 568 rows, one per company per program: speedrun 296, Alchemist 122, South Park Commons 94, AI Grant 36, PearX 17, Neo 2 and HF0 1. Research date: 2026-12-04. Y Combinator and Techstars are excluded because other researchers cover them. I did not touch YC data or YC's Algolia index.

**How the data was collected.** I used public endpoints that the programs' own websites call, saved the raw JSON/HTML under the scratchpad, and processed it with scripts kept in a separate folder.
- **speedrun:** `speedrun.a16z.com/_site/api/companies?cohort=SR00x`, plus each `/companies/<slug>` page for the description, website and location.
- **Alchemist:** the Vault API (`vault.alchemistaccelerator.com/api/v1/alchemist_companies` and `/alchemist_classes/available/classes`), which alchemist.vc/portfolio uses.
- **South Park Commons:** the `company-data` JSON embedded in southparkcommons.com/companies, plus each company page.
- **AI Grant:** the aigrant.com batch lists.
- **PearX, Neo and HF0:** no public rosters exist, so these rows were assembled by hand from Pear's blog (WordPress REST API), TechCrunch and other press.

**How the CSV fields were filled.**
- **category and is_ai:** first assigned by rules (the program's own industry tags, then keywords), then checked by hand. 137 rows were corrected.
- **status = Active:** means the company website returned HTTP 200 and was not a parked page when checked on 2026-12-04.
- **status = Inactive:** used only where the domain showed an expired, unconnected or for-sale page.
- **status = Acquired:** comes from Alchemist's or SPC's own data.
- **Games:** every games-industry company goes in "Consumer & social", as the brief specifies. This includes studios, game platforms and B2B tools sold to game makers.

---

## Q1. Which cohorts ran in Dec 2023 – Dec 2026, when, how big, and on what terms? (program profiles)

### Takeaway
All seven programs ran cohorts in the window, though for HF0 only one company could be placed in an in-window batch. Their size and openness vary widely:
- **a16z speedrun** ran 6 residencies (SR002–SR007). Cohorts grew from about 25–35 companies to about 80, and the program moved from games to general AI.
- **PearX** ran 5 cohorts (S24, W25, S25, W26, S26) of 16–25 companies each.
- **AI Grant** ran batches 3 and 4 (36 companies) and has not opened a batch 5.
- **Alchemist** held Demo Days for Classes 35–42.
- **SPC** funds Founder Fellows continuously, on $1M terms.
- **Neo** ran Neo Accelerator in 2024 and 2025, then replaced it with Neo Residency in Feb 2026.
- **HF0** runs 12-week residencies of about 10 teams but publishes no rosters.

### Cited Findings

#### a16z speedrun

**Terms**

| Period | Terms | Source |
|---|---|---|
| Today | Up to $1M: "$500K for 10% upfront on a SAFE," plus up to $500K more in the next qualifying round ($2M+) within 18 months. Pro rata rights and an option pool are requested; no board seat. $10M+ in credits from 200+ partners. Twelve-week in-person residency in San Francisco. | [speedrun FAQ](https://speedrun.a16z.com/faq) |
| SR006 | The same $500K-for-10% + $500K structure, with "over $5M in credits". | [a16z SR006 application post, Sep 2 2025](https://a16z.com/a16z-speedrun-application-winter-spring-2026/) |
| SR005 | "up to $1M in pre-seed/seed startups in tech and AI". | [a16z SR005 post, Mar 31 2025](https://a16z.com/applications-for-sr005-are-officially-open/) |
| Earlier cohorts | SR002: $500K on a post-money SAFE. SR003: $750K. These come from an aggregator. | [startupintros SR002](https://startupintros.com/news/2024-03-20-a16z-speedrun-sr002); [startupintros SR003](https://startupintros.com/news/2024-10-08-a16z-speedrun-sr003) |
| Undated | a16z's games speedrun page cites $750K per company. | [a16z.com/games/speedrun](https://a16z.com/games/speedrun) (search snippet) |

**Focus**
- **SR005 (2025):** speedrun widened explicitly beyond games. The SR005 call listed AI-first creative tools, AI agents that augment human labour, AI consumer apps, AI marketing tools, real-time collaboration, games and virtual worlds, 3D/multiplayer engines and identity/avatar/streaming tools (paraphrased) ([a16z SR005 post](https://a16z.com/applications-for-sr005-are-officially-open/)).
- **Mar 2025:** the "Meet the new a16z speedrun" post rebranded it for "technology and entertainment startups alike" and gave it a new home at speedrun.a16z.com ([a16z, Mar 12 2025](https://a16z.com/meet-the-new-a16z-speedrun/)).
- **Today:** the FAQ says it invests "across almost every sector" and names AI, robotics, fintech, consumer, B2B and security ([speedrun FAQ](https://speedrun.a16z.com/faq)).

**Scale**
- "Six residencies…over 250 companies with more than $300M invested." Companies that started there include FLORA, Hedra and Runware ([a16z SR007 page](https://a16z.com/applications-for-a16z-speedrun-sr007-are-now-open/)).
- Recent residencies hold 70–80 companies, and fewer than 0.4% of applicants are accepted ([speedrun FAQ](https://speedrun.a16z.com/faq)).

**Cohorts in the window**

| Cohort | Dates / location | Announced size | In public directory (= rows in CSV) | Sources |
|---|---|---|---|---|
| SR001 (excluded) | 2023 | — | 25 (out of window; includes Runware) | [directory API](https://speedrun.a16z.com/_site/api/companies?cohort=SR001) |
| SR002 | Jan 8 – Mar 20 2024, San Francisco | "about 35" (aggregator) | 25 | [startupintros SR002](https://startupintros.com/news/2024-03-20-a16z-speedrun-sr002) |
| SR003 | 12 weeks from Jul 29 2024; LA program Jul 29 – Oct 20 2024; Demo Day during SF Tech Week | 37 (aggregator) | 32 | [startupintros SR003](https://startupintros.com/news/2024-10-08-a16z-speedrun-sr003) (search snippet) |
| SR004 | Jan 6 – Mar 23 2025, San Francisco; Demo Day in GDC week | "about 42" (aggregator) | 42 | [startupintros SR004](https://auth.startupintros.com/news/2025-03-18-a16z-speedrun-sr004) (search snippet) |
| SR005 | Jul 28 – Oct 10 2025, Los Angeles | "just over 60 startups" from "over 10,000" applicants | 59 | [a16z SR005 post](https://a16z.com/applications-for-sr005-are-officially-open/); [speedrun Substack, Aug 6 2025](https://speedrun.substack.com/p/scenes-from-sr-kickoff-week) |
| SR006 | "late January through April 2026", San Francisco (start Jan 26 2026 per CityBiz) | "just over 70 startups" from "over 19,000" applicants per a16z; 36Kr says 60 were selected (conflict) | 59 | [a16z SR006 post](https://a16z.com/a16z-speedrun-application-winter-spring-2026/); [Substack, Feb 5 2026](https://speedrun.substack.com/p/scenes-from-sr006-kickoff-week); [CityBiz](https://www.citybiz.co/?p=738335); [36Kr](https://36kr.com/p/3786499459685632) |
| SR007 | Jul 27 – Oct 11 2026; Demo Day Oct 6; kickoff in LA, residency in SF | "just over 80 startups" from "over 30,000 teams" | 79 | [a16z SR007 page](https://a16z.com/applications-for-a16z-speedrun-sr007-are-now-open/); [Substack, Aug 5 2026](https://speedrun.substack.com/p/scenes-from-sr007-kickoff-week) |
| SR008 (excluded) | Feb 1 – Apr 18 2027; office access from Nov 9 2026; applications closed Nov 1 2026 | — | not public | [speedrun FAQ](https://speedrun.a16z.com/faq) |

**Themes from the directory's industry tags**
- **Games disappeared:** "Gaming" was tagged on 76% of SR002 companies, then 59% (SR003), 31% (SR004), 7% (SR005), 3% (SR006) and 0% (SR007).
- **AI took over:** AI-prefixed tags covered 52%, 56% and 55% of SR002–SR004, then 95%, 88% and 89% of SR005–SR007. "AI Agents" is the most common tag overall (151 of 296).
- **Location:** 141 of 296 companies list San Francisco, 51 New York and 26 Los Angeles.
- **Sector mix:** SR007 is led by AI infrastructure/models, B2B agents and developer tools. It also includes a visible defense and space cluster: Galileo Space (AI satellites for defense intelligence), PhotonSpear ("Orbital Lasers for Missile Defense") and Coalition Systems from SR006.
- Source for all of the above: [speedrun directory API](https://speedrun.a16z.com/_site/api/companies?cohort=SR007).

**Notable companies (directory one-liners; traction figures are self-reported)**
- **FLORA** (SR004, New York): "Cursor for Creatives", an agentic creative-workflow tool. a16z cites it as a speedrun success ([directory](https://speedrun.a16z.com/companies/flora); [a16z](https://a16z.com/applications-for-a16z-speedrun-sr007-are-now-open/)).
- **Hedra** (SR002, San Francisco): describes itself as a "research and infrastructure company for multimodal and physical AI" that trains and serves customer-owned models ([directory](https://speedrun.a16z.com/companies/hedra)).
- **k-ID** (SR002, Singapore; team of 50): "compliance infrastructure for the age-adaptive internet". It provides age assurance and regulatory compliance for games, social media and consumer-AI platforms across 200+ jurisdictions ([directory](https://speedrun.a16z.com/companies/k-id)).
- **Smart Bricks** (SR006): "Applied AI Lab for Real Estate. $12M annualized revenue run-rate" ([directory](https://speedrun.a16z.com/companies/smart-bricks)).
- **Abliteration.ai** (SR007): "Unrestricted LLMs for cybersecurity, agent testing, and defense—$7M ARR" ([directory](https://speedrun.a16z.com/companies/abliteration)).
- **Zingroll** (SR005): AI-generated movie and series streaming platform claiming 150M+ organic views ([directory](https://speedrun.a16z.com/companies/zingroll)).
- **Shockwave** (SR005): AI game platform claiming $2.3M revenue and 180k DAU ([directory](https://speedrun.a16z.com/companies/shockwave)).
- **PicPet** (SR006): social messaging with virtual pets, claiming >240K DAU ([directory](https://speedrun.a16z.com/companies/picpet)).
- **Fictional** (SR007): AI-character consumer app claiming >1.3M users ([directory](https://speedrun.a16z.com/companies/fictional)).

#### PearX (Pear VC)

**Terms**
- **Current PearX page:** "$500K–$2M" per company, with a target of "7% ownership in most companies". Cohorts are "no more than ~25 companies", and programs run 12 weeks: winter from January to April, summer from July to October. Teams must relocate to the SF Bay Area. The page also lists $4.5M in credits and deals, a dedicated recruiter and up to 6 months in Pear Studio ([pear.vc/pearx](https://pear.vc/pearx/)).
- **Earlier posts:** application posts cited "$250k and $2M" per company ([W25 post](https://pear.vc/pearx-w25-applications-are-now-open/); [S26 post](https://pear.vc/pearx-s26-applications/)). PearX was a 14-week program in 2024 ([Camp Pear S24](https://pear.vc/camp-pear-pearx-s24/)) and 12 weeks from S25 on ([S25 post](https://pear.vc/pearx-s25-applications-are-now-open/)).
- **Outcomes Pear claims:** "80% of teams raise from institutional investors" and "16 companies valued at $100M+" ([pear.vc/pearx](https://pear.vc/pearx/)).
- **Pear Fund V:** $333M, announced Oct 14 2026 ([Pear](https://pear.vc/pear-fund-v/); [Business Wire via Morningstar](https://www.morningstar.com/news/business-wire/20261014575623/pear-vc-raises-333m-fund-v-to-double-down-on-finding-founders-before-the-market-does)).

**Cohorts in the window.** No PearX W24 Demo Day appears among Pear's event pages; Pear lists S23, then S24. I therefore treat S24 as the first in-window cohort ([Pear events API listing](https://pear.vc/events/pear-vc-pearx-s24-virtual-demo-day/)).

| Cohort | Dates | Size | Companies found (CSV rows) | Sources |
|---|---|---|---|---|
| S24 | Camp Pear kickoff ~Jul 2024; virtual Demo Day Oct 8 2024 | 22 at kickoff ("21 of the 22 being AI-first"); 21 Demo Day pitches; TechCrunch counted 20 presenters | 7 | [Camp Pear S24](https://pear.vc/camp-pear-pearx-s24/); [S24 Demo Day page](https://pear.vc/events/pear-vc-pearx-s24-virtual-demo-day/); [TechCrunch Oct 15 2024](https://techcrunch.com/2024/10/15/our-favorite-startups-from-pear-vcs-invitational-demo-day/) |
| W25 | Jan 2025; virtual Demo Day Apr 8 2025 | not published (cap ~25) | 2 | [W25 Demo Day page](https://pear.vc/events/pear-vc-pearx-w25-virtual-demo-day/) |
| S25 | Camp Pear Jul 9–11 2025; virtual Demo Day Oct 8 2025 | not published; Pear says cohorts are "typically 20-25 companies" | 2 | [S25 post](https://pear.vc/pearx-s25-applications-are-now-open/); [S25 Demo Day page](https://pear.vc/events/pear-vc-pearx-s25-virtual-demo-day/); [Inside PearX: Demo Day](https://pear.vc/inside-pearx-demo-day/) |
| W26 | Jan 2026 start | not published | 1 | [W26 post](https://pear.vc/pearx-w26-apps-now-open/) |
| S26 | July 2026 start; Demo Day in SF late Sep 2026 | 16 startups | 5 | [S26 post](https://pear.vc/pearx-s26-applications/); [TechCrunch Oct 5 2026](https://techcrunch.com/2026/10/05/5-startups-that-caught-vcs-attention-at-the-latest-pearx-demo-day/) |

The TechCrunch Oct 2026 article says only "latest PearX demo day"; the image filename reads "Pear-S26-Demo-Day". The S26 label is therefore inferred, though it is consistent with the July 2026 start.

**Themes.** S24 was "overwhelmingly comprised of AI companies, with 21 of the 22 being AI-first" ([Camp Pear S24](https://pear.vc/camp-pear-pearx-s24/)), and "over 95% of S24 companies focusing on AI" ([W25 post](https://pear.vc/pearx-w25-applications-are-now-open/)). Pear's S26 call emphasises AI embedded in the workflows of traditional industries ([S26 post](https://pear.vc/pearx-s26-applications/)).

**Notable companies**
- **Andera** (S24): AI-native GRC / SOX controls testing. Raised a $37M Series A led by Lightspeed ([Pear](https://pear.vc/andera-series-a/)).
- **DevAI** (S24): AI agents for enterprise IT network management. Raised $6M led by Emergence ([Pear](https://pear.vc/inside-pearx-how-we-help-with-fundraising/)).
- **ResiQuant** (S24): catastrophe-risk underwriting for property insurers ([Pear](https://pear.vc/inside-pearx-resiquants-s24-journey-from-dorm-room-to-pearx/)).
- **Piston** (W25): cardless fuel payments for fleets. Raised a $7.5M seed led by Spark Capital ([Pear](https://pear.vc/announcing-pistons-7-5m-seed-to-rebuild-the-fuel-payments-network-from-the-ground-up/)).
- **TrueMeter, formerly EcoTrove** (W25): AI utility-bill management. Raised a $4M seed led by Ulu Ventures ([Pear](https://pear.vc/true-meter-seed-round/)).
- **Phinity Labs** (S25): autonomous chip design. Raised a $5.2M seed led by Uncork ([pear.vc/pearx](https://pear.vc/pearx/)).
- **Known** (S25): voice-AI dating. Raised an $8M seed led by Forerunner ([pear.vc/pearx](https://pear.vc/pearx/)).

#### AI Grant (Nat Friedman & Daniel Gross)

**Run by:** Hersh Desai and Lenny Bogdonoff; Nat Friedman and Daniel Gross "have invested $10M in AI Grant" ([aigrant.com](https://aigrant.com/)).

**Terms:** "$250,000 on an uncapped SAFE" (a "no cap, no discount MFN SAFE"), "$350,000 in Azure credits + $250,000 in additional credits", a Summit in San Francisco and an invite-only Demo Day. The site currently reads "Applications for Batch 4 are closed" ([aigrant.com](https://aigrant.com/)).

**Batches in the window**
- **Batch 3 (est. early 2024):** 19 companies listed ([aigrant.com](https://aigrant.com/)).
- **Batch 4:** 17 companies listed ([aigrant.com](https://aigrant.com/)). Applications were "due on August 9th" 2024 ([Hersh Desai on X, Jul 2024](https://x.com/Hersh_Desai/status/1813344726482821280)), so the batch ran in roughly autumn 2024.
- **Batches 1–2:** about 2022–2023, out of window; batch 2 includes Pika, MatX, Lindy, Julius and Listen Labs.
- **No batch 5** had been announced as of 2026-12-04 ([aigrant.com](https://aigrant.com/)).

**Themes and notable companies (all from [aigrant.com](https://aigrant.com/); descriptions from company websites)**
- **Agent and dev infrastructure:** Browserbase (browser infrastructure for AI agents), Vapi (voice-agent API), Momentic (AI QA), Hamming (testing for voice agents), Reworkd (web extraction).
- **Models and research:** Goodfire (interpretability lab), Inception Labs (diffusion LLMs), Silurian (weather foundation models), Artificial Analysis (independent model benchmarks), Haize Labs (AI red-teaming).
- **Applied AI:** Granola (AI meeting notepad), Juicebox (AI recruiting), Didero (autonomous supply chains), Consensus (AI research search), Matic Robots (autonomous indoor robots), K-Scale Labs (consumer humanoids).
- **Overlap:** Goodfire also appears in SPC's portfolio ([SPC](https://www.southparkcommons.com/companies/goodfire)).

#### Alchemist Accelerator (alchemist.vc)

**Terms and focus.** Today Alchemist describes itself as "an early-stage venture firm…we invest at pre-seed and seed." Its "check size ranges from $60,000 to $1 million, depending on the company and the program". It offers a six-month program with a Demo Day and an equity-aligned operator Partner ([Alchemist FAQ](https://www.alchemist.vc/faq)). It is "sector agnostic, always building for the enterprise, with AI and deep tech leading the way" ([alchemist.vc/portfolio](https://www.alchemist.vc/portfolio)).

**Classes in the window.** Demo Day dates come from Alchemist's Vault API ([classes endpoint](https://vault.alchemistaccelerator.com/api/v1/alchemist_classes/available/classes)). Start months are my estimates (Demo Day minus about 6 months).

| Class | Demo Day | Est. start | Public companies with this as primary class (CSV rows) | Notes |
|---|---|---|---|---|
| 35 | 2024-01-30 | ~2023-08 | 13 | Started before Dec 2023 but was still running in the window, so I included it |
| 36 | 2024-05-21 | ~2023-12 | 17 | |
| 37 | 2024-10-01 | ~2024-04 | 19 | |
| 38 | 2025-01-28 | ~2024-08 | 10 | |
| 39 | 2025-05-27 | ~2024-12 | 20 | |
| 40 | 2025-09-30 | ~2025-04 | 12 | |
| 41 | 2026-05-26 | ~2025-12 | 29 | Class 41 lookbook API reports 44 companies, of which 35 are publicly visible ([lookbook API](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies_lookbook?page[size]=20&filter[aclass.class_type:eq]=alchemist&filter[aclass.number:eq]=41)) |
| 42 | 2026-10-28 | ~2026-05 | 2 | Only 2 primary-class companies are public so far |

How the class assignment works:
- The public API exposes 513 companies across all 42 classes ([portfolio API](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies?include=aclass&fields[alchemist_classes]=number&filter[aclass.class_type:eq]=alchemist&page[size]=112)).
- Its "Demo Day" filter (`aclass_tracks_rel`) also attaches 33 older alumni to in-window Demo Days. Examples: NachoNacho (Class 23) at Classes 35 and 40, and Frontier Bio (Class 24) at Classes 38, 39 and 42. I treated these as alumni re-presenting, not new cohort members, and left them out of the CSV.
- 28 of the 122 in-window companies are also tagged to another Demo Day (for example Glidely, Havilo.ai and PayCare AI: primary Class 40, also at Class 41). I kept their primary class.

**Themes.**
- **Enterprise AI:** 100 of 122 rows were classified as AI.
- **Deep tech and quantum:** Entropica Labs, Qoro Quantum, QodeX Quantum and SQK.
- **Semiconductors:** K1 Semiconductor, Yield Tools, Asterquanta and Divergent Physics ("Claude Code for Hardware design").
- **Energy-grid robotics:** Nomadic Drones, Lineer Robotics and Popper Power.
- **Healthcare AI:** Renna Health, PayCare AI, AISI X and Slideflow Labs.
- **Geography:** 104 of 122 are US-based, 38 of them in San Francisco.
- Source: [Vault API data](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies?include=aclass&fields[alchemist_classes]=number&filter[aclass.class_type:eq]=alchemist&page[size]=112).

**Notable companies (by total raise reported in the Vault API)**
- **Halluminate** (Class 37): web and computer-use data to train and evaluate AI agents; $34M total raise.
- **Scription** (Class 36): subscription maintenance plans for industrial equipment; $10.1M.
- **Entropica Labs** (Class 41, Singapore): quantum software infrastructure; $9.15M.
- **Nomadic Drones** (Class 38, Munich): self-recharging grid-inspection drones; $6M. Alchemist's own story page says 3 utilities in Germany and Norway are customers ([alchemist.vc/portfolio](https://www.alchemist.vc/portfolio)).
- **Acquisitions flagged in the data:** Besty AI (AI short-term-rental property manager, Class 37), Feenix.ai (Class 37) and Zignyl (Class 36).

#### South Park Commons (SPC) Founder Fellowship

**Terms.** Fellows get "$1M in funding. $400K for 7% upfront and $600K guaranteed in your next external round", with "Open timelines" (no fixed end date) and Demo Faire events. The Member Residency is the non-funded alternative: 6 months, "no cost, no equity rights". SPC "also invests beyond the Fellowship, including larger checks at seed" ([SPC Founder Fellowship Fall 2026 post, Jul 8 2026](https://www.southparkcommons.com/news/f26-founder-fellowship)).

**Cohorts.** SPC does not publish Founder Fellowship rosters or cohort sizes. Its company page lists 205 portfolio companies, each with a year field; 94 of them carry 2024, 2025 or 2026 ([southparkcommons.com/companies](https://www.southparkcommons.com/companies)).
- **Confirmed Fellows:** only 8 company pages explicitly mention the Founder Fellowship: Nuance Labs, Deep Cogito, Nirva Labs, Cadel AI, Asymptote Labs, Rivo, Suchama AI and First Contact. First Contact's founder bio reads "Founder Fellow SPC S26" ([example](https://www.southparkcommons.com/companies/first-contact)).
- **The other 86 rows** are labelled "SPC portfolio, site year YYYY (Founder Fellowship not confirmed)". Some may be seed-stage investments made outside the Fellowship.
- **The year field is not always the founding year.** Recraft AI shows 2024 although it was already in AI Grant's 2022–23 Batch 1 ([aigrant.com](https://aigrant.com/)).

**Themes.**
- **Frontier and post-training labs:** Recursive Superintelligence, Deep Cogito, Metarch and Nuance Labs.
- **RL environments and training data:** Preference Model, Vmax and Maxinsights.
- **Defense and space:** Arctus Aerospace, Pillar Space Systems, Qosmic and Aurum Systems.
- **Neurotech:** AXION and Lys.
- **India:** a Bengaluru cohort of 9 in-window companies, including Maya Research and BharatSemi.
- Source: [SPC companies](https://www.southparkcommons.com/companies).

**Notable companies (SPC labels them "Unicorn")**
- Profound: brand visibility in AI search.
- Density AI: fast inference compute.
- Recursive Superintelligence: self-improving AI research.
- Rox AI: agent swarms for revenue teams.
- Town: AI tax and admin help for small businesses.
- Goodfire: interpretability.
- Source: [SPC companies](https://www.southparkcommons.com/companies). None is confirmed as having come through the Fellowship.

#### Neo (Neo Accelerator → Neo Residency)

| Program | Terms | Size | Source |
|---|---|---|---|
| Neo Accelerator 2024 | "1.5% + $600K in an uncapped floor", "$350K+ in partner credits", 1-month in-person bootcamp in Colorado | "20 companies" | [Emily Cohen (Neo) on X, Feb 2024](https://x.com/emilyycohen/status/1753208846733218128) |
| Neo Accelerator 2025 | $600K on an uncapped SAFE with a $10M floor; Oregon bootcamp; optional SF office | not stated in the post; ~20 teams per aggregators | [Neo Substack, Jan 28 2025](https://neo.substack.com/p/neo-accelerator-2025-apply-now) |
| Neo Residency (from Feb 20 2026; replaces Neo Accelerator and Semester in SF) | $750K uncapped; $450K+ compute credits; participation rights up to 5% in the next round; student teams get a $40K grant each; 3-month SF workspace; 2-week Oregon bootcamp | 12–15 startups + 5–8 student teams | [Neo Substack, Feb 20 2026](https://neo.substack.com/p/neo-residency-a-new-era) |

The only in-window companies Neo itself names are from the 2024 cohort: "startups like Sapien and Dryft are closing impressive rounds" ([Neo Substack](https://neo.substack.com/p/neo-accelerator-2025-apply-now)).
- **Sapien** is the "AI coworker for CFOs" that raised an $8.7M seed led by General Catalyst ([Fortune, Oct 29 2024](https://fortune.com/2024/10/29/ai-coworkers-startup-cfo-8-7-million-seed-round-general-catalyst/)). It later raised at a reported $180M valuation in a round led by Neo ([Fortune, Sep 8 2026](https://fortune.com/2026/09/08/exclusive-ai-startup-sapien-raises-180m-valuation-companies-find-really-driving-profit-cfo/)).
- **Name clash:** this is a different company from sapien.io, the AI-training-data firm.

#### HF0 (Hacker Fellowship Zero)

**Program.** A 12-week live-in residency in San Francisco.
- **Terms:** third-party directories report "$1M uncapped SAFE for 5%" and note that HF0 removed the figure from its site in late 2025 ([raisefunding.io](https://raisefunding.io/accelerators/hf0-residency)).
- **Batch size:** a 2025 news report says HF0 picked "10 startups selected from 10,000 applicants". Bastazo received $1M on acceptance ([Talk Business & Politics, Feb 6 2025](https://talkbusiness.net/2025/02/bastazo-receives-1-million-completes-hf0-residency-program/)).
- **Access:** hf0.com returned HTTP 403/429 to automated requests, so no roster could be read.

### Inferences
- speedrun's move from games to AI was not gradual. The big break falls between SR004 (31% games-tagged) and SR005 (7%), matching the March 2025 rebrand and the SR005 terms change to "up to $1M". Cohort size nearly doubled from SR004 (~42) to SR007 (~80).
- Investment terms converged on large pre-seed checks:
  - speedrun: $500K for 10% + $500K follow-on.
  - SPC: $400K for 7% + $600K.
  - Neo Residency: $750K uncapped.
  - PearX: $500K–$2M targeting 7%.
  - HF0: reportedly $1M.

  Only AI Grant ($250K uncapped MFN) and Alchemist (from $60K) sit well below the "$1M" headline.
- Alchemist's cohorts appear to be shrinking in public visibility rather than in reality. The Class 41 lookbook counts 44 companies while the general portfolio API shows 29 with Class 41 as their primary class.

### Gaps
- **AI Grant Batch 3 dates:** I found no dated source for the Batch 3 announcement or Demo Day. My "early 2024" estimate rests on Batch 4 applications closing in Aug 2024 and Batch 3 being listed as the batch before it.
- **PearX W24:** I found no evidence that PearX ran a W24 cohort (no Demo Day page). Treat its absence as likely but unconfirmed.
- **Unannounced cohorts:** I found no public list of speedrun SR008 companies (starts Feb 2027) or Alchemist Class 43.
- **Missing cohort sizes:** PearX W25, S25 and W26; Neo 2025 and 2026 (beyond the stated targets); every HF0 batch.

---

## Q2. Company-level list: what is in the CSV and how reliable is each field?

### Takeaway
The CSV holds 568 company rows. Each row is backed by the program's own directory, API or press coverage, and descriptions are the companies' own words, trimmed to 1–2 sentences. Field completeness is high for speedrun, AI Grant and SPC. Alchemist rows have no websites because Alchemist's public API does not expose them. PearX, Neo and HF0 rows are a thin, hand-collected sample.

### Cited Findings

**speedrun (296 rows)**
- Name, one-liner, multi-paragraph description, website, location, team size and cohort all come from `speedrun.a16z.com/companies/<slug>` ([example](https://speedrun.a16z.com/companies/acceler8)).
- Two companies have no website; one has no location.

**Alchemist (122 rows)**
- Name, one-liner, description, location and status come from the Vault API.
- `source_url` points to each company's public Vault profile (`vault.alchemistaccelerator.com/companies/public/<slug>`).
- The single-company endpoint returned HTTP 403, and no website field is exposed, so the website column is blank ([portfolio API](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies?include=aclass&fields[alchemist_classes]=number&filter[aclass.class_type:eq]=alchemist&page[size]=112)).

**South Park Commons (94 rows)**
- Tagline, sector, year and location come from SPC's embedded company JSON. The longer description and website come from each company page ([example](https://www.southparkcommons.com/companies/nyquis)).
- 88 of the 94 have a website.
- cohort_start is blank except for First Contact (S26), because SPC gives no fellowship dates.

**AI Grant (36 rows)**
- Name, tagline and website come from [aigrant.com](https://aigrant.com/). `what_they_do` comes from each company website's meta description where one was available (`source_url` lists both).
- Location is blank because AI Grant does not publish HQs.

**PearX (17), Neo (2), HF0 (1)**
- Built by hand from the sources cited in Q1. Descriptions are paraphrased from those sources and Pear's portfolio taglines ([pear.vc/companies](https://pear.vc/companies/)).

**Status checks (2026-12-04)**
- 517 rows are Active (website live), 41 Unknown, 7 Inactive and 3 Acquired.
- The 7 Inactive rows show expired, unconnected, suspended or for-sale domains:
  - speedrun SR002: Clementine (clementine.games), First Day Entertainment (firstdayentertainment.net), Neon Wild (neonwild.com).
  - speedrun SR003: Spark Space (sparkspace.ai).
  - speedrun SR004: Edgar (edgar.co).
  - AI Grant Batch 3: Matrices (matrices.app), Womp Labs (womplabs.ai).

**Companies in more than one program**
- Echo Chunk, Hatsu Labs and PartyHat: speedrun and SPC.
- Pluvo: speedrun SR006 and Alchemist Class 39.
- Goodfire: AI Grant Batch 4 and SPC.
- Two different speedrun companies are both called "Variant".

### Inferences
- "Active" here means the website is live. It is not proof the company is operating or still pursuing the same idea. Several speedrun SR002/SR003 game studios now show pivoted taglines; Hedra is one example.
- The is_ai flag is generous. It is "yes" whenever the program tags the company as AI or the company's own text centres on AI, ML, LLMs or agents. Overall 480 of 568 rows (85%) are AI.

### Gaps
- No HQ locations are published for AI Grant or PearX companies.
- I found no public websites for Alchemist companies, or for the PearX S26 companies (Speridlabs, Saia, Ren, Veros).
- Status beyond the website check, such as shutdowns or acqui-hires, was not researched company by company.

---

## Q3. What themes dominate across these programs, and which companies are most notable?

### Takeaway
AI dominates every program. 85% of all rows are AI-native, and AI Grant, PearX S24 and speedrun SR005–SR007 are close to 100%. Within AI, six themes recur:
- vertical "AI workforce" or agent companies that replace services labour (accounting, tax, legal, freight forwarding, construction, utilities);
- infrastructure for agents (browsers, testing, observability, memory, payments, phone numbers);
- RL environments, training data and evaluation;
- AI-native consumer entertainment (characters, interactive video, AI games);
- a growing cluster of defense, space and physical-AI companies;
- semiconductor and chip-design tools.

### Cited Findings
- **Category mix across all 568 rows (my classification):**

  | Category | Rows |
  |---|---|
  | Consumer & social | 112 (most are speedrun games and AI-entertainment companies) |
  | B2B software & vertical AI | 96 |
  | AI infrastructure & models | 58 |
  | Developer tools | 54 |
  | Hardware, robotics & manufacturing | 49 |
  | Healthcare & biotech | 45 |
  | Fintech & insurance | 42 |
  | Logistics; Real estate & construction; Defense & aerospace; Climate & energy (each) | 18–19 |
  | Commerce & marketplaces | 17 |
  | Security | 11 |
  | Education | 7 |
  | Food/restaurant | 2 |

  Source: CSV built from the program directories cited above.
- **"AI workforce for X" in speedrun SR005–SR007 one-liners:**
  - Grove Tax: "AI Workforce for Tax Firms".
  - Quanto: AI workforce for accounting firms.
  - Kintow (SR005): "AI Accounting Firm for Restaurants".
  - Heavi: "AI workforce for heavy vehicle mechanics".
  - Vela Energy: "The AI Workforce for Power Delivery".
  - Modern Industrials: AI workforce for building-materials distribution.
  - Rumbo and Nimble: AI operating systems for freight forwarders.

  Source: [speedrun directory](https://speedrun.a16z.com/companies).
- **"AI-native firms" that sell a service rather than software (speedrun):**
  - Athena: "AI-native law firm for M&A and commercial real estate".
  - Fearn: "AI-native patent firm".
  - Concorda: AI-native litigation.
  - Parca: AI-native pre-construction services firm.

  Source: [speedrun directory](https://speedrun.a16z.com/companies).
- **Agent infrastructure:**
  - speedrun: Dial (phone numbers for AI agents), AgentCat (observability for agents), Sparta (testing agents against replicas of Stripe, Zendesk and Salesforce), Cube Computer (cloud dev boxes for agents), Kairo (security plane for agents). Source: [speedrun directory](https://speedrun.a16z.com/companies).
  - AI Grant: Browserbase and Hamming ([aigrant.com](https://aigrant.com/)).
  - SPC: Mesa (versioned filesystem for agents) and Flamecast ("the gateway for AI agents") ([SPC](https://www.southparkcommons.com/companies)).
- **RL environments and training data:**
  - speedrun: Zero Billion (multimodal data and RL envs for frontier labs), Jigsaw (post-training data) ([speedrun directory](https://speedrun.a16z.com/companies)).
  - SPC: Preference Model and Vmax (RL environments), Maxinsights (physical-AI data) ([SPC](https://www.southparkcommons.com/companies)).
  - Alchemist: Halluminate, the largest raise in the Alchemist sample at $34M ([Vault API](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies?include=aclass&fields[alchemist_classes]=number&filter[aclass.class_type:eq]=alchemist&page[size]=112)).
- **Defense and space:**
  - speedrun: PhotonSpear, Galileo Space, Coalition Systems, Mara (anti-drone swarms trained on gameplay), Schemata (defense simulation) and Orbital (data centers in space) ([speedrun directory](https://speedrun.a16z.com/companies)).
  - SPC: Arctus Aerospace, Pillar Space Systems, Qosmic and Aurum Systems ([SPC](https://www.southparkcommons.com/companies)).
  - Alchemist: QDIR (thermal cameras for drones) and Avol (autonomous aircraft) (Vault API).
- **Chips and semiconductors:**
  - PearX: Phinity Labs (S25) and Saia (S26) ([Pear](https://pear.vc/pearx/); [TechCrunch](https://techcrunch.com/2026/10/05/5-startups-that-caught-vcs-attention-at-the-latest-pearx-demo-day/)).
  - SPC: TenX Semi, Leafy Lab, Equivariant Systems and BharatSemi ([SPC](https://www.southparkcommons.com/companies)).
  - Alchemist: K1 Semiconductor, Yield Tools, Asterquanta and Divergent Physics (Vault API).
  - AI Grant: MatX was in batch 2 (out of window).
- **Most notable in-window companies** (cross-program shortlist, sources as cited in Q1):
  - SPC unicorns: Profound, Recursive Superintelligence, Rox AI, Density AI, Town and Goodfire. Goodfire is also AI Grant Batch 4.
  - AI Grant Batch 3–4: Granola, Browserbase, Vapi and Inception Labs.
  - speedrun: FLORA (SR004), Hedra (SR002) and k-ID (SR002).
  - PearX: Andera (S24; $37M Series A).
  - Neo 2024: Sapien (reported $180M valuation).
  - Alchemist Class 37: Halluminate ($34M raised).

### Inferences
- Program identity is converging. speedrun was a games accelerator in 2024 and by 2026 looks like a general AI accelerator; its SR007 sector mix (AI infra, agents, dev tools, defense) resembles PearX's and SPC's. The remaining differences are cohort size (speedrun ~80, versus ≤25 for PearX and ~10 for HF0), cheque structure, and how public each program is about its companies.
- Restaurant and food-tech exposure is minimal in these programs: only 2 rows are categorised Food, restaurant & hospitality. Some restaurant-adjacent companies sit in other categories:
  - Kintow, speedrun SR005: "AI Accounting Firm for Restaurants" ([directory](https://speedrun.a16z.com/companies/kintow)).
  - Anchr, speedrun SR005: "AI Operating System For Food Distributors" ([directory](https://speedrun.a16z.com/companies/anchr)).
  - TrueMeter, PearX W25: utility-cost management that started with restaurant chains ([Pear](https://pear.vc/true-meter-seed-round/)).
  - ZeeHub AI, Alchemist Class 39: supplier compliance in food manufacturing (Vault API).
  - Mahmi Bio, Alchemist Class 41: allergen-safe protein ingredients (Vault API).

### Gaps
- Follow-on funding and valuations were not collected systematically. "Notable" relies on program-reported status (SPC "Unicorn", Alchemist total raise), press, and self-reported traction in speedrun one-liners.

---

## Q4. Coverage estimate per program (found vs announced)

### Takeaway
Coverage is near-complete for AI Grant and high for a16z speedrun. It is moderate and hard to bound for Alchemist, uncertain in scope for SPC (which Fellowship members are public is unclear), and low for PearX, Neo and HF0, none of which publish cohort rosters.

### Cited Findings

| Program | Rows in CSV | Announced / estimated total for in-window cohorts | Coverage | Basis |
|---|---|---|---|---|
| a16z speedrun | 296 (SR002 25, SR003 32, SR004 42, SR005 59, SR006 59, SR007 79) | ≈ 320–335 (SR002 ~35, SR003 37, SR004 ~42, SR005 "just over 60", SR006 "just over 70" per a16z or 60 per 36Kr, SR007 "just over 80") | ≈ 89–92% | [directory API](https://speedrun.a16z.com/_site/api/companies?cohort=SR006); Substack posts and startupintros as cited in Q1 |
| AI Grant | 36 (B3 19, B4 17) | 36 listed on the official site | 100% of the official list | [aigrant.com](https://aigrant.com/) |
| Alchemist | 122 (Classes 35–42) | Not published per class. Class 41 = 44 (lookbook), versus 29 found. If other classes are ~25–45, the total is ≈ 200–300. | ≈ 40–60% overall; Class 42 ≈ 10% | [classes API](https://vault.alchemistaccelerator.com/api/v1/alchemist_classes/available/classes); [Class 41 lookbook API](https://vault.alchemistaccelerator.com/api/v1/alchemist_companies_lookbook?page[size]=20&filter[aclass.class_type:eq]=alchemist&filter[aclass.number:eq]=41) |
| South Park Commons | 94 (8 confirmed Founder Fellows + 86 site-year 2024–26 portfolio companies) | No fellowship totals published | Cannot be estimated; likely most public in-window SPC investments are captured, but Fellowship membership is confirmed for only 8 | [SPC companies](https://www.southparkcommons.com/companies) |
| PearX | 17 (S24 7, W25 2, S25 2, W26 1, S26 5) | ≈ 95–110 (S24 22; S26 16; W25, S25 and W26 likely 20–25 each under the ≤25 cap) | ≈ 15–18% | [Camp Pear S24](https://pear.vc/camp-pear-pearx-s24/); [TechCrunch 2026](https://techcrunch.com/2026/10/05/5-startups-that-caught-vcs-attention-at-the-latest-pearx-demo-day/); [pear.vc/pearx](https://pear.vc/pearx/) |
| Neo | 2 (2024 cohort) | ≈ 20 (2024) + ~20 (2025) + 12–15 startups (2026 Residency) | ≈ 4% | [Emily Cohen on X](https://x.com/emilyycohen/status/1753208846733218128); [Neo Substack](https://neo.substack.com/p/neo-residency-a-new-era) |
| HF0 | 1 | ~10 per batch × roughly 6–8 batches in the window (batch cadence unconfirmed) | < 5% | [Talk Business & Politics](https://talkbusiness.net/2025/02/bastazo-receives-1-million-completes-hf0-residency-program/) |

### Inferences
- Adding speedrun companies from aggregator lists would add little. startupintros' SR002 list of 24 names matches the official directory except for "Glyf" ([startupintros SR002](https://startupintros.com/news/2024-03-20-a16z-speedrun-sr002)). The roughly 35 missing speedrun companies are most likely teams that opted out of the public directory.

### Gaps (sources tried, and leads for anyone continuing)
- **PearX:** Pear's demo-day site (demoday.pear.vc) needs a login, and the Pear portfolio API (`pear.vc/wp-json/wp/v2/companies`, 223 companies) carries no cohort tag. Pear's portfolio does list likely recent PearX companies whose cohort I could not confirm, for example Pravah ("first foundation model for the electric grid"), which is backed by Pear but has no confirmed PearX label. Pear's LinkedIn posts, summarised by TipRanks, are a lead for further names.
- **HF0:** hf0.com blocked automated access (403/429). Other candidates have no confirmed in-window batch:
  - Brix: "incubated by HF0"; seed raised in 2025 ([Yahoo Finance](https://finance.yahoo.com/news/brix-launches-ai-agents-global-200000759.html)).
  - Fyxer, Catalyx Space and The Network, from an aggregator ([startups.gallery](https://startups.gallery/investors/hf0)).
  - Signa: a search result claimed it joined the Sept–Dec 2025 batch, but the cited page now returns 404, and the only "Signa" found in press is a Colombian anti-counterfeiting company. Excluded.
- **Neo:** neo.com/portfolio is a JavaScript (Bubble) app with no static data. No 2025 or 2026 cohort roster was found.
- **SPC:** Founder Fellowship season labels (for example "S26") appear only in a few founder bios. A full F24/S25/F25/S26 roster is not public.
