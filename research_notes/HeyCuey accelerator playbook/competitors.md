# HeyCuey (Cuey) competitive landscape: accelerator-backed startups (Dec 2023 – Dec 2026) and incumbents

**What HeyCuey is (what I compared against).** Cuey is a free-beta macOS app (Apple silicon, macOS 14.4+, activation key required) that listens to your calls through the Mac's own audio, with no bot joining. It transcribes, separates speakers and spots "questions meant for you" on-device. It then hands those questions to the coding agent you already use (Claude Code, Cursor, Codex, GitHub Copilot, Gemini or Antigravity), which answers privately in a notch "island" at the top of the screen, citing your repo, tickets and past meetings. Between calls you hold Control+Option to talk to your agent or circle something on screen. You can also approve or deny Claude Code/Codex permission prompts from the notch. Cuey runs no AI cloud of its own; meeting memory sits on the Mac and reaches the agent through Cuey's memory tools. Its stated next step is "a meeting for your team's agents." The buyer is software engineers and engineering teams, and the demo scenario is an incident review. — [heycuey.com](https://www.heycuey.com/) (home page text and FAQ, read from the site's JS bundle); [Privacy Policy](https://www.heycuey.com/privacy); [Terms](https://www.heycuey.com/terms)

**Framing notes for the report writer**
- **HeyCuey is not a restaurant product.** The assignment's suggested keywords (restaurant, menu, POS, reservations, and so on) assumed a restaurant or hospitality category. I found no restaurant angle on heycuey.com, so I searched for its actual category: AI meeting assistants and copilots, voice interfaces for coding agents, desktop coding-agent tooling, and team/agent memory. If the founders are also building a separate restaurant app, that is outside what heycuey.com shows. The parallel profile (heycuey_profile.md) notes a similarly named but different company, "HeyCue Pro" (heycue.ai), which answers phones for local businesses. If that were the intended target, the relevant accelerator comparables would be the call-answering agents in food_restaurant_hospitality.csv (e.g., Elyra, an AI reservation system for restaurants, and Codyco, an AI reservation team for hotels). I did not research that category further.
- `/pricing` and `/features` on heycuey.com return 404. The site states only "Free beta," so HeyCuey has no public pricing. — [heycuey.com](https://www.heycuey.com/)
- **Method.** I ran keyword sets (meeting/notetaker/transcription/calls; real-time copilot; dictation/voice; Claude Code/Codex/coding agents/MCP; macOS/desktop/on-device/memory; engineering context/decisions) over 5,160 company rows in the earlier research CSVs (yc_2024/2025/2026, techstars, us_vc_accelerators, global_accelerators, food_restaurant_hospitality), plus the founder CSVs and .md notes. I hand-triaged 268 hits and then verified the shortlisted companies on their YC/speedrun pages, websites and press coverage. food_restaurant_hospitality.csv had no relevant hits (only call-answering agents for hotels and restaurants).
- All prices were read on company pricing pages on 2026-12-04 and may include promotions.
- The structured list is in competitors.csv (59 rows: 6 direct, 41 adjacent, 12 incumbent).

---

## Which accelerator-backed startups compete directly with HeyCuey, and which are adjacent?

### Takeaway
I found only one accelerator-backed direct competitor: **Memoir (YC Spring 2026)**, an AI teammate for calls. It differs from Cuey in that a bot joins Google Meet and it targets founders' sales and design calls. The closest product overall is **Stuart for Mac**, which has no accelerator I could find: a notch-based, no-bot Mac app that answers mid-call from your code and hands tasks to Claude Code or Codex. A large set of YC/speedrun companies are adjacent, in four clusters: bot-free or local meeting notes and memory (Circleback, Anarlog/Hyprnote, OpenWhispr, Memory Store, Mosaic, Glen); real-time in-call sales copilots (Caretta, Peppr, Nomi, Othello); voice/hold-to-talk interfaces (Aqua Voice, Willow, ReasonBlocks/Jet); and coding-agent desktop/orchestration apps (Conductor, Paradev, Codevisor, cmux, Rindler, Agent Relay, Linzumi).

### Cited Findings

**Direct competitors (same job: live answers during calls, from your own work, via or alongside a coding agent)**
- **Memoir — YC Spring 2026 (X26).** "An AI teammate that joins your video calls, listens like everyone else, and only talks when you talk to it." It drafts pages and diagrams into the call chat ("Memoir, draft this up") and queues follow-ups for one-click approval. It is "starting with technical founders on the sales and design calls they run in Google Meet." The YC page shows team size 1 and founded 2026. Solo founder Maanav Agrawal has a BS/MCS from UIUC and previously worked at IMC Trading and PwC. YC lists Andrew Miklas as group partner. — [YC page](https://www.ycombinator.com/companies/memoir)
  - The website shows the in-call product, including a Mac control ("You can stop it from your Mac"). — [memoirmeet.com](https://www.memoirmeet.com/)
  - The only YC Launch post (2026-06-01) is titled "Memoir: AI CMO for software companies." This suggests an earlier idea and a pivot to calls (inference). — [YC page](https://www.ycombinator.com/companies/memoir)
  - Pricing and funding are not public.
- **Stuart for Mac — no accelerator or funding found.** "Stuart finds the answer in your code, docs and past calls, and shows it to you while you're still on the call."
  - It is "a Mac app, free to start," "never joins your call," works with Zoom, Meet and Teams, and shows answers "next to your call, or at the top of your screen" (notch). It reads Git repos, docs, Apple Notes, Obsidian, past calls and "Claude Code and Codex sessions," works with Claude Code, Codex and Cursor, "catches every promise" and "hands tasks to your coding agent."
  - Target users: "Technical founders and CTOs" and agency/freelance developers on customer calls.
  - Pricing: Free; Pro $29/mo ($24 billed yearly); Max $79/mo ($66 billed yearly). Usage is allowance-based ("more answers each month").
  - It requires Apple silicon and transcribes on-device (macOS 26) and is in early access. — [stuartdesk.com](https://www.stuartdesk.com/)
- **Callsite — no accelerator found; not verified.** A search snippet describes "a macOS overlay that answers your client's questions about your own code, live on the call," with file:line citations, in early access. The site would not resolve from this session (network allowlist), so I could not verify it. — [trycallsite.com](https://trycallsite.com/) (search snippet only)
- **Cluely — not accelerator-backed (a16z-funded).** A desktop assistant that "operates discreetly on users' desktops, intelligently interpreting live audio and on-screen context to deliver proactive insights" during meetings, sales calls and interviews.
  - Funding: $5.3M seed co-led by Abstract Ventures and Susa Ventures, then a $15M Series A led by a16z (June 2025). Two outside investors put the post-money valuation near $120M. — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/); [a16z](https://a16z.com/announcement/investing-in-cluely/)
  - Pricing: Free Starter; Pro $24.99/mo on a holiday sale (regular $66.99); "Pro + Undetectability" $129.99/mo on sale (regular $499.99), which is "completely hidden to meeting screen sharing software." — [Cluely pricing](https://cluely.com/pricing)
- **Open-source prototypes of Cuey's exact idea (no accelerator):**
  - "clawd copilot" is MIT-licensed. It transcribes mic + system audio to a file that "a Claude Code session reads along," answers when addressed by wake word, and "Nothing joins the call." It runs on macOS 14.4+ via a Core Audio process tap and had 1 GitHub star. — [GitHub](https://github.com/smithavt14/meeting-copilot)
  - "murmur" is a "native macOS notetaker + HUD powered by your own Codex Subscription" via Codex App Server, with on-device Apple SpeechAnalyzer transcription. It had 0 stars and is a preview release. — [GitHub](https://github.com/H0tP0cket/oblivion)

**Adjacent: bot-free/local meeting notes, and meeting/team memory for agents**
- **Circleback — YC W24.** AI meeting notes, action items, automations and search. It offers "a bot or the bot-free desktop app" and "API, MCP, and CLI access" even on Free.
  - Pricing: Free; Pro $15/user/mo; Business $25; Enterprise $35. — [Circleback pricing](https://circleback.ai/pricing)
  - Founders: Ali Haghani (ex-Stripe, led first LLM integration into Stripe support) and Kevin Jacyna (ex-Tableau senior SWE). YC lists Gustaf Alströmer as group partner. — [YC page](https://www.ycombinator.com/companies/circleback)
  - Funding: $2.5M seed from Transpose Platform, Rebel Fund, Pioneer Fund and angels including Kulveer Taggar. In Nov 2024 it had "thousands of paying customers" and was cash-flow positive. — [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)
- **Anarlog, formerly Hyprnote, then Char (Fastrepl) — YC S25.** Launched on YC as "Hyprnote — Open-source AI notetaker for enterprises" (Aug 2025). YC lists Brad Flora as group partner; the company is based in Seoul. — [YC page](https://www.ycombinator.com/companies/char)
  - In May 2026 the notetaker became Anarlog: "open source, MIT, free forever, fully local," with "system audio capture, local-first meeting data, your AI of choice, no bots in your calls." "Char" became a separate AI todo notepad. — [Anarlog blog](https://anarlog.so/blog/char-is-now-anarlog/)
- **OpenWhispr — a16z speedrun SR007 (2026).** "Open-source AI notetaker and voice assistant" with on-device models for privacy-sensitive enterprises.
  - Traction: "10,00+ [sic] daily active users, growing 30% MoM, and $120K+ in ARR, growing 25% MoM." Paying users include employees at Geotab, Siemens and Vista Equity. Founder Gabe Stein is a multiple-exit founder. — [speedrun page](https://speedrun.a16z.com/companies/openwhispr)
  - "Downloaded by 150k+ users." — [openwhispr.com](https://openwhispr.com/)
- **Speck — YC W24, now "Acquired."** AI notetaker for back-to-back calls. CTO Raghav Pillai previously worked at Anduril and Amazon. YC lists Diana Hu as group partner. — [YC page](https://www.ycombinator.com/companies/speck)
- **Rowboat Labs — YC S24.** "Open-source AI coworker with memory." It builds a local knowledge graph, preps meetings, captures meeting notes and supports MCP. CEO Arjun Maheswaran previously co-founded Agara AI (acquired by Coinbase). — [YC page](https://www.ycombinator.com/companies/rowboat-labs)
- **Memory Store / MemStore — YC X26.** "Company Brain… Turn every meeting, Claude session, and Slack chat into context your team and agents share."
  - Founders: Diwank Tomer (Thiel Fellow; "60M weekly NPM downloads") and Ishita Jindal (Julep AI, 7K GitHub stars). YC lists Tom Blomfield as group partner. — [YC page](https://www.ycombinator.com/companies/memory-store)
  - It is now an MCP server (checkin/record/recall) for teams "at Series A or Series B companies with at least 10 employees," at "$150 per team member a month." — [mem.store](https://mem.store/)
- **Mosaic — YC S26.** "Gives teams and their coding agents shared memory across every session, so everyone can understand… why decisions were made." It started as a real-time multiplayer coding environment that it says "went viral." — [YC page](https://www.ycombinator.com/companies/mosaic-inc)
- **Glen — YC S26.** Pulls in "agent sessions from Claude Code, Codex and Cursor, plus Slack messages, GitHub prs, tickets, docs and calls" and injects prior context into new agent tasks. CEO Nikos Dritsakos is ex-Composio. — [YC page](https://www.ycombinator.com/companies/glen)
- **Sentra — a16z speedrun SR006.** Captures "meetings, messages, emails & agent traces" into shared organizational memory. CEO Ashwin Gopinath is ex-MIT professor and created the Reflexion agent framework. — [speedrun page](https://speedrun.a16z.com/companies/sentra)
- **Nessie — YC F25.** Syncs sessions from ChatGPT, Claude, Claude Code, Codex, Cursor and 20+ tools into shared context. Founders are Yale '24 and ex-Amazon. — [YC page](https://www.ycombinator.com/companies/nessie)
- **Epicenter — YC S25.** Local-first, open-source apps sharing one plain-text memory, including the "Whispering" local speech-to-text launch. — [YC page](https://www.ycombinator.com/companies/epicenter)
- **More distant entries from the CSVs:**
  - Goldfish (EF San Francisco 2026): on-device memory for macOS. — [EF](https://www.joinef.com/companies/?company=goldfish)
  - Pocket (YC W26): AI voice-recorder hardware. — [YC](https://www.ycombinator.com/companies/pocket)
  - Pique (Techstars Workforce Development 2025): lecture/meeting notes for neurodivergent learners. — [Techstars](https://www.techstars.com/portfolio?program=Techstars%20Workforce%20Development%20Accelerator)
  - Scriben (South Park Commons 2026): ambient AI pen. — [SPC](https://www.southparkcommons.com/companies/scriben)
  - MeetStream AI (Antler SEA 2025): API/infrastructure for AI agents in meetings. — [Antler](https://www.antler.co/portfolio)

**Adjacent: real-time in-call copilots (mostly sales)**
- **Caretta — YC W26.** "Joins reps in live calls, helping them handle information requests, questions, and objections in real time." It also provides an MCP server. — [YC page](https://www.ycombinator.com/companies/caretta); [caretta.so](https://www.caretta.so/)
- **Peppr AI — YC W25.** A "real-time overlay [that] listens to customer conversations, surfaces approved answers to technical questions instantly," grounded in 150+ enterprise tools. YC lists Harj Taggar as group partner. — [YC page](https://www.ycombinator.com/companies/peppr-ai)
- **Nomi — YC X25.** "Realtime Sales Copilot." It claims to "increase closing rates by 12% on average." — [YC page](https://www.ycombinator.com/companies/nomi)
- **Othello — a16z speedrun SR007.** Real-time prompts on B2B sales calls. It claims "$25M in enterprise pipeline," 30 enterprise customers above $2B market cap, and an all ex-Unit 8200 engineering team. — [speedrun page](https://speedrun.a16z.com/companies/othello)
- **Cuckoo Labs — YC W25.** Real-time AI translation in Zoom and in-person meetings, used by Snowflake, Cognition and PagerDuty. — [YC page](https://www.ycombinator.com/companies/cuckoo-labs)
- **Collar — YC F26.** IR software including "a live teleprompter for meetings." — [YC page](https://www.ycombinator.com/companies/collar)
- **Pickle — YC W25.** Launched as an "AI Body Double for Video Calls" (Feb 2025) and is now "the personal AI agent network for Asia." — [YC page](https://www.ycombinator.com/companies/pickle-2)
  - It reports ~700,000 Korean users since its Oct 14, 2026 beta. — [Korea Herald](https://www.koreaherald.com/article/10958329)
- **AirCaps AI — YC F25.** Speech-to-text, diarization and speaker-ID models for noisy, overlapping audio, launched as "The AI copilot for in-person conversations." CEO Madhav Lavakare wrote a Yale thesis on clean transcripts from noisy multi-speaker audio. — [YC page](https://www.ycombinator.com/companies/aircaps-ai)

**Adjacent: voice/hold-to-talk interfaces**
- **Aqua Voice — YC W24.** AI dictation "into any text field -- Cursor, Gmail, Slack, even your terminal." — [YC page](https://www.ycombinator.com/companies/aqua-voice)
  - It now also has a Notetaker and MCP/CLI. Pricing: Free (2,000 words, 3 meetings); Pro $10/mo; Max $19/mo; Business $19/seat/mo (all billed annually). — [Aqua pricing](https://aquavoice.com/pricing)
- **Willow — YC page lists Spring 2025 (X25).** "The voice interface replacing your keyboard," Mac-first. — [YC page](https://www.ycombinator.com/companies/willow)
  - Pricing: Free; Pro $15 ($12 annual); Business $35 ($28 annual). — [Willow pricing](https://willowvoice.com/pricing)
  - TechCrunch says the founders "got into Y Combinator in the summer of 2024 with a different set of co-founders" and a healthcare idea, then pivoted. Guo "chose not to build another AI notetaker because he felt that the market was saturated." — [TechCrunch](https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said)
- **ReasonBlocks (Jet) — YC X26.** "Hold a key and say what you want done. Jet reads the screen and uses your mouse and keyboard." It launched Dec 2, 2026, after an April 2026 launch on agent memory/cost. — [YC page](https://www.ycombinator.com/companies/reasonblocks)

**Adjacent: coding-agent desktop and orchestration (Cuey's notch "see what your agents are doing / approve from the notch" features)**
- **Conductor — YC S24 (formerly Melty).** "Run a team of coding agents on your Mac." — [YC page](https://www.ycombinator.com/companies/conductor)
  - Raised a $22M Series A from Matrix (Ilya Sukhar) and Spark (Nabeel Hyatt), with "10x" user growth since January 2026. — [Conductor blog](https://www.conductor.build/blog/series-a)
  - The site now reads "Building Conductor at Meta" and "Trusted by 100k+ builders." — [conductor.build](https://www.conductor.build/)
  - Meta acquired it in Nov 2026 per Axios, as listed on the YC page; the Axios page returned 403 to me. — [YC page news](https://www.ycombinator.com/companies/conductor)
- **Paradev (formerly Superset) — YC X26.** Open-source IDE "to run 100s of coding agents in parallel." — [YC page](https://www.ycombinator.com/companies/paradev)
  - Raised an $11.5M seed led by Union Square Ventures (Oct 2026), with 11,000+ GitHub stars in five months. — [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)
- **Codevisor — YC W25.** Open-source native macOS app for Claude Code, Codex and ACP agents. — [YC page](https://www.ycombinator.com/companies/codevisor)
- **cmux — YC S24.** Open-source macOS terminal with "notification rings when agents need attention." — [YC page](https://www.ycombinator.com/companies/cmux)
- **Rindler / Maxxwell — YC S26.** Marks each agent session "working, idle, or waiting on you." — [YC page](https://www.ycombinator.com/companies/rindler)
- **HumanLayer — YC F24.** Acquired by Factory in Nov 2026. — [RuntimeWire](https://runtimewire.com/article/factory-acquires-humanlayer-multiplayer-coding-agents)
- **Agent Relay — YC F26.** "Slack for your team's coding agents." — [YC page](https://www.ycombinator.com/companies/agent-relay)
- **Linzumi — YC X26.** Team chat to direct coding agents; "every decision your team makes compiles into a source of truth." — [YC page](https://www.ycombinator.com/companies/linzumi)
- **Scott AI — YC F25.** Planning workspace "where engineering teams align on what to build before their coding agents start building it." — [YC page](https://www.ycombinator.com/companies/scott-ai)
- **Centauri AI (coSlash) — YC W24.** Orchestrates parallel Claude Code/Codex sessions and team knowledge. — [YC page](https://www.ycombinator.com/companies/centauri-ai)

### Inferences
- In Cuey's exact niche (internal engineering meetings, answers produced by the user's own coding agent, no bot, on-device), I found no funded or accelerator-backed company. The nearest players start from the customer-call use case (Stuart, Callsite) or the bot-in-the-call model (Memoir). Two open-source hobby projects show the idea is in the air.
- Stuart is the most dangerous comparable: near-identical UI (notch, no bot, sources, coding-agent handoff, Claude Code/Codex session reading) and published pricing. The positioning difference is that Stuart sells to customer-facing technical founders and appears to run its own answering engine (allowance-based pricing). Cuey explicitly runs no AI cloud and delegates to the user's agent. The "own engine" point is my reading of Stuart's allowance pricing, not a confirmed fact.
- Several adjacent YC companies show the "team memory for agents" thesis that Cuey names as its next step is already a crowded YC theme in 2026: Memory Store, Mosaic, Glen, Agent Relay and Linzumi.

### Gaps
- Callsite could not be fetched (host not allowed in this session); its founders, backers and pricing are unknown.
- Stuart's company, founders and funding are not on its site; I found no accelerator affiliation.
- Memoir, Caretta, Peppr, Nomi, Mosaic, Glen, Agent Relay, Linzumi and Scott AI have no public funding beyond YC; I found no press on their seed rounds.
- I did not check every YC company's current status (some may have pivoted since the CSV snapshot; Rowboat's site title now reads "Rowboats: your agent team, in one group chat").

---

## Which well-funded non-accelerator companies or incumbents already own this space, and how do they price and position?

### Takeaway
Meeting notes are owned by heavily funded players: Granola (whose AI Grant batch falls inside the window, so it also counts as accelerator-backed, but it now behaves as an incumbent: $1.5B valuation), Otter ($100M+ ARR), Fireflies ($1B), Read AI, and Fathom (now part of Superhuman). Wispr Flow ($2B), coming from dictation, is entering meetings. OpenAI and Anthropic ship meeting recording and voice input natively. Nearly every notetaker now exposes an MCP server so Claude, ChatGPT or Cursor can read meeting notes. That makes "meeting context in your agent" after the call table stakes, priced at roughly $10–35 per user per month with free tiers.

### Cited Findings
- **Granola.** $125M Series C led by Danny Rimer at Index Ventures, with Mamoon Hamid at Kleiner Perkins, at a $1.5B valuation (Mar 2026), up from $250M; $192M raised in total.
  - It has enterprise customers including Vanta, Gusto, Asana, Cursor, Lovable and Mistral. After launching an MCP server in Feb 2026 it added personal and enterprise APIs, because "AI meeting notes are becoming a commodity." — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - Users (including an a16z partner) were upset when Granola locked its local cache and broke on-device agent workflows; it promised APIs and "a way to work with local AI agents." — [same TechCrunch piece](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - Earlier: $43M Series B led by NFDG at $250M (May 2025), with user growth of 10% every week since launch. Angels included Guillermo Rauch, Amjad Masad, Tobi Lütke and Karri Saarinen. — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)
  - Pricing: Basic $0, Business $14/user/mo, Enterprise $35/user/mo. "Bot-free, device-audio capture" is on all plans, along with "MCP (Claude, ChatGPT, etc.)" and free "Voice typing in any app." — [Granola pricing](https://www.granola.ai/pricing)
  - Listed in AI Grant Batch 4 (2024). — earlier research file us_vc_accelerators.csv ([AI Grant](https://aigrant.com/))
- **Otter.ai.** $320M from General Catalyst's Customer Value Fund (non-dilutive, Oct 2026). It crossed $100M ARR in 2025 and has had 40M users to date. — [TechCrunch](https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/)
  - The same article lists competition as Fireflies, Granola, Read AI, "new entrants like Calendly, Wispr, and Superhuman, which acquired Fathom," plus Circleback, Talat and Quill.
  - Pricing: Basic free; Pro $16.99/user/mo ($8.49 annual promo); Business $30 ($24 promo); "New Otter MCP server." — [Otter pricing](https://otter.ai/pricing)
- **Fireflies.ai.** Reported a valuation above $1B after a June 2025 tender offer. This comes from a search summary; I could not read the article body. — [Yahoo Finance](https://finance.yahoo.com/news/fireflies-reaches-1-billion-valuation-150000434.html)
  - Pricing: Free; Pro $10/seat/mo annual ($18 monthly); Business $19 ($29); Enterprise $39 annual-only; claims "1 million+ companies." — [Fireflies pricing](https://fireflies.ai/pricing)
- **Read AI.** Raised a $50M Series B. — [TechCrunch (Circleback article)](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)
  - Pricing: Free (5 meetings/mo); paid $15–$29.75 per user/mo annual ($19.75–$39.75 monthly). Includes a live in-meeting dashboard and coach. — [Read AI pricing](https://www.read.ai/plans-pricing)
- **Fathom.** Acquired by Superhuman (formerly Grammarly) on Sep 14, 2026, terms undisclosed, to ground Superhuman's assistant and agents in conversation context. — [Superhuman blog](https://blog.superhuman.com/superhuman-acquires-fathom/) (search summary)
  - Pricing: Free; Premium $20 ($16 annual); Team $19 ($15); Business $34 ($25). Offers "choice of bot-free (in beta) or bot capture" and "MCP integrations with your LLM of choice." — [Fathom pricing](https://www.fathom.ai/pricing)
- **Wispr Flow.** $280M Series B led by Menlo Ventures at $2B (Aug 2026), $361M raised in total; expanding "into new areas, such as meetings, with its newly released note-taker." — [TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)
  - Pricing: Free; Pro $15/mo ($12 annual); Growth $23–$33/seat; includes "MCP access so your notes work in Claude, ChatGPT." — [Wispr pricing](https://wisprflow.ai/pricing)
- **Cluely.** The VC-funded real-time overlay leader; see the first section (a16z-led $15M Series A). — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/)
- **Other bot-free or MCP notetakers:**
  - Krisp: Core $16 ($8 annual), Advanced $30 ($15 annual); "Bot-free Transcription"; "MCP integration Claude, ChatGPT, Cursor." — [Krisp pricing](https://krisp.ai/pricing/)
  - Jamie: Plus $24, Pro $46, Team $37/seat annual; "MCP for AI tools." — [Jamie pricing](https://www.meetjamie.ai/pricing)
  - Bluedot: $14–$32/user/mo; "MCP integration." — [Bluedot pricing](https://www.bluedothq.com/pricing)
- **Platform owners:**
  - **OpenAI.** ChatGPT Record in ChatGPT for macOS turns meetings into transcript, summary, decisions and follow-up drafts. It is available on Plus, Pro, Business, Enterprise and Edu. The help page also points to a "Meetings plugin" in the new ChatGPT desktop app. — [OpenAI Help](https://help.openai.com/en/articles/11487532-chatgpt-record)
  - **Anthropic.** Claude Code voice dictation: hold Space to talk (Claude Code v2.1.69+, Claude.ai login, local mic only). — [Claude Code docs](https://code.claude.com/docs/en/voice-dictation)
  - TechCrunch reported the rollout on Mar 3, 2026 (search summary). — [TechCrunch](https://techcrunch.com/2026/03/03/claude-code-rolls-out-a-voice-mode-capability/)
- **Notch approval apps.** At least five third-party macOS apps surface Claude Code permission prompts in the notch or menu bar:
  - ClaudeNotch: free for personal use. — [ClaudeNotch](https://rawsun007.github.io/claude-notch/)
  - Vibe Notch: open source. — [Vibe Island guide](https://vibeisland.app/guides/approve-ai-agent-permissions-from-notch/)
  - Coucou: open source; also covers Gemini CLI and Antigravity. — [AlphaSignal](https://alphasignal.ai/news/coucou-puts-claude-code-agent-approvals-inside-your-mac-s-notch)
  - Pushary Isle: $9.99/mo; also covers Codex and Cursor.
  - Claude Pulse.
  - The Pushary Isle and Claude Pulse details come from search summaries.
- **Superwhisper.** Markets "Agentic coding" use with Claude Code, OpenCode, Pi and Codex. — [superwhisper.com](https://superwhisper.com/)
- **Littlebird.** $11M seed led by Lotus Studio (Mar 2026) for a Mac assistant that reads the screen and meetings. — [TechCrunch](https://techcrunch.com/2026/03/23/littlebird-raises-11m-to-capture-context-from-your-computer-so-you-can-query-your-data/) (search summary)

### Inferences
- Notetakers converge on $10–$35 per user per month, free tiers, bot-free capture and MCP. Any per-seat price Cuey sets will be benchmarked against Granola's $14 Business tier and Circleback's $15 Pro.
- Cuey's "no AI cloud of its own" design means near-zero inference cost per user. That could support a lower price or a free tier more cheaply than notetakers that pay for summarization (inference from Cuey's privacy policy and standard cost structure).
- Platform risk is the main incumbent threat: OpenAI (Record and Meetings plugin), Anthropic (Claude Code voice mode) and Granola (MCP and local-agent APIs) are each one feature away from "your agent answers during the meeting."

### Gaps
- I did not verify Zoom AI Companion, Microsoft Teams/365 Copilot or Google Gemini in Meet pricing and in-meeting Q&A features. They are clear incumbents, but I have no fetched source.
- Read AI's and Fathom's current valuations are not reliably public. Fathom's acquisition price is undisclosed.
- A secondary source claims Cluely's CEO retracted an earlier $7M ARR claim in 2026. I could not verify this from a primary source, so I have excluded it from the findings.

---

## Where is the space crowded, where is it under-served, and which wedge would look differentiated to an accelerator partner?

### Takeaway
Crowded: post-meeting notes with MCP export, dictation/hold-to-talk, parallel coding-agent managers, notch approval widgets, and real-time sales copilots. Under-served: internal engineering meetings (incident reviews, design reviews, standups) where the answer lives in the repo, tickets and dashboards. For these, no funded product hands the live question to the engineer's own coding agent without a bot. The most defensible wedge is "the meeting interface for coding agents": bring-your-own-agent, on-device, no bot, built for engineering teams. Do not pitch "AI notetaker for developers" or "voice for Claude Code."

### Cited Findings
- **Crowding evidence: notes and MCP.** Granola says "AI meeting notes are becoming a commodity." — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - Otter lists more than ten notetaker competitors. — [TechCrunch](https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/)
  - MCP export is now on free or low tiers at Circleback ("API, MCP, and CLI access"), Otter, Fathom, Krisp, Jamie, Bluedot, Wispr and Aqua. — [Circleback](https://circleback.ai/pricing); [Otter](https://otter.ai/pricing); [Fathom](https://www.fathom.ai/pricing); [Krisp](https://krisp.ai/pricing/); [Jamie](https://www.meetjamie.ai/pricing); [Bluedot](https://www.bluedothq.com/pricing); [Wispr](https://wisprflow.ai/pricing); [Aqua](https://aquavoice.com/pricing)
- **Crowding evidence: dictation.** TechCrunch names "Willow, Monologue, Aqua, and Superwhisper" plus "free or lower-priced tools" as Wispr's competition. — [TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)
  - Granola gives voice typing away free. — [Granola pricing](https://www.granola.ai/pricing)
  - Claude Code ships native hold-to-talk. — [Claude Code docs](https://code.claude.com/docs/en/voice-dictation)
- **Crowding evidence: coding-agent orchestration.** Conductor (acquired by Meta), Paradev ($11.5M seed), HumanLayer (acquired by Factory), Codevisor, cmux, Rindler, Agent Relay and Linzumi are all YC. Five or more notch approval apps exist. — sources in the previous two sections
- **Crowding evidence: real-time sales copilots.** Caretta (W26), Peppr (W25), Nomi (X25) and Othello (speedrun SR007), plus Cluely. — sources in the first section
- **Under-served evidence.** Stuart's own comparison lists "Claude Code plus a notetaker's MCP" as "The DIY setup." It says a coding agent alone "Leaves out… The call itself," and a notetaker "Leaves out… Your code, and anything you need during the call." This is a competitor framing the same gap. — [stuartdesk.com](https://www.stuartdesk.com/)
  - My web searches on 2026-12-04 for meeting assistants that route live questions to a coding agent surfaced only Stuart, Callsite and small open-source projects (clawd copilot, murmur, and a few similar repos). Mainstream meeting-assistant results (tl;dv, Otter, Cluely, Zoom AI Companion) answer from the transcript or general AI, not from the user's repo through their agent. This is a search-based observation, not an exhaustive census. — [clawd copilot](https://github.com/smithavt14/meeting-copilot); [murmur](https://github.com/H0tP0cket/oblivion); [stuartdesk.com](https://www.stuartdesk.com/)
- **YC's stated interests that fit.** The S25 Requests for Startups included "voice AI" and "AI personal assistant." S26 included "company brain" (Tom Blomfield) and "software for agents" (Aaron Epstein). X26 included "AI dev tools." — earlier research file trends_and_food_tech.md, citing a secondary analysis ([HF dataset](https://huggingface.co/datasets/rdjarbeng/yc-rfs-analysis-2026))
  - YC's Spring 2026 application added an optional question: "attach a coding agent session you're particularly proud of." — earlier research file selection_and_stage.md ([HN thread](https://news.ycombinator.com/item?id=46889045))
- **Privacy positioning.** Bot-free capture is a key adoption driver: "Users might not like bots in meetings visibly taking notes, but a lot of them don't mind if an app on someone's computer is doing the transcription." — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - Cuey goes further: audio, transcripts and voiceprints never leave the Mac. — [Cuey Privacy Policy](https://www.heycuey.com/privacy)

### Inferences
- **Differentiated wedges, in order of strength.** These are my synthesis.
  1. **BYO coding agent as the brain.** No inference bill, no model-quality race, inherits the agent's repo, tool and ticket access, and rides Claude Code/Codex/Cursor adoption. This is the cleanest difference from Stuart, Memoir, Cluely and Granola.
  2. **Internal engineering meetings** (incidents, design reviews, planning), not customer or sales calls. Stuart, Callsite, Memoir, Caretta, Peppr and Cluely all lean toward external calls.
  3. **On-device, no-bot privacy**, which fits companies that ban meeting bots and do not want code-adjacent meeting audio in a vendor cloud.
  4. **Decision memory that agents read** ("didn't we already decide this?"), which bridges into the S26 "company brain" theme. This wedge is crowded (Memory Store, Mosaic, Glen).
- **Wedges that would look undifferentiated:** dictation for coding agents (Wispr, Aqua, Willow, Superwhisper, Claude Code voice mode); notch approvals (free open-source clones); post-meeting notes and recaps (Granola, Circleback and others); parallel agent management (Conductor, Paradev and others).
- **The most likely partner objection** is "Why won't Anthropic, OpenAI or Granola build this?" The credible answers are cross-agent neutrality (six agents supported), on-device speech and speaker models, and team-level meeting memory. Each needs proof through usage data.
- **Platform risk.** macOS-only with Apple silicon limits team-wide adoption. Windows and Linux matter for "team's agents" (Anarlog and clawd copilot already ship Windows builds).

### Gaps
- I found no public data on how often engineers want live answers during internal meetings (demand evidence), or on bot-ban prevalence at companies.
- I could not identify Stuart's or Callsite's traction to gauge how fast the niche is filling.

---

## Which of these competitors got accepted or funded, at what stage, and what did they show (the bar HeyCuey would be compared against)?

### Takeaway
YC admitted several companies in this space at idea or pivot stage: a solo founder (Memoir), a 28-day-old product (Melty, later Conductor), and teams that pivoted after acceptance (Willow, ReasonBlocks, Rindler, Codevisor, cmux, Pickle). What they showed was technical founders with directly relevant engineering backgrounds. Follow-on rounds required usage proof: Conductor's 10x growth and big-company engineer adoption; Paradev's 11k GitHub stars; OpenWhispr's 10k DAU and $120K ARR at speedrun; Granola's 10% weekly growth; Circleback's thousands of paying customers while cash-flow positive.

### Cited Findings
- **Memoir (X26).** Team size 1, founded 2026. Founder background: UIUC BS/MCS, IMC Trading, PwC, "3x National Speech & Debate Finalist." No traction published. — [YC page](https://www.ycombinator.com/companies/memoir)
- **Circleback (W24).** Ex-Stripe and ex-Tableau engineers. By Nov 2024: "thousands of paying customers," "cashflow positive," and a $2.5M seed while avoiding further dilution. — [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)
- **Conductor (S24).** Melty was 28 days old at its Sept 2024 launch, relaunched as Conductor in Aug 2025, raised a Series A (Mar 2026), and was acquired by Meta (Nov 2026). — earlier research file founder_case_studies.md, citing the [YC page](https://www.ycombinator.com/companies/conductor) and [Conductor blog](https://www.conductor.build/blog/series-a)
  - At the Series A: "enormous user growth (10x since January)" and "Google, Meta, Hubspot… all have dozens of engineers using Conductor." — [Conductor blog](https://www.conductor.build/blog/series-a)
  - Founders came from Replicate (led growth) and Point72. — [YC page](https://www.ycombinator.com/companies/conductor)
  - The co-founder came from Netflix ML infrastructure. — earlier research file founder_case_studies.md
- **Paradev (X26).** 11,000+ GitHub stars and 75+ contributors within five months; used at Wix, DoorDash and Netflix; then an $11.5M seed. Founders previously co-founded Onlook (W25), Untether Labs (W23) and Adam (W25). — [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/); [YC page](https://www.ycombinator.com/companies/paradev)
- **OpenWhispr (speedrun SR007).** 10k+ DAU (+30% MoM), $120K+ ARR (+25% MoM), 3 employees, and a multiple-exit founder. — [speedrun page](https://speedrun.a16z.com/companies/openwhispr)
  - speedrun terms: "$500K for 10% upfront on a SAFE," plus up to $500K more in the next round. — earlier research file us_vc_accelerators.md ([a16z SR006 post](https://a16z.com/a16z-speedrun-application-winter-spring-2026/))
- **Othello (speedrun SR007).** $25M pipeline, 30 enterprise customers, ex-Unit 8200 engineers. — [speedrun page](https://speedrun.a16z.com/companies/othello)
- **Memory Store (X26).** Thiel Fellow founder with "60M weekly NPM downloads"; co-founder previously scaled an open-source agent orchestrator (Julep) to 7K stars. — [YC page](https://www.ycombinator.com/companies/memory-store)
- **Agent Relay (F26).** CEO "built Tailwind… eight-figure ARR, 50K+ paying customers"; CTO was founding engineer at Nango (W23). — [YC page](https://www.ycombinator.com/companies/agent-relay)
- **Linzumi (X26).** CEO Sean Grove: OpenAI post-training/alignment, founded OneGraph (acquired by Netlify). — [YC page](https://www.ycombinator.com/companies/linzumi)
- **AirCaps (F25).** Founders with deep speech-AI backgrounds (Yale thesis on noisy multi-speaker transcription; MIT Media Lab). — [YC page](https://www.ycombinator.com/companies/aircaps-ai)
- **Pivots after acceptance** (YC Launch histories):
  - ReasonBlocks: agent-memory cost launch (Apr 2026), then Jet (Dec 2026).
  - Rindler: "Turn Any Website Into An API" (Jul 2026), then Maxxwell.
  - Codevisor: emojis.com, then Lightbox, then Codevisor.
  - cmux: Manaflow, then cmux.
  - Pickle: video-call body double, then Asia agent network.
  - Sources: [ReasonBlocks](https://www.ycombinator.com/companies/reasonblocks); [Rindler](https://www.ycombinator.com/companies/rindler); [Codevisor](https://www.ycombinator.com/companies/codevisor); [cmux](https://www.ycombinator.com/companies/cmux); [Pickle](https://www.ycombinator.com/companies/pickle-2)
  - Willow joined YC with a healthcare idea and different co-founders, then pivoted to dictation. — [TechCrunch](https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said)
- **Granola (AI Grant Batch 4).** Grew 10% every week since its 2024 launch, mainly by word of mouth among VCs and founders, before the $43M Series B. — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)
  - Wispr similarly drew investor inbound because "every single tier one venture fund in the valley uses Wispr Flow." — [TechCrunch](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/)
- **Cluely (no accelerator).** Raised a $5.3M seed and a $15M Series A about two months apart, on viral distribution and claimed profitability. — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/)

### Inferences
- The acceptance bar in this category looks like "credible technical founders plus a sharp insight plus a working demo." Revenue was not required: Memoir was a solo founder with no published traction. Seed and Series A rounds were gated on visible usage: weekly growth, stars, DAU, or named-company engineer adoption.
- For HeyCuey, the comparable proof points would be weekly active engineers, questions answered per meeting, retention, and team expansion (several engineers at one company). Investor-insider usage, the Granola/Wispr playbook, is a proven accelerant in prosumer productivity tools.
- Many category companies pivoted after acceptance, which suggests partners back founders in the "agents plus voice/meetings" space even before the wedge is settled.

### Gaps
- None of the YC pages disclose the traction a company showed at application time; the "bar" is inferred from public post-acceptance data.
- I found no seed-round details for Memoir, Caretta, Peppr, Nomi, Mosaic, Glen, Linzumi, Agent Relay, Scott AI, ReasonBlocks or Anarlog/Fastrepl.

---

## Which investors (firms and, where public, partners who led deals) have backed companies in this category in 2024–2026?

### Takeaway
At growth stage, the category draws top-tier firms: Index (Danny Rimer), Kleiner Perkins (Mamoon Hamid), NFDG, Lightspeed and Spark for Granola; Menlo Ventures (Matt Kraning) and Notable Capital for Wispr; a16z (Bryan Kim, Eric Zhou) for Cluely; and General Catalyst's CVF (Pranav Singhvi) for Otter. Coding-agent desktop tools drew Matrix (Ilya Sukhar), Spark (Nabeel Hyatt) and USV. Early-stage backers include YC, a16z speedrun, Pioneer Fund, Rebel Fund, Transpose Platform, BoxGroup and Lotus Studio. Strategic acquirers (Meta, Factory, Superhuman) are actively buying.

### Cited Findings
- **Granola:**
  - Index Ventures: Danny Rimer led the Series C (Mar 2026).
  - Kleiner Perkins: Mamoon Hamid participated in the Series C.
  - Lightspeed, Spark and NFDG participated as existing investors. — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
  - NFDG (Nat Friedman and Daniel Gross) led the Series B (May 2025), with angels Guillermo Rauch, Amjad Masad, Tobi Lütke and Karri Saarinen. — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)
- **Wispr:**
  - Menlo Ventures led the $30M Series A (Jun 2025); Matt Kraning joined the board. NEA and 8VC participated. — [TechCrunch](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/)
  - Menlo also led the $280M Series B (Aug 2026). Existing investors Notable Capital, NEA, Neo, 8VC and MVP returned; new investors were Acrew, Forerunner, Goodwater, Peak XV, Together Fund and PLUS Capital. — [TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)
  - Notable Capital led a $25M round in Nov 2025 (search summary). — [SiliconANGLE](https://siliconangle.com/2026/08/17/wispr-raises-280m-to-power-up-natural-speech-to-text-using-ai/)
- **Cluely:** a16z, with the investment post by Bryan Kim and Eric Zhou, led the Series A; Abstract Ventures and Susa Ventures co-led the seed. — [a16z](https://a16z.com/announcement/investing-in-cluely/); [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/)
- **Otter:** General Catalyst Customer Value Fund, with partner and co-founder Pranav Singhvi quoted. — [TechCrunch](https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/)
- **Conductor:** Matrix (Ilya Sukhar) led the seed and Series A and joined the board; Spark (Nabeel Hyatt), YC, and founders of Notion and Linear also invested. — [Conductor blog](https://www.conductor.build/blog/series-a)
- **Paradev:** Union Square Ventures led the seed; Y Combinator, Paul Graham and Nicolas Dessaigne are named backers. — [Automater News](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)
- **Circleback:** Transpose Platform, Rebel Fund, Pioneer Fund, and angels Kulveer Taggar, Oliver Jung, JJ Fliegelman, Rich Aberman and Jason Freedman. — [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)
- **Littlebird:** Lotus Studio led the $11M seed. — [TechCrunch](https://techcrunch.com/2026/03/23/littlebird-raises-11m-to-capture-context-from-your-computer-so-you-can-query-your-data/) (search summary)
- **Willow:** BoxGroup reportedly led a ~$4.2–4.5M seed; amount and date conflict across sources. — [Dealroom](https://dealroom.co/news/146403-willow-voice-raises-4-2m-seed-to-turn-voice-into-a-computer-interface/) (search summary)
- **a16z speedrun:** OpenWhispr (SR007), Othello (SR007), Sonder Labs (SR007) and Sentra (SR006). — [speedrun pages](https://speedrun.a16z.com/companies/openwhispr); [Othello](https://speedrun.a16z.com/companies/othello); [Sentra](https://speedrun.a16z.com/companies/sentra)
- **Strategic acquirers:**
  - Meta acquired Conductor (Nov 2026). — [YC page news](https://www.ycombinator.com/companies/conductor)
  - Factory acquired HumanLayer (Nov 2026). — [RuntimeWire](https://runtimewire.com/article/factory-acquires-humanlayer-multiplayer-coding-agents)
  - Superhuman acquired Fathom (Sep 2026). — [Superhuman blog](https://blog.superhuman.com/superhuman-acquires-fathom/)
- **YC group partners listed on category company pages.** These are the "primary group partner" field on YC pages, not necessarily the partner who made the admission decision:
  - Aaron Epstein: Conductor, ReasonBlocks, AirCaps, OpenWork
  - Tyler Bosmeny: Caretta, Mosaic, Rowboat Labs
  - Jared Friedman: Glen, Epicenter, Codevisor, Turnstone
  - Garry Tan: Linzumi, Nessie, Scott AI
  - Nicolas Dessaigne: Willow, HumanLayer, Paradev
  - Brad Flora: Char/Hyprnote, Centauri AI, Pickle
  - Tom Blomfield: Memory Store
  - Gustaf Alströmer: Circleback
  - Diana Hu: Speck
  - Harj Taggar: Peppr AI
  - Andrew Miklas: Memoir
  - Ankit Gupta: Rindler
  - Grey Baker: Agent Relay
  - Sources: the respective YC pages, e.g. [Memoir](https://www.ycombinator.com/companies/memoir), [Conductor](https://www.ycombinator.com/companies/conductor), [Memory Store](https://www.ycombinator.com/companies/memory-store)

### Inferences
- Aaron Epstein (devtools, and the S26 "software for agents" RFS), Tom Blomfield (S26 "company brain" RFS), Jared Friedman and Nicolas Dessaigne repeatedly appear on agent-tooling and memory companies. They are the YC partners most likely to recognize Cuey's thesis quickly. This is inferred from the group-partner field and the RFS authorship cited above.
- Menlo, Index, Spark, Matrix, NFDG and a16z have each backed one company in meetings, voice or agent-desktop. A competing portfolio company may make some of them cautious (e.g., Spark backs both Granola and Conductor). This is an inference, not verified.

### Gaps
- Lead partners are not public for Granola's Spark and Lightspeed positions, Paradev's USV deal, Circleback's seed, Willow's BoxGroup round, or Littlebird's Lotus Studio round.
- Fireflies' and Read AI's investor lists were not verified from primary sources in this pass.
