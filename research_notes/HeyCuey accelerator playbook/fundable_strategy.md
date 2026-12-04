# What would make Cuey fundable: pivots, wedges, features, architecture, business model, distribution and team, measured against what got comparable companies funded in 2024–2026

Analysis date: 2026-12-04. This note builds on the earlier notes in this folder and does not repeat them:
- [cuey_pattern_match.md](cuey_pattern_match.md)
- [competitors.md](competitors.md) and [competitors.csv](competitors.csv)
- [cuey_comparable_set.csv](cuey_comparable_set.csv)
- [fundraising_mechanics.md](fundraising_mechanics.md)
- [legal_and_diligence_risks.md](legal_and_diligence_risks.md)
- [solo_founder_and_ai_moat.md](solo_founder_and_ai_moat.md)
- [fit_and_pitch.md](fit_and_pitch.md)
- [Accelerator startups 2024 to 2026.md](../../reports/Accelerator%20startups%202024%20to%202026.md)

It ignores the restaurant material in those notes ("Track R" in fit_and_pitch.md and Q7 of solo_founder_and_ai_moat.md). It modifies none of them.

**What Cuey is.** The founder describes it this way, and that wording is authoritative:
- A Mac app that listens to meetings without a bot (Zoom, Meet, Teams, Slack).
- It transcribes on the Mac, with speaker labels. No audio or transcript goes to Cuey's server or to a cloud AI.
- It notices when someone asks the user something.
- It hands the thinking to the user's own coding agent: Claude Code, Cursor, Codex, Copilot, Gemini or Antigravity. That agent can see the user's code and tickets.
- Hold-to-talk and on-screen circling.
- Preparation before a meeting from the calendar.
- Recaps and to-dos after the meeting that the agent can act on.
- Between meetings, the notch shows agent Approve/Deny prompts and GitHub/Linear items.
- It is hidden when the user shares their screen.

Status: solo founder, open to a cofounder, free beta launched about late Nov 2026, no public traction.

**Labels**
- Facts carry an inline source. Facts from the earlier notes cite the original URL those notes used; where helpful, the earlier note is also named.
- **"(search summary)"** marks facts from new web searches this session where I read the search engine's summary, not the page. Only the Resolve AI TechCrunch article was fetched in full.
- **Every recommendation, score and estimate is an inference** and carries a confidence label (high, medium or low).
- **"Founder-only"** marks facts only the founder knows.
- No contact details were collected. Investor and partner names are public professional information.

**Method.** I re-read the evidence base. I then ran targeted searches to fill gaps the earlier notes did not cover:
- incident response and AI SRE funding;
- standup-to-ticket tools;
- sales-engineering copilots;
- memory/context-layer rounds;
- open-source traction examples;
- native AI in Zoom, Teams and Meet;
- the Claude Code plugin marketplace;
- engineering-leader budgets;
- enterprise restrictions on notetakers.

The scratch directory `/tmp/claude-0/s/115388395357/scratchpad/strategy/` (`raw/`, `scripts/`) was created, but no raw downloads or scripts were needed; all new material came through the search and fetch tools.

---

## Q1. Option family A: which wedge or positioning pivot has the best evidence? (incident response, standups→code, customer-facing technical calls, team agents' room, compliance-first on-device, agent notch, context layer)

### Takeaway
Nearly every wedge Cuey could pivot into is either already a bundled feature at a well-funded incumbent or crowded with better-credentialed YC teams:
- **Incident calls:** incident.io's Scribe and Rootly's meeting bot already cover them.
- **Meeting-to-ticket:** Atlassian Rovo and Spinach do this.
- **Sales and solutions-engineer copilots:** Stuart, Cluely, Peppr, Caretta, Othello, Atira, Sable.
- **Team agent rooms:** at least 8 YC teams.
- **Notch approvals:** many free or open-source apps.
- **Memory layers:** Mem0, Supermemory, Cognee, Interloom, Granola's MCP.

The one position that is both under-served and built on what Cuey already has is **on-device, consent-first meeting context for the coding agents an engineering team already uses, sold to teams whose legal or security people restrict cloud notetakers**. It works best when applied to recurring internal engineering meetings (design reviews, planning/standups, incident reviews), where decisions turn into tickets and draft code. Incident response is the best demo scenario, not the best company.

### Cited Findings

**A1. Incident response and on-call meetings**

(a) Who got funded:
- **incident.io** raised a $62M Series B led by Insight Partners, with Index Ventures and Point Nine (Apr 2025). Total funding is over $96M, at a reported ~$400M valuation. The stated purpose is "AI agents that resolve incidents with you." — [incident.io blog](https://incident.io/blog/incident.io-raises-62m); [TechCrunch](https://techcrunch.com/2025/04/10/incident-io-raises-62m-at-a-400m-valuation-to-help-it-teams-move-fast-when-things-break) (search summary)
- **Resolve AI** raised a $125M Series A at a $1B valuation, led by Lightspeed, with Greylock, Unusual Ventures, Artisanal and A* (confirmed Feb 4, 2026). It "automates system reliability engineering."
  - The founders are former Splunk executives whose previous startup, Omnition, was acquired by Splunk in 2019.
  - The article names no traction metrics.
  - It names Traversal, "Sequoia-backed," as a competitor in the "AI SRE" category.
  - Source: [TechCrunch (fetched)](https://techcrunch.com/2026/02/04/ai-sre-resolve-ai-confirms-125m-raise-unicorn-valuation/)
- **Rootly** (YC): a $3.2M seed (2021), then a $12M Series A led by Renegade Partners with Google Gradient (Aug 2023). I found no 2025–26 round. — [TechCrunch](https://techcrunch.com/2023/08/10/incident-response-management-platform-rootly-secures-12m/) (search summary)
- **Ciroos** raised $21M (2025) for an "SRE teammate." — [Constellation Research](https://www.constellationr.com/index%2Ephp/insights/news/ciroos-raises-21-million-heres-look-strategy-ceo-ronak-desai) (search summary)

(c) Incident-call capture is already a feature at incumbents:
- **incident.io Scribe** "automates call transcription, generates real-time summaries, and highlights key decisions."
  - It "will request to join all Google Meet, Zoom, and Webex incident calls," so it is a bot.
  - Transcription runs through Recall.ai and ElevenLabs.
  - It keeps only the transcript by default and is available on Pro and Enterprise plans.
  - Source: [incident.io help](https://help.incident.io/en/articles/10200669-scribe-ai-powered-transcription-and-summarisation-for-incident-calls); [incident.io docs](https://docs.incident.io/ai/scribe) (search summary)
- **Rootly's AI Meeting Bot** joins incident bridges on Zoom, Google Meet, Microsoft Teams, Webex and Slack Huddles. After resolution, it updates the incident with a recording, transcription and summary for the postmortem. — [Rootly docs](https://docs.rootly.com/ai-meeting-bot) (search summary)

(e) Fit with Cuey:
- Cuey's own homepage demo is an incident review: a checkout 502 traced to a commit, with a Linear ticket and a patch. — [heycuey.com](https://heycuey.com), as recorded in [heycuey_profile.md](heycuey_profile.md)

**A2. Standups, sprint planning and design reviews turned into tickets and code**

(a) Who got funded:
- **Spinach** (YC W22): an "AI scrum master" for agile teams. It announced a $6M seed in Aug 2022 with backers including Zoom; total funding conflicts across sources ($9.25M vs $11.2M). It is a bot that drafts agendas, runs standups, posts summaries and creates or links Jira, Linear and Asana tickets. [BACKGROUND: pre-2024 round] — [TechCrunch 2022](https://techcrunch.com/2022/08/02/spinach-io-wants-to-help-agile-engineering-teams-run-better-online-meetings); [Atlassian Marketplace listing](https://marketplace.atlassian.com/apps/1231257) (search summary)
- **LightSprint** (YC X26) raised $6.1M for "a collaborative software factory for product teams to plan visually... and ship with an army of cloud agents." — [Business Insider](https://africa.businessinsider.com/news/this-y-combinator-startup-raised-dollar61-million-to-let-product-managers-and/x2hx28k); [cuey_comparable_set.csv](cuey_comparable_set.csv)
- **Scott AI** (YC F25) is a planning workspace "where engineering teams align on what to build before their coding agents start building it." No funding beyond YC was found. — [YC](https://www.ycombinator.com/companies/scott-ai)

(b) Buyer and budget signal:
- Atlassian agreed to buy **DX**, a developer-productivity measurement platform for engineering leaders, for about $1B (Sep 18, 2025) and completed the deal on Nov 10, 2025. Its 10-Q gives cash consideration of $720.4M plus $201.8M in restricted stock. — [TechCrunch](https://techcrunch.com/2025/09/18/atlassian-acquires-dx-a-developer-productivity-platform-for-1b); [Dealroom](https://dealroom.co/news/113441-dx-joins-atlassian-in-1b-deal-to-measure-developer-productivity-1/) (search summary)

(c)/(d) Crowding and platform features:
- **Atlassian Rovo** agents turn pasted meeting transcripts into drafted Jira issues with summaries, descriptions and acceptance criteria. Loom's AI meeting notes produce recaps and a "Create in Jira" step, and Loom describes AI-suggested Jira updates as coming "soon." — [Atlassian Rovo use case](https://www.atlassian.com/software/rovo/use-cases/agent-meeting-transcripts-to-jira-issues); [Loom blog](https://www.atlassian.com/blog/loom/turn-meetings-and-bugs-into-action) (search summary)
- **Zoom AI Companion 3.0** adds "agentic workflows" that turn conversations into action.
  - It is available as a $10/month standalone purchase without a paid Zoom licence.
  - Custom agents are a separate add-on, reported at $12/user/month.
  - Basic (free) users get limited access, reported at about three meetings a month.
  - Source: [Zoom investor release](https://investors.zoom.us/news-releases/news-release-details/zoom-launches-ai-companion-30-agentic-workflows-transforming); [SiliconANGLE, Dec 15 2025](https://siliconangle.com/2025/12/15/zoom-rolls-ai-companion-3-0-browser-access-agentic-automation/); [Zoom news](https://news.zoom.com/ec26-zoom-ai/) (search summary)

(e) Fit and cadence:
- Cuey already integrates GitHub, Linear, Jira and Notion. Its recap lets "your agent... draft the change"; applying the change from Cuey is off during the beta. — [heycuey_profile.md](heycuey_profile.md), citing [heycuey.com](https://heycuey.com)
- Why now: agent-started pull requests rose from 17% (Mar 2026) to more than 40% (Sep 2026) on GitHub. — [GitHub Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), via [fundraising_mechanics.md](fundraising_mechanics.md)

**A3. Customer-facing technical calls (founders, sales and solutions engineers)**

(a) Who got funded:
- **Cluely:** a $5.3M seed (Abstract, Susa), then a $15M Series A led by a16z (2025), on viral distribution. — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/)
- **Othello** (speedrun SR007) claims "$25M in enterprise pipeline" and 30 enterprise customers. — [speedrun](https://speedrun.a16z.com/companies/othello)
- **Peppr** (YC W25), **Caretta** (YC W26) and **Nomi** (YC X25) are real-time sales or technical-answer copilots. — [YC Peppr](https://www.ycombinator.com/companies/peppr-ai); [YC Caretta](https://www.ycombinator.com/companies/caretta); [YC Nomi](https://www.ycombinator.com/companies/nomi)
- **Atira** (Munich): a $15M seed led by Accel (reported Sep 2026) for "industrial sales engineering." — [Dealroom](https://dealroom.co/news/148649-atira-raises-15m-seed-to-automate-industrial-sales-engineering/) (search summary)
- **Opine:** a $5M seed to automate admin in technical sales, with "seven-figure annual recurring revenue." — [Dealroom](https://dealroom.co/news/133912-opine-raises-5m-seed-to-automate-the-admin-grind-in-technical-sales/) (search summary)
- **Sable:** $45M from Sequoia (Jul 2026) for an AI sales employee that covers sales development, demos, solutions engineering and onboarding. — [Dealroom](https://dealroom.co/news/139424-sable-raises-45m-from-sequoia-to-build-an-ai-sales-employee/) (search summary)

(c) Near-twins already in this wedge:
- **Stuart for Mac:** a notch app with no bot. It answers from code, docs and past calls, and hands tasks to Claude Code, Codex or Cursor. Targets are "technical founders and CTOs" and agency developers on customer calls. Pricing: Free / $29 / $79. — [stuartdesk.com](https://www.stuartdesk.com/)
- **Memoir** (YC X26, solo founder): "starting with technical founders on the sales and design calls they run in Google Meet," via a bot. — [YC Memoir](https://www.ycombinator.com/companies/memoir)
- **Callsite** (unverified): "answers your client's questions about your own code, live on the call." — [trycallsite.com](https://trycallsite.com/) (search snippet only, per [competitors.md](competitors.md))

(d) Platform: Claude Meetings' launch integrations are Gong, Attention, Granola, Fireflies and Otter, which are sales and notes tools. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)

Reputational overlap: Cluely sells a "Pro + Undetectability" tier that is "completely hidden to meeting screen sharing software." — [Cluely pricing](https://cluely.com/pricing)

**A4. "A meeting for your team's agents" (Cuey's roadmap)**

(a) Who got funded and on what signal:
- **Paradev** (YC X26): an $11.5M seed led by USV, on 11,000+ GitHub stars in five months. All three founders had cofounded YC companies before. — [automater.ai](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)
- **Conductor:** a $22M Series A (Matrix) on 10x user growth, then acquired by Meta (Nov 2026). — [Conductor blog](https://www.conductor.build/blog/series-a); [TechCrunch](https://techcrunch.com/2026/11/04/meta-acquires-ai-coding-startup-conductor/)
- **HumanLayer** was acquired by Factory with "hundreds of daily active users." — [Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/)

(c) Crowding:
- At least 8 YC companies from F25 to F26 build shared context or memory for a team's agents: Nessie, Linzumi, Memory Store, Wato, Glen, Mosaic, Agent Relay, OpenCrawl. — [cuey_comparable_set.csv](cuey_comparable_set.csv), summarised in [cuey_pattern_match.md](cuey_pattern_match.md)
- Several were funded on team pedigree:
  - Agent Relay: the Tailwind founder.
  - Linzumi: the OneGraph founder, whose company was acquired by Netlify.
  - Memory Store: a Thiel Fellow with 60M weekly NPM downloads. It charges "$150 per team member a month."
  - Sources: [YC Agent Relay](https://www.ycombinator.com/companies/agent-relay); [YC Linzumi](https://www.ycombinator.com/companies/linzumi); [YC Memory Store](https://www.ycombinator.com/companies/memory-store); [mem.store](https://mem.store/)

**A5. Compliance-first, on-device meeting context for security-conscious engineering organisations**

(a) Who got funded on a privacy or control signal:
- **OpenWhispr** (speedrun SR007): an "open-source AI notetaker and voice assistant" with on-device models for privacy-sensitive enterprises. It reports 10K+ DAU (+30% MoM), $120K+ ARR (+25% MoM), and paying users at Geotab, Siemens and Vista Equity. — [speedrun](https://speedrun.a16z.com/companies/openwhispr)
- **Cline:** a $32M seed plus Series A (Emergence, Pace). It is sold to "Zero Trust organizations that cannot pass compliance review with tools that route code through external servers"; users bring their own keys and "inference cannot be the business model." — [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)

(b) Demand and buyer signals (mostly anecdotal):
- In *In re Otter.ai* (N.D. Cal., Aug 13 2026), federal wiretap, CIPA and BIPA claims by non-users survived dismissal. — [Order, ECF 68](https://storage.courtlistener.com/recap/gov.uscourts.cand.454675/gov.uscourts.cand.454675.68.0.pdf)
- *Chamberlain v. Granola* (Jul 30, 2026) attacks bot-free, invisible capture with notice features off by default. — [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem)
- A survey of 500 employed US adults (Jul 2026): 33.4% say an AI notetaker has been present in their work meetings, and only 34.7% of those say they were always asked for permission. — [Stacker](https://stacker.com/stories/business-economy/ai-notetakers-have-sat-1-3-us-workers-meetings-only-third-say-they-were) (search summary)
- A Global Relay webinar poll of compliance and financial-services attendees: 68% restrict AI meeting tools, 20% ban them, 12% allow open use. It is undated and not a representative sample. — [Fellow blog](https://fellow.ai/blog/ai-meeting-notetaker-adoption-in-financial-services/) (search summary; low reliability)
- One insurer told agents that Otter, Fireflies and similar tools "should be disabled during meetings" (May 2026). — [SC Blues notice](https://southcarolinablues.com/en/home/agents/individuals-and-small-groups/news-and-events/2026/ai-note-taking-is-prohibited-effective-immediately.html)
- Fortune (Feb 2026): employers are setting rules on disclosure and consent before recording. — [Fortune](https://fortune.com/2026/02/09/ai-notetakers-are-creating-hr-nightmares/) (search summary)

(c) Pieces of this position already exist:
- **Granola Enterprise:** admin-enforced notices (chat message plus watermark). — [Granola blog](https://www.granola.ai/blog/ai-notetaker-participant-privacy-consent)
- **Meetily:** an MIT-licensed, local-first notetaker (Rust; Whisper/Parakeet; diarization; optional Ollama, Claude or other backends) at about 32.5K GitHub stars (early Nov 2026, third-party tracker). The repo page showed 23.3K in one snippet, so counts conflict. — [Enterprise DNA tracker](https://enterprisedna.co/directories/open-source/meetily); [GitHub](https://github.com/Zackriya-Solutions/meetily) (search summary)
- **Anarlog** (formerly Hyprnote, YC S25): "open source, MIT... fully local... your AI of choice, no bots." — [Anarlog blog](https://anarlog.so/blog/char-is-now-anarlog/)

(d) Platform players solve consent inside their own cloud products:
- **Ask Gemini in Meet** is on by default for admins on Business Plus and Enterprise (expanded to Business Standard from Jan 26, 2026). Participants see a consent banner, and Google says it does not create a recording or keep caption data after the meeting. — [Workspace Updates, Sep 2025](https://workspaceupdates.googleblog.com/2025/09/ask-gemini-in-google-meet.html); [Workspace Updates, Jan 2026](https://workspaceupdates.googleblog.com/2026/01/ask-gemini-google-meet-expansion-business-standard.html); [Google Meet help](https://support.google.com/meet/answer/16024610) (search summary)

(e) Fit: Cuey's architecture already matches the court-tested on-device pattern:
- Voiceprints and transcripts stay on the Mac, and Cuey has no access.
- That pattern is *Barnett v. Apple* and *G.T. v. Samsung* under BIPA, and the "extension of the user" doctrine accepted in the Otter order.
- Gaps: it has no participant notice, voiceprints of non-users are on by default, and it keeps a temporary audio file of up to about 3 hours.
- Source: [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §1–2, citing [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/08/seventh-circuit-holds-that-bipa-does-not-reach-biometric-data-that-remains-on-a-users-device) and [Cuey Privacy](https://www.heycuey.com/privacy)

**A6. The "agent notch" control surface between meetings**
- At least five macOS apps already put Claude Code approvals in the notch or menu bar: ClaudeNotch (free for personal use), Vibe Notch and Coucou (open source), Pushary Isle ($9.99/mo) and Claude Pulse. — [competitors.md](competitors.md), citing [Vibe Island](https://vibeisland.app/guides/approve-ai-agent-permissions-from-notch/) and [AlphaSignal](https://alphasignal.ai/news/coucou-puts-claude-code-agent-approvals-inside-your-mac-s-notch)
- At least 14 YC companies build a human-side control surface for coding agents. — [cuey_pattern_match.md](cuey_pattern_match.md)
- Sentient OS (YC F26): "touch your Mac's notch and say 'finish this for me.'" — [YC Sentient OS](https://www.ycombinator.com/companies/sentient-os)

**A7. Becoming the context layer (an MCP server or API that gives any agent meeting context)**

(a) Who got funded:
- **Mem0:** $24M from YC, Peak XV and Basis Set (Oct 2025). — [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps)
- **Supermemory:** a $2.6–3M seed led by Susa, Browder and SF1, from a solo founder, on named customers. — [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
- **Cognee:** an open-source memory layer for AI agents; a $7.5M seed led by Pebblebed (Feb 2026). — [Cognee blog](https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed) (search summary)
- **Interloom:** a $16.5M seed (Mar 2026) for enterprise memory for agents. — [tech.eu](https://tech.eu/2026/03/23/interloom-raises-165m-to-develop-enterprise-memory-for-ai-agents/) (search summary)
- **Engram:** emerged with $98M (Jun 2026). — [Dealroom](https://dealroom.co/news/135964-engram-emerges-from-stealth-with-98m-to-build-a-learned-memory-layer-for/) (search summary)

(c) Meeting context over MCP is table stakes:
- Granola launched an MCP server (Feb 2026) and APIs because "AI meeting notes are becoming a commodity." — [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/)
- Circleback offers "API, MCP, and CLI access" even on Free. Otter, Fathom, Krisp, Jamie, Bluedot, Wispr and Aqua also ship MCP. — [competitors.md](competitors.md)

**Platform moves that affect every option (dated)**
- **Claude Meetings beta (Nov 12, 2026):** joins Google Meet as a participant and announces itself; answers when addressed; drafts documents; uses connected tools. It is for Team and Enterprise plans only, Meet only at launch, with no mention of Claude Code, and is free until Feb 10, 2027. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)
- **Claude Code voice dictation** (Mar 2026). — [Claude Code docs](https://code.claude.com/docs/en/voice-dictation)
- **ChatGPT Record** in the macOS app. — [OpenAI Help](https://help.openai.com/en/articles/11487532-chatgpt-record)
- **Microsoft Teams Facilitator:**
  - It tracks the agenda, takes notes and "answers questions," and needs a Microsoft 365 Copilot licence.
  - A planned capability lets it detect "knowledge gaps" and post answers, with a timeline of Feb 2027.
  - Source: [Microsoft support](https://support.microsoft.com/en-us/office/facilitator-in-microsoft-teams-meetings-37657f91-39b5-40eb-9421-45141e3ce9f6); [Message Center MC1409304](https://mc.merill.net/message/MC1409304) (search summary)
- **Ask Gemini in Meet** and **Zoom AI Companion 3.0**: see A2 and A5 above.

### Inferences
Each option is assessed on criteria (a)–(f).

**A1. Incident response: use it as the hero scenario, not the company.** (Medium-high confidence.)
- (a)/(b) Budgets are real and rounds are huge, but they went to teams with prior exits (Resolve) or to platforms that own the incident record (incident.io, Rootly).
- (c)/(d) The meeting-capture piece is already a bundled, bot-based feature at both incident platforms. The platform risk comes from those platforms more than from the labs.
- (e) Fit with the demo is excellent, but time-to-proof is poor. Incidents are sporadic per engineer, so weekly-active metrics stay thin. An individual engineer also cannot easily introduce a new recording tool into a company's incident bridge.
- (f) A partner would hear "a feature incident.io could add," and incident.io already ships Scribe plus AI investigation agents.
- Better use: keep the incident review as the demo; target incident.io and Rootly integrations later, as distribution and as relationships with possible acquirers.

**A2. Standups, planning and design reviews into tickets and code: the right usage loop, the wrong standalone pitch.** (Medium confidence.)
- (e) Fit and time-to-proof are the best of any option. The meetings recur daily or weekly, which produces the weekly-active and retention data investors want. Cuey already has the Linear, Jira and GitHub integrations and the agent hand-off.
- (c)/(d) "Meeting to ticket" alone is already offered by Atlassian Rovo, Zoom AI Companion 3.0, Spinach and every notetaker with MCP.
- The defensible version is meeting to code: the user's own agent turns a decision into a draft PR or patch in the repo it can already see. That rides the rise in agent-started PRs from 17% to more than 40%, which a ticketing vendor or notetaker cannot do from the transcript alone.
- (f) It raises the story only when combined with the trust and team angle (see Q6).

**A3. Customer-facing technical calls: avoid as the lead.** (Medium-high confidence.)
- (b) The willingness-to-pay evidence is the strongest of any option, because sales ROI is legible.
- (c) Stuart is already positioned exactly here, with published paid tiers, and the YC-backed copilots and Cluely are well funded.
- Consent exposure is worst on external calls: customers sit in all-party states and the EU.
- Cuey's "hidden on screen share" feature will be pattern-matched to Cluely's "undetectability."
- (e) The personas who use coding agents heavily (engineers) are not the main sales-call personas (AEs and SEs), except technical founders, a small and transient segment.

**A4. Team agents' room: keep it as the vision slide, not the wedge.** (Medium-high confidence.)
- (c) Eight or more YC teams with stronger public credentials are already there.
- (e) It needs a server, multiplayer features and Windows/Linux. That cuts against Cuey's "nothing leaves your Mac" architecture and against a solo founder's 90-day capacity.
- (f) The story is big, but in this sub-slice partners chose on team pedigree or open-source stars, and Cuey has neither yet.

**A5. Compliance-first, on-device context for engineering orgs: the least crowded, most defensible position, but not sufficient alone.** (Medium confidence.)
- (c)/(d) The labs' and video platforms' meeting AI is cloud-based. Claude Meetings joins as a participant, Ask Gemini runs in Google's cloud, and Teams Facilitator needs Copilot licences. None offers bring-your-own-agent.
- (e) Cuey's architecture is already the court-tested on-device pattern. Making it a selling point needs consent defaults and opt-in voiceprints (Q2), not a rebuild.
- Weaknesses:
  - (b) Evidence of a dedicated budget for "approved meeting AI for engineers" is anecdotal: one insurer's ban, a non-representative poll and law-firm advice.
  - (e) Enterprise sales cycles exceed 90 days.
  - (f) A compliance pitch with no users invites the "no clear path to enterprise sales" rejection InsForge received ([InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)).
- It therefore needs bottoms-up engineer usage underneath it (A2) and open-source verifiability on top (Q2).

**A6. Agent notch: avoid as a wedge.** (High confidence.) Free and open-source clones already exist, a YC company already does voice in the notch, and labs or IDEs can add approval surfaces at any time. Keep the feature; never pitch it.

**A7. Context layer as a company: avoid; use it as distribution.** (Medium-high confidence.)
- Memory infrastructure is crowded with well-funded specialists, and meeting MCP is given away free by Granola and Circleback.
- Cuey's distinctive technical piece is a live, during-the-meeting stream of questions and decisions to any agent, captured on-device. That is better as an open-source component that spreads Cuey than as a standalone business.
- Plausible exception: if open-source adoption of that component outruns app adoption, the "app to infrastructure" pivot becomes Path 2 (Q6).

### Gaps
- No public data shows how often engineers want live answers in internal meetings, or what share of engineering organisations ban cloud notetakers. Evidence is anecdotal and one poll is non-representative.
- Traversal's and NeuBird's 2026 round details were not verified. The Zoom custom-agent price and the Facilitator Feb 2027 date come from search summaries.
- Stuart's, Callsite's and Memoir's usage and revenue are not public, so how fast the customer-call niche is filling is unknown.
- Whether Apple will ship system-level meeting transcription on macOS, which would hit A5's on-device angle, was not researched.

---

## Q2. Option family B: which features and architecture changes would change an investor's answer?

### Takeaway
Five changes matter, roughly in this order:
1. **Consent and notice as a product feature, with voiceprints opt-in.** This turns the biggest diligence risk into the main differentiator.
2. **Open-source the local engine** (capture, transcription, question detection and the read-only MCP server). This gives both distribution and verifiable privacy.
3. **Remove the activation-key gate** and replace it with privacy-preserving, opt-in metrics.
4. **An MCP-first live-meeting interface plus a restricted, read-only "meeting mode"** for agents.
5. **A team decision log that lives in the team's own repo**, not on Cuey's servers. This is the team-expansion and switching-cost mechanism that does not break the on-device promise.

Windows support and full enterprise admin matter for team scale but should follow proof. A "data moat" from a hosted team memory graph is the wrong story for Cuey at pre-seed.

### Cited Findings

**Consent and voiceprints**
- What comparables do:
  - Granola's notice features were off by default and are cited in the class action.
  - Granola Enterprise admins can now enforce a chat notice and a watermark.
  - Circleback's bot posts a notice that "can't be turned off." Its bot-free mode leaves notice to the person recording, and auto-start is off by default.
  - Sources: [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem); [Granola blog](https://www.granola.ai/blog/ai-notetaker-participant-privacy-consent); [Circleback blog](https://circleback.ai/blog/recording-consent-for-ai-meeting-notes)
- Google's Ask Gemini shows participants a consent banner. — [Workspace Updates](https://workspaceupdates.googleblog.com/2025/09/ask-gemini-in-google-meet.html) (search summary)
- Apple App Review Guideline 2.5.14 requires "a clear visual and/or audible indication when recording." It applies to App Store apps only. — [Apple](https://developer.apple.com/app-store/review/guidelines/), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md)
- Cuey's own policy says "Voiceprints are made for other participants too… Cuey does not ask those participants for permission." Cuey also keeps a temporary recording of up to about 3 hours for speaker labelling. — [Cuey Privacy](https://www.heycuey.com/privacy)
- The Granola complaint quotes the marketing line "Other people in the room won't know it's there." — [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem)

**Open source as distribution and as trust**

| Company | Open-source signal | Funding or outcome | Source |
|---|---|---|---|
| Browser Use | More than 50,000 GitHub stars at the time of its seed; about 108K now | $17M seed (Felicis, with Paul Graham), Mar 2025 | [TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m) (search summary) |
| Paradev | 11K stars in five months | $11.5M seed | [automater.ai](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/) |
| Cline | About 2.7M installs and about 48K stars; security teams can audit the code | $32M seed plus Series A | [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust) |
| OpenWhispr | Open source, 150K+ downloads | speedrun | [openwhispr.com](https://openwhispr.com/) |
| Meetily | About 32.5K stars | No funding found | [Enterprise DNA](https://enterprisedna.co/directories/open-source/meetily) (search summary) |
| Anarlog | MIT-licensed | No funding found | [YC](https://www.ycombinator.com/companies/char) |

- Redpoint data on 80 dev-tool companies [BACKGROUND, 2023]: median 2,850 stars at seed. Stars "won't land you the role," and at Series A "it is imperative to have design partners." — [Segall](https://jordansegall.substack.com/p/so-how-many-stars-is-enough-a-data), via [fundraising_mechanics.md](fundraising_mechanics.md)

**Measurement and the activation gate**
- Cuey today: "No analytics, cookies, crash reporting or ads. Usage counts are off unless you turn them on." An activation key is requested by email, and activation renews "about once a day." — [Cuey Privacy](https://www.heycuey.com/privacy); [Cuey Terms](https://www.heycuey.com/terms)

**MCP, agent safety and vendor terms**
- Cuey registers a read-only, token-protected "cuey-memory" tool server. "By default Cuey does not answer detected questions automatically." — [Cuey Privacy](https://www.heycuey.com/privacy)
- OWASP LLM01 advises least privilege, human-in-the-loop for privileged operations, and separating untrusted content. Simon Willison's "lethal trifecta" is private data plus untrusted content plus external communication. — [OWASP](https://genai.owasp.org/llmrisk/llm01-prompt-injection/); [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
- Anthropic bars third parties from intermediating Claude subscription credentials. It permits users to run the unmodified Claude Code binary with their own login. The "Claude Code" name may not be used in a product or feature name. — [Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance)
- Claude Code has a plugin system:
  - The official marketplace (`claude-plugins-official`) is available automatically and can be browsed in `/plugin` or at claude.com/plugins.
  - There is a community marketplace with a submission path.
  - Any Git repository can host a third-party marketplace.
  - Source: [Claude Code docs: plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces); [Discover plugins](https://code.claude.com/docs/en/discover-plugins) (search summary)

**Team memory and cross-platform**
- Linzumi: "every decision your team makes compiles into a source of truth." Mosaic gives "teams and their coding agents shared memory… why decisions were made." — [YC Linzumi](https://www.ycombinator.com/companies/linzumi); [YC Mosaic](https://www.ycombinator.com/companies/mosaic-inc)
- Anarlog and the open-source clawd copilot ship Windows builds. Meetily is cross-platform. Cuey is macOS 14.4+ on Apple silicon only. — [competitors.md](competitors.md); [heycuey_profile.md](heycuey_profile.md)
- YC partners on moats: "the only moat that startups have at the beginning is really just speed," and "if you got nothing to defend, don't worry about your moat." — [YC Library](https://www.ycombinator.com/library/Mx-the-7-most-powerful-moats-for-ai-startups)

**Enterprise admin**
- Buyer-side advice after the 2026 suits: inventory "shadow IT" notetakers, review SSO and app permissions, block unauthorised apps, and set consent rules by jurisdiction. — [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem)
- Anthropic's `allowManagedHooksOnly` lets administrators block user hooks, which Cuey relies on for approvals. — [Claude Code hooks](https://code.claude.com/docs/en/hooks), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md)

### Inferences
Feature and architecture options, ranked. Solo-weeks are rough effort estimates (low-medium confidence).

| # | Change | Investor value | Solo-weeks | Do it in the 90 days? | Confidence |
|---|---|---|---|---|---|
| 1 | **Consent and notice as a feature.** Notice on by default: an auto-added line in calendar invites, a one-click "paste notice into chat", a visible on-screen indicator, and a per-meeting "participants informed" acknowledgement. Auto-start off by default. A transcribe-only mode with no audio written to disk. Voiceprints of others opt-in, auto-expiring, with a "forget me" path. Retire "no bot / invisible"-style copy and reframe "hidden on screen share" as "private answers don't leak into your screen share." | High: removes the first two diligence objections and *is* the differentiator for path R1 | 2–3 | Yes, first | Medium-high |
| 2 | **Open-source the local engine** (capture, on-device transcription and diarization, question detection, live-meeting MCP server) under a permissive licence. Keep team and admin features commercial (open-core). | High: the only route to a star or contributor signal; lets security teams verify "nothing leaves the Mac", as Cline sold auditability | 2–4 (cleanup, docs, CI) | Yes, at public launch | Medium |
| 3 | **Remove the activation-key gate.** Open download, optional email sign-in (gives company-domain clustering for the "teams with 3+ seats" metric). Count DAU/WAU from the licence check-in. Ask every user to opt in to content-free usage counts, and publish the opt-in rate. | High: without it there is no funnel and no metrics pack | 1 | Yes, first two weeks | High |
| 4 | **MCP-first live meeting interface plus a restricted "meeting mode".** Expose the current question, recent decisions and transcript excerpts as MCP resources and tools for any MCP-capable agent. Run meeting Q&A with read-only tools and no shell or network by default. Fail closed on hooks. Show provenance in the notch. Keep a local audit log. Ship it as a Claude Code plugin (without "Claude Code" in the name) and as configs for Codex, Cursor and others. | Medium-high: neutrality made concrete; answers the prompt-injection question; plugin marketplaces become a channel | 2–3 | Yes | Medium |
| 5 | **Team decision log in the team's own repo.** The user's agent writes decisions and open questions from meetings as reviewable Markdown records (ADR-style) in a folder of the repo, via a normal PR. Every teammate's agent then reads them. No Cuey server holds team data. | Medium-high: creates multi-seat value and a switching cost without breaking the on-device promise; a team plan can be priced on it | 3–4 | A beta, with design partners | Medium-low (untested idea; Linzumi and Mosaic show demand for decision memory, but not for this design) |
| 6 | **Enterprise admin v0.** A macOS configuration profile, deployable by MDM, that enforces notice, voiceprints off, retention limits, an agent allow-list and meeting mode. | Medium: needed for security sign-off at design partners; full SSO/SCIM and SOC 2 can wait for a paying enterprise (SOC 2 Type 1 is about 3–6 months and $7.5k–$60k per [Drata](https://drata.com/learn/soc-2/type-1-vs-type-2)) | 1–2 | A minimal version | Medium |
| 7 | **Windows support** | Medium for team adoption (mixed-OS teams cannot reach 3+ seats); low for the first raise | 8–16+ | No. Measure how many design-partner teams it blocks, and make it a use of funds | Medium |
| 8 | **A hosted team memory graph (meetings, code and tickets)** as a "data moat" | Low at pre-seed: contradicts on-device, enters the crowded memory slice, and YC partners discount moat claims before proof | Many | No | Medium-high |
| 9 | Notch approvals and hold-to-talk | Retention features, not the pitch (commoditised) | 0 | Keep, de-emphasise | High |

- **A candid note on "hidden on screen share."** The legitimate purpose, keeping private agent answers off a shared screen, is easy to misread as Cluely-style concealment. That is especially true next to "listens without a bot," which is the kind of marketing the Granola complaint quotes. In a consent-first positioning, pair it with a visible capture indicator and say plainly that participants are told. (Medium-high confidence.)

### Gaps
- No public data shows whether open-sourcing a meeting-capture engine converts into paid team usage. Meetily and Anarlog show stars but no public funding or revenue.
- The repo-native decision-log design is my proposal. I found no comparable that stores team meeting decisions only in the customer's repo.
- Accuracy of question detection and speaker attribution on real engineering calls is founder-only and unmeasured publicly.
- I did not verify current Claude Code plugin submission or review rules beyond the documentation summaries.

---

## Q3. Option family C: what business model and packaging would investors find credible?

### Takeaway
The credible model is **Cline's**: the core is free (bring your own agent, so inference is not the business), and Cuey charges for team value and organisational control. That means a free individual tier, a modest Pro tier, a Team tier priced per seat on shared decision memory and team agent features, and an Enterprise tier priced on admin-enforced consent, policy, audit and deployment.
- The **user** is the individual engineer; the **economic buyer** for the Team tier is the engineering manager or head of engineering. Security and legal sign off at Enterprise.
- Do not meter "questions answered": the user's agent already bills the tokens.
- In the 90 days, the goal is not revenue scale. It is proof of willingness to pay: paid design-partner pilots or Pro pre-orders.

### Cited Findings
- **Price anchors** (read 2026-12-04):

  | Product | Pricing |
  |---|---|
  | Granola | $0 / $14 / $35 per user |
  | Circleback | $0 / $15 / $25 / $35 |
  | Stuart | Free / $29 / $79 |
  | Wispr | $15; Growth $23–33 per seat |
  | Memory Store | $150 per team member |
  | Zoom AI Companion | $10/month standalone; custom agents about $12/user/month |

  Sources: [competitors.md](competitors.md); [fundraising_mechanics.md](fundraising_mechanics.md); [SiliconANGLE](https://siliconangle.com/2025/12/15/zoom-rolls-ai-companion-3-0-browser-access-agentic-automation/) (search summary)
- **Cline's model:** users pay model providers directly with "no markup"; "inference cannot be the business model." It monetises through Cline Teams: organisation management, centralised billing, usage tracking, access controls and audit logs. — [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)
- **Bessemer (Feb 2026):**
  - AI apps run "50-60% gross margins vs. 80-90% for SaaS."
  - "Hybrid models... win when you're uncertain."
  - Copilots that only advise risk "soft ROI."
  - Source: [BVP](https://www.bvp.com/atlas/the-ai-pricing-and-monetization-playbook)
- **Kyle Poyar (2025):** seat-based pricing fell from 21% to 15% of companies, and hybrid rose from 27% to 41%. — [Growth Unhinged](https://www.growthunhinged.com/p/2025-state-of-b2b-monetization)
- **Freemium conversion:** "Good = 3-5%... Great = 8-12%." — [Kyle Poyar note](https://substack.com/@kylepoyar/note/c-209940962) (search summary, via [fundraising_mechanics.md](fundraising_mechanics.md))
- **Bottoms-up adoption:** engineers "find the best tool and adopt it without getting bogged down" (a16z, Apr 2026). Enterprise procurement "now mirrors traditional software buying" (a16z, Jun 2025). — [a16z](https://a16z.com/where-enterprises-are-actually-adopting-ai/); [a16z CIO survey](https://a16z.com/ai-enterprise-2025/)
- **Engineering-leader budgets** exist for tooling that spans the development lifecycle: the Atlassian–DX deal at about $1B. — [TechCrunch](https://techcrunch.com/2025/09/18/atlassian-acquires-dx-a-developer-productivity-platform-for-1b)
- **Conductor's Series A proof** was "dozens of engineers" each at Google, Meta, Hubspot and others. — [Conductor blog](https://www.conductor.build/blog/series-a)

### Inferences
- **Packaging proposal** (medium confidence):

  | Tier | Price | Includes |
  |---|---|---|
  | Free (individual) | $0 | On-device capture, question routing to any agent, hold-to-talk, local memory with a history cap, consent features. Consent features are never paywalled. |
  | Pro | $15–25/month | Unlimited memory and search, pre-meeting briefs, multi-agent switching, agent monitor |
  | Team | $30–50/seat/month, minimum 3 seats | Repo-native decision log, cross-teammate routing ("ask the right person's agent"), team meeting mode, shared consent policy |
  | Enterprise | Custom; anchored on Granola Enterprise $35 and Memory Store $150 | MDM policy profile, audit export, agent allow-list, SSO when built, compliance attestation of the on-device architecture, priority support |

- **Sell to engineering managers for revenue, and to individual engineers for adoption.** (Medium-high confidence.) Individual developers will compare Cuey with free MCP from Granola or Circleback plus Claude Code voice, so willingness to pay at the individual tier is likely thin. Team value (decisions reaching everyone's agent) and organisational control (consent and policy) are things an engineering manager can justify.
- **Per seat, not usage.** (Medium confidence.) Cuey has no per-question cost, and a meter on a feature that spends the user's own agent tokens would feel like double-charging. Bessemer's hybrid advice can be met later with a Team base fee plus seats.
- **The margin story is real but secondary.** (High confidence.) Near-zero inference and server cost supports a generous free tier and SaaS-like gross margins. Investors will still ask what customers pay *for*. The answer has to be team and control value, not cheapness.
- **Market sizing: present it bottoms-up and label every assumption.** (Low confidence on the illustration.) Example: if 300,000 engineers at software companies with 30+ engineers adopted a Team plan at $35/seat/month, that is about $126M ARR. Neither input is sourced; it is arithmetic only. Investors discount top-down "meeting software" totals. The inputs to cite are GitHub's 38.3M US developers and the 59% agent-usage pulse ([fundraising_mechanics.md](fundraising_mechanics.md)).

### Gaps
- No bring-your-own-agent meeting product has published conversion or ARR, so the tier prices are anchored on adjacent products only.
- Whether engineering managers hold a budget line for "meeting AI for engineers," distinct from general notetaker seats bought by IT, is unknown. The design-partner interviews in the 90-day plan must answer this.

---

## Q4. Option family D: which distribution moves and proof points, and what metrics should Cuey hit before applying?

### Takeaway
In this slice, inbound came from usage and virality, not decks:
- investors using Granola and Wispr themselves;
- Cluely's viral launch;
- NanoClaw's 50+ investor DMs;
- InsForge's launch week turning into an off-cycle YC offer;
- Metorial's 0 → 350 developers and about 2.6K stars between a rejection and an acceptance.

For Cuey, the order of channels is:
1. design-partner teams (named companies with multiple users);
2. an open-source engine launch with a technical Show HN post;
3. Claude Code plugin and MCP directories;
4. an X demo video;
5. Product Hunt last.

**The bars, from [fundraising_mechanics.md](fundraising_mechanics.md):**
- **An angel round** is credible with a few hundred weekly active engineers growing 5–10% a week, W4 retention well above tourist level, and 2–3 companies with multiple users.
- **A priced seed or a top YC Demo Day** more likely needs thousands of WAU or early ARR (OpenWhispr: 10K DAU and $120K ARR).

### Cited Findings
- **Comparable proof at raise time:**
  - Granola: 10% weekly growth.
  - Conductor: 10x growth and "dozens of engineers" at named companies.
  - Paradev: 11K stars.
  - Cline: 2.7M installs.
  - OpenWhispr: 10K DAU and $120K ARR.
  - Circleback: "thousands of paying customers."
  - Metorial: accepted by YC with 350 developers and about 2.6K stars after an S25 rejection.
  - Sources: [fundraising_mechanics.md](fundraising_mechanics.md) Q2; [Metorial](https://metorial.com/blog/open-sourcing-the-yc-application)
- **YC W26:** the average weekly growth across about 200 companies was "14%" (attributed to Garry Tan), and "70% of the batch applied with zero revenue." — [Lobster Capital](https://lobstercap.substack.com/p/ycs-record-breaking-w26-demo-day)
- **speedrun:** "traction is number one, two, and three." "If your D30 is 80%, you're either measuring it wrong or you're not being truthful." Don't claim PMF from 100 users. — [speedrun Substack](https://speedrun.substack.com/p/sr005-apps-reviewed-the-3-signals-that-get-startups-in)
- **Retention references:**
  - a16z: D30 above 30% for top consumer apps (search summary).
  - A third-hand boldstart figure of about 30% D7 and 23% D28 median dev-tool retention (unverified).
  - Source: [fundraising_mechanics.md](fundraising_mechanics.md) Q2
- **Launch outcomes:**
  - InsForge: 1.5M+ X impressions, #1 on Product Hunt and 3K+ stars, then an off-cycle YC offer. — [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)
  - A typical Show HN gives traffic, not funding: one founder reported 6,000+ visits, about 80 signups and $0. — [Indie Hackers](https://www.indiehackers.com/post/launched-on-hackernews-what-happened-and-what-i-learned-nflqqZoHttex6HhKkKTH) (search summary)
- **Channels:**
  - The Claude Code official plugin marketplace is available to every user by default. A community marketplace accepts submissions. — [Claude Code docs](https://code.claude.com/docs/en/plugin-marketplaces) (search summary)
  - Granola and Wispr spread through investors' own use. — [TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features); [TechCrunch](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/)
- **Open windows:**
  - YC: late W27 applications, and an X27 deadline estimated around early Feb 2027 (unconfirmed).
  - speedrun reviews out-of-window applications for SR009 (late July 2027).
  - The Menlo × Anthropic Anthology Fund is rolling, answers in about two weeks, and invests from $100K.
  - PearX and Antler US are year-round or rolling.
  - Sources: [fit_and_pitch.md](fit_and_pitch.md) Q1; [Menlo Anthology Fund](https://menlovc.com/anthology-fund/)
- **Integration channels and partners:** incident.io and Rootly own incident bridges ([incident.io help](https://help.incident.io/en/articles/10200669-scribe-ai-powered-transcription-and-summarisation-for-incident-calls); [Rootly docs](https://docs.rootly.com/ai-meeting-bot)). Linear, GitHub and Jira are already Cuey integrations ([heycuey_profile.md](heycuey_profile.md)).

### Inferences
- **Define the metrics before launching.** (High confidence.)
  - **WAU:** any captured meeting or hold-to-talk use in the week.
  - **Core-loop WAE (weekly active engineers):** at least one meeting-to-agent action in the week (a question answered, a decision logged, a ticket or draft PR created from a meeting). This is the number to lead with, because it measures the differentiated loop, not the commoditised features.
  - **W1 → W4 retention:** by weekly cohort, rebased after week 1.
  - **Teams:** companies with 3+ active seats.
  - **Paid:** paid pilots, Pro pre-orders, and free-to-paid conversion.
  - **Open source:** stars, external contributors, plugin installs.
- **Rough pre-application bars.** These are inferences extrapolated from the comparables above, not published thresholds (medium confidence):

  | Bar | Core-loop WAE | Growth | W4 retention | Teams with 3+ seats | Willingness to pay | OSS (if open-sourced) |
  |---|---|---|---|---|---|---|
  | Anthology Fund or angels | 100–200 | ≥5% WoW for 4 weeks | ≥30% | 1–2 | 1 paid pilot or LOI | ~1K stars |
  | YC X27 / PearX application (competitive, not guaranteed) | 300–600 | 7–10% WoW for 6–8 weeks | ≥35% | 3–5 | 2 paid pilots or ≥3% Pro conversion | 2–3K stars (near Redpoint's 2,850 seed median, BACKGROUND) |
  | Skip accelerators and raise a seed directly | Thousands | ≥10% WoW | — | Named-company clusters | Early ARR | Viral pull |

- **Channel order and why.** (Medium confidence.)
  1. Design partners, recruited from the founder's network and from engineers who request access. Named multi-seat teams are the Conductor-style proof that matters most.
  2. An open-source launch with a Show HN post about the technical hard part: on-device diarization and question detection on real engineering calls, with published accuracy numbers. Report the resulting WAU, not upvotes.
  3. Listings in the Claude Code plugin marketplace and MCP directories, plus Codex and Cursor configs. This is distribution where the user already lives.
  4. An X demo: a real incident-review clip showing the agent answer with a file:line citation and a visible "participants notified" indicator.
  5. Product Hunt carries the least weight with dev-tool investors.
- **Launch timing.** (Medium confidence.) A launch between about Dec 20 and Jan 2 lands in the holiday trough for engineers and meetings. Launch publicly in the first full week of January 2027, and use December for the private cohort, legal cleanup and open-source preparation.
- **Partner integrations.** (Low-medium confidence.) Approach incident.io and Rootly in the second half of the 90 days, after there are users, with "send the engineer's agent's answer into the incident timeline." It is distribution, and it builds relationships with plausible acquirers.

### Gaps
- No primary 2025–26 source publishes dev-tool retention benchmarks. The retention bars above are judgment anchored on third-hand figures.
- Whether YC's X27 deadline is early February 2027 is unconfirmed.
- Claude Code plugin-marketplace install counts are not public, so the channel's size is unknown.

---

## Q5. Option family E: which cofounder profile would change the odds most, and what company steps come first?

### Takeaway
A solo founder in this slice usually got in with a visible extra (open-source reach, a prior exit, or long tenure at a relevant tool company) or with usage numbers. Cuey publicly shows neither yet. For the recommended path, the cofounder who changes the odds most is a **technical go-to-market cofounder**: an engineer who has done developer relations, community or early sales at a developer-tools company. That person can run the open-source community, recruit design partners and handle security reviews. A second engineer adds less, because the founder visibly ships fast; Windows can be funded later. A domain (SRE) cofounder makes sense only if the incident wedge is chosen. Do not add a "cofounder of convenience" before a deadline. YC asks how long the founders have known each other, and partners now accept cofounders added after traction. The company steps (Delaware C-corp, IP assignment, 83(b), trademark clearance or rename) take weeks and should come first.

### Cited Findings
- **Solo-founder bar:**
  - Solo founders are 17–22% of YC admits.
  - More than half of F26 solo founders had cofounded a company before.
  - Of the one-founder-listed YC companies in Cuey's set with readable bios, all but Memoir show open-source reach, a prior exit or YC company, or deep developer-tool tenure.
  - Sources: [Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the); [cuey_pattern_match.md](cuey_pattern_match.md) Q2
- **Adding a cofounder:**
  - Harj Taggar: "in 90% of the cases, you should really spend all of your efforts trying to find a great co-founder." The exception is an engineer with a specific idea and domain edge who can "bring a co-founder on as you start making some progress and traction." — [YC Library](https://www.ycombinator.com/library/Ld-how-to-find-a-co-founder)
  - Jared Friedman (2026): "a greater trend towards... people adding co-founders later in the company life cycle after the thing has already... gotten off the ground." — [YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026)
  - YC asks "How long have the founders known one another and how did you meet?" — [Metorial's open-sourced application](https://metorial.com/blog/open-sourcing-the-yc-application)
  - Techstars: "solo founders should show how others, such as early employees, contractors or advisors, will help drive results." — [Techstars FAQ](https://www.techstars.com/faq)
  - Across 4,323 YC companies, each additional cofounder is associated with about 21% more capital raised (post-YC funding, not acceptance). — [arXiv 2512.13755](https://arxiv.org/abs/2512.13755)
- **Category partners and investors:**
  - YC group partners who repeatedly back this slice: Aaron Epstein, Jared Friedman and Nicolas Dessaigne (7 set companies each) and Garry Tan (6). Tom Blomfield wrote the S26 "company brain" request. — [cuey_pattern_match.md](cuey_pattern_match.md); [competitors.md](competitors.md)
- **Company readiness:**
  - Investors expect a Delaware C-corp, company-owned IP, founder vesting and an 83(b) filed within 30 days. Stripe Atlas costs about $500 and Clerky about $427–$819.
  - Cuey's Terms name only "Cuey" under Georgia law.
  - "Cuey" collides with getcuey.com, a Mac teleprompter app, and four other products.
  - Source: [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §3, §5
- **Location:** 74% of 2026 YC companies are headquartered in SF (82% in F26). — [Accelerator startups 2024 to 2026.md](../../reports/Accelerator%20startups%202024%20to%202026.md)

### Inferences
**Cofounder profiles, ranked by how much they would raise the odds on path R1** (medium confidence):

| Rank | Profile | Why |
|---|---|---|
| 1 | Technical GTM / DevRel engineer from a developer-tools or agent company | Covers the two weakest scorecard rows: distribution (row 7) and team (row 2). Can run open-source community, design partners and security questionnaires. Reads as "would have met anyway." |
| 2 | Enterprise-security seller with technical depth (ex-security vendor or security-conscious developer-tools company) | Best if design-partner interviews show the security or legal buyer is real; a weaker fit for bottoms-up open-source growth |
| 3 | Second systems/ML engineer (speech, Windows) | Speeds Windows and accuracy work; adds little to the investor story, since the founder already shows build speed |
| 4 | SRE or incident-response domain expert | Only if the founder chooses A1, which this note does not recommend |

- **How to add one.** (Medium-high confidence.) Run a 3–4 week paid trial project in days 1–45, such as owning the open-source launch or the first two design partners. Disclose the start date honestly. Size equity to real commitment; YC partners suggest later cofounders need not be 50/50.
  - Sources: YC Co-Founder Matching, former colleagues, and the strongest early users.
  - If no one fits by day 60, apply solo with an explicit "who else drives results" answer (advisor, contractor), as Techstars asks.
- **Disclose the founder's track record if it exists.** (High confidence.) Any prior startup, exit, years as an engineer in meeting-heavy roles, or big-tech tenure is founder-only and changes scorecard rows 2–4. Cuey's anonymity is itself a negative signal ([cuey_pattern_match.md](cuey_pattern_match.md)).
- **Company steps in days 1–14.** (High confidence.)
  - Form a Delaware C-corp with founder vesting and file the 83(b).
  - Assign IP from pre-incorporation code, the domain, the Apple Developer account and GitHub into the company.
  - Name the entity in the Terms.
  - Commission a trademark knockout search. If the risk is material, rename before the January public launch: the cheapest moment, following the Clubhouse.io → Shortcut precedent.
  - Write a one-page vendor-terms memo per agent, and seek written confirmation from Anthropic.
  - Have counsel review the consent and voiceprint defaults. [get a lawyer]
- **Location.** (Medium confidence.) A credible plan to be in SF for a batch and early sales matters at YC, PearX and speedrun. It is founder-only whether that is possible.

### Gaps
- Founder-only: background, prior companies, candidate cofounders, runway, willingness to relocate.
- No data compares acceptance rates for solo founders versus founders who added a cofounder recently.

---

## Q6. Scored comparison and ranked recommendation: which 1–2 paths are best, and which to avoid?

### Takeaway
**Best path (R1): "the consent-first, open-core meeting layer for engineering teams' coding agents."**
- *Positioning:* on-device, consent built in, bring your own agent; the version a security team can approve.
- *Wedge:* recurring internal engineering meetings: design reviews, planning and standups, with incident reviews as the demo. Decisions become tickets and draft PRs through the agent the team already uses.
- *Distribution:* open-sourcing the local engine plus agent plugin marketplaces.
- *Revenue:* team and enterprise control features (the Cline model).

**Second-best path and hedge (R2): "the open-source live-meeting context engine for any agent."** This is the app-to-infrastructure pivot. Choose it if open-source and plugin adoption clearly outruns app retention and team pull by day 45–60.

**Avoid:**
1. The agent-notch control surface as a wedge.
2. Customer-facing sales and solutions-engineer calls as the lead (head-to-head with Stuart, consent and "undetectable" reputational risk, buyer mismatch).
3. The "team agents' meeting room" as today's pitch (crowded with stronger YC teams, a long build, at odds with on-device).
4. Also do not keep pitching all nine features at once.

Incident response is the best demo, but a weak standalone company.

### Cited Findings
- **Partners choose between near-duplicates on team and evidence.** X26 alone had four coding-agent control products, and rejections cite "moat" and "crowded category." — [cuey_pattern_match.md](cuey_pattern_match.md); [Metorial](https://metorial.com/blog/open-sourcing-the-yc-application); [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)
- **Normal pivots in the slice:** narrow to the most-used feature, go from individual to team, go from app to infrastructure. They usually happen 3–14 months after launch, and 45% of the YC set changed product. — [cuey_pattern_match.md](cuey_pattern_match.md)
- **Investor scepticism about the application layer:** J.P. Morgan commentary in the PitchBook-NVCA Monitor notes caution about "defensible moats in the application layer, especially as foundational model providers continue to build out their product sets." — [Venture Monitor Q3 2026](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)
- **Multi-model usage supports neutrality:** 61% of Copilot users used more than one model in Sep 2026. — [GitHub Octoverse](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)
- **Exits in the slice were team acquisitions:** Conductor → Meta, HumanLayer → Factory, Woz → Kapital ($30M). — [cuey_pattern_match.md](cuey_pattern_match.md)
- Option-specific evidence is in Q1–Q5.

### Inferences
**Scoring.** Each criterion is scored 1–5, where 5 is best for Cuey: (a) strength of funded-comparable signal; (b) budget and market; (c) crowding (5 = least crowded); (d) platform risk (5 = least exposed); (e1) fit with what Cuey has built; (e2) time-to-proof for a solo founder within 90 days; (f) how much it improves the investor story. Maximum 35. All scores are judgments on the cited evidence (overall medium-low confidence; treat differences of 1–2 points as noise). An option scoring ≤2 on e2 cannot produce evidence before the X27 deadline, whatever its total.

| Option | a | b | c | d | e1 | e2 | f | Total | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| **R1: consent-first open-core meeting layer for engineering teams' agents** (A5 positioning + A2 loop + B1–B6 + C Team/Enterprise) | 4 | 3 | 4 | 4 | 5 | 3 | 4 | **27** | **Recommend (primary)** |
| A5 compliance-first on-device for engineering orgs (alone) | 3 | 3 | 4 | 4 | 5 | 2 | 4 | 25 | Use as R1's positioning; too slow alone |
| **R2: open-source live-meeting context engine for any agent** (A7 done as OSS infrastructure) | 4 | 2 | 3 | 3 | 4 | 4 | 3 | **23** | **Recommend as hedge / day-45–60 fork** |
| A1 incident response and on-call meetings | 5 | 5 | 2 | 2 | 4 | 1 | 3 | 22 | Demo, integration and acquirer relationships, not a wedge |
| A2 standups/design reviews → tickets and code (alone) | 2 | 3 | 2 | 2 | 5 | 4 | 3 | 21 | Use as R1's usage loop |
| A3 customer-facing technical calls | 4 | 4 | 1 | 2 | 3 | 3 | 2 | 19 | **Avoid as lead** |
| A7 context layer as a company (closed) | 4 | 3 | 1 | 2 | 3 | 3 | 2 | 18 | Avoid; fold into R2 |
| A4 team agents' meeting room (now) | 4 | 2 | 1 | 2 | 2 | 1 | 3 | 15 | **Avoid as pitch**; keep as vision |
| Status quo: broad v1 with all nine features | 2 | 2 | 1 | 1 | 5 | 3 | 1 | 15 | Avoid |
| A6 agent notch control surface | 2 | 1 | 1 | 1 | 4 | 4 | 1 | 14 | **Avoid** |
| (Other) voice-to-agent / hold-to-talk as the product | 3 | 2 | 1 | 1 | 4 | 4 | 1 | 16 | Avoid (Wispr at $2B, Claude Code voice, Jet, Willow, Aqua) |

**The reasoning a partner would likely use for R1.** (Medium confidence; this is my model of partner reasoning, not a quote.)
1. "The idea is not scarce here; I've seen Stuart, Memoir and a dozen agent tools this year. What is the one thing users come back for weekly, and what won't Anthropic, Google, Zoom or Granola ship?" R1's answer has four parts:
   - the meeting-to-code loop, measured weekly;
   - bring-your-own-agent across vendors (backed by 61% multi-model usage);
   - on-device capture with consent controls that a security team can verify in open source;
   - coverage of Zoom, Teams and Meet without a bot.

   The labs' and platforms' offerings are cloud-based, single-vendor or participant bots (Claude Meetings, Ask Gemini, Facilitator).
2. "Who pays?" The engineering manager, for a team plan whose shared decision log makes every engineer's agent smarter, with Enterprise controls on top: the Cline pattern.
3. "Why you, solo?" Only answerable with numbers (core-loop WAE, retention, multi-seat teams) plus either a cofounder or a disclosed track record.
4. "What about Granola's lawsuit?" R1 turns it into the pitch: notice on by default, voiceprints opt-in, nothing leaves the device, and verifiable in the source.

**Why R2 is the hedge, not the lead.** (Medium confidence.)
- *For:* it has the fastest measurable signal (stars, installs, contributors) and the Browser Use, Paradev, Cline and OpenWhispr precedents. It is the classic "app to infrastructure" pivot.
- *Against:* budget is weakest, meeting MCP is free at incumbents, and memory infrastructure is crowded. Without a hosted product it struggles to show revenue.
- R1 and R2 share their first 30 days (open-sourcing the engine), so the fork costs little. At day 45–60, pick the one the data favours.

**Paths to avoid and why** (medium-high confidence):
- **Agent notch control surface.** Free and open-source clones exist, YC companies are already there, platforms can add it, and it has no buyer budget. It is a retention feature only.
- **Customer-facing technical calls as the lead.**
  - Stuart is a near-identical, already-priced competitor.
  - Well-funded copilots (Cluely, Othello, Sable, Atira) dominate sales budgets.
  - External-party consent risk is highest, and "hidden on screen share" reads as concealment there.
  - The users who live in coding agents are mostly not the people running sales calls.
- **Team agents' meeting room as the current pitch.** At least eight YC teams with prior exits or open-source fame are there. It needs servers and Windows, it contradicts the on-device promise, and it cannot show proof in 90 days.
- **Status quo breadth.** Nine features invite nine competitor comparisons, and the commoditised ones (notch, voice, recaps) are what a partner remembers.

**Honest odds.** (Low confidence.) The pattern-match note put the 24-month outcomes at:
- stall or absorption: about 40–50%;
- a narrower pivot: 25–35%;
- accelerator-backed on evidence: 15–20%;
- breakout: ≤5%.

Executing R1 well mainly shifts probability from "stall" toward "accelerator-backed on evidence" or a cleaner team acquisition. It does not make funding likely by itself. Its main value is that by early March 2027 the founder will know, from data, whether to raise, pivot to R2, or seek a team deal.

### Gaps
- The scores are judgments; no dataset weights these criteria.
- The key unknowns that would change the ranking are founder-only: actual beta usage since launch, which features early users touch, and the founder's background.

---

## Q7. The fundable version of Cuey (proposal), the 90-day plan with milestones, metrics and investor sequencing, and the kill criteria

### Takeaway
A **proposed** pitch is below. The 90 days run from Dec 5, 2026 to about Mar 4, 2027, in three phases:
1. **Days 1–30 (foundations and private cohort):** entity, name, consent defaults, open download, metrics, open-source prep, 20 interviews, first design partner.
2. **Days 31–60 (public open-source launch in early January, design partners, team beta):** the YC X27 application around the estimated early-February deadline, and the Anthology Fund once there is a growth curve.
3. **Days 61–90 (willingness to pay and the raise decision):** paid pilots, a Pro paywall test, and a $0.5–1.5M pre-seed SAFE process if the angel bar is met.

Kill or pivot checkpoints fall at day 45 and day 90.

### Cited Findings
- **Round sizes and terms:**
  - A realistic first round for Cuey today is $500K–$1.5M on a post-money SAFE with a cap of about $8–15M.
  - Carta medians are about $10–11M for a $1M raise and $12–13M for $2M.
  - YC is $125K for 7% plus a $375K MFN SAFE.
  - speedrun is $500K for 10%.
  - Source: [fundraising_mechanics.md](fundraising_mechanics.md) Q1, citing [Carta](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/), [YC Deal](https://www.ycombinator.com/deal) and [speedrun FAQ](https://speedrun.a16z.com/faq)
- **Investor names by tier** (from [fundraising_mechanics.md](fundraising_mechanics.md) Q5):
  - Pre-seed specialists: Susa, Abstract, SF1.vc, Browder, Heavybit, boldstart, Essence VC, Amplify.
  - Platform-adjacent: Menlo × Anthropic Anthology Fund (rolling, about 2-week response, from $100K).
  - Next-round leads once proof exists: Lightspeed, Matrix, Spark, USV, BoxGroup, Lotus Studio.
  - Operator angels from Vercel, Replit, Linear, Notion, Sentry and Cloudflare.
- **Calendar** ([fit_and_pitch.md](fit_and_pitch.md) Q1):
  - YC late W27 applications accepted; X27 deadline estimated early Feb 2027 (unconfirmed).
  - speedrun SR009 starts late July 2027, with out-of-window applications reviewed.
  - PearX and Antler US are year-round or rolling.
  - Vercel X's Jan 2027 cohort closed on Nov 29, 2026.
- **"Skip accelerators" bar:** thousands of WAU at 10%+ weekly growth within 6–10 weeks of launch, the Supermemory and NanoClaw pattern. — [fundraising_mechanics.md](fundraising_mechanics.md) Q6
- **Rejected-then-accepted applicants** added 6–12 weeks of measurable change; YC asks "What changed since the previous application?" — [fit_and_pitch.md](fit_and_pitch.md) Q4
- **Platform clock:** Claude Meetings is free until Feb 10, 2027, and Teams Facilitator's knowledge-gap answers are slated for Feb 2027. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings); [MC1409304](https://mc.merill.net/message/MC1409304) (search summary)

### Inferences

**The "fundable version of Cuey": a proposal, not a description of the current company** (medium confidence)

> Engineering teams now ship much of their code through coding agents (more than 40% of GitHub PRs were agent-started by Sep 2026), but the decisions behind that code are made in meetings those agents never hear. Meanwhile legal and security teams are restricting the cloud notetakers that could bridge the gap after the 2026 Otter and Granola lawsuits. Cuey is the consent-first, open-source meeting layer for coding agents: it captures engineering meetings on the engineer's Mac with notice built in, and hands questions and decisions to whatever agent they already use (Claude Code, Codex, Cursor, Copilot), which answers from the repo and turns decisions into tickets and draft PRs. Our edge is trust plus neutrality: no audio, transcript or inference ever touches our servers (verifiable in our open-source engine), so security teams can approve us where they can't approve meeting bots, and we work with every vendor's agent, which no single lab will do. We start free with individual engineers, expand to teams through a shared decision log that lives in their own repo, and sell admin-enforced consent, policy and audit to engineering orgs, the model Cline used for open-source coding agents.

Notes on the pitch:
- Every number in it must be replaced or backed by Cuey's own data before use.
- "Restricting" rests on anecdotal evidence (Q1, A5).
- Do not claim "approved by security teams" until a design partner's review has passed.

**90-day plan (Dec 5, 2026 – ~Mar 4, 2027).** Targets are inferences calibrated to the bars in Q4 (medium-low confidence on the exact numbers).

| Phase | Dates | Build and company | Proof and distribution | Target metrics at end of phase | Investor and accelerator moves |
|---|---|---|---|---|---|
| **1. Foundations** | Days 1–14 (Dec 5–18) | Delaware C-corp, vesting, 83(b), IP assignment, entity in Terms. Trademark knockout, then a rename decision by day 14. Remove the activation gate; optional sign-in; content-free opt-in counts. Ship consent defaults (B1) and meeting mode (B4) v1. | 20 structured interviews (engineers and EMs at companies with 30–300 engineers, half at security-sensitive companies): what they'd use weekly, who approves tools, would they pay. Instrument per-feature use. | Metrics live. 20 interviews done. 3 design-partner candidates named. | Optional: submit a late W27 YC application as a marker (low odds; it costs a day and creates a "what changed" baseline). Start cofounder trial conversations. |
| **2. Private cohort and open-source prep** | Days 15–30 (Dec 19 – Jan 3) | Clean and document the open-source engine (capture, transcription, question detection, live MCP server). Claude Code plugin and Codex/Cursor configs. Publish a security model and "Trust & compliance" one-pager. Accuracy benchmark on 20+ real engineering calls (with consent). | Private cohort of 50–100 engineers from network and requests. First design partner installs (target 3+ seats). | 50+ activated; 25+ core-loop WAE; first W1 retention read; 1 team with 3+ active seats. | Warm-intro list of 50–100 investors ranked by expected value (no outreach yet). |
| **3. Public launch** | Days 31–45 (Jan 4–18) | Open-source release. Team beta: repo-native decision log (B5), admin profile v0 (B6). Weekly public changelog. | Show HN (technical post plus benchmark), X demo of an incident review with a visible notice, plugin and MCP directory listings, community seeding. Product Hunt later or never. | 1,000–2,000 downloads; 150–250 WAU; 100+ core-loop WAE; ≥25% of activated users show the core loop weekly; 1–2K stars; 2–3 design-partner teams. | **Day ~45:** apply to the Menlo Anthology Fund (rolling, ~2 weeks). Begin operator-angel conversations through users. **Day-45 checkpoint** (kill criteria below). |
| **4. Design partners and X27** | Days 46–60 (Jan 19 – Feb 2) | Iterate on the weekly core loop. Windows demand measured, not built. Cofounder decision by day 60. | 3–5 design-partner teams with 3+ seats each. One security or legal review completed at a partner. Approach incident.io/Rootly about an integration. | 300–500 WAU; 150–300 core-loop WAE; ≥7% WoW for 4+ weeks; W4 ≥30–35% for the December cohort; 3 teams with 3+ seats. | **YC X27 application** (deadline estimated early Feb; confirm), with 6–8 weeks of weekly data. PearX in parallel. If the founder has a strong network, open the angel process now. |
| **5. Willingness to pay and raise** | Days 61–90 (Feb 3 – ~Mar 4) | Price test: Team at $30–50/seat for design partners; Pro paywall or pre-order at $15–25. | Convert 2+ design partners to paid pilots (≥$500/month each, or annual prepay). Publish a case study, with permission. | 600–1,000 WAU; 300–600 core-loop WAE; growth ≥7–10% WoW; W4 ≥35%; 5 teams with 3+ seats; 2 paid pilots or ≥3% Pro conversion; 2–3K stars. | **Pre-seed:** $0.5–1.5M post-money SAFE, cap about $8–15M, with an accelerator carve-out, led by a Susa, Heavybit, boldstart, SF1, Abstract or Browder-type fund plus operator angels. Run in parallel with any YC interview. If YC says no: speedrun SR009 application and reapply to YC with new evidence. **If thousands of WAU at ≥10% WoW:** skip accelerators and raise a seed directly. |

Plan notes:
- **The order of investor approaches follows evidence.** (Medium confidence.)
  - The Anthology Fund first: a fast answer and a thesis fit, since Cuey drives Claude Code usage. It does not require exclusivity to Claude, but avoid naming the product after Claude Code.
  - YC X27 at about day 60, with a growth curve.
  - Pre-seed funds at day 75–90, with retention and paid pilots.
  - Seed leads (Lightspeed, Matrix, USV and similar) only after thousands of WAU or early ARR.
  - Use the YC group partners who repeatedly back this slice (Epstein, Friedman, Dessaigne, Tan, Blomfield) as warm-intro targets through alumni users.
- **Spend the founder's time mostly on users.** (High confidence.) Roughly 50% on users and design partners, 35% on product, and 15% on company, legal and fundraising until day 60. Proof, not features, is what moves this slice.
- **Keep the agent vendors on side.** (Medium confidence.) Use only documented interfaces: hooks, MCP, the Codex app-server, CLIs. Never touch credentials. Request written comfort from Anthropic. This protects the neutrality claim.

**Kill and pivot criteria** (medium confidence on thresholds; the point is to set them before seeing the data)

*At day 45 (about Jan 18):*
- **Activation.** Fewer than 25% of downloads complete permissions and capture a first meeting. Fix onboarding first; kill only if it is still under 25% after two onboarding iterations.
- **Wrong wedge.** Fewer than 25% of WAU use the meeting-to-agent loop weekly, and usage concentrates in hold-to-talk or notch approvals. Those features are commoditised, so stop positioning on meetings. Fork to R2 if open-source and plugin installs are strong; otherwise reconsider the company.
- **Trust thesis fails.** In 15+ conversations with EMs or security leads, fewer than 3 say on-device capture and built-in consent would change whether they approve a meeting tool. Drop compliance as the lead and keep it as hygiene.

*At day 90 (about Mar 4):*
- **Retention.** W4 retention below about 20% in two consecutive cohorts after fixes. There is no retained core loop, so pivot.
- **Growth.** Under 3% WoW for four consecutive weeks after the launch spike, with no channel showing repeatable acquisition.
- **Team pull.** No company with 3+ active seats and no EM asking for a team plan. Path R1 is dead; choose R2 or a team-acquisition conversation.
- **Willingness to pay.** Zero paid pilots or pre-orders after asking 10+ qualified teams. There is no business yet; consider R2's open-source route or stop.
- **Open-source thesis (R2).** Under 1,000 stars and under 10 external contributors 60 days after release. Open-source distribution has not worked.
- **Platform.** Anthropic, OpenAI or Google ships private, bot-free capture with a hand-off to its coding agent across Zoom, Meet and Teams for individuals, *and* fewer than about 30% of Cuey's active users use 2+ agents. The neutrality claim no longer differentiates; pivot or pursue a team deal while the team's know-how is still valuable.

*If several criteria trip, the realistic options are:*
1. R2 (open-source infrastructure);
2. a team acquisition by an agent platform or notes company, the Conductor, HumanLayer and Woz pattern; the clean IP and entity from phase 1 make this possible;
3. a new idea drawn from what the interviews revealed.

A team deal can be a good outcome for a solo founder ([cuey_pattern_match.md](cuey_pattern_match.md) Q6).

### Gaps
- All targets are extrapolations from comparables with disclosed metrics at seed or later. No pre-seed bar for a bring-your-own-agent meeting tool is published.
- The X27 deadline, SR009 window and Anthology Fund criteria may change; confirm before acting.
- Founder-only inputs that would reset the plan: current beta usage, which features early users rely on, runway, background, and any candidate cofounder.
- Whether design-partner security teams will accept a closed-source app with a "no data leaves" claim, before the open-source release, is untested.
