# Global accelerators, Dec 2023 – Dec 2026: Entrepreneur First, Antler, 500 Global, Peak XV Surge, Seedcamp, Plug and Play, Google for Startups Accelerator

The company-level data is in `global_accelerators.csv`, in the same folder. It has **1,441 rows**, one per company per cohort:

| Program | Rows |
|---|---|
| Antler | 590 |
| Google for Startups Accelerator (GfS) | 409 |
| Entrepreneur First (EF) | 189 |
| Plug and Play | 87 |
| Peak XV Surge | 67 |
| Seedcamp | 66 |
| 500 Global | 33 |

Every row has a `source_url` pointing to the page the row came from.

How the rows were collected:
- **EF:** the site's own admin-ajax company endpoint, filtered by founded year.
- **Surge:** surgeahead.com company pages, found through the site's sitemap.
- **Seedcamp and Antler:** their portfolio pages.
- **GfS:** program-page cohort cards, plus Google's public alumni JSON, used only to fill in websites and countries.
- **Everything else:** the cohort-announcement articles.

How some fields were assigned:
- **`category` and `is_ai`:** I assigned these with a keyword-and-tag classifier, then corrected obvious errors by hand. They are not labels the programs published. A 45-row spot check found about 85–90% of categories correct.
- **`cohort_start` for year-only programs (EF, Seedcamp, Antler):** the month is a placeholder ("-06"). Only the year is sourced (see each section).

## How complete is the list, by program?

### Takeaway
Coverage is effectively complete for three programs:
- **Peak XV Surge:** Surge 9–12, 67 of about 68 announced companies.
- **Seedcamp:** all 66 companies the site lists for 2024–26.
- **Entrepreneur First:** all 189 companies its portfolio lists as founded 2024–26.

Google for Startups Accelerator is the largest partial set: 28 cohorts and 409 companies were found, which I estimate is about 60–70% of the cohorts it ran in the window. For Antler, 500 Global and Plug and Play, only the publicly listed slice is captured.

### Cited Findings
- **EF:** the portfolio lists 195 company entries with founded years 2024–2026. Six companies appear twice (two cities, or "unspecified" plus a city), leaving 189 unique companies. Of these, 74 were founded in 2024, 71 in 2025 and 44 in 2026 — [Source](https://www.joinef.com/companies/)
- **Surge 9:** 13 startups, 7 of them in India — [Source](https://inc42.com/buzz/meet-the-7-indian-startups-from-peak-xv-surge-9th-cohort/)
- **Surge 10:** 14 companies — [Source](https://www.peakxv.com/announcement/surge-10-kicks-off-with-our-most-global-sector-diverse-cohort-yet)
- **Surge 11:** 23 startups, three of them in stealth — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-11/)
- **Surge 12:** 18 startups, three of them in stealth — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
- **Surge company pages:** the Surge website has individual company pages for Surge 9–12 members — [Source](https://www.surgeahead.com/companies)
- **Seedcamp:** the portfolio page tags each company with the year Seedcamp invested. It shows 21 companies for 2024, 24 for 2025 and 21 for 2026 — [Source](https://seedcamp.com/companies/)
- **Antler, listed companies:** the portfolio page shows 590 companies tagged with investment years 2024–2026 (283, 219 and 88) — [Source](https://www.antler.co/portfolio)
- **Antler, total portfolio:** Antler says its total portfolio is "1,800" companies across "26 locations worldwide" — [Source](https://www.antler.co/residency)
- **GfS:** Google's public accelerator alumni data holds 3,063 startup records with name, country, region, industry and website, but no cohort or year — [Source](https://goog-for-startups-api.uc.r.appspot.com/_ah/api/get/alumni/)
- **Plug and Play, Morocco:** the Morocco program alone had "accelerated over 100 companies across 6 batches" since 2021 — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)
- **Plug and Play, footprint:** the company operates in "60+ locations across 5 continents" — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)

### Inferences
- **EF (~100% of the public portfolio):** EF does not publish cohort rosters. Its portfolio probably omits teams that dissolved or that EF did not fund, so the true number of cohort participants is higher.
- **Surge (~99%):**
  - Surge 9: 13/13, including one stealth company described only by its product.
  - Surge 10: 14/14.
  - Surge 11: 22/23. The site lists two companies that Inc42 did not name (Companion Labs and Zoop), which are probably former stealth teams. One company is still unnamed.
  - Surge 12: 18/18, including three stealth placeholders.
- **Seedcamp (~100% of the public portfolio, unknown share of all investments):** the site lists only 21–24 companies a year, which looks low for a $180M+ first-cheque fund. Some investments are probably unlisted.
- **GfS (~60–70% of cohorts; 28 cohorts, 409 companies):** see the GfS section. Not found: Japan, Korea, Southeast Asia (2024–25), Brazil (2024–25), Indonesia, Singapore and Canada 2026, US 2026, Africa 2026, Climate North America 2024, Latino Founders 2024, and MENA-T autumn 2025.
- **Antler (590 found, probably under 50% of investments):**
  - If Antler invests at roughly the rate its 1,800-company total implies, 590 is well below what it invested over three years.
  - The 2026 count (88) is clearly incomplete, probably because of listing lag.
  - Some rows tagged "Antler Global" are growth or follow-on investments (for example Micro1, Wrtn and Pixverse) rather than residency companies.
- **500 Global (33 companies, under 10%):** only the Sanabil Accelerator (MENA) batches 9–12 were captured. Other programs in the window (Flagship/Global Launch, Kazakhstan, Japan, Korea, Türkiye, LatAm, and other Saudi or Gulf programs) are not covered.
- **Plug and Play (87 companies, well under 5%):** these are six announced cohorts out of what is probably hundreds of vertical and corporate programs. Plug and Play rarely publishes cohort lists.

### Gaps
- No program publishes a complete, dated cohort roster for 2024–26 except Surge, so the percentages above are my estimates, not sourced figures.
- **Blocked hosts:** web.archive.org (connection closed), globenewswire (403), zawya (400), e27 (403), technode (403), geekwire (403) and yourstory (403). Some cohort announcements, mostly 500 Global, GfS Asia and Plug and Play, were reachable only through these sites, so they are missing.

## Entrepreneur First (EF)

### Takeaway
EF is a talent-first, pre-team program: it recruits individuals, helps them find co-founders, then invests. Its 2024–26 companies are concentrated in London, Paris and Bangalore, with San Francisco growing in 2026. The mix leans heavily toward AI-native B2B, healthcare and biotech, developer tooling, and a visible defense, space and hardware cluster.

### Cited Findings
- **Terms:**
  - "Equity-free grant to support you while you're still ideating"
  - "Up to $250K investment once you form a company"
  - "Up to $5M in follow-on funding" through later rounds
  - "Over $600K in credits"
  - [Source](https://www.joinef.com/)
- **Locations named on EF's homepage:** London, Bangalore and San Francisco, with office space and a San Francisco Demo Day — [Source](https://www.joinef.com/)
- **2024–26 companies by EF location:**
  - London 73
  - Paris 37
  - Bangalore 32
  - San Francisco 20
  - New York 10
  - "Europe" 7
  - unspecified 6
  - other or external 4
  - [Source](https://www.joinef.com/companies/)
- **EF's own industry tags (all years):** the most common in-window tags are Enterprise Services, Dev Tools / Infra, Healthcare, Biotechnology, Industrial & Manufacturing, Financial Services, Legal & Compliance, and Aerospace & Defence — [Source](https://www.joinef.com/companies/)
- **Defense, space and security examples:**
  - Bellum Systems: "Air defense for the era of autonomy" (London, 2026)
  - Lokantara Space: "Full-stack space-native compute on novel, power-efficient AI chips" (London, 2026)
  - Icarus Robotics: "The robotic labor force for space" (San Francisco, 2024)
  - Aule Space: "Jetpacks for life-extension of satellites" (Bangalore, 2025)
  - Repello AI: "AI red teaming for GenAI security" (Bangalore, 2024)
  - Asymmetric Security: "AI agents that fully automate cybersecurity incident response" (London, 2025)
  - [Source](https://www.joinef.com/companies/)
- **AI compute and model examples:**
  - Era Compute: "The compute backbone of Europe's AI future" (2026)
  - Ambra Compute: "Distributed multi-silicon token factory running on idle electricity" (2026)
  - Asage: "expert evals and post-training data for frontier models" (2026)
  - Hyphenbox: "The annotation stack for robotics and physical AI"
  - [Source](https://www.joinef.com/companies/)
- **Vertical AI examples:**
  - Tieout: "AI native audit firm" (Bangalore, 2026)
  - 2by4: "Your autonomous pre-construction team" (2024)
  - Uncovr: "Ambient AI for surgery to automate operative reports and billing" (Paris, 2025)
  - Shmood: "AI feedback loops for design reviews" (New York, 2024)
  - [Source](https://www.joinef.com/companies/)
- **Hospitality example:** Harlow, "A wearable that runs luxury hospitality operations" (San Francisco, 2026) — [Source](https://www.joinef.com/companies/)

### Inferences
- **AI share (by my is_ai classification):** 48/74 (65%) of companies founded in 2024, 49/71 (69%) in 2025, and 33/44 (75%) in 2026.
- **Regional themes (my category assignment):**
  - London: healthcare and biotech (17), B2B and vertical AI (14), and hardware, robotics, defense and space.
  - Paris: hardware and manufacturing, developer tools and healthcare.
  - Bangalore: developer tools and AI infrastructure.
  - San Francisco: consumer and fintech.
- **Overlap with other programs:** several EF companies later appear in other programs here. Eversettled and Uncovr are also Seedcamp investments. Jack & Jill appears in Antler's "Global" fund, and Luo appeared in Plug and Play Morocco Batch 7. This suggests EF companies often raise their next round from European seed funds.

### Gaps
- EF does not publish cohort codes, start dates or cohort sizes. The cohort label in the CSV is "EF {city} (company founded {year})", and cohort_start is the founded year with "-06" as a placeholder.
- 38 companies founded in 2023 were excluded, although some may have come from cohorts that ran into 2024.
- I found no recent EF figure for equity taken, number of cohorts per year, or acceptance rates.

## Peak XV Surge

### Takeaway
Surge is Peak XV's (formerly Sequoia India & SEA) seed program. It now runs about one cohort a year, of 13–23 companies from India, Southeast Asia, Australia, the UAE and the US. The mix shifted from consumer brands and fintech in Surge 9–10 to a majority of AI companies in Surge 11–12.

### Cited Findings
- **Terms and history:**
  - Surge combines "up to $3 Mn of seed capital with company-building workshops, community access, and a global curriculum" — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
  - Surge launched in 2019 and "has launched two cohorts each year since" — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
  - Inc42, citing TechCrunch, reports that Surge 12 is "the first to operate under Peak XV's higher investment ceiling of up to $5 Mn per startup" — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
- **Surge 9:** announced October 2023 with 13 startups, 7 based in India. It had a deeptech and AI tilt, and over 75% of the startups had cross-border operations — [Source](https://inc42.com/buzz/meet-the-7-indian-startups-from-peak-xv-surge-9th-cohort/)
  - The cohort visited NVIDIA's campus in 2024, so it was still running in 2024 — [Source](https://www.peakxv.com/announcement/surge-10-kicks-off-with-our-most-global-sector-diverse-cohort-yet)
- **Surge 10:** 14 companies building from India, Singapore, the Philippines, the UAE, Australia, the UK and the US.
  - It ran October 2024 – February 2025, ending with a US immersion that included OpenAI and Notion.
  - Surge's community had reached "350+ founders, 150+ startups and 17 sectors."
  - [Source](https://www.peakxv.com/announcement/surge-10-kicks-off-with-our-most-global-sector-diverse-cohort-yet)
- **Surge 11:** announced 25 September 2025 with 23 startups, 12 of them in India. 12 were in AI, plus four fintech and consumer-brand startups and three infrastructure or tools startups — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-11/)
- **Surge 12:** announced 29 September 2026 with 18 startups, seven from India, "across sectors like AI, robotics, space, consumer, healthcare, music and fintech" — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
  - Wingit, a Gurugram beauty-commerce concierge, is listed with total funding of $7 Mn — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
- **Notable companies, Surge 12:**
  - hiloop: "The post-training harness for open-weight AI models" (San Francisco)
  - Reinforce Labs: "Evaluate, red-team and fix enterprise AI systems" (Palo Alto)
  - ULOOK: autonomous satellite swarms using RF sensing and AI to track ships, aircraft and ground transmitters (Bengaluru)
  - Rosella: "An AI-native commercial insurance broker for America" (Sydney)
  - Ditto: "An AI dating matchmaker built inside iMessage" (Berkeley)
  - [Source](https://www.surgeahead.com/companies)
  - HQ locations for these come from Inc42 — [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-12/)
- **Notable companies, Surge 11:**
  - Finster AI: AI for financial services (London)
  - SixSense: predictive insights for semiconductor manufacturing (Singapore)
  - Nirmata: AI control hub for Kyverno (Santa Clara)
  - Qbeast: Lakehouse query optimisation
  - Tonbo: a serverless database built on open formats
  - [Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-11/)
- **Notable companies, Surge 9:**
  - Horizon Quantum Computing: software development tools for quantum hardware
  - InCore: RISC-V processors
  - Mindgrove: Indian SoC design
  - Newtrace: green-hydrogen electrolyzers
  - Relevance AI: no-code AI workforce
  - [Source](https://inc42.com/buzz/meet-the-7-indian-startups-from-peak-xv-surge-9th-cohort/)

### Inferences
- **AI share (my classification):** 4/13 in Surge 9, 4/14 in Surge 10, 11/22 in Surge 11 and 12/18 in Surge 12. This matches Peak XV's own framing that "AI is leading the charge."
- **Fewer cohorts per year:** although Inc42 says "two cohorts each year," the dates found (Oct 2023, Oct 2024, Sep 2025, Sep 2026) show one cohort a year during this window.
- **Geography:**
  - India's share fell to about 40–50% (7 of 13, 12 of 23, 7 of 18).
  - Australia (Sydney) and the US Bay Area are now regular sources: Brainfish, AIR Trading, Kindling, Puralink and Rosella are from Sydney; Alma, hiloop, Ditto, Reinforce Labs and Supanote are from the US.

### Gaps
- One Surge 11 company is not named publicly.
- Three Surge 12 companies are stealth. Their rows carry only the descriptor Peak XV published, for example "An Applied AI lab in stealth".
- I could not find HQs for Luma (Surge 10), or for NEAU, Thanks and Zoop (Surge 11).

## Seedcamp

### Takeaway
Seedcamp is a London-based European pre-seed and seed fund, not a cohort accelerator. Its "cohorts" are investment years. The 2024–26 investments it lists are overwhelmingly AI (85% by my classification) and enterprise, with growing security, defense and AI-infrastructure clusters in 2025–26.

### Cited Findings
- **Fund VI:** closed in May 2023 at $180M, nearly double the $95M Fund V, with "ticket sizes up to $1 million" for angel and seed rounds and reserves for follow-ons up to Series B — [Source](https://tech.eu/2023/05/16/seedcamps-sixth-session-secures-180-million/)
- **Fund VII:** in June 2026, TechCrunch reported a $320M raise to expand Seedcamp's US footprint — [Source](https://techcrunch.com/2026/06/22/seedcamp-raises-320m-for-its-new-fund-to-expand-its-us-footprint/)
- **Fund VII split:** Seedcamp's own page lists "$220 million for Fund VII, our flagship first-check fund" and "$100 million for our Select fund", which doubles down "through Series B and beyond" — [Source](https://seedcamp.com/fund-vii/)
- **Recent pre-seed and seed leads:** the homepage cites "Seedcamp leads Topograph's €2M seed" and "Seedcamp co-leads Lupin & Holmes $5.9m pre-seed" — [Source](https://seedcamp.com/)
- **Companies listed for 2024–26:** 21 in 2024, 24 in 2025 and 21 in 2026 — [Source](https://seedcamp.com/companies/)
  - Seedcamp's own tags on these companies: ai 54, enterprise 26, health-bio 10, security 7, fintech 5, defense-resilience 3, developer-tools 3, climate 3 — [Source](https://seedcamp.com/companies/)
- **Notable 2026 investments:**
  - Pelagon: "Autonomous defense systems for coastal and maritime assets"
  - Verra Space: "Physics AI lab for building orbital resilience"
  - Neywa Labs: "Unified local AI inference infrastructure layer for Apple Silicon"
  - Daisytuner: run software across CPUs, GPUs and accelerators without rewrites
  - Depi: "Offensive security for software supply-chain risk"
  - Sablefell: "AI-first defensive cybersecurity infrastructure"
  - Eversettled: AI copilot for settling an estate
  - [Source](https://seedcamp.com/companies/)
- **Notable 2024–25 investments:**
  - Linkup: "AI search engine optimized for LLMs and agents"
  - Miru Labs: AI-assisted threat hunting
  - Cofide: workload identity fabric
  - Uncovr: surgical video to documentation
  - Revox: "Voice AI infrastructure to grow your revenue"
  - [Source](https://seedcamp.com/companies/)

### Inferences
- **AI share (my classification):** 14/21 in 2024, 21/24 in 2025 and 21/21 in 2026.
- **Thematic shift:** defense, resilience and space (Pelagon, Verra Space, Mistt) and AI-native security (Depi, Sablefell) appear only in 2025–26, matching the defense build-up seen in EF London.

### Gaps
- Seedcamp's portfolio page gives no HQ locations, so the location field is blank for all 66 Seedcamp rows. Most companies are probably European.
- Cheque size and ownership per deal are not public on the pages I could reach. A "How we invest" page described in search results was fetched and did not show terms.
- The company listing may not include every 2024–26 investment.

## Google for Startups Accelerator (GfS)

### Takeaway
GfS is an equity-free, roughly 10-week to 3-month, mostly hybrid program run by region and by theme. Each cohort has 10–24 startups, usually from Seed to Series A. Since 2024 almost every regional cohort is branded "AI First", and the thematic tracks are AI for Energy (North America and Europe), AI for Cybersecurity (Latin America) and Women/Black Founders (2024). I found 28 cohorts (409 companies) that started between March 2024 and October 2026.

### Cited Findings
- **Model:**
  - "Each cohort of 10-15 startups … mix of remote and in-person"
  - "Equity-free support for the duration of the program"
  - "Eligible startups receive product credits"
  - North America currently targets "AI/ML-focused Pre-Seed to Series A revenue generating tech startups … minimum of 5+ employees" for "ten-weeks", with a mandatory Demo Day
  - [Source](https://startup.google.com/programs/accelerator/north-america/)
- **Southeast Asia:** a "Three-month equity-free accelerator", Seed to Series B, with a boot camp in San Francisco or Singapore. Kick-off was 18 August 2026 — [Source](https://startup.google.com/programs/accelerator/southeast-asia/)
- **South Africa:** each startup gets "up to R1 million in equity-free funding" plus "$350,000 [R6 million] in Google Cloud credits". The program received more than 400 applications in 2025 — [Source](https://www.maglazana.com/2025/10/13/google-announces-ten-startups-for-2025-accelerator-programme/)
  - In 2026 it received 1,057 applications and selected 15 startups. Google's Africa accelerators have supported "more than 190 startups across 17 African countries" since 2018 — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/introducing-our-2026-cohort-for-the-google-for-startups-accelerator-south-africa/)
- **Africa Class 9:** chosen from "nearly 1,500 applications" and ran 23 June – 22 August 2025 — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/meet-the-15-startups-joining-the-2025-google-for-startups-accelerator-africa-cohort/)
- **India 2026:** 20 AI-first startups chosen from "nearly 2,500 applications", in the program's 10th year in India — [Source](https://analyticsindiamag.com/ai-news/google-picks-20-ai-startups-for-india-accelerator-from-2500-applications)
- **AI First UK:** first cohort of 16, announced 28 April 2025 and running until July — [Source](https://cloud.google.com/blog/topics/startups/announcing-the-first-cohort-of-the-google-for-startups-accelerator)
- **AI for Cybersecurity Latin America:** a 10-week program with companies from Brazil, Chile, Colombia and Mexico — [Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-ai-for-cybersecurity-cohort/)

**Cohorts found** (start month · companies · source):

*2024*
- Women Founders North America · 2024-03 · 15 — [Source](https://blog.google/outreach-initiatives/entrepreneurs/women-founders-2024-north-america-europe/)
- Women Founders Europe & Israel · 2024-03 · 13 — [Source](https://blog.google/outreach-initiatives/entrepreneurs/women-founders-2024-north-america-europe/)
- Black Founders North America · 2024-03 · 13 — [Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-accelerator-black-founders/)
- AI First North America (inaugural) · 2024-04 · 15 — [Source](https://developers.googleblog.com/en/meet-the-inaugural-cohort-of-our-google-for-startups-accelerator-ai-first-north-america/)
- AI First India · 2024-07 · 20 — [Source](https://blog.google/intl/en-in/introducing-the-2024-class-of-google-for-startups-accelerator-ai-first/)
- Africa Class 8 · 2024-07 · 10 — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/meet-the-10-startups-joining-the-2024-google-for-startups-accelerator-africa-cohort/)
- AI First Europe & Israel · 2024-09 · 15 — [Source](https://cloud.google.com/blog/topics/startups/ai-first-accelerator-in-europe-and-israel)
- Canada (5th cohort) · 2024-10 · 14 — [Source](https://blog.google/intl/en-ca/company-news/outreach-initiatives/meet-the-2024-google-for-startups-accelerator-canada-cohort/)
- AI First MENA & Türkiye · 2024-10 · 15 — [Source](https://blog.google/intl/en-mena/company-news/outreach-initiatives/ai-first-accelerator-for-startups-mena-turkey-cohort/)

*2025*
- Cloud AI Accelerator (US) · 2025-04 · 15 — [Source](https://cloud.google.com/blog/topics/startups/new-startups-join-google-ai-accelerator)
- Canada · 2025-04 · 14 — [Source](https://betakit.com/latest-google-for-startup-accelerator-cohort-makes-ai-de-facto-entry-requirement/)
- AI First UK · 2025-04 · 16 — [Source](https://cloud.google.com/blog/topics/startups/announcing-the-first-cohort-of-the-google-for-startups-accelerator)
- Africa Class 9 · 2025-06 · 15 — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/meet-the-15-startups-joining-the-2025-google-for-startups-accelerator-africa-cohort/)
- AI First Australia & New Zealand · 2025-08 · 10 — [Source](https://blog.google/intl/en-au/company-news/outreach-initiatives/ai-accelerator-2025-cohort/)
- AI for Energy North America · 2025-09 · 15 — [Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-ai-energy-accelerator/)
- AI for Energy Europe · 2025-09 · 14 — [Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-ai-energy-accelerator/)
- AI First India · 2025-09 · 20 — [Source](https://blog.google/intl/en-in/company-news/announcing-the-next-cohort-of-google-for-startups-accelerator-ai-first-in-india/)
- South Africa · 2025-09 · 10 — [Source](https://www.maglazana.com/2025/10/13/google-announces-ten-startups-for-2025-accelerator-programme/)
- AI for Cybersecurity Latin America · 2025-10 · 11 — [Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-ai-for-cybersecurity-cohort/)

*2026*
- Brazil · 2026-05 · 11 — [Source](https://startup.google.com/programs/accelerator/brazil/)
- MENA & Türkiye (June) · 2026-06 · 15 — [Source](https://cloud.google.com/blog/topics/startups/meet-the-newest-cohort-of-our-mena-t-startup-accelerator)
- India · 2026-07 · 20 — [Source](https://analyticsindiamag.com/ai-news/google-picks-20-ai-startups-for-india-accelerator-from-2500-applications)
- Southeast Asia · 2026-08 · 24 — [Source](https://startup.google.com/programs/accelerator/southeast-asia/)
- AI for Energy North America · 2026-09 · 12 — [Source](https://startup.google.com/programs/accelerator/north-america/)
- AI for Energy Europe & Israel · 2026-09 · 16 — [Source](https://startup.google.com/programs/accelerator/europe-israel/)
- Australia & New Zealand · 2026-09 · 14 — [Source](https://startup.google.com/programs/accelerator/australia-new-zealand/)
- South Africa · 2026-09 · 15 — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/introducing-our-2026-cohort-for-the-google-for-startups-accelerator-south-africa/)
- MENA & Türkiye (October) · 2026-10 · 12 — [Source](https://startup.google.com/programs/accelerator/middle-east-north-africa-turkey/)

**Notable companies:**
- Glass Health: AI for clinical decision support (AI First North America 2024) — [Source](https://developers.googleblog.com/en/meet-the-inaugural-cohort-of-our-google-for-startups-accelerator-ai-first-north-america/)
- Bindbridge: generative AI that designs molecular glues for targeted protein degradation (AI First UK 2025) — [Source](https://cloud.google.com/blog/topics/startups/announcing-the-first-cohort-of-the-google-for-startups-accelerator)
- Deepgrid: virtual power plant bidding into Nordic markets — [Source](https://startup.google.com/programs/accelerator/europe-israel/)
- Synthium: training data for embodied AI and humanoid robots — [Source](https://startup.google.com/programs/accelerator/southeast-asia/)
- CrediLinq: AI credit-as-a-service for SMEs — [Source](https://startup.google.com/programs/accelerator/southeast-asia/)
- Gheorg: clinically validated AI mental-health support for children aged 4–12 — [Source](https://startup.google.com/programs/accelerator/australia-new-zealand/)
- Kaso: AI group purchasing for restaurants — [Source](https://startup.google.com/programs/accelerator/middle-east-north-africa-turkey/)
- Message Polly: WhatsApp conversational-commerce agents — [Source](https://startup.google.com/programs/accelerator/middle-east-north-africa-turkey/)
- Tradeflow: AI supplier invoicing and ordering for restaurants — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/introducing-our-2026-cohort-for-the-google-for-startups-accelerator-south-africa/)

### Inferences
- **Regional themes (my categories over the CSV rows):**
  - **North America:** a 2024 AI-First/diversity mix, then all AI-for-Energy in 2025–26 (grid, interconnection, demand flexibility).
  - **Europe & Israel:** AI First in 2024, AI for Energy in 2025–26.
  - **India:** 100% AI-first, with consumer, voice and vernacular AI plus developer infrastructure.
  - **Africa:** fintech, agritech and health.
  - **Southeast Asia:** credit and fintech for SMEs, plus robotics and embodied-AI data.
  - **MENA-T:** health, climate, construction, commerce and restaurant procurement.
  - **Latin America:** security and Brazilian AI applications.
- **AI share:** 75% of rows in 2024-start cohorts, 68% in 2025 and 70% in 2026. The energy cohorts pull the share down, because many grid or hardware startups' descriptions do not mention AI.
- **Count of cohorts:** about 9–10 per year were found. Google ran at least 13 regional or thematic tracks in this period, so I estimate 35–45 cohorts started in the window, of which 28 were captured (about 60–75%).

### Gaps
**Cohort rosters not found:**
- Japan, Korea and Singapore AI First (2024–25)
- Southeast Asia 2024–25
- Brazil 2024–25
- Indonesia (with Komdigi) 2025
- ANZ 2024
- Climate Change North America 2024
- Latino Founders 2024
- MENA-T autumn 2025
- Africa 2026 (pan-African)
- Canada 2026
- US Cloud AI 2026

Old program URLs redirect to the generic page, and the Wayback Machine was blocked.

**Thin rows:**
- India 2026: AIM published descriptions for only 4 of the 20 companies, plus group labels (developer infrastructure, fintech) for 9 others. Seven rows have no description.
- Canada 2025: descriptions and websites come from GfS program-page alumni cards where the names matched, not from the BetaKit article.

**Websites:** about 18% of GfS rows have no website. Websites taken from Google's alumni JSON were matched by name plus country or region, so a few may be wrong.

**Sovereign AI program:** an "AI for Sovereign AI" Europe & Israel program page exists, with applications open into January 2027. It was excluded because no cohort has started.

## Antler

### Takeaway
Antler is a global day-zero investor that runs founder residencies in about 26 locations and invests in the teams that form. Of its 2024–26 investments, 590 are publicly listed. By region, the themes are:
- **US:** B2B and vertical AI.
- **Southeast Asia:** the highest AI share, including AI infrastructure.
- **India and MENAP:** fintech and consumer.
- **Europe and Nordics:** enterprise software and climate.
- **Japan and Korea:** healthcare, proptech and hardware.

### Cited Findings
- **UK terms:**
  - "£210,000 inception investment on Day Zero": £125,000 for 8.5% equity (less a £40,000 service fee) plus £85,000 via an MFN convertible note
  - "Up to £330,000 in follow-on" through a matching program, for "up to £500k" in total
  - [Source](https://uk.antler.co/blog/uk-new-terms)
- **Variation by market:** terms differ by country. For example, Singapore announced improved terms with a 6-week residency — [Source](https://www.antler.co/blog/antler-singapore-announces-improved-investment-terms-and-6-week-residency)
  - The Nordics also revised theirs — [Source](https://www.antler.co/blog/antler-nordics-investment-terms)
- **Scale:** Antler reports "26 locations worldwide" and a portfolio of "1,800" — [Source](https://www.antler.co/residency)
- **Public listing by fund, 2024–26 investment years:**

  | Antler fund | Companies listed |
  |---|---|
  | Southeast Asia | 111 |
  | US | 94 |
  | India | 59 |
  | Australia | 57 |
  | Nordics | 51 |
  | Continental Europe | 46 |
  | UK | 40 |
  | MENAP | 33 |
  | Canada | 26 |
  | Japan | 17 |
  | Brazil | 16 |
  | Korea | 16 |
  | Global | 13 |
  | East Africa | 11 |

  [Source](https://www.antler.co/portfolio)
- **Status flags:** the portfolio marks 6 of these companies as "Company Wind Down Mode", 149 as "Actively Fundraising", 29 as "Preparing to Fundraise" and 256 as "Company Building Mode" — [Source](https://www.antler.co/portfolio)
- **Last round, as tagged on the portfolio:**
  - Series C: Wrtn ("AI natural language superapp for South Korea") and Pixverse ("Generative AI")
  - Series B: Micro1 ("AI Recruitment Engine"), FiberSense (fiber-sensing tech) and Mstack (AI full-stack for specialty chemicals)
  - Series A: Peec AI ("We help companies rank higher in AI search results"), Harper ("AI-native commercial insurance brokerage"), Coframe, Fair, Green Aero Propulsion, Inamo, Salmon ("Nubank for the Philippines"), Jack & Jill and Pemo
  - [Source](https://www.antler.co/portfolio)
- **Restaurant and hospitality examples:**
  - Loman AI: "AI phone agents for restaurants" (US, 2024)
  - Pickpad: "Central hub for digital-native restaurants powered by sensors & ML" (US, 2024)
  - Inntelo AI: AI agents for hotel operations (UK, 2024)
  - LocalPasar: digital wholesaler connecting farmers to restaurants (Malaysia, 2025)
  - [Source](https://www.antler.co/portfolio)

### Inferences
- **AI share by region (my classification):**
  - Southeast Asia: 64%
  - Americas: 51%
  - Japan/Korea: 45%
  - Europe: 43%
  - ANZ: 42%
  - India: 37%
  - Middle East & Africa: 36%
- **Overall AI share:** 41% (2024), 55% (2025) and 45% (2026, partial).
- **Fund label vs. residency:** the Series B/C names (Wrtn, Pixverse, Micro1, Mstack) are Antler's later-stage or "Global" fund investments made in 2024–26, not residency-born companies. The "fund" label should not be read as the residency location.

### Gaps
- Antler does not publish residency cohort numbers or dates per city. The CSV labels cohorts "Antler {fund} ({year} investment)", and cohort_start is the year with "-06" as a placeholder.
- Location is country only. 20 rows have no country.
- The listing very likely omits many 2024–26 investments, especially 2026. I found no official per-year investment count for 2024–26, so the share captured cannot be computed.

## 500 Global

### Takeaway
Only 500 Global's Saudi Sanabil Accelerator batches 9–12 (2025–26) were reachable with company lists. They are small, selective MENA cohorts:

| Batch | Companies | Applications |
|---|---|---|
| 9 | 9 | 850+ |
| 10 | 9 | 735+ |
| 11 | 8 | 690+ |
| 12 | 7 | 888 |

The companies are mostly fintech, commerce and regulated-sector B2B, with a shift toward AI, legal tech, construction tech and operational-technology security in 2026.

### Cited Findings
- **Terms:** selected startups may receive "an equity investment of USD $100,000+ from 500 Global"; participation does not guarantee investment; 12-week program in Riyadh — [Source](https://500.co/founders/mena/seed-accelerator)
  - The page also carries a "UPDATED AS OF MAY 2023" disclaimer — [Source](https://500.co/founders/mena/seed-accelerator)
- **Batch 9:** nine companies chosen from more than 850 applications, with Demo Day on 2 July 2025 at Sanabil Hub, Riyadh. Companies: CarbonSifr, Endl, Feesable Technologies, LIVSHO, Raff, ReMatch, Schedex, TwentyToo and Vennre — [Source](https://waya.media/sanabil-and-500-global-announce-ninth-sanabil-accelerator-cohort/)
- **Batch 10:** nine companies from more than 735 applications, with Demo Day on 17 December 2025. Companies: Edufi ("Buy now, pay later for education"), Governata, Local, Maison Safqa, Raspire, Scenario X, Seen AI, ShipTag and WOW AI — [Source](https://waya.media/500-global-sanabil-launch-10th-accelerator-batch/)
- **Batch 11:** ran 5 April – 1 July 2026, with eight startups from more than 690 applications. The first two phases were delivered remotely "in response to regional market conditions." Companies: Carevision, Emtethal, IBEA, Kami, Melon Digital, Raid AI, TPP and Xsquare — [Source](https://www.wamda.com/en/2026/07/500-global-sanabil-startups-latest-accelerator-cohort)
- **Batch 12:** ran 27 September – 9 December 2026, with seven startups from 888 applications, across "OT cybersecurity, sovereign AI and regulatory technology, construction technology, legal technology, women's health, and fintech." Companies: CQR, Daleela, Delta Flow, Inovat, JUSTECH, Ossus AI and Watad — [Source](https://wamda.com/2026/11/500-global-sanabil-investments-select-seven-startups-accelerators-12th-cohort)
  - JUSTECH: "An AI platform that helps Saudi legal professionals cut casework from weeks to hours" — [Source](https://wamda.com/2026/11/500-global-sanabil-investments-select-seven-startups-accelerators-12th-cohort)
- **F&B-relevant companies:**
  - Schedex: "A workforce management tool that cuts labor costs for F&B businesses by up to 15%" (Batch 9) — [Source](https://waya.media/sanabil-and-500-global-announce-ninth-sanabil-accelerator-cohort/)
  - Emtethal: computer vision and IoT to "help hospitality operators detect and prevent food safety" issues (Batch 11) — [Source](https://www.wamda.com/en/2026/07/500-global-sanabil-startups-latest-accelerator-cohort)

### Inferences
- **Acceptance rate:** roughly 1% (7–9 companies from 690–888 applications).
- **AI share (my classification):** 1/9 in Batch 9, then 4/9, 5/8 and 4/7.

### Gaps
- No company lists were found for 500 Global's other programs in the window: Flagship/global accelerator, Kazakhstan (Astana Hub), Japan, Korea, Türkiye, LatAm, other Saudi programs, and Gulf government programs. Several announcements are hosted on zawya or businesswire, which were blocked or timed out from this session.
- 500 Global's portfolio site does not expose cohort labels or dates.
- HQ and website are blank for all 33 Sanabil rows, because the articles do not give them.
- The cohort_start for Batches 9 and 10 is inferred from the Demo Day date and the 12-week length.

## Plug and Play

### Takeaway
Plug and Play is a corporate-innovation platform that runs many sponsor-funded vertical accelerators. Publicly announced cohort lists are rare, so six cohorts (87 companies) were captured:
- **Visa Africa Fintech Cohort 2 (2024):** fintech.
- **Morocco Batch 7 (2024):** mixed.
- **UK Health / WMHTIA Cohort 2 (2024):** healthtech.
- **Visa Inclusive Fintech Cohort 2 (2025):** fintech.
- **Topeka Animal Health Cohort 9 (2025):** animal health.
- **Lifetech Indianapolis Batch 1 (2025):** life sciences.

### Cited Findings
- **Model:** Plug and Play describes itself as "the leading innovation platform, connecting startups, corporations, venture capital firms, universities, and government agencies," with "corporate innovation programs" and "startup acceleration programs" and an in-house VC — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)
- **Visa Africa Fintech Accelerator Cohort 2:** a "12-week program, aligned with Visa's $1 billion commitment to Africa by 2027", covering neo-banking, merchant payments, credit scoring and more — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/062824-Visa-Fintech-Cohort-2-Announcement)
- **Plug and Play Morocco:** has "accelerated over 100 companies across 6 batches, making direct investments in 8 startups" since 2021 — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)
  - Batch 7 includes Veat, "An on-demand courier application that enables restaurant owners to launch a customized delivery service", and Luo (pan-African cross-border payments) — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)
- **UK Health Cohort 2 (with WMHTIA):** 11 startups — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/072924-UK-Health-Batch-Announcement)
- **Visa Inclusive Fintech Accelerator Cohort 2:** includes Foode, "a mobile-first platform that transforms every dining experience into an opportunity" — [Source](https://www.plugandplaytechcenter.com/press/inclusive-accelerator-second-cohort)
- **Topeka animal-health cohort:** 13 animal-health startups from six countries were selected for the ninth cohort of the 18-week program, announced 13 August 2025 with Hill's Pet Nutrition as a partner. Over 100 startups have graduated since spring 2021 — [Source](https://www.prnewswire.com/news-releases/plug-and-play-topeka-selects-new-cohort-of-nine-animal-health-startups-for-accelerator-program-302528226.html)
- **Lifetech Indianapolis:** the inaugural batch of 12 companies was announced on 20 October 2025. It runs for four months, ending with an expo in February 2026, and was built with IU LAB, Indiana University and IU Health. The release names 11 of the 12 — [Source](https://www.prnewswire.com/news-releases/plug-and-play-lifetech-announces-inaugural-batch-of-12-innovative-startups-in-indianapolis-302587828.html)

### Inferences
- The visible Plug and Play cohorts follow the sponsor's vertical: Visa means fintech, the Topeka cohort is animal health, and Indiana University is life sciences. Plug and Play's themes are therefore set by sponsors rather than by an internal thesis.
- AI share is low (16 of 87 by my classification), partly because the Visa Africa rows carry only a segment label.

### Gaps
- Plug and Play runs many more programs whose cohort lists are not published, or are behind blocked hosts. Examples: Silicon Valley vertical batches (a "Silicon Valley Fall Batches of 2026" release exists but was not collected), Japan, Saudi Arabia and Europe.
- **Unparsed cohorts:** pages for Japan Summer 2025 (`japan_s25`), Lithuania, Seattle and Takeoff batches were saved but not converted into rows. They were not cleanly parseable as company lists, and some may fall outside the window.
- **Partial rows:**
  - Visa Africa rows: only the segment and country are given.
  - Inclusive Fintech: 11 of 13 parsed.
  - Lifetech: 11 of 12 (the release names only 11).
- Equity or fee terms for Plug and Play accelerators were not found on the pages reached.

## Cross-program themes by region, and notable companies

### Takeaway
Across the 1,441 rows, the largest categories are:

| Category | Rows |
|---|---|
| B2B software & vertical AI | 253 |
| Healthcare & biotech | 220 |
| Fintech & insurance | 203 |
| Consumer & social | 172 |
| Climate & energy | 104 (driven by GfS AI for Energy) |

814 of 1,441 rows (56%) are AI companies by my classification. Defense, space and AI-infrastructure companies are a small but rising share of the European and Bay Area pre-seed programs (EF, Seedcamp, Antler): 2% in 2024, 5% in 2025 and 6% in 2026 for defense alone. Restaurant and food tech is a niche (26 rows) concentrated in Antler US, GfS MENA-T and South Africa, and Sanabil.

### Cited Findings
- **Restaurant- and food-operations companies (all from cohort or portfolio pages):**
  - Loman AI: "AI phone agents for restaurants" — [Source](https://www.antler.co/portfolio)
  - Pickpad: hub for digital-native restaurants — [Source](https://www.antler.co/portfolio)
  - Kaso: restaurant group purchasing — [Source](https://startup.google.com/programs/accelerator/middle-east-north-africa-turkey/)
  - Tradeflow: restaurant supplier invoicing and ordering — [Source](https://blog.google/intl/en-africa/company-news/outreach-and-initiatives/introducing-our-2026-cohort-for-the-google-for-startups-accelerator-south-africa/)
  - martee ai: demand forecasting for food businesses — [Source](https://cloud.google.com/blog/topics/startups/ai-first-accelerator-in-europe-and-israel)
  - Schedex: F&B workforce management — [Source](https://waya.media/sanabil-and-500-global-announce-ninth-sanabil-accelerator-cohort/)
  - Emtethal: hospitality food safety — [Source](https://www.wamda.com/en/2026/07/500-global-sanabil-startups-latest-accelerator-cohort)
  - Veat: restaurant delivery white-label — [Source](https://www.plugandplaytechcenter.com/about-us/pressroom/071524-Morocco-Batch-7-Announcement)
  - Foode: dining-experience platform — [Source](https://www.plugandplaytechcenter.com/press/inclusive-accelerator-second-cohort)
  - Farmio: AI-native food supply chain across Asia — [Source](https://startup.google.com/programs/accelerator/southeast-asia/)
  - Harlow: wearable for luxury hospitality operations — [Source](https://www.joinef.com/companies/)
  - The Health Factory: packaged bread brand — [Source](https://www.surgeahead.com/companies/the-health-factory)
- **Companies in more than one program:**
  - OnFinance AI: Surge 11 ([Source](https://inc42.com/buzz/meet-the-startups-from-peak-xvs-surge-11/)) and GfS India 2026 ([Source](https://analyticsindiamag.com/ai-news/google-picks-20-ai-startups-for-india-accelerator-from-2500-applications))
  - Dodo Payments: Antler ([Source](https://www.antler.co/portfolio)) and GfS India 2026 ([Source](https://analyticsindiamag.com/ai-news/google-picks-20-ai-startups-for-india-accelerator-from-2500-applications))
  - Synthium: Antler ([Source](https://www.antler.co/portfolio)) and GfS Southeast Asia 2026 ([Source](https://startup.google.com/programs/accelerator/southeast-asia/))
  - TruBuild: Antler MENAP ([Source](https://www.antler.co/portfolio)) and GfS MENA-T June 2026 ([Source](https://cloud.google.com/blog/topics/startups/meet-the-newest-cohort-of-our-mena-t-startup-accelerator))
  - Enkel: Antler Nordics ([Source](https://www.antler.co/portfolio)) and GfS AI for Energy Europe 2025 ([Source](https://blog.google/company-news/outreach-and-initiatives/entrepreneurs/google-for-startups-ai-energy-accelerator/))
  - MyWonder and Aignosis: Antler India ([Source](https://www.antler.co/portfolio)) and GfS AI First India 2025 ([Source](https://blog.google/intl/en-in/company-news/announcing-the-next-cohort-of-google-for-startups-accelerator-ai-first-in-india/))
  - Source.dev: Seedcamp ([Source](https://seedcamp.com/companies/)) and GfS AI First UK 2025 ([Source](https://cloud.google.com/blog/topics/startups/announcing-the-first-cohort-of-the-google-for-startups-accelerator))
  - Eversettled and Uncovr: EF ([Source](https://www.joinef.com/companies/)) and Seedcamp ([Source](https://seedcamp.com/companies/))

### Inferences
- **Regional summary (my categories, all programs):**
  - **UK and Europe (EF London/Paris, Seedcamp, Antler Europe/Nordics, GfS Europe):** vertical AI, healthcare and biotech, a rising defense, space and security cluster, and energy-grid software.
  - **India (EF Bangalore, Surge, Antler India, GfS India):** developer tools and infrastructure, fintech, consumer and D2C brands, and vernacular or voice AI.
  - **US (EF SF/NY, Antler US, GfS NA):** B2B and vertical AI, AI infrastructure, and grid and energy (GfS).
  - **Southeast Asia and ANZ (Antler SEA/AU, GfS SEA/ANZ, Surge):** SME credit and fintech, AI infrastructure, robotics data, and health.
  - **MENA (Antler MENAP, Sanabil, GfS MENA-T):** fintech, commerce, construction and proptech, regulated-sector AI, and restaurant procurement.
  - **Africa (GfS Africa/SA, Plug and Play Visa Africa, Antler East Africa):** fintech and payments, agritech, and health.
- **Startups stack programs:** the overlap list shows startups taking an equity-free Google program alongside or after an equity accelerator. Google's cohorts often draw from other programs' portfolios.

### Gaps
- Category and AI labels are my own rule-based assignments. They are not sourced from the programs, and a spot check suggests about 10–15% are debatable.
- Notability here is based on publicly tagged last round (Antler), funding disclosed in cohort articles (Inc42), or thematic significance. No systematic funding or traction data was collected.
