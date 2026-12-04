# Who YC accepted, W24 to F26: founder patterns from a 374-company sample and published analyses

**Scope.** This covers Y Combinator companies in the 11 batches from Winter 2024 (W24) through Fall 2026 (F26): W24, S24, F24, W25, X25 (Spring 2025), S25, F25, W26, X26 (Spring 2026), S26 and F26. It looks at who the founders are (team shape, schools, employers, credentials, founder–market fit, geography) and how that changed from batch to batch. Today is 2026-12-04. F26 Demo Day was due on 2 December 2026, so F26 directory pages may still be filling in ([Dealroom YC batches page](https://dealroom.co/yc-batches/)). yc-oss also lists 27 early "Winter 2027" companies, which are excluded as outside the window ([yc-oss meta](https://yc-oss.github.io/api/meta.json)).

**How the sample was built.**
- **Population.** 2,063 companies in the 11 batch files of the community-maintained yc-oss dataset (snapshot dated 2026-12-04). Batch sizes: W24 248, S24 248, F24 94, W25 164, X25 143, S25 167, F25 146, W26 197, X26 191, S26 226, F26 239 ([yc-oss batch index](https://yc-oss.github.io/api/meta.json)).
- **Sample.** I drew 34 companies per batch, 374 in total. Within each batch, companies were split by category in proportion to that batch's mix and picked at random (seed 20261204).
- **Categories.** Each company was assigned one of six categories from its yc-oss industry, sub-industry and tags:
  - "AI infra/dev tools/security": B2B engineering, infrastructure, security and analytics.
  - "Vertical AI & B2B apps": other B2B, plus real estate, government and education.
  - "Hardware/robotics/defense/industrial": Industrials, plus anything tagged hardware, robotics, drones, defense, aerospace or semiconductors.
  - "Healthcare & bio".
  - "Fintech".
  - "Consumer".
- **Source pages.** I read each company's public YC directory page, which shows each founder's title and short bio. That was 374 pages, all returned HTTP 200, fetched about one every 1–4 seconds.
- **What was kept.** Only role titles and bio text, used to build the company-level flags. No names, contact details, social links, ages or protected attributes went into the CSV.
- **How flags were assigned.**
  - A regex pass flagged schools, employers, PhDs, students/dropouts, repeat founders and prior-YC founders.
  - I then read every company's founder bios by hand. I assigned `domain_expert_founder` and corrected false positives, for example "acquired by Nvidia" (an acquirer, not an employer) and YC batch codes of companies the founder only worked at.
- **Domain-expertise types.** The type is the prefix of `domain_expertise_note`:
  - `industry:` worked in the customer's industry (for example, a former DOJ antitrust official building legal AI).
  - `function:` did the job the product serves (for example, a former fraud-ML engineer building fraud tooling).
  - `research:` deep research or invention in the product's core science or technology (for example, ultrasound-imaging PhDs building ultrasound).
  - `user-engineer:` an experienced software engineer building generic developer tooling. This is the weakest tier.
  - "Strict" domain expertise below means industry + function + research only.
- **Files.** The output is [founder_patterns.csv](founder_patterns.csv), one row per company. Scripts and raw pages are in the session scratchpad: `/tmp/claude-0/s/115388395357/scratchpad/founders/` (raw pages under `raw/`, code under `scripts/`, manual judgments in `manual/overrides.tsv`).

**Limits. Read every number below as a floor, not a census.**
1. **Bios are short and self-written.** The median founder bio is about 126–205 characters, depending on year. Only 52% of companies name any school and 45% name any employer. YC's own partners say one in six S26 founders holds a PhD ([Summify summary of YC Lightcone "State of Startups 2026"](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV); [The Paper](https://m.thepaper.cn/newsDetail_forward_34111547)). Yet only 6% of sampled S26 companies mention a PhD at all. Credentials are badly under-reported in bios, so "yes" rates are lower bounds. I report both "share of all companies" and "share of companies where the bio allowed a yes/no call".
2. **Bios are current, not as of acceptance.** Some founders have since moved on: a company was acquired, renamed or pivoted, or the founder joined an acquirer. I tried to judge history *before* the YC company, but some contamination remains.
3. **YC pages can omit founders.** Some single-founder pages carry bios that say "co-founder", and a founder who left may be dropped. "Listed founders = 1" therefore overstates solo founding. I give an adjusted estimate.
4. **One reviewer, no second rater.** All domain-expertise and correction calls are my own judgment. Categories come from a keyword heuristic.
5. **Small subgroups.** There are 34 companies per batch, and only 21 consumer and 25 fintech companies. Per-batch swings of ±15 points are within noise. 95% confidence intervals are given for headline rates.
6. **X25 and other 2025 bios were noticeably thinner.** Only 62% of 2025 companies had substantive bios, against 84% in 2024 and 82% in 2026. This depresses 2025 rates for every flag.
7. **Demographics.** No age, gender, ethnicity or nationality was collected. Demographics below come only from published aggregates.

---

## Team shape: how many founders per company, technical cofounders, team size

### Takeaway
The default YC company in 2024–2026 is a two-founder, technical team. About 61% of sampled companies list exactly two founders, and nearly every company where it can be judged (98%) has a technical founder. Solo founders make up roughly 15–20% after adjustment, consistent with YC's "nearly one in five". Teams are tiny: median headcount is 3 across the population and 2 in the latest batches.

### Cited Findings
- **Founders per company.**
  - 372 of the 374 sampled companies list founders: 734 founders in total, a mean of 1.97 and a median of 2 per company ([sample CSV](founder_patterns.csv)).
  - Distribution: 1 founder 22%, 2 founders 61%, 3 founders 15%, 4 or more 2% ([sample CSV](founder_patterns.csv)).
  - Two of the 374 pages listed no founders at all: one X26 hardware company and one F26 infra company ([sample CSV](founder_patterns.csv)).
- **Adjusted solo rate.**
  - Of the 82 companies with a single listed founder, 19 have bios using co-founder language ("co-founder", "my co-founders"). Excluding these leaves an adjusted solo-founder rate of about 17% overall: 23% in 2024, 14% in 2025 and 16% in 2026 ([sample CSV](founder_patterns.csv)).
  - Comparison: YC partners said in September 2026 that the solo-founder share has risen from about 5% to "over 18–19%" ([Summify summary of YC Lightcone](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV)). The Paper summarises it as "quietly approaching one-fifth" ([The Paper](https://m.thepaper.cn/newsDetail_forward_34111547)).
  - Extruct counted 22 solo founders in W26 (11% of 199) and 129 two-founder companies (about 65%) ([Extruct W26](https://www.extruct.ai/research/ycw26/)). It counted 26 solo companies in X26 (13%) ([Extruct X26](https://www.extruct.ai/research/ycx26/)).
  - A DEV analysis of all 2026 batches reports "34 solo founders" ([DEV Community](https://dev.to/eliofbm/yc-2026s-most-telling-number-is-2-the-two-person-company-is-the-new-default-10oi)). That count comes from the directory's `team_size` field, which is total headcount, so it measures one-person companies, not solo-founded ones. Treat it as a different metric.
- **Pre-window baseline.** For S23, Rebel Fund put the average at about 2.25 co-founders per startup and described a consistent bias against solo founders ([Jared Heyman, S23 analysis, via search excerpt](https://jaredheyman.medium.com/on-the-y-combinator-summer-2023-batch-986f38cc3f56)). The page itself was blocked (HTTP 403), so this figure is unverified.
- **Technical founder.**
  - 86% of all sampled companies (95% CI 83–89%) have an identifiable technical founder, through a CTO or engineering title or engineering, CS, ML or science background in the bio. That is 98% of companies where it could be judged (323 yes, 8 no, 43 unknown) ([sample CSV](founder_patterns.csv)).
  - Seven of the 8 "no" companies list a single non-technical founder (PM, consultant, designer or operator). The eighth lists two founders with business, music and sports backgrounds ([sample CSV](founder_patterns.csv)).
  - Rebel Fund says the "technical" founder group has "really taken over since 2023" ([Jared Heyman, "On the new Y Combinator", via search excerpt](https://jaredheyman.medium.com/on-the-new-y-combinator-3c28e548896c)).
- **Team size (headcount, population of 2,063 companies, yc-oss `team_size`).**
  - Median headcount was 4 in 2024 and 2025 and 3 in 2026. It was 2 in F26 ([yc-oss F26](https://yc-oss.github.io/api/batches/fall-2026.json)).
  - The share of companies with 2 or fewer people rose from 28% (2024) to 46% (2026), and from 26% in W24 to 56% in F26.
  - The share with a headcount of 1 rose from 3% to 7–8% ([yc-oss W24](https://yc-oss.github.io/api/batches/winter-2024.json); [yc-oss F26](https://yc-oss.github.io/api/batches/fall-2026.json)).
  - Headcount is a current snapshot, so newer batches have simply had less time to hire.
- **Founders by category** (mean listed founders; [sample CSV](founder_patterns.csv)):
  - Fintech has the most multi-founder teams: 2.16 mean and only 8% listed solo.
  - Infra/dev tools and consumer have the most single-founder pages: 28–29% listed solo.
  - Hardware is 68% two-founder.

| Group | n | 1 founder | 2 | 3 | 4+ | mean | median team_size |
|---|---|---|---|---|---|---|---|
| All | 372 | 22% | 61% | 15% | 2% | 1.97 | 3 |
| 2024 | 102 | 29% | 55% | 12% | 4% | 1.90 | 4 |
| 2025 | 136 | 19% | 67% | 12% | 1% | 1.96 | 4 |
| 2026 | 134 | 19% | 60% | 19% | 2% | 2.04 | 3 |
| AI infra/dev tools/security | 100 | 28% | 52% | 19% | 1% | 1.93 | 3 |
| Vertical AI & B2B apps | 135 | 19% | 64% | 14% | 2% | 1.99 | 3 |
| Hardware/robotics/defense/industrial | 60 | 22% | 68% | 7% | 3% | 1.92 | 3 |
| Healthcare & bio | 31 | 23% | 55% | 19% | 3% | 2.03 | 4 |
| Fintech | 25 | 8% | 68% | 24% | 0% | 2.16 | 3 |
| Consumer | 21 | 29% | 62% | 0% | 10% | 1.90 | 3 |

(Founder counts are as listed on YC pages. team_size is the yc-oss median for sampled companies. Sources: [sample CSV](founder_patterns.csv); [yc-oss batch files](https://yc-oss.github.io/api/batches/winter-2025.json).)

### Inferences
- **Two founders, at least one technical, is close to a de facto requirement.** Confidence: high. A non-technical solo founder appears in only about 2% of sampled companies, and every such case is an operator with deep domain or product experience.
- **Solo founding is accepted at roughly one company in six to one in five, but the sample cannot confirm that it is still rising inside the window.** Confidence: medium on the level, low on the trend. The adjusted solo rate fell from 23% (2024) to 14–16% (2025–26), but the 2024 figure includes page-omission noise. YC's own "5% to 19%" claim likely compares with pre-2023 batches.
- **The very small headcounts in 2026 batches mostly reflect company age.** Even so, the share of companies at 2 people or fewer at F26 (56%) is consistent with YC's message that AI lets small teams go further ([The Paper](https://m.thepaper.cn/newsDetail_forward_34111547)). Confidence: medium.

### Gaps
- No published source gives an official YC solo-founder rate per batch in 2024–2026. The YC figure comes from a podcast summary, and I could not reach a primary transcript (Teahose returned 403).
- The directory does not say whether a single-founder page reflects true solo founding or an unlisted or departed cofounder.

---

## Backgrounds: schools, employers, dropouts/students, PhDs, ex-big-tech, repeat and prior-YC founders

### Takeaway
Where bios disclose them, credentials are elite but not dominant:
- 48% of companies that name a school name Stanford, MIT, Berkeley, Harvard or CMU.
- 56% of companies that name an employer name a big-tech firm.
- About a quarter of all companies include a repeat founder (a third where determinable).
- Roughly one in ten includes a student or dropout.
- Ex-OpenAI or Anthropic founders are essentially absent from the sample.

Bios lean toward builder signals (shipped products, revenue, exits, competitions) more than degrees.

### Cited Findings
**Overall flags** (all from the [sample CSV](founder_patterns.csv)):

| Flag (company has ≥1 founder with…) | yes | no | unknown | yes / all (95% CI) | yes / known (95% CI) |
|---|---|---|---|---|---|
| Technical founder | 323 | 8 | 43 | 86% (83–89%) | 98% (95–99%) |
| Repeat founder (founded a company before) | 96 | 198 | 80 | 26% (22–30%) | 33% (28–38%) |
| Prior YC founder (founded an earlier YC company) | 25 | 260 | 89 | 7% (5–10%) | 9% (6–13%) |
| PhD (holder or candidate) | 21 | 264 | 89 | 6% (4–8%) | 7% (5–11%) |
| Current student or dropout (incl. grad-school dropouts) | 40 | 250 | 84 | 11% (8–14%) | 14% (10–18%) |
| Domain expert, any type | 180 | 132 | 62 | 48% (43–53%) | 58% (52–63%) |

Weighting by batch size changes none of these by more than 1 point ([sample CSV](founder_patterns.csv)).

- **Schools** (share of all 374 companies with ≥1 founder naming the school; [sample CSV](founder_patterns.csv)):
  - Stanford 9% (32), MIT 8% (31), Berkeley 6% (21), Harvard 4% (16), Waterloo 4% (15), IITs 3% (12), Oxford 3% (11).
  - Cornell, Penn/Wharton, Yale, Cambridge and Columbia: 2% each (8–9).
  - UChicago, Imperial, Georgia Tech and UIUC: about 2% each.
  - CMU only 1% (4).
- **Disclosure and concentration among schools.**
  - Only 193 companies (52%) name any school.
  - Among those, 48% name one of Stanford, MIT, Berkeley, Harvard or CMU (25% of all companies).
  - 74% name a school from a top-21 US research-university list (38% of all).
  - 33% name a non-US school such as Waterloo, an IIT, Oxford, Cambridge, Imperial, Toronto, ETH or KTH (64 companies, 17% of all) ([sample CSV](founder_patterns.csv)).
- **Published school comparisons.**
  - Extruct counts Berkeley 30, Stanford 22 and Harvard 18 founders in W26, about 16% of founders ([Extruct W26](https://www.extruct.ai/research/ycw26/)).
  - For S25 it lists Berkeley 7, Michigan 6, Stanford 5, Dartmouth 5, Wharton 4, TUM 3, Toronto 3 and Harvard 3 among 231 founders ([Extruct S25](https://www.extruct.ai/research/ycs25/)).
  - Specter's chart caption puts Stanford as the top university at 22.5% of the 2025 cohort's founders. The denominator is unclear and may be founders within the top-15 list ([Specter](https://www.tryspecter.com/blog/y-combinator-unpacked-2025)).
  - Rebel Fund: "for the first time last year, more than half of YC founders graduated from a top 20 university" ([Heyman via search excerpt](https://jaredheyman.medium.com/on-the-new-y-combinator-3c28e548896c); [Ryan Hoover summary on X](https://x.com/rrhoover/status/1986866885044932760)).
- **Employers** (share of all companies; [sample CSV](founder_patterns.csv)):
  - Google 8% (29), Meta 6% (22), Microsoft 6% (22; includes LinkedIn, GitHub and Azure), Amazon/AWS 6% (22).
  - A YC-backed startup, as an employee: 6% (22).
  - Apple 3%, McKinsey 3%, Palantir 2%, BCG 2%; Tesla, SpaceX, NASA and military 2% each.
  - IBM, Airbnb, Uber, DeepMind and Nvidia 1–2% each.
  - **OpenAI 0, Anthropic 0** (after removing false matches such as "deployed at OpenAI" and "cited by Anthropic").
- **Disclosure and concentration among employers.**
  - Only 169 companies (45%) name any employer.
  - Big tech (Google/DeepMind, Meta, Amazon, Apple, Microsoft, Nvidia, Netflix): 25% of all companies and 56% of those naming an employer.
  - Unicorn-scale startups (Stripe, Palantir, Airbnb, Uber, DoorDash, Databricks, Scale AI, Anduril, SpaceX, Tesla and similar): 13%.
  - Consulting (MBB + Big 4): 7%. Defense, aerospace, Palantir or military: 7%. Quant/HFT: 2%. Frontier AI labs: 1%, all DeepMind ([sample CSV](founder_patterns.csv)).
- **Published employer comparisons.**
  - Extruct: 48 of 160 S25 startups (30%) have founders from Google, Meta, Amazon or "other major tech" ([Extruct S25](https://www.extruct.ai/research/ycs25/)). Our S25 big-tech rate is 32%, a close match.
  - Extruct W26: Amazon is the #1 feeder (14 companies) and Apple #2 (12) ([Extruct W26](https://www.extruct.ai/research/ycw26/)).
  - Specter: Google is the top past employer of 2025 founders at 18.5% ([Specter](https://www.tryspecter.com/blog/y-combinator-unpacked-2025)).
  - Rebel Fund: "nearly half of YC founders have worked at a top 20 employer vs only ~25% a decade ago" ([Heyman via search excerpt](https://jaredheyman.medium.com/on-the-new-y-combinator-3c28e548896c)).
  - Academic study of 2005–2024 YC companies: 16.7% had a FAANG founder ([Adl, arXiv 2512.13755](https://arxiv.org/html/2512.13755v1)). That dataset is Kaggle-sourced and of uneven quality.
- **Employer groups by category** ([sample CSV](founder_patterns.csv)):
  - Big tech is most common in infra/dev tools (29%) and vertical AI (30%), and least common in hardware (15%), healthcare (19%) and consumer (19%).
  - Defense, aerospace, Palantir or military backgrounds concentrate in hardware (16%).
  - Consulting (20%) and banks/asset managers (16%) concentrate in fintech.
- **YC network.**
  - 13% of companies include either a prior YC founder or a former employee of a YC-backed startup, rising from 9% (2024) to 12% (2025) and 15% (2026) ([sample CSV](founder_patterns.csv)).
  - Rebel Fund notes a "massive upswing" in founders who previously worked at a YC-backed startup ([Ryan Hoover summary on X](https://x.com/rrhoover/status/1986866885044932760)).
  - Crunchbase News, using YC-supplied data, counts 454 founders who went through YC at least twice. The annual count of returning founders peaked at 65 in 2025 ([Tech Times summary of Crunchbase News](https://www.techtimes.com/articles/323376/20260806/yc-data-454-repeat-founders-reveal-how-ai-rewriting-second-act-playbooks.htm)).
  - Cross-check: our 2025 prior-YC rate (7%, or 10 of 136) scaled to 620 companies in 2025 is about 45 companies. That fits 65 returning founders if 1–2 alumni sit in each such company.
- **Students and dropouts.**
  - 40 companies (11%) include a current student, a founder on leave or a dropout ([sample CSV](founder_patterns.csv)).
  - By bio wording: about 25 are undergraduate or high-school dropouts, about 14 involve graduate or professional school (PhD, master's, MBA, medical or law school dropouts or deferrals), and about 8 are current students or on leave. Some overlap.
  - Examples include "Dropped out of MIT at 19", "dropped out for YC S26", "deferred Brown Medical School" and "Oxford dropout (declined med school)".
- **Published context on dropouts.**
  - TechCrunch reports that "college dropout" has become a coveted founder credential in YC pitches. An investor says "I don't believe YC formally tracks dropout status" ([TechCrunch, 2025-12-31](https://techcrunch.com/2025/12/31/college-dropout-has-become-the-most-coveted-startup-founder-credential)).
  - YC launched "Early Decision" in September 2025 so students can be funded now and join after graduating ([TechCrunch, 2025-09-24](https://techcrunch.com/2025/09/24/y-combinator-launches-early-decision-for-students-who-want-to-graduate-first-build-later)).
- **PhDs.**
  - 6% of companies mention a PhD holder or candidate. That rises to 23% in healthcare & bio and 10% in hardware, and is 0–4% in fintech, vertical AI and infra ([sample CSV](founder_patterns.csv)).
  - YC's Jared Friedman said one in six S26 founders has a PhD, linking it to deep-tech projects ([The Paper](https://m.thepaper.cn/newsDetail_forward_34111547); [Summify](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV)). The gap with bios shows how much they under-report.
  - Other credentials are rare in bios: MBA in 16 companies (4%), MD/physician 3, JD/lawyer 3 ([sample CSV](founder_patterns.csv)).
- **How bios signal quality** (share of all companies; [sample CSV](founder_patterns.csv) / [YC directory pages](https://www.ycombinator.com/companies)):
  - Revenue, ARR or exit metrics: 23%.
  - Research papers: 8%.
  - Something built or founded at age 10–19: 6%.
  - Olympiads, competitive programming or hackathon wins: 5%.
  - Thiel or Z Fellows, Kleiner fellowship or Forbes 30 Under 30: 1%.
- **Age** (published only; not collected here).
  - Rebel Fund says average founder age held around 29 from 2015 but "now stands at ~26 years and falling", with W26 founders "much younger and fresher out of school" ([Heyman via search excerpts](https://jaredheyman.medium.com/on-the-new-y-combinator-3c28e548896c); [Heyman W26](https://jaredheyman.medium.com/on-the-freakishly-strong-yc-w26-batch-056ccb666076)). Both Medium pages returned 403, so I could not verify these figures directly.
  - A Substack profile cites a median age of 24 for S25 without a method ([Catalaize](https://catalaize.substack.com/p/y-combinator-s25-batch-profile-and)).
  - Extruct reports 5.8 years of average professional experience for W26 founders, against about 9 historically ([Extruct W26](https://www.extruct.ai/research/ycw26/)), and a 6.5-year mean (5-year median) for S25 ([Extruct S25](https://www.extruct.ai/research/ycs25/)).
  - YC partners in September 2026 also described a resurgence of experienced founders in their late 30s to 50s ([Summify](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV)).
- **Published aggregate demographics for W24.** These are YC's own figures, self-reported and opt-in ([YC blog, "Meet the YC Winter 2024 Batch"](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)).
  - 21% of companies have a woman founder; 11% of founders are women.
  - Self-identified race: White 36%, Asian 25%, South Asian 18%, multi-racial 10%, Middle Eastern 5%, Black 4%, Hispanic 2%.

### Inferences
- **YC's pedigree filter is real but not exclusive.** Confidence: medium. About half of companies that disclose schools are from the five elite US CS schools, and about half that disclose employers are big-tech alumni. But half of companies disclose neither, and these are often students, international founders or operators. The binding filter looks like technical ability plus evidence of shipping, not credentials alone.
- **The ex-frontier-lab founder is a rounding error in YC's 2024–26 intake.** Confidence: medium-high. There are zero OpenAI or Anthropic alumni in 374 companies. That fits frontier-lab spinouts raising large seed rounds directly instead of going through YC. This is an inference, and the sample cannot test the mechanism.
- **YC is a two-ended market.** Confidence: medium. It admits a visible minority of very young dropouts or students (about 11–14%) alongside a growing share of repeat and YC-network founders (about 26–33%). The "younger founders" story in published data and the "experienced founder resurgence" story are both true at once.
- **PhD prevalence is concentrated where the science is the moat.** Confidence: medium-high. That means bio and health, and hardware such as photonics, materials and ultrasound, which is consistent with YC partners' comments.

### Gaps
- There is no reliable published per-batch dropout or student count; YC does not appear to track it ([TechCrunch](https://techcrunch.com/2025/12/31/college-dropout-has-become-the-most-coveted-startup-founder-credential)).
- Bios do not disclose degrees consistently, so school and employer shares among all founders cannot be estimated without LinkedIn-style data. That data was not collected because of the scope restrictions.
- I could not read Rebel Fund's full Medium posts or the original Crunchbase article (both returned 403). Their figures are taken from excerpts and secondary summaries.

---

## Founder–market fit: how often a founder has direct domain experience

### Takeaway
About half of companies where it can be judged have a founder with strict domain expertise (industry, function or research): 41% of all, 50% of known. The rate varies sharply by category:
- **Highest** in fintech (72%), hardware/defense (69% of known) and healthcare/bio (58% of known), where insiders dominate (ex-bankers, ex-insurers, ex-SpaceX/Anduril engineers, physicians, domain PhDs).
- **Lowest** in consumer (31% of known) and generic vertical-AI agents (43% of known), which are often built by strong engineers without industry backgrounds.
- **Infra/dev tools** founders are mostly practitioner-engineers building for people like themselves.

### Cited Findings
- **Domain expertise by category** (share of all companies; [sample CSV](founder_patterns.csv)):

| Category | n | any yes | industry | function | research | user-engineer | strict (ind+func+res) | no | unknown | strict / known |
|---|---|---|---|---|---|---|---|---|---|---|
| All | 374 | 48% | 24% | 10% | 7% | 7% | 41% | 35% | 17% | 50% |
| AI infra/dev tools/security | 101 | 55% | 8% | 20% | 7% | 21% | 35% | 27% | 18% | 42% |
| Vertical AI & B2B apps | 135 | 39% | 24% | 9% | 3% | 3% | 36% | 45% | 16% | 43% |
| Hardware/robotics/defense/industrial | 61 | 54% | 30% | 7% | 18% | 0% | 54% | 25% | 21% | 69% |
| Healthcare & bio | 31 | 48% | 26% | 3% | 19% | 0% | 48% | 35% | 16% | 58% |
| Fintech | 25 | 72% | 68% | 4% | 0% | 0% | 72% | 28% | 0% | 72% |
| Consumer | 21 | 24% | 19% | 5% | 0% | 0% | 24% | 52% | 24% | 31% |

- **Examples of insider founders** (company names only; [sample CSV](founder_patterns.csv)). The relevant YC page is listed in `source_url`.
  - Legal AI built by former senior DOJ antitrust officials (FluxCap, X26).
  - Robotic welding with a former welding foreman on the team (Advanced Metal Research, X26).
  - Reusable unmanned jets led by an 11-year USAF fighter pilot and a former Boom Supersonic production director (Keres, F26).
  - AI primary care with a physician co-founder (Prana, W26).
  - An ERP for manufacturers from founders who ran a US keyboard factory for six years (Organizely, F26).
  - Regulated-manufacturing AI from a founder who spent eight years in a family PCB-manufacturing business (GroundControl, X25).
  - An AI mortgage lender from a founder whose last startup ran a mortgage system of record (Chestnut, X25).
  - Grid-planning agents from Octopus Energy and National Grid alumni (Squid, W26).
- **Examples of outsiders accepted**, with no industry background in the bios ([sample CSV](founder_patterns.csv)):
  - A litigation document-review company founded by former Netflix/Airbnb product and Chime engineering leads (Abel, W24).
  - A plaintiff-law-firm growth platform led by a former Azure storage architect (Mimos, S25).
  - A dental front-office agent from founders whose bios cite exam rankings and degrees but no dental background (Patientdesk.ai, W26).
  - A police-workflow tool from MIT-educated founders with no policing background in their bios (Code Four, X25).
- **Insiders by year in vertical AI.** Strict domain expertise among determinable vertical-AI companies was 49% (2024), 30% (2025) and 50% (2026). The 2025 dip coincides with thinner bios ([sample CSV](founder_patterns.csv)).
  - In hardware it held at 62–72% every year.
  - In infra/dev tools it fell from 56% to 31% as the category shifted toward agent infrastructure built by generalist engineers.
- **Correlation with other traits** (determinable companies; [sample CSV](founder_patterns.csv)):
  - PhD present: 81% strict domain expertise (17/21), against 47% for others.
  - Repeat founder: 59% (54/92), against 46%.
  - Student or dropout: 45%, against 50%.
  - Big-tech alumni: 43%, against 52%.
  - In other words, big-tech alumni are slightly *less* likely to be domain insiders, and are more often generalist engineers moving into a vertical.
- **Published views (opinions, not data).**
  - An attendee's W26 Demo Day review argued that "domain expertise beats degrees" ([Gate.com post, search excerpt](https://www.gate.com/post/status/20699391)). This is one person's impression.
  - VC theses (CRV, Greylock, Bessemer) favour domain-plus-technical teams for vertical AI. These firms have an investment stake in the thesis ([Bessemer playbook](https://bvp.com/atlas/building-vertical-ai-an-early-stage-playbook-for-founders)).
  - An analysis of W24–W26 cohorts reports the vertical share of AI companies rising from 59% to 71% ([Towards AI, via search excerpt; page 403](https://pub.towardsai.net/i-analyzed-every-yc-company-from-winter-2024-to-winter-2026-heres-what-s-actually-changing-2e9d9d40d0da)).

### Inferences
- **In regulated, capital-intensive or physical markets, YC mostly accepts founder–market-fit teams.** This covers fintech, insurance, defense, aerospace, energy and manufacturing. Confidence: medium. Insiders bring credibility, customer access and compliance know-how that a generalist cannot fake in a 10-minute interview.
- **In horizontal or agentic software, technical excellence substitutes for industry background.** Confidence: medium. A large share of "vertical AI agent" companies are run by ex-big-tech or new-grad engineers who picked a vertical. YC appears to back the team and expect it to learn the domain by talking to users.
- **For consumer, founder–market fit means being the user** (creators, athletes, hobbyists), which bios rarely frame as professional expertise. Confidence: low. Consumer's low score is partly a measurement artefact.

### Gaps
- No published dataset measures founder–market fit for YC batches. All rates here are my coding of short bios, with no second rater.
- The `user-engineer` tier (generic SWE building dev tools) is a judgment call. Readers who exclude it should use the "strict" columns.

---

## Geography: where founders are based and where they come from

### Takeaway
YC 2024–2026 companies are overwhelmingly headquartered in San Francisco: 68% of the sample and 60%→74% of the population from 2024 to 2026, reaching 82% in F26. New York is a distant second at about 12%, and about 11% are headquartered outside the US, mostly London and Western Europe. Founder origins are far more international: published estimates put 40–55% of founders as educated or raised outside the US. Most of them relocate to US-headquartered companies.

### Cited Findings
- **Sample headquarters** ([sample CSV](founder_patterns.csv)).
  - San Francisco 254 (68%), New York 45 (12%), other US 26 (7%), outside the US 42 (11%), unknown 7.
  - Non-US headquarters: London 13; Paris 4; Berlin, Stockholm and Bengaluru 3 each; Toronto, Tel Aviv and Mexico City 2 each; one each in Amsterdam, Zürich, Copenhagen, Helsinki, Vancouver, Hong Kong, Mumbai, São Paulo, Ankara and Germany.
  - By category, fintech is the least SF-concentrated (40% SF) and consumer the most (81%).
- **Population headquarters** (yc-oss `all_locations` contains "San Francisco").
  - 60% in 2024, 62% in 2025 and 74% in 2026. By batch: W24 60%, S25 67%, W26 69%, S26 77%, F26 82%.
  - Companies with a US region: 84% (2024), 84% (2025), 88% (2026) ([yc-oss batch files](https://yc-oss.github.io/api/batches/summer-2026.json)).
- **Published HQ figures.**
  - Extruct: 76% of X26 companies headquartered in SF (155 of 205) ([Extruct X26](https://www.extruct.ai/research/ycx26/)).
  - W26: 69 companies in SF proper, and 78 of 117 with location data (67%) in California ([Extruct W26](https://www.extruct.ai/research/ycw26/)).
  - S25: 79% US-headquartered ([Extruct S25](https://www.extruct.ai/research/ycs25/)).
- **Founder origin** (published aggregates only).
  - Specter (by first study location or language): 45% US, 35% Asia, 15% Europe and 5% LATAM/Africa for 2025 founders, against 60/25/~4/~5 for 2023 ([Specter](https://www.tryspecter.com/blog/y-combinator-unpacked-2025)).
  - Extruct X26: 50% US-origin and 50% international, led by the UK (33), India (29), France (21), Canada (17), Germany (14) and Switzerland (10). 91% of international founders work at a US-headquartered company ([Extruct X26](https://www.extruct.ai/research/ycx26/)).
  - About 40% of S25 primary founders are from outside the US, per unnamed estimates ([Catalaize](https://catalaize.substack.com/p/y-combinator-s25-batch-profile-and)).
- **Education geography in this sample** (a professional-credential proxy, not nationality).
  - 17% of all companies (64), and 33% of those naming a school, name a non-US university: Waterloo 15, IITs 12, Oxford 11, Cambridge 8, Imperial 6, ETH 4, Toronto 4, KTH 3, Polytechnique 3 ([sample CSV](founder_patterns.csv)).
  - 72% of these companies (46 of 64) are nonetheless US-headquartered ([sample CSV](founder_patterns.csv)).
- **Relocation norms.**
  - Garry Tan said in January 2024 that "you sort of have to be in San Francisco". YC "highly encourages" founders to live near its Dogpatch office, and claims SF-built startups do better ([Fortune, 2024-01-12](https://fortune.com/2024/01/12/garry-tan-founders-y-combinator-headquarters)).
  - The batch is run in person in San Francisco ([Forbes Australia, 2024-04-24](https://www.forbes.com.au/covers/innovation/y-combinator-startup-factory/)).
  - The W24 post says many founders decided to make SF home ([YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)).
- **Non-US hardware hubs.** The non-US part of W26 skews to energy, defense, healthcare and industrial robotics, with hubs in London, Munich, Amsterdam, Copenhagen and Sydney ([Extruct W26](https://www.extruct.ai/research/ycw26/)).

### Inferences
- **YC functions as a relocation pipeline.** Confidence: high for the HQ pattern, medium for the mechanism. Roughly half of founders are educated abroad, yet about 85–90% of companies list US headquarters and about three-quarters list San Francisco by 2026. Acceptance correlates with willingness to move to SF.
- **The rising SF share partly reflects the hardware and defense mix and YC's push to cluster founders.** Confidence: low-medium. Directory locations are self-updated and may lag or lead the actual move.

### Gaps
- Directory HQs are current self-reports, not location at application. No official YC statistic on international founder share for 2024–2026 batches was found. Founder nationality was deliberately not collected.

---

## Trends across 2024, 2025 and 2026 batches

### Takeaway
Three shifts stand out across W24 to F26:
1. **A swing toward hardware, robotics and defense.** It went from 10% to 24% of the sample (p=0.004) and from 7% to 20% Industrials in the population, consistent with YC's own "hard tech 8%→20%".
2. **More experienced founders.** Repeat founders rose from 21% to 34% of companies (p=0.025), and YC-network founders from 9% to 15%.
3. **Slightly more students and dropouts.** They rose from 6% to 12% (p=0.09).

Big-tech alumni shares drifted down slightly (31%→24%, not significant). Domain-expertise rates were flat (48% strict in both 2024 and 2026). SF concentration rose sharply in the population.

### Cited Findings
- **Per-year flags** (yes / all, known-only in brackets; [sample CSV](founder_patterns.csv)):

| Year | n | Technical | Repeat founder | Prior YC founder | PhD | Student/dropout | Domain expert (any) | Big-tech alum | Unicorn-startup alum | Top-US school | Non-US school | HQ SF | HQ US |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2024 | 102 | 89% [97%] | 21% [24%] | 4% [5%] | 6% [7%] | 6% [7%] | 55% [62%] | 31% | 23% | 43% | 18% | 69% | 90% |
| 2025 | 136 | 83% [97%] | 21% [31%] | 7% [11%] | 4% [7%] | 12% [19%] | 36% [48%] | 21% | 7% | 36% | 12% | 63% | 85% |
| 2026 | 136 | 88% [98%] | 34% [40%] | 8% [10%] | 7% [8%] | 12% [15%] | 55% [63%] | 24% | 12% | 36% | 22% | 72% | 87% |

- **Per-batch flags** (yes / all [known]; n=34 each; [sample CSV](founder_patterns.csv)):

| Batch | Technical | Repeat | Prior YC | PhD | Student/dropout | Domain (any) | Big tech | Top-US school | HQ SF |
|---|---|---|---|---|---|---|---|---|---|
| W24 | 88% [100%] | 21% [26%] | 9% [11%] | 9% [11%] | 6% [7%] | 50% [63%] | 38% | 35% | 62% |
| S24 | 94% [94%] | 21% [23%] | 3% [3%] | 9% [10%] | 0% [0%] | 59% [61%] | 32% | 53% | 85% |
| F24 | 85% [97%] | 21% [24%] | 0% [0%] | 0% [0%] | 12% [13%] | 56% [63%] | 24% | 41% | 59% |
| W25 | 82% [93%] | 18% [25%] | 3% [5%] | 3% [5%] | 21% [30%] | 41% [50%] | 18% | 32% | 56% |
| X25 | 71% [96%] | 21% [39%] | 9% [18%] | 0% [0%] | 3% [6%] | 26% [50%] | 15% | 21% | 65% |
| S25 | 97% [100%] | 15% [21%] | 6% [8%] | 6% [8%] | 12% [15%] | 44% [50%] | 32% | 53% | 71% |
| F25 | 82% [100%] | 32% [39%] | 12% [16%] | 9% [13%] | 15% [22%] | 32% [41%] | 21% | 38% | 62% |
| W26 | 88% [97%] | 38% [42%] | 12% [13%] | 3% [3%] | 9% [10%] | 53% [58%] | 21% | 47% | 74% |
| X26 | 88% [100%] | 38% [50%] | 9% [12%] | 12% [15%] | 3% [4%] | 59% [65%] | 32% | 32% | 59% |
| S26 | 88% [97%] | 32% [34%] | 6% [6%] | 6% [6%] | 26% [28%] | 50% [57%] | 29% | 35% | 71% |
| F26 | 85% [100%] | 26% [36%] | 6% [8%] | 6% [8%] | 12% [16%] | 59% [74%] | 15% | 29% | 85% |

- **2024 vs 2026 two-proportion tests** ([sample CSV](founder_patterns.csv)):
  - Repeat founder: 21%→34%, p=0.025.
  - Hardware category: 10%→24%, p=0.004.
  - Student/dropout: 6%→12%, p=0.087.
  - Listed-solo: 29%→19%, p=0.064.
  - Big-tech alumni: 31%→24%, p=0.22.
  - Prior YC founder: 4%→8%, p=0.19.
  - Top-US school: 43%→36%, p=0.27.
  - Strict domain expertise: 48%→48%, p=0.97.
  - Substantive-bio share (84%→82%) did not change, so the 2024–2026 comparisons are not driven by disclosure differences. The 2025 dip *is* partly a disclosure artefact (62% substantive).
- **Population industry mix** (yc-oss `industry`):
  - Industrials: 7% (2024), 10% (2025), 20% (2026); 24% in each of S26 and F26.
  - B2B: 63% → 65% → 57%; 51% in F26.
  - Consumer: 9% → 7% → 5%.
  - Healthcare: 11% → 7% → 8%.
  - ([yc-oss batch files](https://yc-oss.github.io/api/batches/fall-2026.json))
- **Published industry mix.**
  - YC's Diana Hu (September 2026): hard tech rose "from 8% to 20%" of accepted companies over 12–18 months. Robotics went from 1% to 6–7%, US manufacturing from 4% to 10%, defense from 1.5% to 5%, semiconductors/photonics from 1% to about 4%, and power infrastructure from 1% to about 3% ([The Paper](https://m.thepaper.cn/newsDetail_forward_34111547); [Summify](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV)).
  - Specter: Industrials rose from 1.8% (2023) to 9.0% (2025) of companies ([Specter](https://www.tryspecter.com/blog/y-combinator-unpacked-2025)).
  - W24 was 65% B2B, 11% consumer, 10% healthcare, 8% fintech and 4% industrials ([YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)).
- **Founder-type trend in published data.**
  - Rebel Fund describes founders getting younger since 2023: average age about 26, with "over half" aged 25 or younger ([Heyman via search excerpt](https://jaredheyman.medium.com/on-the-new-y-combinator-3c28e548896c)).
  - Extruct's average years of experience fell to 5.8 in W26 ([Extruct W26](https://www.extruct.ai/research/ycw26/)).
  - Crunchbase/YC data show returning YC founders at a high of 65 in 2025 ([Tech Times](https://www.techtimes.com/articles/323376/20260806/yc-data-454-repeat-founders-reveal-how-ai-rewriting-second-act-playbooks.htm)).
  - YC partners in 2026 described experienced founders' resurgence alongside solo founders and hard tech ([Summify](https://summify.io/discover/the-state-of-startups-in-2026-yslXlV)).
- **Selectivity and scale.**
  - W24: 260 companies from more than 27,000 applications, an acceptance rate under 1% ([YC blog](https://www.ycombinator.com/blog/meet-the-yc-winter-2024-batch)).
  - YC moved to four batches a year from Fall 2024 ([Tech Times](https://www.techtimes.com/articles/323376/20260806/yc-data-454-repeat-founders-reveal-how-ai-rewriting-second-act-playbooks.htm)).
  - 2026 batches total 853 companies in yc-oss, against 590 in 2024 ([yc-oss meta](https://yc-oss.github.io/api/meta.json)).

### Inferences
These are the cross-cutting inferences about who gets accepted, with confidence for each.
1. **The modern YC admit is a technical team of two, usually under-credentialed on paper but showing evidence of shipping.** Confidence: high. Examples are revenue, exits, open-source traction and products built as teenagers.
2. **YC widened its intake toward founders who have done it before.** Confidence: medium. The share of companies with a repeat founder rose by more than half between 2024 and 2026 (statistically significant), and YC-network ties (prior YC founders and ex-YC-startup employees) rose from about 9% to 15%. Larger, more frequent batches give alumni more slots, and YC partners now talk up experienced founders.
3. **At the same time, YC keeps a growing slot for very young dropouts.** Confidence: medium-low (p≈0.09). The result is a barbell; the mid-career big-tech engineer without startup experience is, if anything, slightly less prominent (not significant).
4. **The category mix is shifting the founder mix.** Confidence: medium-high. As hardware, defense and energy rose from about 7–10% to about 20–24%, YC accepted more founders from SpaceX, Anduril, NASA, the military and national labs, plus domain PhDs. These teams show the highest rates of strict founder–market fit (about 69%).
5. **Founder–market fit is not a universal filter.** Confidence: medium. It is near-universal in fintech and hardware, and optional in AI agents, infra and consumer. Founders pitching a regulated or physical market without insider experience are the minority among those accepted.
6. **Accepted companies increasingly end up in San Francisco.** Confidence: high. 82% of F26 companies list SF, even though about half of founders are educated abroad.

### Gaps
- Batch-level differences of under about 15 points are not distinguishable with n=34 per batch.
- I found no published per-batch series for repeat founders, PhDs or domain expertise to validate these trends.
- F26 pages may still be incomplete.
- Bios reflect 2026 updates for all batches, which may advantage older batches, whose founders have had time to add context, or newer ones, whose bios were freshly written.
