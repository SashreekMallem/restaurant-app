# HeyCuey (Cuey) fundraising mechanics: raising a first round for a solo-founder dev-tool / AI-agent-tooling startup, Dec 2026 – 2027

Research date: 2026-12-04. Window: 2025–2026. Older material is labelled **[BACKGROUND]**.

**The case.** Cuey is a free-beta macOS app (Apple silicon, activation key by email). It listens to calls on-device with no bot, spots questions aimed at the user, and hands them to the user's own coding agent (Claude Code, Cursor, Codex, Copilot, Gemini), which answers privately in a notch overlay. It runs no AI cloud of its own and has no public pricing. It went public around 28 Nov – 1 Dec 2026 (DMG dated Nov 28; legal pages effective Nov 30 / Dec 1). It shows no public traction, team or entity name. Its roadmap is "a meeting for your team's agents." Details and sources are in `heycuey_profile.md`.

**How this note relates to the sibling notes.** It builds on them and does not repeat them. Those files were not modified.
- `fit_and_pitch.md`: accelerator terms and deadlines (YC, speedrun, Techstars, Antler, PearX, Neo), YC application questions, the 1-minute video, and rejection reasons.
- `competitors.md`: competitor pricing, comparables' funding, and category investors.
- `solo_founder_and_ai_moat.md`: solo-founder acceptance rates, and the wrapper/moat debate.

Where a fact comes from one of those files, it is marked **[SIBLING]**, and the original URL is cited.

**Labels**
- **[SAY]**: what an investor, program or founder states.
- **[DATA]**: counts or statistics, with the data source named.
- **[TESTIMONY]**: a founder's own account.
- **[BACKGROUND]**: pre-2025 material.
- **Inferences** are mine and each carries a confidence level.

**Method and access limits**
- Carta's own pages (carta.com/data/...) returned HTTP 403 to the fetch tool, so Carta figures are taken from search-result excerpts of Carta pages or from named secondary write-ups. Each is flagged.
- The Q3 2026 PitchBook-NVCA Venture Monitor PDF was downloaded to `/tmp/claude-0/s/115388395357/scratchpad/fundraising/raw/nvca/` and its chart values were read from the extracted text.
- No investor contact details were collected.

---

## Q1. Round size and terms: pre-seed and seed sizes, SAFE caps and dilution (2025–2026); YC vs non-accelerator caps; what a solo-founder pre-seed looks like

### Takeaway
- **SAFEs are the default.** About 93% of US pre-seed rounds were SAFEs in Q2 2026, and post-money capped SAFEs are standard.
- **Pre-seed caps by round size (Carta):**
  - about $10–11M post-money for a $1M raise;
  - about $12–13M for $2M;
  - about $15–20M for $3M;
  - $40M median for $2.5M+ rounds in Q3 2026, up from $30M a year earlier.
- **Seed (PitchBook, 2026 through Q3):**
  - all sectors: median deal $3.0M at an $18.3M pre-money;
  - AI companies: median deal $4.5M at a $21.0M pre-money.
- **YC companies price far above that at Demo Day.** An investor's recap puts the W26 "default" round at $4M on $40M post, against $2M on $20M in W23.
- **Typical founder dilution** is roughly 10% for a non-YC $1M pre-seed. Via YC it is about 18% (7% fixed, the MFN converting at about 1%, then about 10% for the Demo Day round).
- **Solo founders** start about 36% of new companies but take a much smaller share of rounds and dollars.

### Cited Findings

**Instrument and structure (Carta, via search excerpts of Carta pages; pages returned 403)**
- [DATA, Carta] "In Q2 2026, 93% of all pre-seed rounds were structured as SAFEs," and about 91% of SAFEs on Carta that quarter were post-money SAFEs. In H1 2026, 94% of post-money SAFEs carried a valuation cap. — [Carta, "In the pre-seed market, valuation caps on new SAFEs keep getting bigger" (Q2 2026)](https://carta.com/data/safe-valuation-caps-q2-2026/); [Carta State of Pre-Seed Q3 2026](https://carta.com/data/state-of-pre-seed-q3-2026/) (search excerpts)
- [DATA, Carta] In 2025, US startups on Carta raised $10.4B across 50,316 SAFEs and convertible notes. — [Carta State of Pre-Seed 2025 in review](https://carta.com/data/state-of-pre-seed-2025/) (search excerpt)
- [DATA, Carta] The middle bracket is shrinking: rounds of $1M–$2.5M were 24% of pre-seed rounds in Q1 2023 but 18% in Q1 2026. — [Carta State of Pre-Seed Q1 2026](https://carta.com/data/state-of-pre-seed-q1-2026/) (search excerpt)

**Pre-seed valuation caps by round size**
- [DATA, Carta / Peter Walker, 13 Aug 2025] Median post-money SAFE caps: "Raising $1M? Median is $10M-$11M valuation cap. Raising $2M? $12M-$13M." About $15M–$20M for $3M. Walker adds that "most all of these have revenue before these rounds." — [Carta, "Pre-Revenue Pre-Seed Startups Are Not Raising at Wild Valuations"](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/) (search excerpt)
- [DATA, Carta] Full-year 2025 medians: about $10M for $250K–$1M rounds and about $15M for $1M–$2.5M rounds. — [Carta State of Pre-Seed 2025 in review](https://carta.com/data/state-of-pre-seed-2025-full-report/) (search excerpt; also repeated by secondary guides such as [Seedforge](https://seedforge.com/blog/how-much-to-raise-in-your-pre-seed-round-2026-guide))
- [DATA, Carta] Q2 2025: for SAFE rounds under $250K, "the median valuation cap is now $7.5 million, up from $6.5 million last quarter." Carta links the rise to AI. — [Carta State of Pre-Seed Q2 2025](https://carta.com/data/state-of-pre-seed-q2-2025/) (search excerpt)
- [DATA, Carta] Large pre-seed rounds:
  - Q2 2026: "On SAFEs larger than $2.5 million, the median valuation cap was $35 million in Q2 2026, up 40% year over year." — [Carta Q2 2026 SAFE caps](https://carta.com/data/safe-valuation-caps-q2-2026/) (search excerpt)
  - Q3 2026: "The median val cap on a $2.5 million or larger deal rose 33% from $30 million in Q3 2025 to $40 million in Q3 2026." The median post-money cap rose year over year in every size tier. — [Carta State of Pre-Seed Q3 2026](https://carta.com/data/state-of-pre-seed-q3-2026/) (search excerpt)
- [DATA, Carta] Caps are dispersed: 90th-percentile caps have run 2.5x–3.5x the medians. For a $1M round, caps ranged from about $6M to $16M ("There Is No Correct Valuation Cap", April 2026). — [Carta 2026 SAFE caps analysis](https://carta.com/data/safe-valuation-caps-q2-2026/); [Carta, "There Is No Correct Valuation Cap for Early Fundraising"](https://carta.com/data/linkedin-no-right-valuation-cap-early-fundraise/) (both search excerpts)
- **Conflict:** secondary blogs give Q2 2026 figures for the $1M–$2.5M bracket of $15M in one source and $18M in another. I could not verify either against Carta. — [waveup](https://waveup.com/blog/seed-round-benchmarks/); [finrofca](https://www.finrofca.com/news/safe-valuation-caps-2026)

**Seed rounds, all sectors and AI (PitchBook-NVCA, data as of 30 Sep 2026)**
- [DATA, PitchBook-NVCA Q3 2026 Venture Monitor, chart values]
  - Median US seed **pre-money** was $16.0M in 2025 and **$18.3M in 2026 YTD**.
  - Median seed **deal value** was $3.4M in 2025 and **$3.0M in 2026**. The chart is titled "Median deal value continues to rise across all series except for seed."
  - Series A: pre-money $48.1M → $60.3M; deal value $13.7M → $17.4M.
  — [Q3 2026 PitchBook-NVCA Venture Monitor (PDF)](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)
- [DATA, same] AI companies only:
  - Median AI seed deal value: $4.0M (2025) → **$4.5M (2026)**.
  - Median AI seed pre-money: $17.5M → **$21.0M**.
  - AI Series A: deal $15.0M → $20.0M; pre-money $58.0M → $78.0M.
  — [Venture Monitor PDF](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)
- [DATA, same] AI took 82.7% of 2026 US deal value and 44.9% of Q3 deal count. Through Q3 2026, $34.3B went into an estimated 8,625 first-time financings, already above 2021's full-year record of 8,507. — [Venture Monitor PDF](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)
- [SAY, J.P. Morgan commentary inside the Venture Monitor] "Many investors are cautious about durable intellectual property differentiation and defensible moats in the application layer, especially as foundational model providers continue to build out their product sets." VCs are "shifting focus to infrastructure and orchestration-layer companies." Many keep "a barbell approach: maintaining a broader appetite for seed deals while doubling down as proof points (and annual recurring revenue) materialize." — [Venture Monitor PDF](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)

**Seed rounds (Carta Q3 2026, via SaaStr's write-up; Carta page 403)**
- [DATA, Carta via SaaStr]
  - Q3 2026 had 426 seed rounds, down 27% year over year, which Carta calls the lowest since at least 2023. Seed dollars were $4.1B, up 21%.
  - The 2026 median seed "valuation" was $19.7M. SaaStr does not say whether this is pre- or post-money.
  - About 1 in 4 seed rounds is a bridge.
  - The median seed-to-Series A gap was 664 days in Q3 2026, down from a peak of 869.
  - 18.7% of 2024 seed companies raised a Series A within seven quarters, against 13.1% of the 2022 cohort.
  - The Series A median valuation was $63.3M.
  — [SaaStr, "5 Interesting Learnings from Carta's Q3 2026 Data"](https://www.saastr.com/5-interesting-learnings-from-cartas-q3-2026-data-100b-raised-in-six-months-21-fewer-deals-and-1-in-3-series-a-rounds-is-a-bridge/)
- **Conflict:** Carta's seed benchmark page is titled with a Q1 2023 – Q3 2026 median post-money of about $19.6M and pre-money of $15.0M. That suggests the $19.7M headline may be post-money. PitchBook's $18.3M is explicitly pre-money. The two datasets differ, so don't mix them. — [Carta seed benchmarking](https://carta.com/data/explore/round-benchmarking/seed/?stages=seed&startQuarter=Q1+2023&endQuarter=Q3+2026) (search excerpt)
- [DATA, AngelList, H1 2025] More than 40% of AngelList deals went to AI startups in H1 2025, nearly double 2024's 21%. Median pre-seed and seed valuations held flat while Series A and B rose. This comes from a search summary; I did not read the PDF. — [AngelList State of Venture H1 2025](https://angellist.com/blog/the-state-of-u-s-early-stage-venture-and-startups-h1-25)

**What investors are pricing right now (named VCs, 2026)**
- [SAY, TechCrunch, 31 Mar 2026] Quoted figures and views:
  - Realm's founder: "it's pretty typical" to see a $10M seed at $40–45M post, "especially for AI companies." (Realm itself raised $5M at $25M post in 2024.)
  - Vermilion's Ashley Smith: at YC's March 2026 Demo Day some companies asked for "$5M at a $40M post-money." Investors are pricing rounds "years ahead of traction."
  - MaC Ventures: its last two seed cheques were $3M–$4M at $25M and $30M post, and both companies had over $2M in revenue.
  - Patron's Amber Atherton: "AI has raised the bar that much higher for founders to have a live product with users and revenue straight out of the gate."
  - Work-Bench's Jonathan Lehr: "Less room for experimentation, less tolerance for pivots."
  — [TechCrunch](https://techcrunch.com/2026/03/31/its-not-your-imagination-ai-seed-startups-are-commanding-higher-valuations)

**YC terms and Demo Day pricing**
- [SAY, YC] "$125,000 on a post-money safe for 7%" plus "$375,000 on an uncapped safe with a Most Favored Nation ('MFN') provision."
  - The MFN SAFE "will automatically convert in the priced round on the terms of the lowest cap SAFE (or other most favorable terms, such as a discount)." It covers SAFEs "issued between the specific MFN start date (around the start of the batch) and the priced round."
  - YC's own example: a $15M post-money cap converts the $375K to 2.5%.
  - YC also has a participation right in later rounds.
  — [YC Deal](https://www.ycombinator.com/deal)
- [SAY, YC FAQ] "Each YC batch has many companies who have already raised over $1M." Also: "A large percentage of each batch has already raised money at a higher valuation than is implied by the YC investment." You do not need to incorporate before applying. — [YC FAQ](https://www.ycombinator.com/faq)
- [DATA/SAY, investor recap; Lobster Capital invests in YC companies; 28 Mar 2026] Batch figures:
  - "The default YC round this batch [W26] is $4M on $40M post-money." In W23, "it was $2M on $20M."
  - "Roughly 10 companies raising at $100M post."
  - "70% of the batch applied with zero revenue."
  - "The average weekly growth across ~200 companies is 14%," attributed to Garry Tan.
  - The $4M/$40M default figure has no cited source in the post.
  — [Lobster Capital Substack](https://lobstercap.substack.com/p/ycs-record-breaking-w26-demo-day)
- [DATA, TechCrunch, 18 Jun 2026, unnamed VCs] At YC's Spring 2026 Demo Day, "some of them commanded valuations of over $175 million." 9 Mothers was reportedly valued at "upward of $200 million." Investors were "clearly willing to pay a premium for proven, repeat founders." — [TechCrunch](https://techcrunch.com/2026/06/18/the-11-standout-startups-from-ycs-demo-day-according-to-vcs/)
- [SAY, YC partner Tom Blomfield; 20VC, 13 May 2024, BACKGROUND] Advice to YC founders:
  - Founders are "giving away 25 or 30% of their company at seed that's too much."
  - The typical outcome is roughly $1.5–2M at $15–20M (about 10% dilution), though a top lead may reasonably ask for 15–20%.
  - "Raising less early is probably best for most companies."
  — [20VC summary (auto-captions)](https://rosetta.to/u/20vc/tom-blomfield-do-the-best-all-raise-pre-demo-day-yc-s-fundraising-advice-to-star)
- [SAY, YC, 2016, BACKGROUND] Ralston: "most rounds will require up to 20% dilution and you should try to avoid more than 25%." At the time, "Seed valuations tend to range from $2mm-$10mm." — [YC, A Guide to Seed Fundraising](https://www.ycombinator.com/blog/how-to-raise-a-seed-round/)

**Other accelerator terms** (for comparing implied pricing) [SIBLING]
- speedrun: "$500K for 10% upfront on a SAFE," plus up to $500K more in the next qualifying round ($2M+) within 18 months. — [speedrun FAQ](https://speedrun.a16z.com/faq)
- Techstars: $220K ($200K uncapped MFN SAFE plus $20K for 5%). Neo: $750K uncapped. PearX: $500K–$2M targeting about 7%. — sources in `fit_and_pitch.md` Q1

**Solo-founder rounds**
- [DATA, Carta] Solo-founder shares:
  - About 36% of startups founded on Carta in 2025 were solo-led, up from 31% in 2024 (2026 Founder Ownership Report).
  - Startups with solo founders "raised just 20% of rounds last year."
  - Of 2024-founded startups that had raised capital, about 17% had a solo founder.
  - Solo founders received only 14.7% of 2024 priced-round cash (Solo Founders Report 2025).
  — [Carta Founder Ownership 2026](https://carta.com/data/founder-ownership-2026/); [Carta Solo Founders Report 2025](https://carta.com/data/solo-founders-report) (search excerpts; the two reports use different samples)
- [DATA, solo-founder AI-tooling example] Supermemory raised a $2.6M seed (TechCrunch, 6 Oct 2025), led by Susa Ventures, Browder Capital and SF1.vc. Angels included Cloudflare CTO Dane Knecht, Google's Jeff Dean, Logan Kilpatrick and Sentry founder David Cramer. Only the founder, Dhravya Shah, is named. The founder's own post calls it a $3M pre-seed, so the amount and label conflict. — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/); [Supermemory blog](https://supermemory.ai/blog/supermemory-raises-3-million-and-building-the-best-memory-engine-for-llms)
- [SIBLING] Memoir (YC X26) is a solo founder in Cuey's direct category; no funding beyond YC is public. — [YC Memoir](https://www.ycombinator.com/companies/memoir)

### Inferences
- **(High confidence) Implied prices of each route.** These are my arithmetic on the terms above.

| Route | What you get | Implied price or dilution |
|---|---|---|
| YC | $125K for 7% | About $1.8M post-money |
| YC MFN at a $40M Demo Day cap | $375K | About 0.9% |
| YC MFN at a $20M cap | $375K | About 1.9% |
| speedrun | $500K for 10% | $5M post-money |
| W26 "default" Demo Day round | $4M on $40M post | 10% |
| PitchBook 2026 median seed, all sectors | $3.0M on $18.3M pre | About 14% |
| PitchBook 2026 median seed, AI | $4.5M on $21.0M pre | About 18% |

  - Post-money SAFEs stack on the founder. A YC company that raises the W26 default ends Demo Day about 18% diluted (7 + ~0.9 + 10), before an option pool.
  - A non-accelerator $1M pre-seed at a $10M cap costs 10%.
- **(Medium-high confidence) A realistic first round for Cuey today (no public traction, solo, Mac-only, launched a week ago).** Carta's medians and Walker's note that most such rounds "have revenue" both point to the same range:
  - A $500K–$1.5M angel/pre-seed round on a post-money SAFE.
  - A cap of about $8–15M, nearer the low end without usage data.
  - Caps of $20M+ before any traction are 90th-percentile outcomes in Carta's spread.
- **(Medium confidence) YC Demo Day caps of $20–40M+ are a different market.** They reflect YC's signal, the 2026 batch growth of 14% a week, and auction dynamics. Cuey should not anchor on them unless it is in a batch.
- **(Medium confidence) The 2026 seed market is "fewer, bigger rounds."** Carta's seed count fell 27% year over year while dollars rose 21%, and JPM/PitchBook report scepticism about application-layer moats. For a solo founder whose product sits on other companies' agents, investors will want usage proof before the seed, not just a demo.

### Gaps
- I could not read Carta's Q3 2026 pre-seed report directly (403), so the $250K–$1M and $1M–$2.5M bracket medians for Q2/Q3 2026 are unverified. Secondary figures conflict ($15M vs $18M).
- I found no 2025–26 Pulley publication with SAFE cap data. The search returned only Carta results.
- No official YC data on Demo Day caps exists. The $4M/$40M "default" is one investor's unsourced statement, and the TechCrunch $175M+ figures come from unnamed VCs.
- No dataset splits pre-seed caps by solo vs multi-founder, or dev tools vs other sectors.

---

## Q2. Metrics bar: what comparable dev-tool and AI-productivity companies showed, and what investors say the key metrics are

### Takeaway
- **What got comparables funded was usage slope.** Examples:
  - Granola: 10% weekly growth.
  - YC W26: 14% average weekly growth.
  - OpenWhispr: 10K DAU, +30% MoM and $120K ARR at speedrun.
  - Conductor: 10x user growth plus dozens of engineers each at Google, Meta and others.
  - Paradev: 11K GitHub stars in 5 months.
  - Cline: 2.7M installs.
  - Circleback: thousands of paying customers, cash-flow positive.
- **Investors' named metrics for AI and prosumer tools:**
  - retention rebased after the "tourist" churn (a16z's M3 and M12/M3);
  - weekly active usage of the core action;
  - free-to-paid conversion (3–5% good, 8–12% great for freemium);
  - team expansion and named-company adoption, the bottoms-up enterprise signal;
  - stars and waitlists as a weak, discounted signal.
- **For Cuey**, the core numbers are:
  - weekly active engineers;
  - meetings per user per week;
  - questions routed and answered per meeting;
  - W4 retention;
  - companies with three or more users.

### Cited Findings

**What comparables showed when they raised** [mostly SIBLING; company-reported]

| Company | Round | Proof shown | Source |
|---|---|---|---|
| Granola | $43M Series B (May 2025) | "10% every week since launch"; word of mouth among VCs and founders | [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features) |
| Circleback (YC W24) | $2.5M seed | "thousands of paying customers", cash-flow positive (Nov 2024) | [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/) |
| OpenWhispr (speedrun SR007) | speedrun | "10,00+ [sic] daily active users, growing 30% MoM, and $120K+ in ARR, growing 25% MoM" | [speedrun](https://speedrun.a16z.com/companies/openwhispr) |
| Conductor (YC S24) | $22M Series A (30 Mar 2026) | "enormous user growth (10x since January)"; Google, Meta, Hubspot, Ramp, Datadog, Amazon, Spotify and others "all have dozens of engineers using Conductor" | [Conductor blog](https://www.conductor.build/blog/series-a) |
| Paradev (YC X26) | $11.5M seed (Oct 2026) | 11,000+ GitHub stars and 75+ contributors in five months; used at Wix, DoorDash, Netflix | [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/) |
| Cline | $32M seed + Series A (31 Jul 2025) | ~2.7M installs, ~48K GitHub stars, 20K Discord; named by SAP and Samsung | [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust) |
| Supermemory | $2.6M seed (Oct 2025) | Named customers (Cluely, Composio's Rube, Montra, Scira); no usage numbers | [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/) |
| NanoClaw | $12M seed (May 2026) | "many thousands of people using"; "under six weeks from committing the first lines of code to a term sheet" | [TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/) |
| Metorial (YC F25, accepted after an S25 rejection) | YC | 0 → 350 early-access devs; GitHub stars ~700 → 2.6K; inbound enterprise ask | [Metorial](https://metorial.com/blog/open-sourcing-the-yc-application) [SIBLING] |
| Cluely | $5.3M seed, then $15M A (2025) | Viral distribution; subscription revenue "within a few weeks of launch" | [a16z](https://a16z.com/announcement/investing-in-cluely/) [SIBLING] |

- [DATA, investor recap citing Garry Tan] YC W26: average weekly growth of about 14% across about 200 companies, "70% of the batch applied with zero revenue," and 14 companies at $1M+ ARR at Demo Day. — [Lobster Capital](https://lobstercap.substack.com/p/ycs-record-breaking-w26-demo-day)

**What investors say to measure: AI and prosumer retention**
- [SAY, a16z Growth, Santiago Rodriguez and Alex Immerman, 10 Sep 2025]
  - M3 is the "true" customer base after "AI tourists" churn. M12/M3 measures how surviving customers perform over the first year.
  - Strong M12/M3 is a "leading indicator to >100% long term net dollar retention."
  - The benchmark values are only in an image I could not read. The dataset is "dozens of AI companies… with more than $1M of ARR."
  — [a16z, AI retention benchmarks](https://a16z.com/ai-retention-benchmarks/)
- [SAY, a16z, Sep 2025, search summary] For consumer subscriptions, 30–40% user and revenue retention at the end of year 1 was considered "best in class." The fastest-growing consumer AI companies see revenue retention above 100%. — [a16z, "The Cinderella 'Glass Slipper' Effect"](https://a16z.com/the-cinderella-glass-slipper-effect-retention-rules-in-the-ai-era/) (search summary)
- [SAY, a16z, Dec 2025, search summary] D30 retention is above 30% for top consumer apps. — [a16z State of Consumer AI 2025](https://a16z.com/state-of-consumer-ai-2025-product-hits-misses-and-whats-next/) (search summary)
- [DATA, a16z, Olivia Moore and Marc Andrusko, 6 Jun 2025]
  - The median enterprise AI startup "reached more than $2 million in ARR in its first year"; the median consumer AI startup reached $4.2M. The pre-AI best-in-class benchmark was $1M.
  - Enterprise companies raised a Series A "just nine months post-monetization," and consumer companies "within eight months."
  — [a16z, revenue benchmarks for AI apps](https://a16z.com/revenue-benchmarks-ai-apps/)
- [SAY, speedrun reviewers] Josh Lu: "traction is number one, two, and three." Also: "If your D30 is 80%, you're either measuring it wrong or you're not being truthful." Do not claim PMF from 100 users. Waitlists, LOIs and a viral "sizzle reel" count as early signals. — [speedrun Substack](https://speedrun.substack.com/p/sr005-apps-reviewed-the-3-signals-that-get-startups-in) [SIBLING]

**What investors say to measure: free-to-paid conversion**
- [DATA, Kyle Poyar with ChartMogul and ProductLed, 2026 edition, ~200 self-serve products]
  - "Freemium… Good = 3-5%… Great = 8-12%." Great conversion is up compared with 2023.
  - Conversion is higher for AI products. Free trials that require a credit card convert at about 30%.
  - The sample was 55% SaaS, 30% hybrid AI/SaaS and only 9% AI-native.
  — [Kyle Poyar note](https://substack.com/@kylepoyar/note/c-209940962); [ChartMogul SaaS Conversion Report](https://chartmogul.com/reports/saas-conversion-report/) (search summaries)
- [TESTIMONY, Growth Unhinged, 8 Jan 2025] Navattic went from 5% activation and 1% free-to-paid to about 33% activation and 5% conversion after onboarding work. — [Growth Unhinged](https://www.growthunhinged.com/p/our-first-try-at-plg-nearly-failed) (search summary)

**What investors say to measure: dev-tool and open-source signals [BACKGROUND, 2023]**
- [DATA, Redpoint's Jordan Segall, 1 Feb 2023; 80 dev-tool companies]
  - Median GitHub stars at seed: 2,850. At Series A: 4,980.
  - Median contributors: 25 at seed, 50 at Series A.
  - Average star growth from seed to A was 7.9% a month; about 10% a month is "best-in-class."
  - At least 49 of 69 seed companies had no revenue.
  - Stars are like a resume: they get you noticed but "won't land you the role." At Series A, "it is imperative to have design partners in place."
  — [Segall, "So How Many Stars Is Enough?"](https://jordansegall.substack.com/p/so-how-many-stars-is-enough-a-data)
- [SAY, secondary guides; treat as low reliability] Several 2025–26 guides say devtools investors discount stars and Discord size. They name weekly active developers and weekly active teams as the gold-standard metrics. One cites boldstart data of about 30% D7 and 23% D28 median dev-tool retention; I could not trace it to a boldstart primary source. — [qcgrowth](https://www.qcgrowth.com/blog/gtm-for-devtools-at-pre-seed); [Peerlist on fake GitHub stars](https://peerlist.io/saxenashikhil/articles/inside-githubs-fake-star-economy)

**What investors say to measure: growth rate [BACKGROUND]**
- [SAY, Paul Graham, YC-era advice] Aim for about 5–7% week-over-week growth; 10% is exceptional. Revenue is the best growth metric. — as summarised by [TechCrunch 2016](https://techcrunch.com/2016/12/18/growth-as-a-false-signal-in-y-combinator-startups/?ncid=rss)

**What investors say to measure: bottoms-up enterprise signals**
- [SAY, a16z, Kimberly Tan, 8 Apr 2026]
  - "Coding is the dominant use case for AI by nearly an order of magnitude."
  - "Engineers also tend to be early adopters who demand the best-of-breed tools… it's easier for them to simply find the best tool and adopt it without getting bogged down."
  - "29% of the Fortune 500 and ~19% of the Global 2000" are live, paying customers of a leading AI startup.
  — [a16z, "Where Enterprises are Actually Adopting AI"](https://a16z.com/where-enterprises-are-actually-adopting-ai/)
- [SAY, a16z CIO survey, 10 Jun 2025] "Procurement now mirrors traditional software buying." Bottoms-up adoption still meets a formal buying process at scale. — [a16z, How 100 Enterprise CIOs Are Building and Buying Gen AI in 2025](https://a16z.com/ai-enterprise-2025/)

**Cuey-specific measurement constraint** [SIBLING]
- Cuey's privacy policy says: "No analytics, cookies, crash reporting or ads. Usage counts are off unless you turn them on." Activation renews "about once a day." — [Cuey Privacy Policy](https://www.heycuey.com/privacy); [Cuey Terms §3](https://www.heycuey.com/terms)

### Inferences
- **(High confidence) A minimum metrics pack for a Cuey pre-seed or YC application, in priority order:**
  1. **Weekly active engineers**, defined as people with at least one meeting captured, or at least one hold-to-talk query, per week. The daily licence check-in gives a privacy-preserving DAU/WAU count without content telemetry.
  2. **Week-over-week growth** of that number. The 2026 YC reference is 14% a week for the batch average; PG's background bar is 5–7%.
  3. **W1/W4 cohort retention.** Use a16z's M3 logic, rebased after the first week of "try it once" users.
  4. **Engagement depth:** meetings per active user per week, and questions routed and answered (or "Answer this" taps) per meeting.
  5. **Team signal:** the number of companies with three or more active engineers, plus any engineering manager asking for a team plan. This is the bottoms-up-to-enterprise proof Conductor used ("dozens of engineers" at named companies).
  6. **Demand:** key requests and the requested-to-activated rate, given the email-gated beta.
  7. **Willingness to pay:** pre-orders, paid design partners, or a paywall test.
- **(Medium-high confidence) Rough bars for Cuey's raise**, extrapolated from the comparables (not a published threshold):
  - An **angel round** is credible with a few hundred weekly active engineers growing at least 5–10% a week, W4 retention well above the "tourist" level, and two or three companies with multiple users.
  - A **priced seed or a top-quartile YC Demo Day round** would more likely need thousands of WAU or early ARR, comparable to OpenWhispr's 10K DAU and $120K ARR at speedrun.
- **(Medium confidence) Investors will read Cuey's opt-in-only usage telemetry as a measurement risk** unless the founder shows opt-in rates and licence check-in data. Turning privacy into a metric, for example "x% of users opted into usage counts," can be part of the story.
- **(Medium confidence) GitHub stars do not apply directly.** Cuey is closed-source. Substitute download-to-activation and key-request funnels. Open-sourcing a component, such as the meeting-memory MCP server, is the only way to generate a star signal like Paradev's or Cline's.

### Gaps
- a16z's M12/M3 benchmark values sit in an image I could not read. The consumer-retention figures (30–40% at year 1; D30 above 30%) come from search summaries of a16z pages.
- I found no primary 2025–26 source (a16z, Heavybit, boldstart, Amplify) that publishes numeric D7/D30 retention or activation bars specifically for developer tools. The boldstart figures are third-hand.
- No comparable disclosed metrics *at pre-seed*. Most figures above are seed or Series A, or accelerator-page claims.

---

## Q3. Monetization for a "bring your own agent" product: how comparables price, what investors find credible with near-zero inference cost, and how bottoms-up tools reach enterprise

### Takeaway
- **Comparables price at roughly $10–35 per user per month** with free tiers. Cuey-like Stuart charges $29 and $79; Memory Store charges $150 per team member. Details are in the sibling `competitors.md`.
- **The closest BYO-compute precedent is Cline.** Its open-source agent is free and bring-your-own-key ("inference cannot be the business model"). It monetizes through **Cline Teams**: organization management, centralized billing, usage tracking, access controls and audit logs. On that, it raised $32M from Emergence and Pace.
- **Investors in 2025–26 favour hybrid pricing over pure seats** (hybrid rose from 27% to 41% of companies; seats fell from 21% to 15%). They warn that copilots that only "advise" carry "soft ROI."
- **Near-zero inference cost is credible** as a gross-margin and free-tier advantage. AI apps typically run 50–60% gross margins against 80–90% for SaaS. It is not a pricing story on its own.
- **Cuey's credible package**, per my inference:
  - free individual tier;
  - Pro around $15–30 a month;
  - Team/Enterprise priced on controls (SSO, admin, retention, audit, on-device compliance attestations) and team meeting memory.

### Cited Findings

**Price anchors from comparables** [SIBLING; read on pricing pages 2026-12-04]
- **Stuart for Mac** (closest product): Free; Pro $29/mo; Max $79/mo, with allowance-based answers. — [stuartdesk.com](https://www.stuartdesk.com/)
- **Granola:** Basic $0; Business $14/user/mo; Enterprise $35/user/mo. MCP on all plans. — [Granola pricing](https://www.granola.ai/pricing)
- **Circleback** (YC W24): Free; Pro $15/user/mo; Business $25; Enterprise $35. "API, MCP, and CLI access" even on Free. — [Circleback pricing](https://circleback.ai/pricing)
- **Wispr Flow:** Pro $15/mo ($12 annual); Growth $23–33/seat. — [Wispr pricing](https://wisprflow.ai/pricing)
- **Aqua Voice:** Pro $10; Max $19; Business $19/seat (annual). — [Aqua pricing](https://aquavoice.com/pricing)
- **Memory Store** (YC X26; team memory for agents): "$150 per team member a month." — [mem.store](https://mem.store/)
- **Cluely:** Pro $24.99 on a holiday sale (regular $66.99); "Pro + Undetectability" $129.99 on sale. — [Cluely pricing](https://cluely.com/pricing)
- **Notch approval apps:** free or open source, or about $9.99/mo (Pushary Isle). — see `competitors.md`

**Bring-your-own-key / bring-your-own-agent precedent: Cline**
- [SAY/DATA, Cline, 31 Jul 2025] Funding: "$32M combined Series A and Seed." Leads: Emergence Capital and Pace Capital, with 1984 Ventures, Essence VC and Cox Exponential.
- Monetization:
  - Users bring their own keys and pay model providers directly, with "no markup."
  - Founder Saoud Rizwan: "inference cannot be the business model."
  - Cline Teams adds organization management, centralized billing, usage tracking, access controls and audit logs. Self-hosted options are planned.
- Why enterprises buy:
  - Security teams can audit the code.
  - Code stays under the customer's control with its own API keys.
  - It fits "Zero Trust organizations that cannot pass compliance review with tools that route code through external servers."
- Source: [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)
- [DATA, secondary] Cline later reported 5M+ installs (Jan 2026) and 8M+ (Aug 2026). — [search summary of later reports](https://sacra.com/c/cline)

**Investor guidance on AI pricing (2025–2026)**
- [SAY/DATA, Bessemer, "The AI Pricing and Monetization Playbook," 10 Feb 2026]
  - AI companies "see 50-60% gross margins vs. 80-90% for SaaS."
  - "Hybrid models (base subscription + usage/outcome tiers) win when you're uncertain."
  - Copilots are typically priced per seat or by consumption. Copilots that only advise risk "soft ROI" and weaker willingness to pay.
  - Agents are priced on ROI, "decoupling output from human headcount."
  - "Test value early, price boldly." If buyers say "sold" immediately, you're "probably too cheap."
  - Supermaven's Jacob Jackson: "The right way to price is relative to the value being delivered."
  — [BVP Atlas](https://www.bvp.com/atlas/the-ai-pricing-and-monetization-playbook)
- [DATA, Kyle Poyar, 2025 State of B2B Monetization; 240+ software and AI companies, Apr–May 2025]
  - "Seat-based pricing is down from 21% to 15%." Flat-fee fell from 29% to 22%.
  - "Hybrid pricing is up from 27% to 41%."
  - "Outcome-based pricing is only 5 percent of primary models today, but 25 percent expect it by 2028."
  - Growth Unhinged says a 2026 refresh exists; I did not read it.
  — [Growth Unhinged](https://www.growthunhinged.com/p/2025-state-of-b2b-monetization)
- [SAY, Bain] Outcome-based pricing has found a real home mainly in customer support. Many "usage" models are "structurally capacity models." — [Bain](https://www.bain.com/insights/ai-pricing-a-reality-check-on-effort-usage-and-outcomes/) (search summary)

**Bottoms-up to enterprise: evidence from comparables**
- [DATA, SIBLING] Granola went from individual notepad to "enterprise AI app." Its enterprise customers include Vanta, Gusto, Asana, Cursor, Lovable and Mistral. It launched MCP plus personal and enterprise APIs because "AI meeting notes are becoming a commodity." — [TechCrunch, 25 Mar 2026](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
- [DATA] Conductor's Series A story was multi-engineer usage inside large companies: "dozens of engineers" each at Google, Meta, Hubspot, Datadog, Amazon and others. — [Conductor blog](https://www.conductor.build/blog/series-a)
- [DATA, GitHub Octoverse 2026, data Oct 2025 – Sep 2026, published 28 Oct 2026]
  - 61% of Copilot users used more than one model in September 2026.
  - Paying Copilot users used 47 distinct models in September, up from 29 in May.
  This supports a neutral, multi-agent layer. — [GitHub blog](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- [DATA, a16z CIO survey, Jun 2025] "37% of respondents are now using 5 or more models as opposed to 29% last year." — [a16z](https://a16z.com/ai-enterprise-2025/)

### Inferences
- **(High confidence) Cuey's cost structure is a margin argument, not a price argument.** With no LLM inference and on-device speech, Cuey's marginal cost is mostly licence servers and relay. It can run a generous free tier and still show SaaS-like gross margins, which Bessemer says AI apps rarely reach (50–60%). Investors will still ask what customers pay *for*, because Cuey's answers are produced by an agent the user already pays Anthropic, OpenAI or Cursor for.
- **(Medium-high confidence) A pricing story investors are likely to find credible**, modelled on Cline's split between a free BYO core and paid controls, plus the notetaker price band:
  - **Free (individual):** live question routing, hold-to-talk and local memory, with a cap on stored meetings or memory history.
  - **Pro, about $15–30 a month:** unlimited memory and search, pre-call briefs, multi-agent support and the agent monitor. This sits between Granola/Circleback ($14–15) and Stuart Pro ($29).
  - **Team, about $25–50 per seat:** shared decision memory and "a meeting for your team's agents" (the roadmap). Comparable is Memory Store at $150 per member for a narrower team-memory product.
  - **Enterprise:** SSO/SCIM, admin policy for recording consent and voiceprints, retention controls, audit logs and an on-device compliance attestation. Like Cline, Cuey can sell to organizations that cannot use cloud notetakers.
- **(Medium confidence) Avoid usage-based pricing on "questions answered."** Cuey bears no per-question cost, Bessemer's "soft ROI" warning applies to copilots, and a meter on a feature that makes the user's agent spend tokens would feel like double charging. Seat plus team-memory tiers fit better.
- **(Medium confidence) The enterprise-path slide should show three steps:**
  1. Engineers adopt individually. a16z says engineers "find the best tool and adopt it without getting bogged down."
  2. Three or more engineers at one company appear, as Conductor showed.
  3. A team plan with shared meeting memory follows, then security and compliance features to clear procurement, which "mirrors traditional software buying."

### Gaps
- No public BYO-*agent* (as opposed to BYO-key) meeting product has published conversion or ARR, so there is no direct monetization comparable for Cuey.
- I did not read the 2026 refresh of Growth Unhinged's monetization report or Bessemer's figures by category.
- Stuart's revenue, and whether it runs its own models, is unknown (see `competitors.md`).

---

## Q4. Pitch materials: what a 2026 pre-seed deck and 1-minute video/demo should contain for dev tools

### Takeaway
- **The deck structure everyone uses is still the YC seed deck template** (title, problem, solution, traction, insight, business model, market, team, ask) or Sequoia's 10 sections (adding "why now," "competition/alternatives" and vision). The YC template is [BACKGROUND] but is still served by YC.
- **Keep it short.** speedrun reviewers say 7 slides is enough and 15 is the longest. Put no valuation or cap in the deck.
- **The YC video is founders talking for one minute; the demo goes elsewhere.** The demo is Cuey's strongest asset (see `fit_and_pitch.md` Q4).
- **For dev-tool market sizing, a bottoms-up count is the defensible approach:** developers who use coding agents and sit in meetings, multiplied by price. GitHub's 2026 Octoverse (225M+ developers; 38.3M in the US; more than 40% of PRs agent-started) and Stack Overflow's agent-usage data (31% in 2025; 59% in an April 2026 pulse) supply the inputs.
- **No public decks from Granola, Circleback, Conductor, Paradev, Wispr, Cluely or OpenWhispr were found.**

### Cited Findings

**Deck structure**
- [SAY, YC seed deck template, Aaron Harris; reviewed by Jared Friedman; introduced 2018, BACKGROUND but still hosted by YC]
  - "Focus on narrative. The rest is commentary."
  - Slides in order:
    1. Title, with a one-line description.
    2. Problem: "how it affects real people or businesses."
    3. Solution, "in as few words as possible."
    4. Traction, with clear numbers and no expectation of a smooth curve. Example bullets: "50% growth per month"; "100% retention."
    5. Why it works / unique insight.
    6. Business model.
    7. Market: size and how you'll grow it.
    8. Team: founders' fit, since advisors matter less.
    9. The ask: amount and use of funds. It "should not include valuation, cap, or other fundraising terms."
  — [YC seed deck template (Google Slides)](https://docs.google.com/presentation/d/17nFIwCyf2Kz-Ao5HGnmvNZ74L8eSKA2C2Qdaoe-47OM/htmlpresent); [YC Library page](https://www.ycombinator.com/library/2u-how-to-build-your-seed-round-pitch-deck) (body not rendered to the fetch tool)
- [SAY, Sequoia, "Writing a Business Plan"; the page shows a 3 Dec 2026 timestamp, though the content is long-standing] Sections in order:
  1. Company purpose, in one sentence.
  2. Problem.
  3. Solution: "key insight… why it's distinctive and durable."
  4. Why now: "why no one has built it before."
  5. Market potential.
  6. Competition / alternatives: "direct and indirect competitors and show how you'll win."
  7. Business model.
  8. Team.
  9. Financials.
  10. Vision: five years out.
  — [Sequoia](https://www.sequoiacap.com/article/writing-a-business-plan/)
- [SAY, speedrun partners, Jun 2025] "I don't think you need more than seven slides" (Lu). "Fifteen is the longest" (Segal). Don't send private deck links. — [speedrun Substack](https://speedrun.substack.com/p/sr005-apps-reviewed-the-3-signals-that-get-startups-in) [SIBLING]
- [DATA, DocSend 2020, BACKGROUND] Unsuccessful pre-seed decks drew an average of 3 min 30 s of reading time. 40% of successful pre-seed teams had shorter-than-average decks, and 65% of unsuccessful ones had more slides than average. — [DocSend pre-seed report](https://www.docsend.com/blog/docsend-pre-seed-fundraising-report/) (search summary)
- [SAY, YC 2016, BACKGROUND] "Investors are looking for compelling founders who have a believable dream and as much evidence as possible." "There is no substitute for an extraordinary amount of practice." — [YC, A Guide to Seed Fundraising](https://www.ycombinator.com/blog/how-to-raise-a-seed-round/)

**Video and demo** [SIBLING]
- YC: "1 minute long… nothing except the founders talking… This is not the place to submit a demo." Speak from bullet points, not a script. — [YC: The Application Video](https://www.ycombinator.com/video/)
- speedrun: speak to camera yourself, not with an AI voice; production quality doesn't matter. — [speedrun FAQ](https://speedrun.a16z.com/faq)

**Inputs for "why now" and bottoms-up market sizing**
- [DATA, GitHub Octoverse 2026; Oct 2025 – Sep 2026; published 28 Oct 2026]
  - "More than 225 million" developers on GitHub; 38.3M in the US.
  - Agent-started pull requests rose from 17% in March 2026 to "more than 40%" by September 2026, or 110M in September.
  - Copilot monthly active users on agentic features: 55%, up from 35% a year earlier.
  — [GitHub blog](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- [DATA, Stack Overflow]
  - 2025 survey (the blog cites "27k+" respondents for the tooling section): 31% used AI agents. About 14.1% use agents at work daily and 9% weekly (search summary of the survey page).
  - April 2026 pulse: agent use "almost doubled (59%)," with "Claude Code increasing in usage (from 41% to 55%)." No sample size is given.
  — [Stack Overflow blog, 1 Oct 2026](https://stackoverflow.blog/2026/10/01/a-look-back-before-we-look-forward-a-developer-survey-retrospective/); [Stack Overflow 2025 survey, AI section](https://survey.stackoverflow.co/2025/ai)
- [SAY, a16z, Apr 2026] "Coding is the dominant use case for AI by nearly an order of magnitude." — [a16z](https://a16z.com/where-enterprises-are-actually-adopting-ai/)

**Competition slide inputs** [SIBLING]
- Direct competitors: Stuart for Mac and Memoir (YC X26).
- The "DIY setup": a coding agent plus a notetaker's MCP.
- Notetakers: Granola, Circleback, Otter, Fathom/Superhuman.
- Overlays: Cluely.
- Platform features: ChatGPT Record and Claude Code voice mode.
- Stuart's own site frames the gap: a coding agent alone "Leaves out… The call itself."
— [stuartdesk.com](https://www.stuartdesk.com/); full list in `competitors.md`

### Inferences
- **(High confidence) A 10-slide Cuey pre-seed deck:**
  1. **Title:** "Cuey: your coding agent, in your meetings." One line: "On-device; no bot; works with Claude Code, Cursor, Codex, Copilot, Gemini."
  2. **Problem:** engineers are asked things in incident reviews, design reviews and standups that their agent could answer from the repo, tickets and history. Context is retyped in both directions.
  3. **Solution:** a 20–30 s GIF of the notch answer with sources, plus one sentence on hold-to-talk.
  4. **Why now:**
     - More than 40% of GitHub PRs are agent-started (Sep 2026).
     - 59% of developers use agents (SO pulse, Apr 2026).
     - 61% of Copilot users use multiple models, which argues for agent-neutral tooling.
     - Bot bans and on-device speech models have matured.
  5. **Traction:** WAU, week-over-week growth, W4 retention, questions answered per meeting, and the number of companies with three or more users. Show raw counts, not percentages alone.
  6. **Insight / why it works:** bring-your-own-agent means no inference bill and no model race. On-device processing passes security review. Internal engineering meetings are an unserved use case.
  7. **Business model:** free → Pro → Team (shared decision memory) → Enterprise controls. Cline is the analogy for monetizing controls around a BYO core.
  8. **Market:** bottoms-up. Engineers using coding agents in meeting-heavy roles (US 38.3M GitHub developers × an agent-usage share × the share in meeting-heavy roles) × $20–40 a month. Label every assumption. The team plan is the expansion. Keep this to one slide; investors discount top-down "$X B meeting software" claims.
  9. **Competition:** a two-axis chart.
     - Axis 1: answers from *your agent and repo* versus from the transcript or a general LLM.
     - Axis 2: on-device / no bot versus cloud bot.
     - Place Stuart, Memoir, Granola+MCP, Cluely, Circleback, ChatGPT Record and Claude Code voice.
  10. **Team and ask:** solo founder's relevant shipping history and why them. Ask for $X for 18–24 months to reach Y WAU and launch the team plan, with no cap on the slide.
- **(High confidence) Demo video, separate from the YC founder video:** 60–90 s of one real incident-review call.
  1. A question is asked aloud.
  2. Cuey flags it.
  3. Claude Code answers in the notch with a file:line citation.
  4. The engineer answers the room.
  5. Post-call recap and a drafted patch.
  6. Hold-to-talk between calls.
  Show "no bot in the participant list" on screen.
- **(Medium confidence) Address the two predictable objections in the deck itself:** platform risk (Anthropic, OpenAI or Granola adding this) and recording consent and biometrics. Partners raise both quickly (see `heycuey_profile.md` §5).

### Gaps
- I found no published pitch deck from Granola, Circleback, Conductor, Paradev, Wispr Flow, Cluely or OpenWhispr, so there is no real comparable deck example.
- No a16z (main firm) seed-deck guide from 2025–26 was found. speedrun's slide-count advice is the closest a16z source.
- No 2025–26 DocSend deck-engagement data was found; the DocSend figures are from 2020.

---

## Q5. Investor pipeline: who backs dev tools and AI-agent tooling at pre-seed and seed, and how founders get intros, run the process and use launches

### Takeaway
- **The investor pool, in five groups:**
  - Dev-tool specialists: Heavybit, boldstart, Essence VC, Amplify.
  - Seed funds that led category deals: Susa and Abstract (Cluely seed), Susa and SF1.vc (Supermemory), Matrix (Conductor), USV (Paradev), Lightspeed (Granola seed), Transpose/Rebel/Pioneer (Circleback), BoxGroup (Willow), Lotus Studio (Littlebird), Valley Capital Partners (NanoClaw).
  - The Menlo × Anthropic **Anthology Fund**: rolling, about 2-week response, from $100K, pre-seed eligible.
  - **Vercel Ventures** through Vercel X. The Jan 2027 cohort closed on 29 Nov 2026.
  - Operator angels from Vercel, Replit, Linear, Notion, Shopify, Anthropic, Google, Cloudflare, Sentry and StackBlitz.
- **Process norms:**
  - Warm intros or credible inbound.
  - Talk to investors in parallel; the first commitment is "half the total difficulty."
  - Close on rolling post-money SAFEs. At YC, start two weeks before Demo Day.
- **In this category the strongest inbound came from usage and virality**, not decks: investors using Granola and Wispr, Cluely's viral launch, NanoClaw's 50+ investor DMs, Supermemory's investor met over X, and InsForge's launch week.

### Cited Findings

**Funds and lead investors on comparable or adjacent rounds (2025–2026 unless noted)**
- **Cline** (seed + Series A, 31 Jul 2025): Emergence Capital and Pace Capital (leads); 1984 Ventures, Essence VC, Cox Exponential. — [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)
- **Supermemory** (seed, Oct 2025): Susa Ventures, Browder Capital (a solo-GP fund) and SF1.vc. — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- **NanoClaw** (seed, May 2026): Valley Capital Partners (lead); Docker, Vercel, Monday.com, Slow Ventures. — [TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/)
- **Conductor:** Matrix (Ilya Sukhar led the seed and the A); Spark (Nabeel Hyatt); YC. — [Conductor blog](https://www.conductor.build/blog/series-a)
- **Paradev:** Union Square Ventures (seed lead). — [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/) [SIBLING]
- **Cluely:** Abstract Ventures and Susa Ventures (seed co-leads); a16z (Series A). — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/) [SIBLING]
- **Granola:** Lightspeed (Michael Mignano) and Betaworks at seed. — [TechCrunch](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m) [SIBLING]
- **Circleback:** Transpose Platform, Rebel Fund, Pioneer Fund. — [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/) [SIBLING]
- **Willow:** BoxGroup (reported). — [Dealroom](https://dealroom.co/news/146403-willow-voice-raises-4-2m-seed-to-turn-voice-into-a-computer-interface/) [SIBLING]
- **Littlebird:** Lotus Studio. — [TechCrunch](https://techcrunch.com/2026/03/23/littlebird-raises-11m-to-capture-context-from-your-computer-so-you-can-query-your-data/) [SIBLING]
- **Dev-tool specialists** (secondary or aggregator sources; verify before outreach):
  - Heavybit "prefers to lead or co-lead Pre-Seed and Seed." It led Antfly's $2M pre-seed (Sep 2026), co-led Modiqo's $3M pre-seed, and led a $3M SAFE in Continue (later acqui-hired by Cursor).
  - boldstart led a $4M inception round in Agentuity (Apr 2026). First cheques are typically $250K–$5M.
  - Essence VC is an engineer-first solo GP investing at repo or demo stage ($10K–$2M).
  - Amplify Partners writes small initial cheques into technical dev-tool founders.
  — [Yahoo Finance / Antfly release](https://finance.yahoo.com/technology/ai/articles/antfly-raises-2-million-led-130000605.html); [f4.fund Heavybit](https://f4.fund/firms/heavybit); [f4.fund boldstart](https://f4.fund/firms/boldstart-ventures) (search summaries)
- **Most active seed investors overall** [DATA, Crunchbase, Q3 2026]: Y Combinator at least 221 known seed rounds; Antler 31; LvlUp Ventures 24; Rebel Fund 23. — [Crunchbase News](https://news.crunchbase.com/venture/q3-2026-active-investors-kept-deal-pace-a16z-insight-sequoia/) (search summary)

**Platform-company funds and programs**
- [SAY, Menlo Ventures] The **Anthology Fund**:
  - "A $100 million initiative" with Anthropic.
  - "We will make Pre-Seed, Seed, and Series A investments… as lead or participating investors," with "investments starting at $100,000 (and up!)."
  - Includes Anthropic credits ($25K in one place on the page, $30K in another) and "Regular access to the Anthropic team."
  - "The application process is rolling. Applicants can expect a response within two weeks." Reapply after "at least three months."
  - A secondary source says it has backed 60+ companies, with exits including Graphite (unverified).
  — [Menlo Anthology Fund](https://menlovc.com/anthology-fund/); [secondary count](https://valueaddvc.com/blog/menlo-ventures-2026-3b-fund-14b-anthropic-stake-and-recent-ai-deals)
- [SAY, Vercel, 18 Nov 2026] **Vercel X**:
  - Runs Jan 19 – Mar 2, 2027 in SF for "idea and pre-seed stages." Solo founders can apply. Applicants must be Vercel customers and must not have done a traditional VC accelerator or raised an institutional seed round.
  - "No equity"; $9M+ credit pool; winning teams get funding from Vercel Ventures; 40 teams.
  - **The deadline was 29 Nov 2026**, now passed.
  — [Vercel blog](https://vercel.com/blog/vercel-x)
- [SAY, GitHub, BACKGROUND] The GitHub Fund with M12 began with "$10 million" to invest in "eight to ten companies each year," pre-seed to seed. I found no 2025–26 activity. — [GitHub Fund](https://resources.github.com/github-fund)

**Operator angels on comparable rounds** (public announcements only)
- Granola Series B: Guillermo Rauch (Vercel), Amjad Masad (Replit), Tobi Lütke (Shopify), Karri Saarinen (Linear). Seed: Mike Krieger (Instagram co-founder; later Anthropic). — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features) [SIBLING]
- Cline: Jared Friedman (YC), Logan Kilpatrick, Addy Osmani, Eric Simons (StackBlitz/Bolt), Theodore Browne. — [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)
- Supermemory: Dane Knecht (Cloudflare CTO), Jeff Dean (Google), Logan Kilpatrick, David Cramer (Sentry), plus unnamed OpenAI, Meta and Google executives. — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- Conductor: founders of Notion and Linear. Paradev: Paul Graham, Nicolas Dessaigne. NanoClaw: Clem Delangue (Hugging Face). — [Conductor blog](https://www.conductor.build/blog/series-a); [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/); [TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/)

**How intros happened, and launches creating inbound**
- [TESTIMONY] Supermemory: Browder said "I connected with Dhravya over X." Cloudflare colleagues urged him to productize. "Y Combinator approached him, but he already had investors, so the timing didn't work." — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- [TESTIMONY] NanoClaw:
  - Andrej Karpathy praised it on X; "about 50 or more founders and tech executives sent DMs asking to invest."
  - "Under six weeks from committing the first lines of code to a term sheet."
  - The founders turned down a roughly $20M acquihire offer.
  — [TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/)
- [TESTIMONY, SIBLING] InsForge: a launch week with 1.5M+ X impressions, #1 on Product Hunt and 3K+ GitHub stars led to an off-cycle YC offer. — [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)
- [DATA, SIBLING] Investors as users:
  - Granola grew "mainly by word of mouth among VCs and founders." — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)
  - For Wispr, "every single tier one venture fund in the valley uses Wispr Flow." — [TechCrunch](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/)
- [TESTIMONY, founder posts] A Show HN launch typically produces traffic rather than funding. One founder reported 6,000+ visits, about 80 signups and $0, and wrote that HN "validates curiosity, not fit." — [Indie Hackers](https://www.indiehackers.com/post/launched-on-hackernews-what-happened-and-what-i-learned-nflqqZoHttex6HhKkKTH) (search summary)

**Running the process**
- [SAY, YC partner Blomfield, May 2024, BACKGROUND] YC tells founders "they can start fundraising two weeks before demo day and not before," to run "a competitive process with lots of people bidding." About "80 or 85%" of YC companies raise their full target. YC keeps a database of about 10,000 investors with founder reviews, and badly reviewed investors get fewer meetings. — [20VC summary](https://rosetta.to/u/20vc/tom-blomfield-do-the-best-all-raise-pre-demo-day-yc-s-fundraising-advice-to-star)
- [SAY, PG, Sep 2013, BACKGROUND]
  - "You should always talk to investors in parallel rather than serially."
  - "Expected value = how likely an investor is to say yes, multiplied by how good it would be if they did."
  - "Getting the first substantial offer can be half the total difficulty of fundraising."
  - "It's a mistake to have fixed plans… Startups simply raise money from investors one at a time till they feel they have enough."
  - A three-working-day exploding offer is acceptable; shorter is a sign of a sketchy investor.
  — [Paul Graham, "How to Raise Money"](https://paulgraham.com/fr.html)
- [SAY, YC 2016, BACKGROUND] "By far the best way to meet a venture capitalist or an angel is via a warm introduction." "Your goal is not to close–it is to get the next meeting." "Once the first money is in, each subsequent close will get faster and easier." — [YC, A Guide to Seed Fundraising](https://www.ycombinator.com/blog/how-to-raise-a-seed-round/)
- [DATA, DocSend, BACKGROUND] Some pre-seed founders raise with little outreach, while others contact "upwards of 100, 150 or even 200 investors." There is only a weak correlation between investors contacted and meetings held. — [DocSend Startup Fundraising Playbook](https://www.docsend.com/startup-fundraising/) (search summary)
- [TESTIMONY/SAY, TechCrunch, 11 Mar 2025] "It's actually becoming more common for YC startups to raise less capital than was offered to them by investors." Otherwise Fund's Terrence Rohan: "Folks are getting to substantial revenue quicker and with fewer people." — [TechCrunch](https://techcrunch.com/2025/03/11/y-combinator-founders-raising-less-money-signal-a-vibe-shift-vc-says)

### Inferences
- **(Medium-high confidence) A tiered target list for Cuey.** Names only; no contact details. Ranked by evidence of category conviction and stage fit.
  1. **Pre-seed specialists and solo-GP or small seed funds that have led AI-tooling pre-seeds:**
     - Susa Ventures (Cluely seed and Supermemory seed, the most repeated name found);
     - Abstract Ventures, SF1.vc, Browder Capital;
     - Heavybit, boldstart, Essence VC, Amplify;
     - Pioneer Fund and Rebel Fund (both YC-adjacent, useful if Cuey joins YC).
  2. **Platform-adjacent:** Menlo's Anthology Fund. It fits a product that drives Claude Code usage, has a rolling two-week response and does not require Claude. Watch Vercel Ventures for the next Vercel X window.
  3. **Seed leads for the *next* round, once there are usage proofs:** Lightspeed, Matrix, Spark, USV, BoxGroup, Lotus Studio, Valley Capital Partners.
     - Some may hesitate because of portfolio conflicts: Spark backs Granola and Conductor; Matrix backs Conductor, now at Meta.
  4. **Operator angels whose public cheques sit in this category:** dev-tool and agent-platform founders and executives (the Vercel, Replit, Linear, Notion, StackBlitz, Sentry and Cloudflare names above), plus DevRel leads at model companies. Logan Kilpatrick appears on both the Cline and Supermemory rounds.
- **(High confidence) Process for a solo founder raising a $0.5–1.5M SAFE round:**
  1. **Weeks 0–4:** instrument metrics. Run a public launch to create inbound: Show HN with a technical post on on-device diarization and question detection; Product Hunt; and an X video of the notch demo. Get a few investors and operators to use Cuey in their own meetings, the Granola/Wispr playbook.
  2. **Weeks 4–8:** build a list of 50–100 investors ranked by expected value. Ask existing users and operator contacts for warm intros. Meet in parallel within a 2–4 week window.
  3. **Close on rolling post-money SAFEs at one cap.** Raise the cap only for later tranches once demand exceeds the target. Each close makes the next easier (YC/Ralston).
- **(Medium confidence) Launch channels for a Mac developer tool, in order of investor signal:**
  1. Developer usage inside named companies.
  2. X virality amplified by known engineers (Karpathy-level amplification is luck, not a plan).
  3. HN front page, which brings developer traffic and some VC scouts.
  4. Product Hunt, which carries the least weight with dev-tool investors.
  Treat HN and PH as acquisition events and report the resulting WAU, not the upvotes.

### Gaps
- Lead partners are not public for many of the funds above. Heavybit, boldstart, Essence and Amplify activity comes from aggregators and press releases, not their own portfolio pages.
- I found no public record of Anthropic, OpenAI, Cursor or GitHub *employees* as named angels in a 2025–26 pre-seed of a meeting or agent-interface tool. The operator angels above are from announced rounds only.
- No 2025–26 dataset gives the number of investor meetings or the weeks to close a pre-seed. DocSend's data is older and undated.
- OpenWhispr's investors beyond speedrun were not found.

---

## Q6. Timing: raise from angels before YC/speedrun, apply first, or skip accelerators? Dilution vs signal, MFN interactions

### Takeaway
- **Raising angels first and applying to accelerators are compatible.**
  - YC says many companies in each batch "have already raised over $1M," often at higher valuations than YC's implied price.
  - YC's $375K MFN SAFE only looks at SAFEs issued from "around the start of the batch."
  - speedrun accepts companies that have raised but prefers to be the first cheque. Vercel X excludes anyone with an institutional seed.
- **What an accelerator costs:**
  - YC costs about 8–9% total (7% plus the MFN). That buys the signal behind $20–40M+ Demo Day caps and Demo Day access.
  - speedrun costs 10% at a $5M implied post.
- **Whether Cuey should take it:** for Cuey (solo, a week after launch, no public traction, crowded category) the signal and investor network are probably worth that dilution. Going straight to a priced seed is not realistic yet.
- **Open windows as of 4 Dec 2026:**
  - YC late W27, or X27 (estimated Feb 2027);
  - speedrun SR009 (late July 2027);
  - the Anthology Fund (rolling).
- **Recommended sequence:**
  1. Instrument and launch now.
  2. Apply to YC immediately.
  3. In parallel, raise a small angel SAFE ($250K–$750K) only from investors who add distribution.
  4. Skip accelerators only if usage takes off fast enough to attract seed leads directly, as Supermemory and NanoClaw did.

### Cited Findings
- [SAY, YC] Raising before YC:
  - "We've already raised funding. Can we still apply?" "Sure. Each YC batch has many companies who have already raised over $1M."
  - "A large percentage of each batch has already raised money at a higher valuation than is implied by the YC investment."
  - YC can help "any startup that hasn't already raised a series A round from VCs."
  — [YC FAQ](https://www.ycombinator.com/faq)
- [SAY, YC] The MFN SAFE converts "on the terms of the lowest cap SAFE… issued between the specific MFN start date (around the start of the batch) and the priced round." The page does not say explicitly whether earlier SAFEs are excluded. — [YC Deal](https://www.ycombinator.com/deal)
- [SAY, speedrun] "We aim to be the first check into your company," but speedrun accepts early-stage companies that have already raised. No cap on prior funding is stated. It asks for pro rata rights. — [speedrun FAQ](https://speedrun.a16z.com/faq)
- [SAY, Vercel] Vercel X excludes anyone who has "taken part in a traditional VC accelerator or raised an institutional seed round." — [Vercel blog](https://vercel.com/blog/vercel-x)
- [DATA, SIBLING] Open windows as of 4 Dec 2026:
  - YC accepts late W27 applications and applications to future batches.
  - speedrun SR008 closed on 1 Nov; out-of-window applications are reviewed for SR009 (starts late July 2027).
  - Techstars Spring 2027 closed on 18 Nov.
  - Antler US, PearX and EF are rolling.
  — [YC Apply](https://www.ycombinator.com/apply); [speedrun FAQ](https://speedrun.a16z.com/faq); see `fit_and_pitch.md` Q1
- [DATA, SIBLING] Solo founders were about 18–22% of 2026 YC batches (up from about 5%); more than half of F26 solo founders had cofounded before. — [YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026); [Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)
- [TESTIMONY] Skipping YC because angels came first: Supermemory ("Y Combinator approached him, but he already had investors"). — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- [TESTIMONY] Skipping accelerators via virality: NanoClaw went from code to term sheet in under six weeks with 50+ inbound investors. — [TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/)
- [DATA] The pricing gap between the two markets:
  - YC W26 "default" round: $4M on $40M post. — [Lobster Capital](https://lobstercap.substack.com/p/ycs-record-breaking-w26-demo-day)
  - Carta median pre-seed caps: about $10–13M for $1–2M raises. — [Carta](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/) (search excerpt)
- [SAY, Work-Bench's Lehr, Mar 2026] Seed investors now show "less tolerance for pivots, and more scrutiny if progress doesn't match the capital raised." — [TechCrunch](https://techcrunch.com/2026/03/31/its-not-your-imagination-ai-seed-startups-are-commanding-higher-valuations)
- [DATA, Carta via SaaStr] The median gap from seed to Series A is 664 days, and about 1 in 4 seed rounds is a bridge. A first round therefore needs 18–24 months of runway. — [SaaStr](https://www.saastr.com/5-interesting-learnings-from-cartas-q3-2026-data-100b-raised-in-six-months-21-fewer-deals-and-1-in-3-series-a-rounds-is-a-bridge/)

### Inferences
- **(High confidence) Approximate founder dilution for each path.** Post-money SAFEs, before an option pool.

| Path | Dilution | How it adds up |
|---|---|---|
| A: angels only | ~8–10% | $0.75–1M at a $10M cap |
| B: YC only, then Demo Day round | ~18% | 7% + ~0.9% (MFN at a $40M cap) + 10% ($4M at $40M); ~19% if the round is $2M at $20M |
| C: angels, then YC, then Demo Day | ~23% | 5% ($500K at $10M) + 7% + ~1% + 10% |
| D: speedrun, then a seed | ~19–21% | 10%, then a $2–3M seed at an $18–21M pre (~10–12.5% of what remains); speedrun may add up to $500K in that seed |

  - Path B/C: the MFN would be about 1.9% at a $20M cap.
  - Path C sits at the top of Ralston's "up to 20%… avoid more than 25%" range. That is acceptable only if the angels bring users or distribution.
- **(Medium-high confidence) MFN and cap-interaction risks to check with counsel before signing any pre-YC SAFE:**
  1. YC's MFN window starts "around the start of the batch." A pre-YC low-cap SAFE therefore most likely does **not** lower YC's MFN conversion. YC's page implies this but does not state it.
  2. If Cuey issues an **uncapped MFN SAFE to angels** before YC, check whether YC's $125K-for-7% SAFE (implied cap about $1.8M) counts as a "subsequent convertible security" under that angel's MFN. Without a carve-out for accelerator SAFEs, an angel could claim terms based on YC's implied price. **Prefer capped post-money SAFEs for angels, or an explicit accelerator carve-out.**
  3. A low pre-YC cap (say $8M) does not bind Demo Day pricing. YC's FAQ says many companies raised above YC's implied price, and the reverse is common too. It does show later investors a reference price, so keep the pre-YC tranche small.
- **(Medium confidence) Why YC (or speedrun) is probably worth it for Cuey now:**
  - YC is "the YC for solo founders" in 2026, and accepted solo founders in Cuey's category (Memoir).
  - It brings the partners who back agent tooling (see `competitors.md`) and the YC investor network and database.
  - It converts a crowded-category, no-traction story into a Demo Day auction. Demo Day prices run about 3–4x the non-accelerator cap for similar progress (W26 $40M default vs a ~$10–13M Carta median).
  - Main costs: about 8–9% dilution, a full-time move to SF, and the solo-founder hurdle.
- **(Medium confidence) When to skip accelerators:** if, within 6–10 weeks of a public launch, Cuey shows thousands of WAU at 10%+ weekly growth, or strong inbound from investors who use it themselves. A direct angel/seed round led by a Susa- or Heavybit-type fund then preserves more equity. That is the Supermemory and NanoClaw pattern.
- **(Medium confidence) A dated plan:**
  - **Dec 2026:** instrument opt-in metrics; set up a Delaware C-corp (Cuey's Terms name only "Cuey," with Georgia governing law); public launch.
  - **Dec–Jan:** submit a late W27 YC application now. YC answers late applications on a rolling basis, and earlier is better. Prepare an X27 application (estimated Feb 2027) with 6–8 weeks of growth data. Apply to the Anthology Fund in parallel.
  - **Jan–Feb:** close a $250K–$750K angel SAFE (capped, about $8–12M, with an accelerator carve-out) from investors and operators who use Cuey.
  - **If accepted:** do the batch, then the Demo Day round.
  - **If rejected:** apply to speedrun for SR009 (late July 2027) with the added traction, and raise the rest of the pre-seed from the Tier-1 funds above.

### Gaps
- YC's deal page does not explicitly say whether SAFEs issued before the MFN start date are excluded. The exact definition of the YC MFN window and any carve-outs needs the actual SAFE documents.
- I found no data on whether pre-YC angel rounds raise or lower YC acceptance odds, or on how Demo Day pricing compares for companies with and without a pre-YC round.
- speedrun's SAFE type and cap mechanics are not published. The $5M implied post-money is my arithmetic.
- The YC X27, S27 and F27 deadlines and the speedrun SR009 window are unconfirmed (see `fit_and_pitch.md` Q1 Gaps).
