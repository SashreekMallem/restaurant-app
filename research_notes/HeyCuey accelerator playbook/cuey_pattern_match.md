# Cuey (heycuey.com) against the accelerator patterns: comparable set, base rates, founder fit, scorecard, hidden lines and futures

Analysis date: 2026-12-04. This note mostly re-analyses the earlier notes and CSVs in this repository, with targeted web checks on recent exits and platform moves. The comparable set (76 companies) is in [cuey_comparable_set.csv](cuey_comparable_set.csv).
- Labels: "founder-only" marks facts only Cuey's founder knows. "Founder-provided" marks the one fact that came from the task brief, not from a public source: the founder is currently solo and open to adding a cofounder. Inferences carry confidence labels.
- Scripts and raw downloads are in `/tmp/claude-0/s/115388395357/scratchpad/patternmatch/` (`scripts/`, `raw/`, `out/`).
- Founder information is limited to public professional bios on YC directory pages.

## Q1. Cohort base rates: how big is Cuey's slice, how has it fared, how often did its companies pivot, and who bought them?

### Takeaway
Cuey's slice is small but fashionable: 76 of 5,116 accelerator companies (1.5%), or 60 of 2,063 YC companies (2.9%). At YC it rose from 2.0% of 2024 batches to 3.8% of 2026 batches and peaked at 6.8% of X26, driven by tools for coding agents. Survival looks high only because the companies are young. The exits so far are early team-style acquisitions in which the product was shut down or open-sourced: Speck; Conductor, bought by Meta; and HumanLayer, bought by Factory. Close to half the YC companies in the slice reached it by pivoting from another idea.

### Cited Findings

**How the comparable set was defined (rule plus manual review)**
- Universe: 5,116 company rows.

  | Source | Companies |
  |---|---|
  | YC (2024–2026 batch files) | 2,063 |
  | a16z speedrun | 296 |
  | Other US programs | 272 |
  | Techstars | 1,044 |
  | Global programs | 1,441 |

  Sources: [yc_2024_batches.csv](../Accelerator%20startups%202024%20to%202026/yc_2024_batches.csv); [yc_2025_batches.csv](../Accelerator%20startups%202024%20to%202026/yc_2025_batches.csv); [yc_2026_batches.csv](../Accelerator%20startups%202024%20to%202026/yc_2026_batches.csv); [us_vc_accelerators.csv](../Accelerator%20startups%202024%20to%202026/us_vc_accelerators.csv); [techstars.csv](../Accelerator%20startups%202024%20to%202026/techstars.csv); [global_accelerators.csv](../Accelerator%20startups%202024%20to%202026/global_accelerators.csv).
- Keyword rule. Case-insensitive regexes ran over name, one-liner and description. For YC rows they also ran over yc-oss `long_description` and `tags` ([yc-oss API](https://yc-oss.github.io/api/companies/all.json), snapshot 2026-12-04T12:07Z). Four families:
  - **A (meetings and calls):** `meetings?`, `notepad`, `transcri*`, `note-tak*`, `meeting (assistant|copilot|memory|agent|bot)`, `in-call`, `live calls`, `during (your) calls`, `video calls`, `sales calls`, `zoom`, `google meet`, `microsoft teams`, `joins (your) meetings`, `real-time copilot`, `bot-free`.
  - **B (voice):** `dictat*`, `voice keyboard`, `voice typing`, `speech-to-text`, `voice interface`, `push-to-talk`, `hold a key`, `talk to your computer|mac|agent`, `voice (input|command|assistant|os)`, `replace your keyboard`. Two extra scans ran: "voice/speech AND (mac|desktop|keyboard|any app|terminal|IDE|wearable…)" and "notch|menu bar|Mac app|on your Mac".
  - **C (coding agents):** `coding agents?`, `claude code`, `codex`, `cursor`, `agentic (coding|engineering)`, `agent sessions`, `parallel agents`, `run … agents`, `software factory`, `agent (inbox|control plane|orchestration)`, `ACP`.
  - **D (memory and companions):** `memory (layer|for agents|for teams)`, `company brain`, `shared (memory|context)`, `context (layer|engine)`, `agent memory`, `second brain`, `remembers everything`, `personal (AI|assistant|agent)`, `AI (assistant|companion|coworker|teammate) for/on/in`, `desktop (assistant|app|agent)`, `on-device`, `(reads) your screen`, `MCP`, `institutional (knowledge)`.
- The rules returned 331 hits: D 164, C 120, A 69, B 17. Every hit was then reviewed by hand.
- Included: products in one of four slices:
  - A: horizontal or sales meeting/call assistants, in-call copilots, meeting translation, meeting-bot infrastructure, note-capture hardware.
  - B: voice interfaces to computers and agents, and conversation speech stacks.
  - C: human-side tooling for coding agents, such as desktop or terminal apps, orchestration, monitoring, approvals, team coordination, planning and session memory.
  - D: horizontal memory or company-brain layers, local personal context, and desktop assistants that observe the screen or meetings.
- Excluded:
  - phone voice agents;
  - vertical scribes and vertical "brains";
  - coding agents themselves and "Claude Code for X";
  - code review, testing and verification;
  - sandboxes, compute, cost optimizers and MCP gateways;
  - general "AI employee" products and consumer companions.
- Each kept company was rated 1 (closest), 2 (adjacent) or 3 (distant). Result: 76 companies, of which 18 are rated closest. — [cuey_comparable_set.csv](cuey_comparable_set.csv)

**Count and share of batch**

| Program and year | All companies | In set | Share |
|---|---|---|---|
| YC 2024 | 590 | 12 | 2.0% |
| YC 2025 | 620 | 16 | 2.6% |
| YC 2026 | 853 | 32 | 3.8% |
| YC total | 2,063 | 60 | 2.9% |
| a16z speedrun (2025: 2/101; 2026: 5/138) | 296 | 7 | 2.4% |
| Other US programs (set members: Granola and Symphonic Labs from AI Grant, Inerrata from Alchemist, Scriben from SPC) | 272 | 4* | 1.5% |
| Techstars (Pique) | 1,044 | 1 | 0.1% |
| Global programs (set members: MeetStream AI from Antler SEA, Simular from Google for Startups, Open Swarm and Goldfish from EF SF) | 1,441 | 4* | 0.3% |
| All | 5,116 | 76 | 1.5% |

\*Program grouping follows the source CSVs: Google for Startups and EF San Francisco companies sit in the global file. Source: the CSVs above and [cuey_comparable_set.csv](cuey_comparable_set.csv).

- YC by batch (set / batch size): W24 7/248 (2.8%); S24 4/248 (1.6%); F24 1/94 (1.1%); W25 5/164 (3.0%); X25 3/143 (2.1%); S25 2/167 (1.2%); F25 6/146 (4.1%); W26 6/197 (3.0%); **X26 13/191 (6.8%)**; S26 6/226 (2.7%); F26 7/239 (2.9%). — same sources
- Slice mix at YC (2024 / 2025 / 2026). Growth is in coding-agent tooling and memory. — same sources

  | Slice | 2024 | 2025 | 2026 |
  |---|---|---|---|
  | A, meetings and calls | 2 | 7 | 4 |
  | B, voice | 1 | 3 | 4 |
  | C, coding-agent tooling | 6 | 4 | 15 |
  | D, memory | 3 | 2 | 9 |

- At least 14 YC companies in the set build a human-side control surface or coordination layer for coding agents: Conductor, cmux, Centauri, HumanLayer, Codevisor, Emdash, Current, Paradev, Vespin, Linzumi, Rindler, herdr, Agent Relay, OpenCrawl. — [cuey_comparable_set.csv](cuey_comparable_set.csv)
- At least 8 YC companies from F25 to F26 build shared context or memory for a team's agents, which is Cuey's stated roadmap direction: Nessie, Linzumi, Memory Store, Wato, Glen, Mosaic, Agent Relay, OpenCrawl. — [cuey_comparable_set.csv](cuey_comparable_set.csv); Cuey's roadmap is "Next: a meeting for your team's agents" ([heycuey.com](https://heycuey.com)).

**Status today (YC directory status in the batch CSVs)**

| Cohort | All YC: Active / Acquired / Inactive | Dev tools + AI infra | Cuey set |
|---|---|---|---|
| 2024 | 517 / 27 (4.6%) / 46 (7.8%) of 590 | 107 / 6 (4.7%) / 16 (12.4%) of 129 | 9 / **3 (25%)** / 0 of 12 |
| 2025 | 590 / 16 (2.6%) / 14 (2.3%) of 620 | 152 / 7 (4.3%) / 4 (2.5%) of 163 | 15 / 0 / 1 (Coasts) of 16 |
| 2026 | 843 / 2 / 8 of 853 | 215 / 0 / 3 of 218 | 32 / 0 / 0 of 32 |
| Total | 45 acquired (2.2%), 68 inactive (3.3%) | 13 acquired (2.5%), 23 inactive (4.5%) | 3 acquired (5.0%), 1 inactive (1.7%) |

- Sources: the three YC batch CSVs above. All 16 non-YC set companies show "Active" or "Unknown" in the program CSVs; those portfolio pages rarely update status.

**Former names and pivots**
- Rule for a "substantive" former name: lowercase both names, strip parentheses and suffixes (ai, labs, inc, hq, technologies, app, io, dev, so, com, sh), and count the former name only if it is neither equal to nor contained in the current name. — [yc-oss API](https://yc-oss.github.io/api/companies/all.json)

  | Cohort | All YC | Dev + infra | Cuey set |
  |---|---|---|---|
  | 2024 | 47% | 53% | 4/12 (33%) |
  | 2025 | 39% | 43% | 8/16 (50%) |
  | 2026 | 31% | 38% | 13/32 (41%) |

- Hand-coding launch posts, former names and press:
  - 27 of 60 YC set companies (45%) show a product pivot: 8/12 in 2024, 8/16 in 2025 and 11/32 in 2026.
  - 7 more are rename-only: Hyprnote→Char, Duo Labs→Pinch, Juno→Scott AI, Superset→Paradev, OnePatch→OpenCrawl, FISSION→OpenSpec, and a "[Placeholder] Sean Grove NewCo" for Linzumi.
  - In total about 57% show some name or idea change.
  - Sources: each company's YC page (launches and news) and the yc-oss API, as compiled in [cuey_comparable_set.csv](cuey_comparable_set.csv).
- Pivots **into** coding-agent tooling: 11 of the 25 YC slice-C companies (44%). Each row gives the former idea, then the current one.

  | Company | Former idea | Now |
  |---|---|---|
  | Conductor | Melty AI code editor (Sep 2024) | parallel Claude Codes (Aug 2025) |
  | Codevisor | emojis.com, then Lightbox | macOS app for coding agents |
  | Current | Pops AI games (May 2026) | runs hundreds of coding agents |
  | Vespin | Stage code review (May 2026) | inbox for coding agents |
  | Rindler | website-to-API (Jul 2026) | multi-agent desktop app |
  | cmux | Manaflow AI ops (Jul 2024) | terminal for coding agents (Mar 2026) |
  | Centauri | finance ETL (Mar 2024) | coding-agent management layer |
  | Nuanced | AI image detection (Feb 2024) | spec-first coding app |
  | Sparkles | Lovable for existing projects | team coding agents |
  | HumanLayer | human-in-the-loop API | multiplayer coding-agent IDE |
  | Coasts | JSX Tool | worktree isolation; now Inactive |

  Source: [cuey_comparable_set.csv](cuey_comparable_set.csv), from the YC pages.
- Pivots **into** meetings and calls: 4 of the 13 YC slice-A companies.
  - Memoir: launched in Jun 2026 as an "AI CMO for software companies," then became an AI teammate in calls. Former names: Tachyon, Agentsite, Agentsight, Recon.
  - Logical: from a "proactive desktop copilot" (Nov 2025) to "Nutmeg: the notetaker purpose-built for meetings with screen shares" (Nov 25, 2026).
  - Speck: from "AI-powered web automation" (Mar 2024) to an AI notetaker, then acquired.
  - Peppr: from knowledge capture to an in-call sales teleprompter.
  - Source: [YC Memoir](https://www.ycombinator.com/companies/memoir); [YC Logical](https://www.ycombinator.com/companies/logical); [YC Speck](https://www.ycombinator.com/companies/speck); [YC Peppr AI](https://www.ycombinator.com/companies/peppr-ai)
- Pivot **out of** calls:
  - Pickle went from "AI Body Double for Video Calls" (Feb 2025) to "the personal AI agent network for Asia," with about 700,000 Korean users. — [YC Pickle](https://www.ycombinator.com/companies/pickle-2); [Korea Herald](https://www.koreaherald.com/article/10958329)
- A voice pivot announced two days ago:
  - ReasonBlocks went from an agent-memory and cost tool (Apr 2026) to Jet, "a fast AI assistant that uses your Mac… Hold a key and say what you want done" (Dec 2, 2026). — [YC ReasonBlocks](https://www.ycombinator.com/companies/reasonblocks)

**Public follow-on funding in the set (lower bound; I searched YC page news and the competitor notes only)**
- 2024 YC set: 3 of 12 have a public round.
  - Circleback: $2.5M seed; thousands of paying customers and cash-flow positive. — [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)
  - Mem0: $24M. — [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/)
  - Conductor: $22M Series A (Mar 2026). — [Conductor blog](https://www.conductor.build/blog/series-a)
  - Aqua Voice's reported funding conflicts ($500K to $3.25M). — [competitors.csv](competitors.csv)
- 2025 YC set: 1 of 16. Willow: a ~$4.2–4.5M seed led by BoxGroup, with amount and date conflicting across sources. — [competitors.csv](competitors.csv)
- 2026 YC set: 3 of 32.
  - Pocket: $11M. — [TechCrunch](https://techcrunch.com/2026/06/29/pocket-raises-11m-in-bet-on-rising-demand-for-ai-note-taking-devices/)
  - LightSprint: $6.1M. — [Business Insider](https://africa.businessinsider.com/news/this-y-combinator-startup-raised-dollar61-million-to-let-product-managers-and/x2hx28k)
  - Paradev: $11.5M seed led by USV. — [automater.ai](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)
- Outside YC: Granola (AI Grant Batch 4) has raised $192M in total, including a $125M Series C at a $1.5B valuation (Mar 2026). — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
- Context:
  - In a random 15-company YC sample, 4 had public follow-on funding. — [founder_case_studies.md](../Accelerator%20startups%202024%20to%202026/founder_case_studies.md)
  - 4.2% of young YC companies raised a Series A within a year of Demo Day (2025). — [Venture Curator / Rebel Fund](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations)

**Acquirers and deal shape**
- **Conductor (YC S24) → Meta**, Nov 4, 2026:
  - Terms were undisclosed.
  - The team joins Meta. Core app features keep working until early next year; the cloud service shut down on Nov 20, after which cloud data is deleted.
  - Conductor's batch started in Jul 2024, so the deal came about 28 months later.
  - — [Axios](https://www.axios.com/2026/11/04/meta-acquires-ai-coding-startup-conductor); [TechCrunch](https://techcrunch.com/2026/11/04/meta-acquires-ai-coding-startup-conductor/); [SiliconANGLE](https://siliconangle.com/2026/11/04/meta-acquires-ai-coding-startup-conductor-whose-app-runs-several-coding-agents-at-once/); [InfoWorld](https://www.infoworld.com/article/4245065/meta-acquires-conductor-as-ai-coding-shifts-toward-multi-agent-development.html)
- **HumanLayer (YC F24) → Factory**, early Nov 2026:
  - The creators join Factory. The hosted product will be open-sourced, with at least 30 days of hosted access and refunds.
  - Reports describe "hundreds of daily active users."
  - These details come from search summaries; The New Stack returned 403.
  - — [Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/); [Beri.net](https://www.beri.net/article/factory-humanlayer-acquisition-hosted-platform-30-day-transition-export-self-host-open-source-refunds-coding-agents-customer-continuity)
- **Speck (YC W24)** is "Acquired" in YC's directory. I found no acquirer. — [YC Speck](https://www.ycombinator.com/companies/speck)
- Other deals in or near the category:
  - Woz (YC W25), a Claude Code plugin that cuts token cost, sold to Kapital, a Mexican financial group, for $30M in cash and stock (Oct 19, 2026, per a write-up of a press release). — [Beri.net](https://www.beri.net/article/kapital-woz-acquisition-wozcode-claude-code-cost-plugin-customer-continuity)
  - OpenAI agreed to acquire developer-tooling startup Pierre Computer (Nov 4, 2026). — [SiliconANGLE](https://siliconangle.com/2026/11/04/openai-to-acquire-developer-tooling-startup-pierre-computer/)
  - Superhuman acquired Fathom (Sep 2026). — [Superhuman blog](https://blog.superhuman.com/superhuman-acquires-fathom/)
  - Factory also bought Lumetric. — [Factory](https://factory.ai/news/lumetric)
- All 13 acquired YC dev-tools/AI-infra companies from 2024–2025:
  - Trieve
  - floatingpoint
  - Sepal AI
  - Conductor
  - AutoComputer
  - HumanLayer
  - TensorPool
  - Woz
  - ZeroEntropy
  - Blaxel
  - Propolis
  - Metis
  - cubic

  — [yc_2024_batches.csv](../Accelerator%20startups%202024%20to%202026/yc_2024_batches.csv); [yc_2025_batches.csv](../Accelerator%20startups%202024%20to%202026/yc_2025_batches.csv)

### Inferences
- **The slice is in fashion at YC, so being in it is not itself a negative, but the bar is set by many well-backed peers.** (High confidence.)
  - Its YC share almost doubled from 2024 to 2026 and peaked in X26.
  - The same group partners fund it again and again: Aaron Epstein, Nicolas Dessaigne and Jared Friedman each back 7 of the 60 YC set companies, and Garry Tan backs 6 ([YC company pages](https://www.ycombinator.com/companies)).
  - YC funded near-duplicates in a single batch: X26 alone has Paradev, Current, Linzumi and Vespin.
- **Exits in this slice so far are team acquisitions about two years after the batch, not product buys.** (Medium-high confidence.)
  - Meta shut Conductor's cloud service within weeks of buying it.
  - Factory is open-sourcing HumanLayer's product.
  - Both deals closed in the same week as OpenAI's Pierre deal. That suggests AI labs and agent platforms are buying shipping teams and know-how in agent UX.
  - The 25% acquisition rate of the 2024 set (3 of 12) is small-n, but it is consistent with that reading.
- **Pivoting is the normal path in, not a red flag.** (High confidence.) 45% of the YC set changed product, and 44% of coding-agent tools came from another idea, often within 3–14 months of a launch. The flip side: new direct competitors can appear in a single batch.
- **The low inactive rate says nothing yet about safety.** (High confidence.) Most of the set is under 18 months from its batch. The all-YC 2024 cohort already shows 7.8% inactive, and dev-tools 12.4%.

### Gaps
- Statuses of non-YC set companies are mostly unverified; portfolio pages rarely mark failures.
- Follow-on funding was not searched company-by-company for all 76. The counts above are a lower bound, and most speedrun, EF and Antler rows are "Not checked."
- Deal terms for Conductor and HumanLayer are undisclosed. Speck's acquirer was not found.
- Keyword recall is imperfect: products described without these words may be missing, and the closeness ratings are judgment calls.
- yc-oss status and former-name fields can lag the YC site.

## Q2. Founder patterns: dev-tools/AI-infra founders versus everyone, and how a solo Cuey founder compares

### Takeaway
In the 374-company YC sample, dev-tools/AI-infra founders match the overall sample on technical skill (98% of determinable companies) and prior YC (9%). They are listed solo slightly more often (28% vs 22%) and are slightly less often repeat founders (29% vs 33% of known). Their domain edge is mostly the weak "user-engineer" kind (21% vs 7%). The solo founders who got into Cuey's slice nearly all brought one visible extra: open-source reach, a prior exit or YC company, or many years at a relevant tool company. Publicly, Cuey shows none of these today.

### Cited Findings

**Founder flags from the 374-company sample**

The table is recomputed from [founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv), category "AI infra/dev tools/security". "Known" excludes "unknown" values.

| Flag | All (n=374) | Dev tools/AI infra (n=101) | All other categories (n=273) |
|---|---|---|---|
| Listed with one founder | 22% | 28% | 20% |
| Mean founders listed | 1.97 | 1.93 | 1.99 |
| Technical founder (of known) | 86% (98%) | 86% (98%) | 86% (98%) |
| Repeat founder (of known) | 26% (33%) | 23% (29%) | 27% (34%) |
| Prior YC founder (of known) | 7% (9%) | 7% (9%) | 7% (9%) |
| Student or dropout present | 11% | 8% | 12% |
| Big-tech employer named | 25% | 29% | 24% |
| Any domain expertise (of known) | 48% (58%) | 55% (67%) | 45% (54%) |
| Of which "user-engineer" only | 7% | 21% | 1% |
| Strict domain expertise (industry, function or research) | 41% | 35% | 44% |
| HQ in San Francisco | 68% | 75% | — |

- Dev-tools trend by YC year (2024 / 2025 / 2026): listed solo 36% / 24% / 25%; repeat founder 21% / 22% / 25%; strict domain expertise 50% / 29% / 28%; big-tech employer 32% / 22% / 34%. — [founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv)
- The 28 dev-tools companies listed with one founder:
  - Repeat founder: 4 yes, 17 no, 7 unknown.
  - Technical: 19 yes, 2 no, 7 unknown.
  - Domain-expertise type: user-engineer 6, function 3, research 2, industry 1, none recorded 16.
  - All 82 one-founder companies: repeat founder 13 yes, 52 no, 17 unknown.
  - — [founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv)
- Adjusted for founders who simply did not create a profile, the solo rate is about 17%. Repeat founders rose from 21% (2024) to 34% (2026). — [founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md)

**External context**
- F26 batch: "Solo founders run 22% of F26 companies." More than half of those solo founders had cofounded a company before, and more than nine in ten classified founders are technical. — [Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)
- YC partner Diana Hu: solo-founder companies rose from about 5% of admits to "over eighteen, nineteen percent." — [YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026)
- YC FAQ: "We regularly accept solo founders. That said, our advice remains that one-person startups are tough." — [YC FAQ](https://www.ycombinator.com/faq)
- Harj Taggar:
  - "In 90% of the cases, you should really spend all of your efforts trying to find a great co-founder."
  - The exception: a founder with a specific idea and domain experience who can build. Such a founder can start alone and bring a cofounder on later.
  - — [YC Library, "How To Find A Co-Founder"](https://www.ycombinator.com/library/Ld-how-to-find-a-co-founder)
- Carta: solo founders started 30% of 2024 startups but received only 14.7% of cash raised in priced rounds. This figure was seen via search snippet only. — [Carta](https://carta.com/data/solo-founders-report/)

**Cuey's comparable set: founder profiles from 60 YC company pages**
- Of the 60 pages, 21 list one founder and 1 (HeyClicky) lists none. Only 5 show a team size of 1: Current, Epicenter, Graphify Labs, herdr and Memoir. — [YC company pages](https://www.ycombinator.com/companies)
- A one-founder listing does not prove a solo company:
  - HumanLayer lists one founder, but press describes two creators. — [Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/)
  - Willow lists one founder, but TechCrunch describes cofounders. — [TechCrunch](https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said)
- What the one-founder-listed set companies show publicly:

  | Type of extra | Company | Public signal | Source |
  |---|---|---|---|
  | Open-source reach | Graphify Labs | Open-source tool with 116K+ (bio) to 152K+ (company text) GitHub stars | [YC](https://www.ycombinator.com/companies/graphify-labs) |
  | Open-source reach | OpenSpec | 20k+ stars | [YC](https://www.ycombinator.com/companies/openspec) |
  | Open-source reach | Epicenter | About 10k commits a year; worked at three YC startups | [YC](https://www.ycombinator.com/companies/epicenter) |
  | Prior exit or prior YC | Glen | First company bootstrapped to a ~$500K acquisition; ex-Composio | [YC](https://www.ycombinator.com/companies/glen) |
  | Prior exit or prior YC | Linzumi | OpenAI post-training; founded OneGraph, acquired by Netlify | [YC](https://www.ycombinator.com/companies/linzumi) |
  | Prior exit or prior YC | Emdash | Previously founded Soff (YC S24); MIT CSAIL research | [YC](https://www.ycombinator.com/companies/emdash) |
  | Years at relevant tool companies | HumanLayer | 7 years at Replicated | [YC](https://www.ycombinator.com/companies/humanlayer) |
  | Years at relevant tool companies | Nuanced | 7+ years at GitHub | [YC](https://www.ycombinator.com/companies/nuanced) |
  | Years at relevant tool companies | Current | 6 years building creative tools used by millions; Playground AI | [YC](https://www.ycombinator.com/companies/current) |
  | Years at relevant tool companies | herdr | Led AI engineering teams | [YC](https://www.ycombinator.com/companies/herdr) |
  | No visible extra | Memoir | UIUC; IMC Trading; PwC | [YC](https://www.ycombinator.com/companies/memoir) |

  Memoir launched in the batch under a different idea and had four earlier names.
- Teams in the closest analogs:
  - Agent Relay: Tailwind founder (14 years, eight-figure ARR) plus a founding engineer from Nango.
  - Paradev: all three founders previously cofounded YC companies.
  - Memory Store: a Thiel Fellow with 60M weekly NPM downloads, plus the builder of Julep (7K stars).
  - Conductor: CEO previously led growth at Replicate.
  - Circleback: a Stripe engineer who led the first LLM integration in Stripe support, plus a Tableau senior engineer.
  - — [YC Agent Relay](https://www.ycombinator.com/companies/agent-relay); [YC Paradev](https://www.ycombinator.com/companies/paradev); [YC Memory Store](https://www.ycombinator.com/companies/memory-store); [YC Conductor](https://www.ycombinator.com/companies/conductor); [YC Circleback](https://www.ycombinator.com/companies/circleback)
- 18 set companies also appear in the 374-company sample:
  - Centauri, Nuanced, Driver, cmux, Peppr, Willow, Hyperspell, AirCaps, Pocket, Turnstone, Emdash, OpenSpec, Paradev, Current, LightSprint, Rindler, herdr, Agent Relay.
  - 8 of them are coded user-engineer, and 7 are repeat founders.
  - — [founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv)

### Inferences
- **The typical accepted founder in Cuey's category:**
  - two technical founders, based in San Francisco;
  - a big-tech or startup engineering background (about 3 in 10 name a big-tech employer);
  - domain fit of the "I am the user" kind;
  - about one in three a repeat founder.

  (High confidence; the figures come straight from the sample.)
- **A solo founder in this slice usually needs a visible extra.** (Medium-high confidence.) Of the one-founder-listed YC set companies with readable bios, all but Memoir show open-source reach, a prior exit or YC company, or deep tenure at a developer-tool company. Memoir is the closest "solo, no visible extra" analog, but it was accepted under a different idea and reached calls later. It shows YC will back a solo founder, not that YC backs this idea from a solo founder without traction.
- **How Cuey compares on public evidence:**
  - **Technical ability:** it is the one strong signal. Cuey has shipped a native macOS app with on-device speech-to-text, speaker diarization and voiceprints, six agent integrations and approvals in the notch ([heycuey.com](https://heycuey.com)). (Medium-high confidence that this reads as "technical.")
  - **Unknown (founder-only):** repeat founding, prior YC, big-tech background, years spent as an engineer in meeting-heavy roles, and location plans.
  - **If none of those apply,** Cuey sits with the roughly two-thirds of solo dev-tool admits who are not repeat founders. Those founders mostly carried OSS or usage proof.
- **Anonymity is itself a negative signal.** (High confidence.) The site has no team page and no founder name ([heycuey_profile.md](heycuey_profile.md)). Partners pattern-match on founders. The closest analogs lead with founder bios.

### Gaps
- Founder-only:
  - Cuey founder's background: prior startups or exits, employers, years of engineering, prior YC applications, willingness to move to San Francisco, and any candidate cofounder.
- Limits of the data:
  - Bios on YC pages are short and current, so all flags are floors.
  - No program publishes acceptance rates for solo founders versus teams.

## Q3. Stage at acceptance for the closest analogs: what signal they had and what happened next

### Takeaway
The closest analogs got in on one of two signals. Some were teams partners would back before the product existed (Paradev, Linzumi, Agent Relay, Memory Store, Glen). Others had products already pulling users (Granola, Circleback, OpenWhispr). Several entered on a different idea and reached Cuey's space only later (Conductor, HumanLayer, Memoir, Mosaic, HeyClicky). Large rounds went to products with visible pull, and the exits were team acquisitions.

### Cited Findings

| Analog (program, batch) | Founded | Visible signal at or near acceptance | What happened next | Sources |
|---|---|---|---|---|
| Granola (AI Grant Batch 4, 2024) | — | Launched 2024. Grew "10% every week since launch," mainly by word of mouth among VCs and founders. | $20M (Oct 2024); $43M Series B at $250M (May 2025); $125M Series C at $1.5B (Mar 2026). Added an MCP server (Feb 2026) and APIs because "AI meeting notes are becoming a commodity." | [TechCrunch Oct 2024](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m); [TechCrunch May 2025](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features); [TechCrunch Mar 2026](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/) |
| Circleback (YC W24) | 2023 | Two founders (Stripe's first LLM support integration; Tableau). Product launched in batch on Jan 30, 2024. | $2.5M seed (Nov 2024); thousands of paying customers; cash-flow positive. Active. | [YC](https://www.ycombinator.com/companies/circleback); [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/) |
| Char, formerly Hyprnote (YC S25) | 2023 | Three founders; an open-source "AI notetaker for enterprises" (Aug 2025 launch). | Renamed. Now a local-first Mac notepad and command center with bot-free capture and an MCP server for Claude Code, Cursor and Codex. No funding found. | [YC](https://www.ycombinator.com/companies/char) |
| Memoir (YC X26) | 2026 | Solo, team size 1. Launched in batch as "AI CMO for software companies" (Jun 2026); four earlier names. | Pivoted to an AI teammate that joins calls (Google Meet first). No funding found. | [YC](https://www.ycombinator.com/companies/memoir); [competitors.csv](competitors.csv) |
| OpenWhispr (a16z speedrun SR007, 2026) | — | 10,000+ DAU (+30% MoM), $120K+ ARR (+25% MoM), open source. | Active; speedrun standard terms. | [speedrun](https://speedrun.a16z.com/companies/openwhispr) |
| Aqua Voice (YC W24) | 2023 | Two founders; voice-only text editor launched in batch (Mar 2024). | Desktop dictation (Dec 2024), then a notetaker and MCP. Funding reports conflict. | [YC](https://www.ycombinator.com/companies/aqua-voice); [competitors.csv](competitors.csv) |
| HeyClicky (YC X26) | 2026 | No founders listed. Earlier names makesomething and Humansongs. Launched May 2026 as an "AI buddy that lives next to your computer cursor." | Active. No funding found. | [YC](https://www.ycombinator.com/companies/heyclicky) |
| Conductor (YC S24) | 2024 | Team; CEO previously led growth at Replicate. Entered as Melty, an open-source AI code editor (Sep 2024 launch). | Pivoted (Aug 2025) to "run a bunch of Claude Codes in parallel." $22M Series A (Mar 2026), with 10x user growth since Jan 2026 and "100k+ builders." Acquired by Meta (Nov 4, 2026). | [YC](https://www.ycombinator.com/companies/conductor); [Conductor blog](https://www.conductor.build/blog/series-a); [Axios](https://www.axios.com/2026/11/04/meta-acquires-ai-coding-startup-conductor) |
| HumanLayer (YC F24) | 2023 | Founder spent 7 years at Replicated. Launched a human-in-the-loop API (Oct 2024). TechCrunch named it one of four F24 startups enterprises should watch. | Pivoted to a multiplayer coding-agent IDE. Acquired by Factory (Nov 2026) with "hundreds of daily active users"; product to be open-sourced. | [YC](https://www.ycombinator.com/companies/humanlayer); [TechCrunch](https://techcrunch.com/2024/12/07/the-four-startups-from-ycs-fall-batch-that-enterprises-should-pay-attention-to/); [Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/) |
| Paradev, formerly Superset (YC X26) | 2026 | Three founders who had all cofounded YC companies before. Company founded the year of its batch. | Open-source launch (May 2026); 11,000+ stars in five months; $11.5M seed led by USV (Oct 2026). | [YC](https://www.ycombinator.com/companies/paradev); [automater.ai](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/) |
| Linzumi (YC X26) | 2025 | Founder from OpenAI post-training who founded OneGraph (acquired by Netlify). The company's former name was "[Placeholder] Sean Grove NewCo." | Launched Jun 2026 as team chat to direct coding agents. No funding found. | [YC](https://www.ycombinator.com/companies/linzumi) |
| Glen (YC S26) | 2026 | Ex-Composio; prior bootstrapped exit of about $500K. | Launched Aug 2026 as a "shared learning layer for all the agents in your organization." No funding found. | [YC](https://www.ycombinator.com/companies/glen) |
| Mosaic (YC S26) | 2026 | Two founders, one ex-NVIDIA. The company says its earlier multiplayer coding environment "went viral." Former names Synq Labs and Emergent Computing. | Repositioned as shared memory for a team's agents (Aug 2026). No funding found. | [YC](https://www.ycombinator.com/companies/mosaic-inc) |
| Agent Relay (YC F26) | 2026 | Tailwind founder (14 years, eight-figure ARR) plus a Nango founding engineer. | Open-source "Slack for your team's coding agents" (Oct 2026). Too early for outcomes. | [YC](https://www.ycombinator.com/companies/agent-relay) |
| Memory Store (YC X26) | 2025 | A Thiel Fellow with 60M weekly NPM downloads, plus Julep (7K stars). | "Your company's brain": turns meetings, Claude sessions and Slack into shared context (May 2026). No funding found. | [YC](https://www.ycombinator.com/companies/memory-store) |

- Background: about 40% of each YC batch is "just an idea." Only 7% of recent batches had more than $50K monthly revenue at acceptance, and about half of companies applied more than once. — [YC FAQ](https://www.ycombinator.com/faq)
- In founder testimony, rejections of dev-tool and infra companies cite "moat" and a "crowded category." Later acceptances followed new evidence: GitHub stars and enterprise inbound for Metorial, and a viral launch for InsForge. — [Metorial](https://metorial.com/blog/open-sourcing-the-yc-application); [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries); [selection_and_stage.md](../Accelerator%20startups%202024%20to%202026/selection_and_stage.md)

### Inferences
- **None of the 15 closest analogs entered with Cuey's current profile on this idea:** solo, no public traction, no visible founder pedigree, closed distribution. (High confidence.) Memoir and HeyClicky come closest on visible signals, but both entered under a different idea or name.
- **Two routes worked in this slice:** (Medium-high confidence.)
  - **Team conviction:** prior founders, exits or large OSS reach. This route fits companies founded in the same year as their batch, such as Paradev, Glen, Agent Relay and Linzumi.
  - **Usage evidence:** Granola, Circleback, OpenWhispr.
  - Cuey can realistically take only the second route unless the founder has an undisclosed track record.
- **The "real" product often arrives after acceptance.** (Medium confidence.) Conductor pivoted about 13 months after its batch, then grew. HumanLayer's exit product was its second idea. If Cuey gets into an accelerator, partners will be betting on the founder's ability to find the wedge, not on the current feature set.

### Gaps
- Metrics at the moment of application are almost never public. The "signal" column relies on founder bios, founding year versus batch, and launch timing.
- OpenWhispr's metrics are as of the speedrun page date, not its application.
- Granola's founder backgrounds and Sentra's details were not re-checked here.

## Q4. Scorecard: Cuey against each acceptance and breakout pattern

### Takeaway
Cuey scores strong on theme fit and probably on technical ability. It scores weak on every pattern that partners in this slice actually used to choose between near-duplicate teams: team, track record, usage proof, distribution, a differentiated wedge, and company readiness. The fastest way to reach "strong" is evidence: weekly active engineers, retention and team pilots. The second is a cofounder or a disclosed track record.

### Cited Findings

**Patterns and their sources**
- Technical founder: 98% of determinable admits have one. — [founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md)
- YC now invites evidence of how founders build with coding agents: an optional coding-agent session (Spring 2026) and a "Paxel builder report." — [HN, Feb 2026](https://news.ycombinator.com/item?id=46889045); [YC FAQ](https://www.ycombinator.com/faq)
- Solo founders: 17–22% of admits. More than half of F26 solo admits had cofounded before. — [founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md); [Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)
- Repeat founders: 26% overall (33% of known), rising to 34% by 2026. — [founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md)
- Breakouts paired an unfair founder advantage with early evidence. The advantages: domain insider, repeat founder with an exit, deep technical pedigree, or viral open-source pull. — [founder_case_studies.md](../Accelerator%20startups%202024%20to%202026/founder_case_studies.md)
- Early moats: "the only moat that startups have at the beginning is really just speed." — [YC Library, "The 7 Most Powerful Moats For AI Startups"](https://www.ycombinator.com/library/Mx-the-7-most-powerful-moats-for-ai-startups)
- In consumer AI, "what matters is velocity." — [a16z](https://a16z.com/momentum-as-ai-moat/)
- YC is about 83% Bay Area. — [Lobster Capital](https://lobstercap.substack.com/p/ycs-evolution-tells-you-everything)
- 75% of dev-tool companies in the sample are headquartered in San Francisco. — [founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv)
- YC's Requests for Startups have covered voice AI, AI personal assistants, the company brain, software for agents and AI dev tools in recent batches. — [YC RFS](https://www.ycombinator.com/rfs); [selection_and_stage.md](../Accelerator%20startups%202024%20to%202026/selection_and_stage.md)

**Cuey's public state**
- Free beta. Requires macOS 14.4+ on Apple silicon. An activation key, requested by email, is needed.
- DMG dated Nov 28, Terms effective Nov 30, site updated Dec 4, 2026.
- No customer logos, testimonials, user counts, press, social links, GitHub or team page.
- Governing law is Georgia; no legal entity is named.
- — [heycuey_profile.md](heycuey_profile.md); [heycuey.com](https://heycuey.com); [Terms](https://www.heycuey.com/terms)

**Competition and risk**
- Direct competitors:
  - Stuart for Mac: notch app, bot-free, hands tasks to Claude Code, Codex or Cursor; Free / $29 / $79.
  - Memoir (YC X26).
  - Callsite.
  - Cluely.
  - The clawd copilot open-source project.
  - — [competitors.csv](competitors.csv); [stuartdesk.com](https://www.stuartdesk.com/)
- Legal exposures for a call listener:
  - all-party consent;
  - BIPA voiceprints, with Otter and Fireflies suits in 2025–2026;
  - prompt injection into an agent that has shell access.
  - — [legal_and_diligence_risks.md](legal_and_diligence_risks.md)

### Inferences
Scores reflect public evidence only. Overall confidence in the scorecard is medium.

| # | Pattern (source) | Where Cuey stands | Score | What would move it to "strong" |
|---|---|---|---|---|
| 1 | Technical founder; builds fast with agents ([founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md); [YC FAQ](https://www.ycombinator.com/faq)) | Solo-built native macOS app with on-device STT, diarization and voiceprints, 6 agent integrations, calendar and tracker integrations, approvals in the notch ([heycuey.com](https://heycuey.com)). Founder's background is founder-only. | Likely strong | Attach a coding-agent session or builder report, plus a public commit or release history |
| 2 | Team: 78–83% of admits have 2+ founders; solo admits mostly prior founders ([Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)) | Solo (founder-provided). Open to a cofounder. | Weak | A committed cofounder with shared history, ideally go-to-market or enterprise-security; or a disclosed founding track record |
| 3 | Repeat founder or exit, 26–34% ([founder_patterns.md](../Accelerator%20startups%202024%20to%202026/founder_patterns.md)) | Unknown (founder-only) | Unknown | Disclose any prior company, exit or YC history |
| 4 | Founder–market fit: dev-tools admits are mostly "I am the user" ([founder_patterns.csv](../Accelerator%20startups%202024%20to%202026/founder_patterns.csv)) | Product is clearly for engineers in meetings who use coding agents; founder's own history unknown | Plausible | A concrete story: years as an engineer or manager fielding questions in meetings, and the cost of that |
| 5 | Usage or revenue evidence; dev tools pushed to the evidence route ([selection_and_stage.md](../Accelerator%20startups%202024%20to%202026/selection_and_stage.md); [YC FAQ](https://www.ycombinator.com/faq)) | No public users. Launched about a week ago behind activation keys ([heycuey_profile.md](heycuey_profile.md)). | Weak | Weekly active engineers, week-4 retention, and answers per meeting that users accept. Benchmarks: OpenWhispr's 10K DAU and $120K ARR ([speedrun](https://speedrun.a16z.com/companies/openwhispr)); Hyper's 50+ teams in 12 days ([YC](https://www.ycombinator.com/companies/hyper-4)); Granola's 10% weekly growth ([TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)) |
| 6 | Speed as the early moat ([YC Library](https://www.ycombinator.com/library/Mx-the-7-most-powerful-moats-for-ai-startups)) | A polished, broad v1 shipped solo. No public changelog cadence yet. | Medium | A visible weekly release cadence; turn user requests into releases within days |
| 7 | Distribution engine: OSS pull, community or insider word of mouth ([founder_case_studies.md](../Accelerator%20startups%202024%20to%202026/founder_case_studies.md); Paradev's 11K stars, [automater.ai](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)) | Closed DMG with gated keys. No social, GitHub or launch posts. The name collides with other products ([heycuey_profile.md](heycuey_profile.md)). | Weak | Open-source one piece (for example the read-only memory tool server or the question detector); a Show HN or Product Hunt launch; seeding in coding-agent communities; a distinct name |
| 8 | Differentiated wedge versus "crowded, no moat" feedback ([Metorial](https://metorial.com/blog/open-sourcing-the-yc-application); [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)) | Stuart is near-identical. Memoir is YC-backed. Granola, Circleback and Char expose meetings to agents via MCP. Claude Meetings is in beta ([competitors.csv](competitors.csv); [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)). | Weak | One measurable edge users choose Cuey for, plus a team workflow that a single-vendor platform will not build (see Q5) |
| 9 | Theme fit with partner theses and RFS ([YC RFS](https://www.ycombinator.com/rfs)) | Squarely in "software for agents," voice and company context | Strong (but not a selector) | Already strong. Name the group partners who back this slice (Q1) when choosing advisors and warm introductions |
| 10 | Location: Bay Area concentration ([Lobster Capital](https://lobstercap.substack.com/p/ycs-evolution-tells-you-everything)) | Georgia governing law and mailing address ([Terms](https://www.heycuey.com/terms)) | Weak or unknown | A plan to be in San Francisco for the batch and early sales |
| 11 | Company readiness: Delaware C-corp, IP assignment, consent and biometrics posture ([legal_and_diligence_risks.md](legal_and_diligence_risks.md)) | No entity named. Voiceprints of non-users. Consent handled by the user. | Weak | Delaware C-corp, IP assignment, consent UX and a counsel-reviewed biometric policy before applying |
| B1 | Breakout: repeat founder with exit ([founder_case_studies.md](../Accelerator%20startups%202024%20to%202026/founder_case_studies.md)) | Unknown | Unknown | Disclose |
| B2 | Breakout: deep technical match | On-device speech, diarization and voiceprint pipeline in a notch app: real but not unique | Medium | Publish accuracy on real engineering calls (question detection, speaker attribution) |
| B3 | Breakout: open-source pull | None | Weak | As in row 7 |
| B4 | Breakout: revenue or usage at application | None | Weak | As in row 5 |

### Gaps
- Founder-only:
  - Every "Unknown" row.
  - Real usage since launch, waitlist size, and whether any teams or companies are piloting.
- Not public:
  - How partners weight theme fit versus proof.
- Not established by this research:
  - The scores are judgments on public evidence. A strong undisclosed track record would change rows 2–4 and B1.

## Q5. Hidden lines: what the data implies but nobody says outright

### Takeaway
In this slice, ideas are abundant and proof is scarce. Partners pick between near-duplicates on team and evidence, exits are team acquisitions, platforms are now visibly moving into "agents in meetings," and pivots are the normal route to the eventual product. Cuey's most defensible position is a neutral layer that works with every vendor's agent, privately, without a bot. Its most likely pivots all lead into categories that are already crowded.

### Cited Findings
- **Ideas duplicate within batches.**
  - X26 alone has four coding-agent control products (Paradev, Current, Linzumi, Vespin).
  - The set holds at least 14 coordination or control surfaces and at least 8 team-agent shared-context products.
  - — [cuey_comparable_set.csv](cuey_comparable_set.csv)
- **Platform moves into Cuey's space (dated):**
  - **Claude Meetings beta (Nov 12, 2026):**
    - Joins Google Meet as a participant and announces itself; answers when addressed (in writing by default); drafts documents and whiteboards; looks up connected tools; produces a post-meeting page.
    - Team and Enterprise plans only; Meet only at launch.
    - Integrations listed: Gong, Attention, Granola, Fireflies and Otter. No mention of Claude Code.
    - — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)
  - An unconfirmed Aug 2026 report described an Anthropic meeting recorder that assigns tasks to Claude agents. — [Reworked](https://www.reworked.co/digital-workplace/anthropic-explores-meeting-recorder-that-assigns-tasks-to-claude-agents/)
  - **Claude Code voice mode:** hold-to-talk dictation launched Mar 2026. — [Claude Code docs](https://code.claude.com/docs/en/voice-dictation); [TechCrunch](https://techcrunch.com/2026/03/03/claude-code-rolls-out-a-voice-mode-capability/)
  - **ChatGPT Record:** meeting recording in the macOS app. — [OpenAI Help](https://help.openai.com/en/articles/11487532-chatgpt-record)
  - **Granola:** launched an MCP server (Feb 2026) and APIs because notes are "becoming a commodity." — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - **Other notch and coding-agent apps:** AgentPeek, AgentNotch, Pushary and Vibe Island ship agent status and approvals in the notch. — [heycuey_profile.md](heycuey_profile.md); [Vibe Island](https://github.com/vibeislandapp/vibe-island)
  - **YC companies on the Mac notch:** Sentient OS (F26): "touch your Mac's notch and say 'finish this for me.'" — [YC Sentient OS](https://www.ycombinator.com/companies/sentient-os)
- **Exit shape:**
  - Meta closed Conductor's cloud service weeks after the deal. — [TechCrunch](https://techcrunch.com/2026/11/04/meta-acquires-ai-coding-startup-conductor/)
  - Factory is open-sourcing HumanLayer's product. — [Beri.net](https://www.beri.net/article/factory-humanlayer-acquisition-hosted-platform-30-day-transition-export-self-host-open-source-refunds-coding-agents-customer-continuity)
  - Woz sold for $30M in cash and stock to a non-tech financial group. — [Beri.net](https://www.beri.net/article/kapital-woz-acquisition-wozcode-claude-code-cost-plugin-customer-continuity)
- **Pivot timing:**
  - Memoir launched as an AI CMO in Jun 2026, then moved into calls.
  - Current and Vespin launched in May 2026 and had pivoted by year end.
  - ReasonBlocks went from agent memory (Apr 2026) to a voice computer-use assistant (Dec 2026).
  - Logical went from desktop copilot (Nov 2025) to a notetaker for screen-share meetings (Nov 2026).
  - — [cuey_comparable_set.csv](cuey_comparable_set.csv)
- **Crowded-category rejections** were phrased as "moat" or "crowded category," not "wrapper." — [solo_founder_and_ai_moat.md](solo_founder_and_ai_moat.md)
- **Cuey runs no AI cloud of its own.** The user's own agent does all model work. — [heycuey.com](https://heycuey.com)

### Inferences
- **Proof beats idea, especially here.** (High confidence.) Partners see several versions of every agent-tooling idea per batch, so the idea itself carries little weight. What separated funded peers was a known team (Paradev, Agent Relay, Linzumi) or numbers (Granola, OpenWhispr, Circleback). For Cuey, every week of usage data is worth more than any feature.
- **Likely exit paths, if Cuey works:** (Medium confidence.)
  1. A team acquisition by an agent platform or AI lab that wants meeting context and agent UX. Factory-, Meta- and OpenAI-style buyers fit, as could Granola or a notetaker adding agent features.
  2. A small strategic sale to a meeting or notes company, along the lines of Superhuman buying Fathom.
  3. A large independent outcome. This is rare and needs Granola-like growth.

  The data suggests the product often does not survive the deal. The buyer pays for the team's speed and know-how.
- **Platform kill risk is real but uneven.** (Medium confidence.)
  - The most exposed parts are generic answering in meetings and voice to agent. Claude Meetings already answers when addressed; Claude Code already has voice; Granola already exposes meetings to agents.
  - Cuey's remaining gaps versus platforms:
    - **Private answers** (Claude Meetings answers the room).
    - **Bot-free capture** (Claude Meetings joins as a participant).
    - **Any vendor's agent** (each lab favors its own).
    - **Zoom and Teams coverage** (Claude Meetings is Meet-only).
    - **Individual developers** (Claude Meetings is Team and Enterprise only).
  - Each of these, except cross-vendor neutrality, is one release away from closing for at least one platform.
  - Cross-vendor neutrality is the most durable claim, but only while users actually run multiple agents.
  - Inferring that Anthropic or OpenAI will connect meetings to their coding agents within 12 months is speculation (low-medium confidence). The direction of travel is clear from Claude Meetings plus the "Parka" report.
- **Stuart is the near-twin and the real comparison a partner will make.** (Medium-high confidence.) Same notch design, no bot, hand-off to coding agents, and it already shows paid tiers. Memoir is the YC-backed alternative, but it uses a bot. A partner will ask "why you over Stuart?" before "why you over Granola?"
- **Normal pivots in this slice:** (Medium confidence.)
  1. Narrow to the most-used sub-feature.
  2. Move from individual to team context.
  3. Move from app to infrastructure.

  These typically happen 3–14 months after a launch.
- **Cuey's likely pivots, each with its crowding:** (Medium-low confidence.)

  | Pivot | Existing companies there | Note |
  |---|---|---|
  | (a) Team "agents meeting room" (its own roadmap) | Mosaic, Glen, Agent Relay, OpenCrawl, Linzumi, Memory Store, Nessie, Wato | All YC-backed teams |
  | (b) Notch control surface or approvals for coding agents | Conductor (now Meta), Codevisor, cmux, Current, notch apps | Weakest as a standalone |
  | (c) Voice to agent | Jet, HeyClicky, Aqua, Willow, Wispr, Claude Code voice | — |
  | (d) Engineering-call notetaker with code context | Logical's Nutmeg, Stuart, Circleback, Char | — |
  | (e) Compliance-first, on-device meeting context for agents, sold to security-conscious engineering orgs | OpenWhispr's privacy-enterprise angle | Least crowded per the set; leans on Cuey's on-device design |

- **Accelerator timing:** (Low-medium confidence.) The X26 peak and the two November acquisitions suggest partner appetite for coding-agent tooling was highest in 2026. By W27/S27, "another agent manager" may read as late, while "agents plus meetings for teams" may still read as open. Evidence will matter more than timing.

### Gaps
- No public statement from Anthropic, OpenAI or Google on connecting in-meeting answers to their coding agents. The "Parka" report is unconfirmed.
- Not yet measurable:
  - How many developers actually run more than one coding agent. This decides how valuable neutrality is.
- No public data:
  - Stuart's and Memoir's usage.
- Not established by this research:
  - How acquirers valued agent-UX teams. Terms are undisclosed except Woz's.

## Q6. Futures: scenarios for the next 12–24 months

### Takeaway
On base rates from the set and Cuey's current profile, the most likely 24-month outcome is that Cuey stalls or is absorbed. Next most likely is a pivot to a narrower wedge. A real accelerator-backed path needs usage evidence within about one application cycle. A breakout is possible but rare. The founder's best lever is to collect proof fast and decide by fixed dates.

### Cited Findings
- 45% of the YC set changed product, and 44% of coding-agent tools came from another idea. — [cuey_comparable_set.csv](cuey_comparable_set.csv)
- 3 of 12 of the 2024 YC set were acquired by Dec 2026 (2–3 years after their batches); the two with public details were team-style deals. 1 of 16 of the 2025 set is inactive. — [YC batch CSVs](../Accelerator%20startups%202024%20to%202026/yc_2024_batches.csv); [TechCrunch](https://techcrunch.com/2026/11/04/meta-acquires-ai-coding-startup-conductor/)
- 4.2% of young YC companies raised a Series A within a year of Demo Day. — [Venture Curator / Rebel Fund](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations)
- Seed rounds in the slice:
  - Paradev: $11.5M, with 11K stars.
  - LightSprint: $6.1M.
  - Pocket: $11M, with "soaring" revenue.
  - Circleback: $2.5M, cash-flow positive.
  - — sources in Q1
- About 40% of YC admits are idea-stage, and about half applied more than once. — [YC FAQ](https://www.ycombinator.com/faq)
- Claude Meetings beta is free until Feb 10, 2027 and Meet-only at launch. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)

### Inferences
Likelihoods are rough judgments that combine the set's base rates with Cuey's weaker-than-peer starting point (solo, no public traction, not accelerator-backed). Treat them as low-medium confidence and roughly exclusive "primary outcomes at 24 months."

**Scenario 1: stall, then shut down, open-source or a small team acquisition. About 40–50%.**
- **Analogs:** Coasts (inactive about 14 months after its batch); Speck (quiet acquisition); HumanLayer, if one imagines the same deal without the YC network.
- **How it happens:** platforms close the gaps listed in Q5, and Stuart and Memoir take the visible spots.
- **Leading indicators:**
  - Claude Meetings or ChatGPT adds private answers, Zoom support or a coding-agent hand-off.
  - Cuey's weekly active users stay flat after the first cohort.
  - Few users invite teammates.
  - Stuart or Memoir announce funding.
- **Founder actions:**
  - Set a dated kill-or-pivot test, for example 8–12 weeks of retention data.
  - Keep the IP and entity clean so a team deal or an open-source release is possible.
  - Build relationships with agent-platform teams (Factory-type acquirers) early.

**Scenario 2: pivot to a narrower wedge inside the slice. About 25–35%.**
- **Analogs:** Conductor (Melty to Conductor, then a Series A); Logical (to Nutmeg); Memoir (into calls); Vespin, Current and ReasonBlocks.
- **Likely targets:** (e) compliance-first on-device meeting context for engineering orgs; (a) a team "agents meeting room"; or (d) an engineering-call notetaker with code context (Q5 list).
- **Leading indicators:**
  - Usage concentrates in one feature: between-call voice, notch approvals, or after-call follow-ups.
  - Repeated requests for shared or team context.
  - Security teams asking about on-device guarantees.
- **Founder actions:**
  - Instrument usage per feature.
  - Run about 20 structured user interviews.
  - Pick the wedge from the data, not the roadmap.
  - Expect to repeat this once. Peers did.

**Scenario 3: accelerator-backed on evidence, continuing the current thesis. About 15–20%.**
- **Analogs:**
  - Circleback: a product launched in batch, then a seed, then cash-flow positive.
  - OpenWhispr: speedrun admission with usage metrics.
  - Metorial and InsForge: rejected, then accepted after new evidence.
- **Leading indicators:**
  - Steady week-over-week growth in weekly active engineers. Granola-like 10% a week would be exceptional.
  - Team pilots at 3–5 companies, including one paid.
  - Inbound from engineering managers.
  - A cofounder joins.
- **Founder actions:**
  - Apply to YC, speedrun or PearX deadlines with metrics, not features.
  - Incorporate as a Delaware C-corp with IP assignment.
  - Ship consent and biometric handling.
  - Resolve the name collision.
  - Get warm paths to the partners who repeatedly fund this slice (Q1).
  - If rejected, reapply with new evidence. About half of YC admits applied more than once.

**Scenario 4: breakout as the neutral "agents in meetings" layer. About 5% or less.**
- **Analogs:** Granola (word-of-mouth growth to a $1.5B valuation); Conductor (100k+ builders, $22M Series A, then acquired by Meta within about 28 months of its batch).
- **What it requires:**
  - Developers run multiple agents.
  - Platforms stay single-vendor and bot-based.
  - Cuey becomes the default private channel, then the team "room."
- **Leading indicators:**
  - Organic spread within companies, with several users at the same email domain.
  - A community or open-source flywheel.
  - Agent vendors or tools (Factory, Cursor, Codex users) recommending Cuey.
  - Credible inbound acquisition interest.
- **Founder actions:**
  - Make cross-vendor neutrality and privacy the explicit product promise.
  - Open-source a component for distribution.
  - Publish accuracy benchmarks on engineering calls.
  - Recruit a cofounder before scaling.

### Gaps
- Founder-only:
  - Cuey's actual post-launch usage, which would shift these likelihoods more than anything else here.
  - The founder's runway and the founder's own definition of success. A team acquisition may be a good outcome for a solo founder.
- No public data:
  - Base rates for non-accelerator, solo-founded developer tools in this slice. The likelihoods borrow from accelerator-backed peers and are adjusted downward by judgment.
- Not known at this date:
  - Platform roadmaps for Claude Meetings, ChatGPT Record and Granola beyond what is announced.
