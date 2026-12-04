# Prove Cuey's One-Engine Thesis in 90 Days

Cuey's fundable story is consolidation argued as architecture. Developers who build with coding agents now run separate apps for dictation, meeting notes, questions about the screen or the call, and agent approvals; each captures the same microphone and screen and shares nothing with the agent that writes their code. Cuey replaces them with **one on-device engine wired to the coding agent the user already pays for** (this is the founder's thesis; whether investors will fund it is an inference held with medium confidence). Investors will back the thesis only if, within about 90 days, Cuey proves it with cross-feature moments no point product can produce and with weekly use inside named engineering teams; a mid-call "make a ticket for what the PM just asked" that lands in Linear with context is the kind of moment that counts, and consent-first defaults and an open-source engine are what make it adoptable. The slice is small and crowded: meeting, voice, coding-agent and agent-memory tools are only **76 of 5,116 accelerator companies** admitted from December 2023 to December 2026 but **3.8% of YC's 2026 batches** ([yc-oss](https://yc-oss.github.io/api/companies/all.json)), and none of Cuey's 15 closest admitted analogs entered looking as Cuey does now: solo, a week after an activation-key-gated launch, with no public users, founder bio or legal entity. Rivals are converging on the same idea, which both validates it and starts a race: Wispr Flow raised **$280M at a $2B valuation** and is adding a notetaker ([TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)), HeyClicky claims **80,000+ users** for a voice-first screen assistant with dictation and computer use ([heyclicky.com](https://heyclicky.com)), Granola gives voice typing away, and Anthropic's Claude Meetings beta has answered questions inside Google Meet since 12 November 2026 ([VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)). Cuey's edges must therefore be bring-your-own-agent, on-device capture, staying on in meetings, and the link to code and tickets, with each feature good enough against the best point product. Building on other companies' AI is not disqualifying, but solo founders admitted to this slice almost always showed a visible extra (open-source reach, a prior exit or years at a developer-tool company), so the founder needs one, a technical go-to-market cofounder, or usage numbers. The calendar starts today: Vercel X's official page says applications are **open until 4 December**, Betaworks Camp's Spring 2027 window runs December–January, the Menlo–Anthropic Anthology Fund and Greylock Edge are rolling and best approached around 18 January with launch data, and YC's Spring 2027 deadline is estimated for early February. The first round should be a **$0.5–1.5M post-money SAFE at an $8–15M cap**, raised between 3 February and 4 March 2027 after shipping the consent and voiceprint defaults that a July 2026 class action against Granola makes urgent. Even with this plan, the likeliest two-year outcome is a stall or small team acquisition (about 40–50%), so the plan fixes kill criteria at day 45 and day 90 (inference).

*Scope: this report draws on Cuey's own site, the founder's product description and positioning (which override any inference from the site) and research on 5,116 companies admitted from December 2023 to December 2026 to YC, a16z speedrun, Techstars and other programs, including a 76-company comparable set, a 374-company YC founder sample and a review of 38 further programs. The strategy section answers the founder's question of what could make investors fund Cuey. Facts only the founder knows are gathered in a checklist. Every recommendation, score and target is an inference and carries a confidence label where the underlying analysis gave one. The legal section is research, not legal advice.*

## Cuey sits in a small, crowded slice and scores strong on product but weak on what partners chose on

### What Cuey is, and what a partner sees today

Cuey is **one on-device engine with several ways in**, wired to the coding agent the user already runs (Claude Code, Cursor, Codex, Copilot, Gemini or Antigravity). There are three directions in. **The user talks to it**: Wispr Flow-style dictation types into whichever app or tab is active, hold-to-talk sends a spoken request to the agent, and an "ask anything" mode answers questions about what is on screen or what is happening in the meeting, including things the user circles. **It listens for the user**: it hears Zoom, Meet, Teams and Slack calls without a bot joining and labels speakers on the Mac. When it notices a question asked of the user, it hands it to the agent, which can see the user's code and tickets; it also warms the agent up from the calendar and writes a recap of decisions and to-dos that the agent can act on. **It surfaces what needs the user**: the Mac's notch shows coding-agent Approve/Deny prompts and GitHub or Linear items. It stays hidden on screen share.

Under all of these sits one capture of audio and screen and one transcript and speaker model: speech-to-text, speaker separation and question detection, in about 700 MB of on-device models. A read-only "cuey-memory" tool server lets agents query the result. Cuey runs **no language model or AI cloud of its own** ([heycuey.com](https://heycuey.com); [Cuey Privacy Policy](https://www.heycuey.com/privacy)). The dictation, ask-anything and consolidation framing come from the founder; the public site shows hold-to-talk and circling.

The public footprint is thin. The site reads "Free beta · macOS 14.4+ · Apple Silicon · needs an activation key," and keys are requested by email. The download is dated 28 November 2026, and the legal pages took effect on 30 November and 1 December. The site shows none of what investors look for:

| Missing | Details |
|---|---|
| Commercial proof | Pricing, customer logos, testimonials, usage numbers |
| People and presence | Social links, GitHub, team page, founder name |
| Legal entity | None named. The Terms identify the company only as "Cuey", under Georgia law, with a Georgia mailing address |

Sources: [heycuey.com](https://heycuey.com); [Cuey Terms](https://www.heycuey.com/terms).

The name is crowded too: getcuey.com sells a Mac teleprompter called Cuey, and heycue.io offers a Mac and Windows meeting assistant ([getcuey.com](https://getcuey.com/); [heycue.io](https://heycue.io/)).

### The slice by the numbers

The comparable set came from keyword rules for meetings, voice, coding-agent tooling and agent memory, run over 5,116 accelerator companies; all 331 hits were reviewed by hand. That left **seventy-six companies (1.5%), 18 of them rated closest to Cuey**. Sixty of the 76 are YC companies, 2.9% of YC's 2,063 in the window ([yc-oss](https://yc-oss.github.io/api/companies/all.json); [YC directory](https://www.ycombinator.com/companies)).

The slice's share of YC batches rose from **2.0% in 2024 to 3.8% in 2026**. Almost all the growth came from two areas:

| Area | YC companies in 2024 | 2025 | 2026 |
|---|---|---|---|
| Coding-agent tooling | 6 | 4 | 15 |
| Agent memory | 3 | 2 | 9 |

YC funds near-duplicates within a single batch. Spring 2026 (X26) alone holds Paradev, Current, Linzumi and Vespin. At least eight YC companies from Fall 2025 to Fall 2026 build shared context for a team's agents, which is Cuey's own stated next step, "a meeting for your team's agents" ([YC Linzumi](https://www.ycombinator.com/companies/linzumi); [YC Glen](https://www.ycombinator.com/companies/glen); [YC Agent Relay](https://www.ycombinator.com/companies/agent-relay); [heycuey.com](https://heycuey.com)).

| YC cohort | All YC: acquired / inactive | YC dev tools and AI infra: acquired / inactive | Cuey's slice at YC: acquired / inactive |
|---|---|---|---|
| 2024 | 4.6% / 7.8% of 590 | 4.7% / 12.4% of 129 | **3 of 12 (25%)** / none |
| 2025 | 2.6% / 2.3% of 620 | 4.3% / 2.5% of 163 | none / 1 of 16 (Coasts) |
| 2026 | 2 / 8 of 853 | 0 / 3 of 218 | none / none of 32 |

*Source: YC directory status, compiled from [YC company pages](https://www.ycombinator.com/companies). Young cohorts look healthy only because they are young.*

**Pivoting is the normal way into this slice.** Twenty-seven of its 60 YC companies (45%) changed product, including eleven of the 25 YC coding-agent tools. Conductor came from the Melty code editor, Codevisor from emojis.com, Current from AI games, Vespin from code review, and HumanLayer from a human-in-the-loop API. Memoir, Logical, Speck and Peppr pivoted *into* calls, and Pickle pivoted out of them ([YC Conductor](https://www.ycombinator.com/companies/conductor); [YC Memoir](https://www.ycombinator.com/companies/memoir); [YC Logical](https://www.ycombinator.com/companies/logical); [YC Pickle](https://www.ycombinator.com/companies/pickle-2)).

**Exits so far are team acquisitions in which the product is shut down or open-sourced.**

| Company | Buyer and outcome | Source |
|---|---|---|
| Conductor | Meta bought it on 4 November 2026 and closed its cloud service on 20 November | [TechCrunch](https://techcrunch.com/2026/11/04/meta-acquires-ai-coding-startup-conductor/) |
| HumanLayer | Factory bought it, reportedly at "hundreds of daily active users," and is open-sourcing the product | [Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/) |
| Speck | Listed as acquired, with no named buyer | [YC Speck](https://www.ycombinator.com/companies/speck) |
| Pierre Computer | OpenAI agreed to buy the developer-tooling startup | [SiliconANGLE](https://siliconangle.com/2026/11/04/openai-to-acquire-developer-tooling-startup-pierre-computer/) |
| Woz | A Claude Code cost plugin, sold for $30M in cash and stock | [Beri.net](https://www.beri.net/article/kapital-woz-acquisition-wozcode-claude-code-cost-plugin-customer-continuity) |

**Public follow-on money is thin.**

| YC cohort | Companies with public follow-on rounds |
|---|---|
| 2024 | 3 of 12: Circleback ($2.5M), Mem0 ($24M), Conductor ($22M) |
| 2025 | 1 of 16: Willow |
| 2026 | 3 of 32: Pocket ($11M), LightSprint ($6.1M), Paradev ($11.5M) |

Sources: [TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/); [TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps/); [TechCrunch](https://techcrunch.com/2026/06/29/pocket-raises-11m-in-bet-on-rising-demand-for-ai-note-taking-devices/); [Business Insider](https://africa.businessinsider.com/news/this-y-combinator-startup-raised-dollar61-million-to-let-product-managers-and/x2hx28k); [Automater](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/).

Across all of YC, only **4.2% of young companies raised a Series A within a year of Demo Day** ([Venture Curator](https://www.venturecurator.com/p/yc-series-a-enterprise-ai-spend-valuations)).

### The competitive map: every surface is taken, and the point products are converging on Cuey's thesis

| Type | Main examples (program) | How they differ from Cuey | Threat |
|---|---|---|---|
| **Direct: live answers in calls from your own work** | Stuart for Mac (no accelerator found); Memoir (YC X26); Callsite (unverified); Cluely (a16z-funded); open-source prototype "clawd copilot" | Stuart is the near-twin: a notch app with no bot that answers from code and hands tasks to Claude Code, Codex or Cursor, sold to founders for *customer* calls at $29 or $79 a month. Memoir puts a bot in Google Meet. Cluely is a general overlay | Highest from Stuart |
| **Voice-first screen assistants** | HeyClicky (YC X26 per YC's directory); Jet by ReasonBlocks (YC X26); Littlebird ($11M seed led by Lotus Studio) | HeyClicky sees the screen on a hotkey, talks back, draws on screen, runs an agent with computer use, and offers dictation, for general users on cloud AI. Jet drives mouse and keyboard. Littlebird captures screen and meetings for later questions | High: the consumer version of the consolidation idea |
| **Platforms** | Claude Meetings beta; Microsoft Teams Facilitator; Ask Gemini in Meet; Zoom AI Companion 3.0; ChatGPT Record | Claude Meetings joins Meet as an announced participant, on Team and Enterprise plans only. Facilitator "answers questions" with an M365 Copilot licence; knowledge-gap answers are slated for February 2027. Ask Gemini shows participants a consent banner. Zoom's companion costs $10 a month standalone. All are cloud-based, single-vendor or participant bots | Highest strategic risk |
| **Dictation and voice input** | Wispr Flow ($280M Series B led by Menlo at $2B, now with a notetaker); Aqua Voice (YC W24, now with a notetaker and MCP); Willow (YC X25); OpenWhispr (speedrun SR007, notetaker plus voice assistant on-device); Superwhisper; Granola's free voice typing; Claude Code voice mode | Dictation into any app, increasingly bundled with meeting notes and MCP. Granola's and Claude Code's versions are free | High: where Cuey's daily habit competes |
| **Incident and planning platforms** | incident.io Scribe; Rootly AI Meeting Bot; Atlassian Rovo; Spinach (YC W22) | Bots on incident bridges and stand-ups that turn calls into timelines and Jira issues | High for those wedges |
| **Bot-free notes with agent access** | Granola (AI Grant); Circleback (YC W24); Char, formerly Hyprnote (YC S25); Logical's Nutmeg (YC F25); open-source Meetily | Answer from the transcript after the call; expose notes to agents through MCP | High: "meeting context in your agent" is table stakes |
| **Team and agent memory** | Memory Store (YC X26); Mosaic and Glen (YC S26); Agent Relay (YC F26); Linzumi (YC X26); Nessie (YC F25); Sentra (speedrun SR006) | Shared decision memory for teams and their agents, which is Cuey's roadmap | High for the roadmap |
| **Coding-agent desktop and approvals** | Conductor (YC S24, now Meta); Paradev (YC X26); Codevisor (YC W25); cmux (YC S24); Emdash (YC W26); free notch-approval apps | Manage many agents; approvals in the notch | High for notch features |
| **Real-time sales copilots** | Caretta (YC W26); Peppr AI (YC W25); Othello (speedrun SR007); Sable ($45M) | Same in-call mechanics, for revenue teams | Low as a rival, high as a distraction |

Sources: [stuartdesk.com](https://www.stuartdesk.com/); [YC Memoir](https://www.ycombinator.com/companies/memoir); [Cluely pricing](https://cluely.com/pricing); [clawd copilot](https://github.com/smithavt14/meeting-copilot); [heyclicky.com](https://heyclicky.com); [YC HeyClicky](https://www.ycombinator.com/companies/heyclicky); [YC ReasonBlocks](https://www.ycombinator.com/companies/reasonblocks); [TechCrunch on Littlebird](https://techcrunch.com/2026/03/23/littlebird-raises-11m-to-capture-context-from-your-computer-so-you-can-query-your-data/); [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings); [Microsoft support](https://support.microsoft.com/en-us/office/facilitator-in-microsoft-teams-meetings-37657f91-39b5-40eb-9421-45141e3ce9f6); [MC1409304](https://mc.merill.net/message/MC1409304); [Workspace Updates](https://workspaceupdates.googleblog.com/2025/09/ask-gemini-in-google-meet.html); [SiliconANGLE](https://siliconangle.com/2025/12/15/zoom-rolls-ai-companion-3-0-browser-access-agentic-automation/); [OpenAI Help](https://help.openai.com/en/articles/11487532-chatgpt-record); [Wispr pricing](https://wisprflow.ai/pricing); [YC Aqua Voice](https://www.ycombinator.com/companies/aqua-voice); [Aqua pricing](https://aquavoice.com/pricing); [YC Willow](https://www.ycombinator.com/companies/willow); [speedrun OpenWhispr](https://speedrun.a16z.com/companies/openwhispr); [superwhisper.com](https://superwhisper.com/); [Granola pricing](https://www.granola.ai/pricing); [Claude Code docs](https://code.claude.com/docs/en/voice-dictation); [incident.io help](https://help.incident.io/en/articles/10200669-scribe-ai-powered-transcription-and-summarisation-for-incident-calls); [Rootly docs](https://docs.rootly.com/ai-meeting-bot); [Atlassian Rovo](https://www.atlassian.com/software/rovo/use-cases/agent-meeting-transcripts-to-jira-issues); [TechCrunch on Spinach](https://techcrunch.com/2022/08/02/spinach-io-wants-to-help-agile-engineering-teams-run-better-online-meetings); [Circleback pricing](https://circleback.ai/pricing); [YC Char](https://www.ycombinator.com/companies/char); [Enterprise DNA on Meetily](https://enterprisedna.co/directories/open-source/meetily); [YC Memory Store](https://www.ycombinator.com/companies/memory-store); [YC Mosaic](https://www.ycombinator.com/companies/mosaic-inc); [YC Paradev](https://www.ycombinator.com/companies/paradev); [YC Caretta](https://www.ycombinator.com/companies/caretta); [Dealroom on Sable](https://dealroom.co/news/139424-sable-raises-45m-from-sequoia-to-build-an-ai-sales-employee/).

**Every surface Cuey offers is already crowded on its own, and the point products are converging from both ends.**

| Cuey's surface | Who already offers it | Source |
|---|---|---|
| Meeting notes and MCP | Granola opened an MCP server and APIs because **"AI meeting notes are becoming a commodity"** | [TechCrunch](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/) |
| Dictation | Granola gives "Voice typing in any app" away on every plan | [Granola pricing](https://www.granola.ai/pricing) |
| Hold-to-talk | Claude Code ships it natively | [Claude Code docs](https://code.claude.com/docs/en/voice-dictation) |
| Notch approvals | At least five free or cheap macOS apps | [AlphaSignal](https://alphasignal.ai/news/coucou-puts-claude-code-agent-approvals-inside-your-mac-s-notch) |

The voice side is moving into meetings:
- **Wispr Flow** is backed by Menlo Ventures in both its $30M Series A and its **$280M Series B at $2B**. It is expanding "into new areas, such as meetings, with its newly released note-taker" ([TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)).
- **Aqua Voice** added a notetaker and MCP ([Aqua pricing](https://aquavoice.com/pricing)).
- **OpenWhispr** entered speedrun as an "open-source AI notetaker and voice assistant" running on-device models ([speedrun](https://speedrun.a16z.com/companies/openwhispr)).

(Inference:) dictation plus notes plus agent access is becoming the standard bundle, so having all the features will not set Cuey apart. What remains open is how they connect, and to whose agent.

**HeyClicky is the closest consumer version of Cuey's thesis.** It calls itself an "ai buddy that lives on your mac or windows pc." The user presses a hotkey, and it sees the screen (only when invoked). It answers out loud and draws rings, arrows and highlights on screen to guide the user. Its "heyclicky agent" handles files, acts in signed-in Chrome tabs through an extension, and can move the mouse and keyboard in a "drive" mode with approval. It also offers dictation and routines.

| Aspect | HeyClicky |
|---|---|
| AI | Cloud models from OpenAI, Anthropic and Google; Deepgram, Groq and Cerebras for dictation |
| Bring your own key | None found |
| On-device | No |
| Certifications | "no soc 2 or iso 27001 yet" |
| Pricing | Free; Pro $16 a month billed yearly ($20 monthly); Max $80 a month billed yearly ($100 monthly) |
| Users | 80,000+ claimed |
| Launch and entity | Launched as "Clicky" in April 2026 under Humansongs, Inc., a Delaware company |
| Growth | X testimonials from prominent tech figures |
| Mission | "the ai interface the next billion people will use", aimed at general consumers and workers |
| During calls | Deliberately stays quiet; no meeting features |

Sources: [heyclicky.com](https://heyclicky.com); [HeyClicky privacy policy](https://heyclicky.com/privacy-policy).

Its site shows no backers, though YC's directory lists it in the Spring 2026 batch ([YC HeyClicky](https://www.ycombinator.com/companies/heyclicky)).

What HeyClicky means for Cuey (inference):
- **It validates the thesis.** It shows demand and willingness to pay for a voice-first, screen-aware assistant, and for the one-assistant consolidation idea.
- **Cuey's difference is audience and plumbing.** Cuey is for developers. It works through their own coding agent, with code and ticket context and no extra AI subscription. It runs on-device. It stays on in meetings, where HeyClicky switches off.
- **The risk is that HeyClicky closes the gap.** It already has dictation, screen understanding and computer use, and could add a developer mode or a meeting mode.

A proposed contrast line (a proposal, not a tested message): **"HeyClicky is the AI buddy for everyone; Cuey is the AI buddy for developers — it works through the coding agent you already use, and it stays on in your meetings."**

Against Claude Meetings, Cuey differs in five ways:
- It answers privately rather than to the room.
- No bot joins the call.
- It works with any vendor's agent.
- It covers Zoom and Teams.
- It serves individual developers.

(Inference:) every one of these except cross-vendor neutrality is one release away from closing for at least one platform. Stuart's comparison page names the gap Cuey fills: a coding agent alone "leaves out… the call itself," and a notetaker leaves out "your code" ([stuartdesk.com](https://www.stuartdesk.com/)).

YC has funded the bring-your-own-AI idea twice ([YC Turnstone](https://www.ycombinator.com/companies/turnstone); [YC Sentient OS](https://www.ycombinator.com/companies/sentient-os)):
- **Turnstone (W26)** runs agents "with the AI subscriptions or API keys you already have."
- **Sentient OS (F26)** is "the personal agent with zero inference cost."

### Who gets into this slice, and how Cuey scores

YC's own data shows who gets into this slice.

**Developer-tool founders look like other YC founders, but more often solo and in SF.** The 374-company YC founder sample includes 101 developer-tool and AI-infrastructure companies ([YC directory](https://www.ycombinator.com/companies)):

| Measure | Developer-tool and AI-infra companies | All sampled companies |
|---|---|---|
| Has a technical founder (where founders could be classified) | **98%** | About the same |
| Listed with one founder | **28%** | **22%** |
| Repeat founders (of known cases) | 29% | 33% |
| Domain edge is "I am the user", the weakest kind | 21% | 7% |
| Headquartered in San Francisco | **75%** | Not given |

**Solo founders are now common at YC.** They rose from about 5% of admits to "over eighteen, nineteen percent" ([YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026)). They run 22% of the Fall 2026 batch, and more than half of them had cofounded a company before ([Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)).

**Solo founders in Cuey's slice almost always bring a visible extra.** Twenty-one of the 60 YC pages in the slice list one founder. Those with readable bios nearly all show one of these:

| Visible extra | Examples |
|---|---|
| Open-source reach | Graphify Labs' 152K+ GitHub stars; OpenSpec's 20K+ ([YC Graphify Labs](https://www.ycombinator.com/companies/graphify-labs); [YC OpenSpec](https://www.ycombinator.com/companies/openspec)) |
| A prior exit or YC company | Glen's founder sold a bootstrapped company for about $500K; Linzumi's sold OneGraph to Netlify; Emdash's founded a YC Summer 2024 company ([YC Glen](https://www.ycombinator.com/companies/glen); [YC Linzumi](https://www.ycombinator.com/companies/linzumi); [YC Emdash](https://www.ycombinator.com/companies/emdash)) |
| Years at a relevant tool company | HumanLayer's seven years at Replicated; Nuanced's seven-plus at GitHub ([YC HumanLayer](https://www.ycombinator.com/companies/humanlayer); [YC Nuanced](https://www.ycombinator.com/companies/nuanced)) |

The exception is Memoir. It entered Spring 2026 as an "AI CMO for software companies" and moved into calls only afterwards ([YC Memoir](https://www.ycombinator.com/companies/memoir)). (Inference:) Memoir shows YC will back a solo founder. It does not show YC will back *this idea* from a solo founder without traction.

| Pattern (source) | Cuey today | Score | What moves it to strong |
|---|---|---|---|
| Technical founder who builds fast with agents; YC now invites a coding-agent session and a "Paxel builder report" ([YC FAQ](https://www.ycombinator.com/faq); [HN](https://news.ycombinator.com/item?id=46889045)) | A shipped native macOS engine with on-device speech, speaker and question models, dictation, screen questions, six agent integrations and notch approvals ([heycuey.com](https://heycuey.com)) | **Likely strong** | Attach agent sessions or a builder report and a public release history |
| Team: 78–83% of admits have two or more founders; most solo admits had cofounded before ([Rebel Fund](https://insights.rebelfund.vc/p/on-the-yc-f26-batch-return-of-the)) | Solo, open to a cofounder | **Weak** | A cofounder with shared history, or a disclosed founding track record |
| Repeat founder or exit: 26–34% of admits ([YC directory](https://www.ycombinator.com/companies)) | Not public | **Unknown** | Disclose any prior company, exit or YC history |
| Founder–market fit: developer-tool admits are mostly "I am the user" | The founder's history is not public; the consolidation pain is one many engineers live | **Plausible** | A concrete story of the five-app stack the founder replaced |
| Usage at application: dev tools in crowded categories were pushed to the evidence route ([Metorial](https://metorial.com/blog/open-sourcing-the-yc-application)) | No public users; about a week since an activation-key-gated launch | **Weak** | Weekly active engineers, cross-feature use, retention and multi-seat teams (bars in the next section) |
| Speed as the early moat ([YC Library](https://www.ycombinator.com/library/Mx-the-7-most-powerful-moats-for-ai-startups)) | A broad, polished v1 shipped solo; no public changelog | **Medium** | A visible weekly release cadence |
| Distribution engine: open-source pull or insider word of mouth ([Automater](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/); [TechCrunch](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m)) | Closed download behind keys; no social presence or GitHub; the name collides with others | **Weak** | Open-source the local engine, a Show HN, plugin listings, a distinct name |
| Differentiated wedge, against "crowded… no moat" rejections ([InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)) | Stuart is near-identical in calls, HeyClicky owns the consumer version, Wispr and Aqua bundle dictation with notes, Claude Meetings is in beta | **Weak** | An architecture argument proven by cross-feature moments, plus a team workflow no single-vendor platform will build |
| Theme fit with Requests for Startups ([RFS dataset](https://huggingface.co/datasets/rdjarbeng/yc-rfs-analysis-2026)) | Squarely inside voice, company brain, software for agents and AI dev tools | **Strong** (not a selector) | Already there |
| Location: YC is about 83% Bay Area ([Lobster Capital](https://lobstercap.substack.com/p/ycs-evolution-tells-you-everything)) | Georgia governing law and mailing address | **Weak or unknown** | A plan to be in San Francisco for a batch and early sales |
| Company readiness ([Amplify](https://amplifypartners.com/blog-posts/incorporation-overview)) | No entity named; voiceprints of non-users; consent left to the user | **Weak** | Delaware C-corp, IP assignment, consent and biometric defaults before applying |

The pattern is lopsided (inference). Cuey scores well on everything a partner can see in the product. It scores poorly, or cannot be scored, on everything that takes people, time or paperwork, which are exactly the dimensions partners used to choose between near-duplicates. The next section is about closing those gaps.

## What would make Cuey fundable: one on-device engine for the agent users already pay for, consent-first, open-core and proven in 90 days

The founder asked what could actually make investors fund Cuey: a pivot, a feature, the architecture, or something else. The answer from the evidence is **the architecture, argued as consolidation and proven with numbers** (inference, medium confidence). That means three things:
- **Positioning:** a consolidation story told as architecture, not as a list of features.
- **Proof:** cross-feature moments and weekly use in named teams.
- **Adoption:** consent-first, open-core packaging that lets a security team approve it, sold to teams the way Cline sells.

**The hedge, R2, is an open-source live-meeting context engine for any agent.** R1 and R2 share their first 30 days of work, so choosing between them at day 45–60 costs little.

Framings to avoid:
- pitching any single surface as the company: dictation, the notch or meeting notes;
- leading with customer-facing sales calls;
- the "team agents' room" as today's story;
- a list of every feature.

### The consolidation thesis: one engine, several ways in, proven by moments no single app can do

**The problem is a stack of separate apps.** Developers who work with coding agents now assemble it themselves:
- Wispr Flow or Aqua for dictation;
- Granola for meeting notes;
- a Cluely- or HeyClicky-style assistant for questions about the screen or the call;
- a notch app for agent approvals;
- the coding agent itself.

Each point product captures the same microphone and often the same screen. Several carry their own AI subscription. None shares what it heard with the agent that writes the code. At list prices, Wispr Pro ($15 a month), Granola Business ($14 a user) and either HeyClicky Pro ($20 monthly) or Cluely Pro ($24.99 on sale, $66.99 regular) add up to roughly **$49–96 a month before the coding agent** ([Wispr pricing](https://wisprflow.ai/pricing); [Granola pricing](https://www.granola.ai/pricing); [heyclicky.com](https://heyclicky.com); [Cluely pricing](https://cluely.com/pricing)). This is illustrative arithmetic, not a survey of what developers actually pay.

**The founder's answer is architectural.** Cuey has one capture of audio and screen, one transcript and speaker model, and one context store, all on the Mac and wired to the agent the user already pays for. Dictation, meetings and screen questions are different ways into the same context. Presented this way, Cuey is an architecture argument rather than a feature bundle, and the argument explains why Cuey has no inference bill of its own (inference, medium confidence).

**The proof partners will look for is cross-feature moments that no single app can produce.** These three are illustrations, not measured behaviour:
- **Mid-call:** the engineer says "make a ticket for what the PM just asked." A Linear issue appears with the question, the speaker and the relevant code attached.
- **During or after the call:** the engineer asks about an error on screen, and the agent answers already knowing that the meeting was about that outage.
- **After the call:** the agent starts the fix the team agreed on and puts the draft PR in the notch for approval.

Each moment needs the transcript, the screen and the repo in one place, which is exactly what separate apps cannot share. The one-line version is a proposal, not a tested message: **"One app that hears, sees and speaks for the coding agent you already use."**

**Convergence validates the thesis and starts a race.** Wispr Flow is adding a notetaker, Aqua added notes and MCP, Granola gives voice typing away, OpenWhispr combines notes and voice on-device, Littlebird captures screen and meetings, HeyClicky combines voice, screen and computer use, and Claude Meetings brings Anthropic's own assistant into calls. (Inference:) within a year most point products will be small bundles, so Cuey cannot win by having more features. Its edges are the four things no converging rival combines:
- **bring-your-own-agent** across vendors, with no extra AI subscription;
- **on-device capture**, with consent built in;
- **presence in meetings**, where HeyClicky stays quiet;
- **the link to code and tickets**, through an agent that already knows the repo.

**Three caveats keep the thesis honest** (medium confidence):
- **Each feature is judged against the best point product.** Dictation is compared with Wispr Flow, notes with Granola, screen questions with HeyClicky and Cluely, and approvals with free notch apps. Each must be good enough on its own, and the connection between them must be clearly better. A weak dictation engine sinks the whole story.
- **Partners will still ask which feature is the daily front door.** Dictation is the likeliest candidate: it is used many times a day, it earns the microphone and accessibility permissions that everything else needs, and investors understand it. Wispr spread because "every single tier one venture fund in the valley uses Wispr Flow" ([TechCrunch](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/)). But only the founder's usage data can decide.
- **A pitch that walks through features one at a time still reads as a bundle.** It invites one comparison per feature, in markets TechCrunch describes as crowded: it lists "Willow, Monologue, Aqua, and Superwhisper" plus "free or lower-priced tools" as competition for dictation alone ([TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)).

**How this changes the recommended path R1.** The strategy analysis scored single wedges. It recommended R1 as a consent-first, open-core meeting layer for engineering teams' coding agents. The founder's thesis keeps what made R1 score well and changes its frame. **R1 becomes the consent-first, open-core context engine for the coding agent an engineer already uses, adopted first by engineering teams.**
- **Consent-first and open-core** are what let a security team approve one engine that hears and sees everything.
- **Meetings** remain the hardest context to copy. They are also the route from one engineer to a paying team, through a shared decision log.
- **Dictation and screen questions** are not cut or demoted. They are ways in.

### How the strategy options score: R1's strengths are the engine's edges

Each option below is scored 1–5 on seven criteria, where 5 is best for Cuey:

| Criterion | What it measures |
|---|---|
| a | Strength of funded comparables |
| b | Budget |
| c | Crowding (5 means least crowded) |
| d | Platform risk (5 means least exposed) |
| e1 | Fit with what Cuey has built |
| e2 | Time to proof for a solo founder within 90 days |
| f | How much it improves the investor story |

How to read the scores:
- They are judgments on the cited evidence, with overall medium-low confidence. Treat differences of one or two points as noise.
- An option scoring 2 or less on e2 cannot produce evidence before the Spring 2027 YC deadline.
- R1 was scored as a meeting layer. Its top scores (least crowding, lowest platform risk, best fit) come from on-device capture, consent and bring-your-own-agent. Those are the engine's edges, so the scores carry over to the reframed R1 (inference).
- "Headline" verdicts describe what the pitch leads with, not which features ship.

| Option | a | b | c | d | e1 | e2 | f | Total | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| **R1: consent-first, open-core layer for engineering teams' coding agents** | 4 | 3 | 4 | 4 | 5 | 3 | 4 | **27** | **Recommended; pitch as one engine** |
| Compliance-first on-device for engineering orgs, alone | 3 | 3 | 4 | 4 | 5 | 2 | 4 | 25 | R1's positioning; too slow alone |
| **R2: open-source live-meeting context engine for any agent** | 4 | 2 | 3 | 3 | 4 | 4 | 3 | **23** | **Hedge; fork at day 45–60** |
| Incident response and on-call meetings | 5 | 5 | 2 | 2 | 4 | 1 | 3 | 22 | The demo and acquirer relationships, not the wedge |
| Stand-ups and design reviews into tickets and code, alone | 2 | 3 | 2 | 2 | 5 | 4 | 3 | 21 | R1's team usage loop |
| Customer-facing technical calls | 4 | 4 | 1 | 2 | 3 | 3 | 2 | 19 | **Avoid as lead** |
| Context layer as a closed company | 4 | 3 | 1 | 2 | 3 | 3 | 2 | 18 | Avoid; fold into R2 |
| Voice-to-agent and dictation as the headline | 3 | 2 | 1 | 1 | 4 | 4 | 1 | 16 | Not the headline; the likely front door |
| Team agents' meeting room, now | 4 | 2 | 1 | 2 | 2 | 1 | 3 | 15 | **Avoid as pitch**; keep as vision |
| Every feature pitched as a list | 2 | 2 | 1 | 1 | 5 | 3 | 1 | 15 | Avoid the list; pitch the engine |
| Agent notch as the headline | 2 | 1 | 1 | 1 | 4 | 4 | 1 | 14 | Not the headline; the surface where work lands |

**Incident response is the best demo and a weak company** (inference, medium-high confidence).
- **The budgets are real.** incident.io raised a $62M Series B at a reported ~$400M valuation for "AI agents that resolve incidents with you" ([incident.io](https://incident.io/blog/incident.io-raises-62m)). Resolve AI confirmed $125M at a $1B valuation, led by Lightspeed; its founders had sold a previous company to Splunk ([TechCrunch](https://techcrunch.com/2026/02/04/ai-sre-resolve-ai-confirms-125m-raise-unicorn-valuation/)).
- **The incident platforms already join the calls.** incident.io's Scribe joins incident calls on Meet, Zoom and Webex, and Rootly's meeting bot joins incident bridges on five platforms ([incident.io help](https://help.incident.io/en/articles/10200669-scribe-ai-powered-transcription-and-summarisation-for-incident-calls); [Rootly docs](https://docs.rootly.com/ai-meeting-bot)).
- **Incidents are too rare per engineer** to produce weekly-active data within 90 days.

Cuey's homepage demo is already an incident review (a checkout 502 traced to a commit), and it should stay the demo.

**Stand-ups, planning and design reviews are the right team loop but the wrong standalone pitch** (inference, medium confidence).
- **Why they are the right loop:** they recur weekly, which produces the retention data investors want, and Cuey already integrates GitHub, Linear and Jira.
- **Why "meeting to ticket" alone is crowded:** Atlassian Rovo drafts Jira issues from transcripts ([Atlassian Rovo](https://www.atlassian.com/software/rovo/use-cases/agent-meeting-transcripts-to-jira-issues)), Zoom AI Companion 3.0 adds "agentic workflows" ([SiliconANGLE](https://siliconangle.com/2025/12/15/zoom-rolls-ai-companion-3-0-browser-access-agentic-automation/)), and Spinach has run AI stand-ups since 2022.
- **The defensible version is meeting to code:** the user's own agent turns a decision into a draft PR in the repo it can already see. It rides agent-started PRs, which rose from 17% to more than 40% of GitHub PRs in six months ([Octoverse](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).
- **Engineering leaders have budget for this kind of tooling:** Atlassian bought the developer-productivity platform DX for about $1B ([TechCrunch](https://techcrunch.com/2025/09/18/atlassian-acquires-dx-a-developer-productivity-platform-for-1b)).

**Customer-facing technical calls have the clearest willingness to pay and the worst fit** (inference, medium-high confidence). Willingness to pay is proven: Sequoia put $45M into Sable's AI sales employee, and Accel led a $15M seed for Atira's industrial sales engineering ([Dealroom](https://dealroom.co/news/139424-sable-raises-45m-from-sequoia-to-build-an-ai-sales-employee/); [Dealroom](https://dealroom.co/news/148649-atira-raises-15m-seed-to-automate-industrial-sales-engineering/)). The fit is poor for four reasons:
- Stuart already sits exactly there, with paid tiers.
- Consent exposure is worst with outside parties.
- "Hidden on screen share" reads as Cluely-style concealment in that setting.
- The people who live in coding agents mostly do not run sales calls.

**The compliance-first, on-device position is the least crowded, and Cuey has already built it** (inference, medium confidence).

Privacy has been funded in adjacent products:
- OpenWhispr entered speedrun as an on-device notetaker with paying users at Geotab, Siemens and Vista Equity ([speedrun](https://speedrun.a16z.com/companies/openwhispr)).
- Cline sells to "Zero Trust organizations that cannot pass compliance review with tools that route code through external servers" ([Cline](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)).

The demand signals are real but mostly anecdotal:
- In a survey of 500 US workers, 33.4% had seen an AI notetaker at work, and only 34.7% of those were always asked for permission ([Stacker](https://stacker.com/stories/business-economy/ai-notetakers-have-sat-1-3-us-workers-meetings-only-third-say-they-were)).
- In a non-representative poll of compliance staff, 68% restrict AI meeting tools and 20% ban them ([Fellow](https://fellow.ai/blog/ai-meeting-notetaker-adoption-in-financial-services/)).
- One insurer told its agents to disable cloud notetakers ([SC Blues](https://southcarolinablues.com/en/home/agents/individuals-and-small-groups/news-and-events/2026/ai-note-taking-is-prohibited-effective-immediately.html)).

Cloud-only rivals cannot offer this. HeyClicky says it has "no soc 2 or iso 27001 yet" ([HeyClicky privacy policy](https://heyclicky.com/privacy-policy)), and the platforms solve consent only inside their own clouds.

On its own, this position is too slow. Enterprise sales cycles run past 90 days, and a compliance pitch with no users invites the "no clear path to enterprise sales" rejection InsForge received ([InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries)). It needs engineer usage underneath it and open-source verifiability on top.

**The context layer is crowded as a company but useful as distribution** (inference, medium-high confidence). Memory infrastructure is well funded:
- Mem0 raised $24M ([TechCrunch](https://techcrunch.com/2025/10/28/mem0-raises-24m-from-yc-peak-xv-and-basis-set-to-build-the-memory-layer-for-ai-apps)).
- Cognee raised a $7.5M seed ([Cognee](https://www.cognee.ai/blog/cognee-news/cognee-raises-seven-million-five-hundred-thousand-dollars-seed)).
- Interloom raised $16.5M ([tech.eu](https://tech.eu/2026/03/23/interloom-raises-165m-to-develop-enterprise-memory-for-ai-agents/)).
- Engram debuted with $98M ([Dealroom](https://dealroom.co/news/135964-engram-emerges-from-stealth-with-98m-to-build-a-learned-memory-layer-for/)).

Meanwhile, Granola and Circleback give meeting MCP away free. The team agents' room faces eight or more YC teams with stronger credentials, and it needs servers that contradict the on-device promise.

### Five product changes would change an investor's answer

| # | Change | Why it moves investors | Solo-weeks | In the 90 days? | Confidence |
|---|---|---|---|---|---|
| 1 | **Consent and notice as a feature.** Notice on by default: a calendar-invite line, a one-click chat paste, an on-screen indicator, and a per-meeting "participants informed" step. Auto-start off. A transcribe-only mode with no audio on disk. Other people's voiceprints opt-in, auto-expiring, with a "forget me" path. Retire "invisible"-style copy | Removes the first two diligence objections and is what makes one always-available engine acceptable | 2–3 | Yes, first | Medium-high |
| 2 | **Open-source the local engine** (capture, on-device transcription and diarization, question detection, live MCP server); keep team and admin features commercial | The only route to a star and contributor signal; lets security teams verify "nothing leaves the Mac," as Cline sold auditability | 2–4 | Yes, at launch | Medium |
| 3 | **Remove the activation-key gate.** Optional email sign-in to cluster company domains; count weekly actives from the licence check-in; publish the opt-in rate for content-free usage counts | Without it there is no funnel and no metrics | 1 | Yes, first two weeks | High |
| 4 | **MCP-first live interface and a read-only "meeting mode."** No shell or network by default; hooks fail closed; provenance shown in the notch; local audit log. Ship as a Claude Code plugin (without "Claude Code" in the name) and as Codex and Cursor configs | Makes neutrality concrete, answers the prompt-injection question, and opens plugin marketplaces as a channel | 2–3 | Yes | Medium |
| 5 | **A team decision log in the team's own repo.** ADR-style Markdown records added by normal PR, which every teammate's agent reads; no Cuey server holds team data | Multi-seat value and switching cost without breaking the on-device promise; the basis for Team pricing | 3–4 | Beta with design partners | Medium-low (untested design) |
| 6 | Enterprise admin v0: an MDM profile enforcing notice, voiceprints off, retention, an agent allow-list and meeting mode | Needed for security sign-off at design partners; SSO and SOC 2 can wait (Type 1 costs $7.5K–60K over 3–6 months, per [Drata](https://drata.com/learn/soc-2/type-1-vs-type-2)) | 1–2 | Minimal version | Medium |
| 7 | Windows | Mixed-OS teams cannot reach three seats, and HeyClicky already covers Windows; low value for the first raise | 8–16+ | No; measure demand, fund later | Medium |
| 8 | A hosted team memory graph as a "data moat" | Contradicts on-device, enters a crowded slice, and partners discount moats claimed before proof | Many | No | Medium-high |
| 9 | Dictation, hold-to-talk, ask-about-the-screen and notch approvals | The ways in to the engine and the likely daily habit; each must hold up against its best point product | Ongoing polish | Keep; benchmark and instrument each | High on keeping; retention role unproven |

**Open source has repeatedly produced the evidence this slice rewards:**
- Browser Use had more than 50,000 GitHub stars at its $17M seed ([TechCrunch](https://techcrunch.com/2025/03/23/browser-use-the-tool-making-it-easier-for-ai-agents-to-navigate-websites-raises-17m)).
- Paradev reached 11,000 stars in five months.
- Cline reports about 2.7M installs.

Stars alone are not enough, though: they "won't land you the role" without design partners ([Segall](https://jordansegall.substack.com/p/so-how-many-stars-is-enough-a-data)).

**Plugin marketplaces are a ready channel.** Claude Code's official plugin marketplace is available to every user by default, and a community marketplace accepts submissions ([Claude Code docs](https://code.claude.com/docs/en/plugin-marketplaces)).

**The screen-share behaviour needs new wording.** Present it as "your private answers never leak into your shared screen," shown beside a visible participant notice. Never call it "invisible."

### The business model investors will believe is Cline's

**Cline shows the model.** Its users pay model providers directly, with "no markup." The company says "inference cannot be the business model" and charges instead for organisation management, centralised billing, access controls and audit logs ([Cline](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust)). This matters because Bessemer puts AI-app gross margins at "50-60%… vs. 80-90% for SaaS" ([Bessemer](https://www.bvp.com/atlas/the-ai-pricing-and-monetization-playbook)). Cuey's near-zero inference cost supports a generous free tier, but investors will still ask what customers pay *for* (inference, high confidence).

| Tier | Price (inference, medium confidence) | Includes |
|---|---|---|
| Free | $0 | On-device capture, dictation and hold-to-talk, question routing to any agent, capped local memory, and consent features, which are never paywalled |
| Pro | $15–25 a month, below the cost of the point products it replaces | Unlimited memory and search, pre-meeting briefs, multi-agent switching, agent monitor |
| Team | $30–50 per seat a month, minimum three seats | Repo-native decision log, routing to the right teammate's agent, team meeting mode, shared consent policy |
| Enterprise | Custom, anchored on Granola Enterprise ($35) and Memory Store ($150) | MDM policy profile, audit export, agent allow-list, SSO when built, attestation of the on-device architecture |

**Individuals will adopt, but managers will pay** (inference, medium-high confidence).
- **The consolidation thesis gives individuals a reason to switch.** One app replaces several subscriptions and sends no new AI bill.
- **Individual willingness to pay is still capped.** Granola and Claude Code offer free voice typing, Granola and Circleback offer free meeting MCP, and Wispr's Pro plan costs $15 ([Wispr pricing](https://wisprflow.ai/pricing); [Granola pricing](https://www.granola.ai/pricing)).
- **Managers pay for what the team gets.** That means decisions that reach every teammate's agent, plus organisational control.

**Price per seat, never per question.** The user's own agent already pays for the tokens.

**Size the market bottom-up, with every assumption labelled.** Confidence in any illustration is low. For example, 300,000 engineers on a $35 Team seat would be about $126M ARR; that is arithmetic, not a forecast.

### Distribution, metrics and team: proof comes from named teams and open source, not decks

**In this slice, investor interest followed usage.** The examples:
- investors used Granola and Wispr themselves;
- Cluely had a viral launch;
- NanoClaw drew 50+ investor DMs;
- HeyClicky grew through testimonials on X;
- InsForge's launch week led to an off-cycle YC offer.

**A typical Show HN brings traffic, not money.** One founder reported 6,000 visits, about 80 sign-ups and $0 ([Indie Hackers](https://www.indiehackers.com/post/launched-on-hackernews-what-happened-and-what-i-learned-nflqqZoHttex6HhKkKTH)).

**Use the channels in this order** (inference, medium confidence):
1. Design-partner teams at named companies, with multiple seats each.
2. An open-source release, with a technical Show HN that publishes on-device accuracy numbers.
3. Claude Code plugin and MCP directory listings, plus Codex and Cursor configs.
4. An X demo of a cross-feature moment from a real incident review, with a visible "participants notified" indicator.
5. Product Hunt last, if at all.

Launch in the first full week of January. Late December is a holiday trough for engineers and their meetings.

**Lead with core-loop weekly active engineers.** These are engineers whose own agent acted on context Cuey captured at least once in the week. The context can come from a meeting, dictation or a screen question; the action can be a question answered from the repo, a ticket filed, or a draft PR started. Three supporting numbers test the consolidation thesis directly (all three definitions are proposals, medium-low confidence):

| Number | What it measures |
|---|---|
| Cross-feature share | Weekly actives using two or more ways in |
| Front-door split | Which way in each user opens first and uses most |
| Replaced apps | Share of actives who say they stopped using or paying for a point product such as Wispr Flow, Granola or HeyClicky |

Also track:
- weekly actives (any use);
- days per week of use;
- W1-to-W4 retention, by cohort and by feature;
- companies with three or more active seats;
- paid pilots or Pro pre-orders;
- stars, contributors and plugin installs.

The bars below are extrapolated from the comparables; they are not published thresholds (medium confidence).

| Bar | Core-loop weekly active engineers | Growth | W4 retention | Teams with 3+ seats | Willingness to pay | Open source |
|---|---|---|---|---|---|---|
| Anthology Fund or angels | 100–200 | ≥5% a week for 4 weeks | ≥30% | 1–2 | 1 paid pilot or letter of intent | ~1K stars |
| YC Spring 2027 or PearX (competitive, not guaranteed) | 300–600 | 7–10% a week for 6–8 weeks | ≥35% | 3–5 | 2 paid pilots or ≥3% Pro conversion | 2–3K stars |
| Skip accelerators; raise a seed directly | Thousands | ≥10% a week | — | Named-company clusters | Early ARR | Viral pull |

**Hire for distribution first** (inference, medium confidence). The candidates, in order:
1. **A technical go-to-market or developer-relations engineer** from a developer-tools or agent company. This person would raise R1's odds the most, because they cover the two weakest scorecard rows: distribution and team.
2. An enterprise-security seller with technical depth.
3. A second systems or speech engineer.

An incident-response specialist helps only if the incident wedge were chosen.

**Test a cofounder with paid work before committing.** Run a three-to-four-week paid trial project in days 1–45, such as owning the open-source launch or the first two design partners. If no one fits by day 60, apply solo, with an explicit answer to the question of who else drives results.

### The recommended path, the hedge and the framings to avoid

R1 answers the four questions a partner is likely to ask. These questions model partner reasoning with medium confidence; they are not quotes.

| Partner question | R1's answer |
|---|---|
| "The idea isn't scarce. What do users come back for, and what won't Anthropic, Google, Zoom, Wispr, HeyClicky or Granola ship?" | **What users come back for:** one engine, measured by weekly cross-feature moments and kept open by a daily habit. **What rivals won't ship:** three things no rival combines. Bring-your-own-agent across vendors, supported by 61% of Copilot users using more than one model ([Octoverse](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)); on-device capture whose consent controls a security team can verify in open source; and presence in Zoom, Teams and Meet without a bot |
| "Who pays?" | The engineering manager. They pay for a Team plan whose shared decision log makes every engineer's agent smarter, with Enterprise controls on top |
| "Why you, solo?" | Only numbers answer this, plus a cofounder or a disclosed track record |
| "What about Granola's lawsuit?" | It becomes part of the pitch: notice on by default, voiceprints opt-in, nothing leaving the device, all verifiable in source |

**R2, the open-source context engine, is the hedge, not the lead** (medium confidence).
- **For it:** it gives the fastest measurable signal (stars, installs, contributors), and Browser Use, Paradev, Cline and OpenWhispr all used this route.
- **Against it:** it has the weakest budget, incumbents give meeting MCP away free, and the memory field is crowded.
- **When to choose it:** at day 45–60, only if open-source and plugin adoption clearly outruns app retention and team pull.

**Six framings to avoid** (medium-high confidence). None of them means removing a feature.

| Framing | Why to avoid it |
|---|---|
| Leading with the notch | Free clones, YC companies already there, platforms able to add it, and no budget |
| Leading with dictation | A head-to-head with a $2B Wispr, HeyClicky, Aqua, Willow, Superwhisper and two free offerings |
| Leading with meetings alone | Hides the daily habit and invites a straight comparison with Granola and Claude Meetings |
| Leading with customer calls | A fight with Stuart, the highest third-party consent risk, and a buyer mismatch |
| Leading with the team agents' room | Eight or more stronger YC teams, a product that needs servers and Windows, and no way to show proof in 90 days |
| Listing every feature | One comparison per feature |

Executing R1 well mostly shifts probability away from "stall". It moves it toward "accelerator-backed on evidence" or a cleaner team acquisition. The main value is that by early March 2027 the founder will know from data whether to raise, fork to R2, or seek a team deal. Confidence in the odds themselves is low.

### A proposed pitch (a proposal, not a description of the current company)

> Engineering teams now ship much of their code through coding agents (more than 40% of GitHub PRs were agent-started by September 2026), yet the developers running them juggle four or five separate apps around the agent: one for dictation, one for meeting notes, one for questions about the screen or the call, one for agent approvals. Each captures the same microphone and screen, several charge their own AI subscription, and none shares what it heard with the agent that writes the code. Cuey replaces them with one on-device engine: a single audio and screen capture and one transcript and speaker model, wired to the coding agent the user already pays for (Claude Code, Codex, Cursor, Copilot). Dictation, meetings and screen questions become different ways into the same context, so the agent that already knows the repo also knows what was just said and what is on screen, and turns it into tickets and draft PRs. Our edge is trust plus neutrality: no audio, transcript or inference touches our servers (verifiable in our open-source engine), notice and consent are built in so security teams can approve it after the 2026 Otter and Granola lawsuits, and it works with every vendor's agent, which no single lab will do. We start free with individual engineers, expand to teams through a shared decision log that lives in their own repo, and sell admin-enforced consent, policy and audit to engineering orgs, the model Cline used for open-source coding agents.

**This paragraph adapts the strategy analysis's meeting-layer pitch to the founder's consolidation thesis.** The product page and demo should open on the one-liner, "One app that hears, sees and speaks for the coding agent you already use," and then show the three cross-feature moments.

Three cautions apply before using the pitch (medium confidence):
- **Back every number with Cuey's own data.**
- **Present the app count as typical, not measured.** The "four or five apps" figure describes the founder's thesis until interviews and the replaced-apps metric confirm it.
- **Don't claim security approval yet.** Say "approved by security teams" only after a design partner's review has passed.

### The 90-day plan, 5 December 2026 to 4 March 2027

Targets are inferences calibrated to the bars above; confidence on the exact numbers is medium-low. The program and investor column follows the same sequence as the application calendar and the round mechanics in the fundraising section.

**Phase 1: Foundations, days 1–14 (5–18 December)**

| | |
|---|---|
| Build and company | Delaware C-corp, vesting, 83(b), IP assignment, entity named in the Terms. Trademark knock-out and rename decision by day 14. Remove the key gate. Ship consent defaults and meeting mode v1 |
| Proof and distribution | 20 structured interviews with engineers and managers at companies of 30–300 engineers, half of them security-sensitive, covering which point apps each person runs and pays for. Per-feature instrumentation for dictation, ask, meetings and the notch |
| Targets at end of phase | Metrics live; 20 interviews done; 3 design-partner candidates named |
| Program and investor moves | **Vercel X today (4 December)**, if the page still shows it open. Betaworks Spring 2027 early-consideration form. Optional late YC Winter 2027 application as a baseline marker. Start cofounder trial conversations |

**Phase 2: Private cohort, days 15–30 (19 December – 3 January)**

| | |
|---|---|
| Build and company | Prepare the open-source engine. Claude Code plugin and Codex/Cursor configs. Security model and trust one-pager. Accuracy benchmark on 20+ consented engineering calls. Side-by-side dictation and notes checks against Wispr Flow and Granola |
| Proof and distribution | Private cohort of 50–100 engineers; first design-partner installs |
| Targets at end of phase | 50+ activated; 25+ core-loop weekly actives; first W1 read by feature; 1 team with 3+ seats |
| Program and investor moves | Ranked warm-introduction list of 50–100 investors, with no outreach yet. Betaworks full application when its window opens. Vercel X decisions due mid-December |

**Phase 3: Public launch, days 31–45 (4–18 January)**

| | |
|---|---|
| Build and company | Open-source release. Team beta (repo decision log, admin profile v0). Weekly public changelog |
| Proof and distribution | Show HN with benchmark; X demo of a cross-feature moment; plugin and MCP listings |
| Targets at end of phase | 1,000–2,000 downloads. 150–250 weekly actives. 100+ core-loop weekly actives. ≥25% of weekly actives using two or more ways in. 1–2K stars. 2–3 design-partner teams |
| Program and investor moves | **Day ~45: Anthology Fund and Greylock Edge** applications, with launch data. Operator-angel conversations through users. **Day-45 checkpoint** |

**Phase 4: Design partners and YC, days 46–60 (19 January – 2 February)**

| | |
|---|---|
| Build and company | Iterate on the weekly loop. Measure Windows demand rather than building for it. Cofounder decision by day 60 |
| Proof and distribution | 3–5 design-partner teams with 3+ seats. One security or legal review passed at a partner. Approach incident.io and Rootly about an integration |
| Targets at end of phase | 300–500 weekly actives. 150–300 core-loop weekly actives. ≥7% weekly growth for 4+ weeks. W4 retention ≥30–35% for the December cohort. 3 teams with 3+ seats |
| Program and investor moves | **YC Spring 2027** (deadline estimated early February; confirm) and **PearX** in parallel, with 6–8 weeks of weekly data. Conviction Embed if a cohort date is posted |

**Phase 5: Willingness to pay and raise, days 61–90 (3 February – 4 March)**

| | |
|---|---|
| Build and company | Price tests: Team at $30–50 a seat for design partners; Pro paywall or pre-order at $15–25 |
| Proof and distribution | Convert 2+ design partners to paid pilots (≥$500 a month or annual prepay). Publish a case study, with permission |
| Targets at end of phase | 600–1,000 weekly actives. 300–600 core-loop weekly actives. ≥7–10% weekly growth. W4 retention ≥35%. 5 teams with 3+ seats. 2 paid pilots or ≥3% Pro conversion. 2–3K stars |
| Program and investor moves | **Pre-seed: $0.5–1.5M post-money SAFE at an $8–15M cap**, with an accelerator carve-out. Led from the first-cheque tier plus operator angels, in parallel with any YC interview. **Day-90 checkpoint.** If weekly actives reach the thousands at ≥10% weekly growth, skip accelerators and raise a seed |

**One tension in the plan is deliberate** (inference). The YC application at day ~60 goes in with phase-4 numbers, which sit below the competitive YC bar. File it anyway, for three reasons:
- It costs a day.
- About half of YC admits applied more than once ([YC FAQ](https://www.ycombinator.com/faq)).
- A documented baseline is what rejected-then-accepted founders used to answer "what changed."

**Split the founder's time until day 60** (high confidence): roughly 50% on users and design partners, 35% on product, and 15% on company, legal and fundraising.

### Kill and pivot criteria, set before seeing the data

| Checkpoint | Trigger | Response |
|---|---|---|
| Day 45 (~18 Jan): activation | Under 25% of downloads grant permissions and use any feature | Fix onboarding. Kill only if still under 25% after two iterations |
| Day 45: does the engine thesis hold? | Under 25% of weekly actives use two or more ways in, and cross-feature moments rarely recur | First check which feature drives W4 retention. There are three cases. (1) One way in retains and users gradually cross into others: the front door is working, so keep the thesis and judge again at day 60. (2) Users retain on one feature and never cross: Cuey is a point product competing with Wispr, Granola or HeyClicky on their terms, so either commit to that category's pitch or fork to R2. (3) No feature retains: treat it as an activation problem. Only the founder's per-feature data can tell these cases apart |
| Day 45: trust thesis | In 15+ conversations with managers or security leads, fewer than 3 say on-device capture and built-in consent would change whether they approve the tool | Drop compliance as the lead; keep it as hygiene |
| Day 90 (~4 Mar): retention | W4 retention under about 20% in two consecutive cohorts after fixes, across all features | No retained habit or loop: pivot |
| Day 90: growth | Under 3% weekly growth for four consecutive weeks after the launch spike, with no repeatable channel | Pivot or stop |
| Day 90: team pull | No company with 3+ active seats, and no manager asking for a team plan | R1 is dead: choose R2 or open a team-acquisition conversation |
| Day 90: willingness to pay | Zero paid pilots or pre-orders after asking 10+ qualified teams | No business yet: take R2's open-source route or stop |
| Day 90: open source (R2) | Under 1,000 stars and under 10 external contributors 60 days after release | Open-source distribution has not worked |
| Any time: platform or converger | A lab, or a converging assistant such as HeyClicky or Wispr Flow, ships private, bot-free meeting capture with a hand-off to coding agents across Zoom, Meet and Teams. **And** fewer than about 30% of Cuey's actives use 2+ agents | Neutrality no longer differentiates: pivot, or pursue a team deal while the know-how is valuable |

**The thresholds carry medium confidence; the point is to fix them in advance.** If several trip, there are three realistic options:
- R2, as open-source infrastructure;
- a team acquisition in the Conductor, HumanLayer or Woz pattern, which the clean IP and entity from phase 1 make possible;
- a new idea drawn from the interviews.

## Where Cuey is likely headed: what admitted analogs did next, and four futures

### How the closest admitted companies looked at entry, and what happened next

| Company (program) | Signal at or near admission | Afterwards |
|---|---|---|
| **Granola** (AI Grant Batch 4) | Grew "10% every week," mainly by word of mouth among VCs and founders | $20M, then $43M at $250M, then a $125M Series C at $1.5B; added MCP, APIs and free voice typing ([TechCrunch](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features)) |
| **Circleback** (YC W24) | Two founders, one of whom built Stripe's first LLM support integration; launched in batch | $2.5M seed; "thousands of paying customers," cash-flow positive ([TechCrunch](https://techcrunch.com/2024/11/26/yc-backed-circleback-is-out-to-become-the-best-meeting-notetaker/)) |
| **OpenWhispr** (speedrun SR007) | Notetaker plus voice assistant; 10,000+ daily users growing 30% a month; $120K+ ARR; open source | Active; too recent to judge ([speedrun](https://speedrun.a16z.com/companies/openwhispr)) |
| **Willow** (YC X25) | Entered YC with a healthcare idea and different cofounders | Pivoted to a Mac-first voice keyboard; its founder "chose not to build another AI notetaker" because that market was "saturated"; seed reportedly led by BoxGroup ([TechCrunch](https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said)) |
| **HeyClicky**, formerly makesomething and Humansongs (YC X26) | Team of one or none listed on its YC page | Launched April 2026; claims 80,000+ users for a voice-first screen assistant with paid tiers ([YC](https://www.ycombinator.com/companies/heyclicky); [heyclicky.com](https://heyclicky.com)) |
| **Char**, formerly Hyprnote (YC S25) | Three founders; open-source notetaker | Renamed; local-first Mac notepad with MCP for Claude Code, Cursor and Codex; no funding found ([YC](https://www.ycombinator.com/companies/char)) |
| **Memoir** (YC X26) | Solo, team of one; launched in batch as an "AI CMO" | Pivoted to an AI teammate that joins calls; no funding found ([YC](https://www.ycombinator.com/companies/memoir)) |
| **Conductor**, formerly Melty (YC S24) | Team whose CEO led growth at Replicate; entered as an open-source code editor | Pivoted 13 months after its batch; $22M Series A on 10x growth and "100k+ builders"; bought by Meta ([Conductor](https://www.conductor.build/blog/series-a); [Axios](https://www.axios.com/2026/11/04/meta-acquires-ai-coding-startup-conductor)) |
| **HumanLayer** (YC F24) | Seven years at Replicated; human-in-the-loop API | Pivoted to a multiplayer coding-agent IDE; bought by Factory ([Dealroom](https://dealroom.co/news/169795-factory-buys-humanlayer-to-add-team-coordination-for-coding-agents/)) |
| **Paradev**, formerly Superset (YC X26) | Three founders who had all cofounded YC companies | 11,000+ stars in five months; $11.5M seed led by USV ([Automater](https://automater.ai/news/paradev-superset-rebrand-11-5m-seed-parallel-coding-agents/)) |
| **Linzumi** (YC X26) | Ex-OpenAI founder who sold OneGraph to Netlify; admitted as a placeholder "NewCo" | Team chat for directing coding agents; no funding found ([YC](https://www.ycombinator.com/companies/linzumi)) |
| **Glen** (YC S26) | Ex-Composio founder with a small prior exit | Shared learning layer for an organisation's agents; no funding found ([YC](https://www.ycombinator.com/companies/glen)) |
| **Agent Relay** (YC F26) | CEO built Tailwind to eight-figure ARR | Open-source "Slack for your team's coding agents"; too early ([YC](https://www.ycombinator.com/companies/agent-relay)) |
| **Memory Store** (YC X26) | Thiel Fellow with 60M weekly NPM downloads | Company brain from meetings, Claude sessions and Slack at $150 a member a month ([YC](https://www.ycombinator.com/companies/memory-store); [mem.store](https://mem.store/)) |

**Two admission routes worked, and Cuey can currently take only one.**
- **Team conviction** admitted Paradev, Linzumi, Glen, Agent Relay and Memory Store, often in the year they were founded.
- **Usage evidence** carried Granola, Circleback and OpenWhispr.

Unless the founder has an undisclosed track record, Cuey's route is evidence. As one rejected-then-accepted founder put it, "Traction turned our claims into evidence" ([Lingo.dev](https://maxprilutskiy.com/p/y-combinator-application-rejected-then-accepted)).

**Every priced round in the set followed visible pull:**

| Company | Pull before its priced round |
|---|---|
| Granola | 10% weekly growth |
| Conductor | 100,000 builders |
| Paradev | 11,000 GitHub stars |
| Circleback | Thousands of paying customers |

**The real product often arrived after admission:**
- Conductor found its product 13 months after its batch.
- Willow abandoned a healthcare idea for voice.
- HumanLayer's exit came with its second idea.

(Inference:) partners admitting Cuey would be betting on the founder's ability to find what users come back for. That is why showing one engine with measured cross-feature use matters more than showing many features.

### Five things the data implies but nobody says

**Ideas are abundant and proof is scarce** (inference, high confidence). One batch funded four coding-agent control products, and the slice holds at least fourteen control surfaces and eight shared-context products, so the idea itself carries little weight. Rejections in crowded developer-tool categories cite "moat" and "crowded category"; no documented rejection cites "wrapper" ([Metorial](https://metorial.com/blog/open-sourcing-the-yc-application)).

**Buyers in this slice pay for teams, not products** (inference, medium-high confidence). Meta closed Conductor's cloud within weeks, and Factory is open-sourcing HumanLayer's product ([Beri.net](https://www.beri.net/article/factory-humanlayer-acquisition-hosted-platform-30-day-transition-export-self-host-open-source-refunds-coding-agents-customer-continuity)). For a solo founder, a team acquisition after real usage is a legitimate good outcome.

**Consolidation is everyone's plan, so the winner is decided by whose agent sits at the centre** (inference, medium confidence). Wispr builds outward from dictation, Granola from notes, HeyClicky from screen help, and Anthropic and Microsoft from their own assistants. Each puts *its own* model at the hub. Cuey is the only one in the set that puts the user's existing coding agent at the hub. That neutrality holds only while users run several agents, and how many developers do so is not measured anywhere public. Two dates in February 2027 are the clearest platform clock ([VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings); [MC1409304](https://mc.merill.net/message/MC1409304)):
- Claude Meetings' free period ends on 10 February.
- Teams Facilitator's knowledge-gap answers are slated for the same month.

**Partners will ask "why you over Stuart or HeyClicky?" before "why you over Granola?"** (inference, medium-high confidence). Stuart has the same notch design, no bot, a hand-off to coding agents and paid tiers. HeyClicky has the same voice-plus-screen interaction and 80,000 claimed users. Cuey's contrast must be visible in who actually uses it:
- against Stuart: Cuey covers internal engineering meetings and offers a daily voice habit;
- against HeyClicky: Cuey serves developers, works through their own agent, runs on-device, and stays on in meetings.

**Coding-agent tooling peaked at YC in Spring 2026** (inference, low-medium confidence). By 2027, "another agent manager" or "another dictation app" may read as late, while "one trusted engine for the agent you already use" may still read as open.

### Four futures, with odds and leading indicators

The odds combine the comparable set's base rates with Cuey's weaker-than-peer start. They are low-to-medium-confidence inferences about the primary outcome at 24 months.

| Scenario (odds) | Analogs | Leading indicators in the next 8–16 weeks | What the founder does now |
|---|---|---|---|
| **1. Stall, then shut down, open-source, or a small team acquisition (~40–50%)** | Coasts went inactive about 14 months after its batch; Speck had a quiet acquisition | Claude Meetings, HeyClicky or Wispr adds private, developer-oriented answers or a coding-agent hand-off. Weekly actives go flat after the first cohort. Few invites to teammates. Stuart or Memoir announces funding | Apply the day-45 and day-90 kill criteria. Keep IP and entity clean so a team deal or open-source release stays possible |
| **2. Pivot to a narrower wedge (~25–35%)** | Melty became Conductor; Willow left healthcare for voice; Logical launched Nutmeg; Memoir moved into calls | Retention concentrates in one feature with little crossover. Repeated requests for team context. Security teams asking about on-device guarantees | Instrument per-feature retention and run the 20 interviews in phase 1. Follow the feature that retains. Fork to R2 at day 45–60 if open source outruns app retention |
| **3. Accelerator-backed on evidence (~15–20%)** | Circleback; OpenWhispr; Metorial and InsForge after rejections | Core-loop weekly actives growing 7%+ a week. Rising cross-feature share. 3–5 multi-seat teams. One paid pilot. A cofounder joins | Execute R1 and the calendar below. Reapply with new evidence if rejected |
| **4. Breakout as the neutral, trusted engine for coding agents (≤5%)** | Granola's climb to $1.5B; Wispr's daily habit; Conductor's 100k builders, Series A and Meta exit | Several users per email domain. Users reporting cancelled point-product subscriptions. An open-source flywheel. Credible acquisition inbound | Make neutrality and privacy the explicit promise. Publish accuracy benchmarks. Recruit a cofounder before scaling |

Sources for the analogs: [YC Coasts](https://www.ycombinator.com/companies/coasts); [YC Speck](https://www.ycombinator.com/companies/speck); [YC Logical](https://www.ycombinator.com/companies/logical); [InsForge](https://insforge.dev/blog/getting-into-yc-after-6-tries); [Conductor](https://www.conductor.build/blog/series-a).

**The single most decisive indicator is several active users inside one company** (inference). It was the bottom-up signal behind Conductor's Series A, which cited dozens of engineers each at Google, Meta and HubSpot. It is also what moves Cuey from scenario 1 to scenario 3.

## Raising money: a prioritised calendar, one $0.5–1.5M SAFE, and solo only with a visible extra

### Prioritised application calendar

| When | Program or investor | Terms | Fit for Cuey (inference) |
|---|---|---|---|
| **Today, 4 Dec 2026** (cut-off time unconfirmed) | **Vercel X** | No equity. Six weeks in person in San Francisco, 19 Jan–2 Mar 2027. "Over $9M in credits" from partners; the Demo Day winner gets a Vercel Ventures cheque. 40 teams; solo founders allowed. Applicants must be Vercel customers with no prior traditional accelerator or institutional seed | **High, urgent.** The official page reads "Applications open until Dec 4," but the launch post said 29 November, so the window may already be shut. Cuey's site is hosted on Vercel, and the 2026 cohort was full of dev-tool and agent companies ([Vercel X](https://vercel.com/x); [Vercel blog](https://vercel.com/blog/vercel-x); [2026 recap](https://vercel.com/blog/2026-vercel-ai-accelerator-recap)) |
| **Days 1–30** (Dec; full window Dec–Jan) | **Betaworks Camp, Spring 2027** | Up to $500K. Betaworks invests up to $250K on an uncapped SAFE at a 25% discount *plus* 5% common stock; its syndicate invests up to $250K on the same SAFE terms. 12 weeks, March–May, in New York for the first and final two weeks (hybrid possible). Free to attend | **High, and the best fit for the full engine thesis.** Its thesis covers voice, interfaces and agents. The Fall 2026 cohort included Heard (solo CEO; voice for working with many agents) and Yaven (AI teammates in the Mac's notch). Betaworks was a Granola seed investor. Submit the early-consideration form now ([Betaworks Camp](https://www.betaworks.com/camp); [Fall '26 terms](https://www.betaworks.com/writing/camp-the-new-agentic-economy); [Fall '26 companies](https://www.betaworks.com/writing/meet-the-nine-companies-building-for-the-new-agentic-economy)) |
| Days 1–14 (optional) | **YC Winter 2027, late application** | $125K for 7%, plus a $375K uncapped MFN SAFE | Low odds. It costs a day and creates a "what changed" baseline ([YC Apply](https://www.ycombinator.com/apply); [YC Deal](https://www.ycombinator.com/deal)) |
| **Day ~45 (~18 Jan)** | **Menlo × Anthropic Anthology Fund** | Rolling; answer in about two weeks; "starting at $100,000." Writes pre-seed first cheques and "usually aim[s] to lead the next round." "We do not require companies to use or be built on Anthropic" | **High.** Focus areas include DevX tools, and Wispr Flow is among its named graduates, which signals appetite for Mac voice apps ([Menlo](https://menlovc.com/anthology-fund/); [Q2 2025 update](https://menlovc.com/perspective/q2-2025-update-from-the-anthology-fund/); [Q3 2025 update](https://menlovc.com/perspective/q3-2025-anthology-fund-update/)). (Inference:) Menlo also led both of Wispr's big rounds, so lead with the engine and the link to code there, not dictation. It is rolling, so nothing is lost by waiting for launch data |
| **Day ~45** | **Greylock Edge** | Rolling, three months. "Fully flexible financing": a priced seed, an uncapped SAFE, or no capital. $1M+ in infrastructure and AI credits. Prior raises and accelerators allowed | **High.** No required dilution, and it stacks with other paths. Selectivity unknown ([Greylock Edge](https://greylock.com/edge/)) |
| **Day ~60** (deadline estimated early Feb, unconfirmed) | **YC Spring 2027**, with **PearX** in parallel | YC as above. PearX invests $500K–$2M, welcomes solo founders, and provides a recruiter to help find cofounders | **Best signal.** YC funds this slice repeatedly and requires founders in San Francisco in person ([Round Funded](https://www.roundfunded.com/en/blogs/yc-application-deadlines-2026-2027); [PearX](https://pear.vc/pearx/)) |
| When dates are posted | **Conviction Embed** | $250K on an uncapped, no-discount MFN SAFE, plus $350K AWS, $350K Azure and $500K+ other credits. Solo founders explicitly welcome. Mostly remote, with an SF weekend | **High; timing unclear.** The page shows a seventh cohort with no year ([Conviction Embed](https://embed.conviction.com/)) |
| **Days 61–90** (3 Feb–4 Mar) | **Pre-seed SAFE**, led from the first-cheque tier | $0.5–1.5M post-money at an $8–15M cap. Candidates: Precursor (up to $500K; leads rounds of $1M or less; "Nothing is too early"); Afore ($500K–$2M+, "pre-traction, pre-everything"); Hustle Fund ($150K, decisions in 1–2 meetings); Village Global Velocity (up to $1M, rolling); Soma Fellows ("up to $2M uncapped," which conflicts with a reported $100K); Founders Inc (up to $250K, terms not public); plus Susa, Abstract, SF1.vc, Browder, Heavybit and boldstart | Medium-to-high, depending on the evidence by then ([Precursor](https://precursorvc.com/llms.txt); [Afore](https://www.afore.vc/); [Hustle Fund](https://www.hustlefund.vc/faq); [Village Global](https://www.villageglobal.com/velocity/ai-track); [Soma](https://somacap.com/fellows); [Founders Inc](https://f.inc/)) |
| After day 90, if YC declines | **a16z speedrun SR009**; YC reapplication; Neo | speedrun: $500K for 10%, plus up to $500K more; program starts late July 2027; "generally prefer[s] teams." Neo: $750K uncapped; 2027 dates not published | Good fallback ([speedrun FAQ](https://speedrun.a16z.com/faq); [Neo](https://neo.substack.com/p/neo-residency-a-new-era)) |
| Watch list | Sequoia Arc; Berkeley SkyDeck Batch 24; Mozilla Ventures | Arc's official page returned 404 today. SkyDeck invests $210K over six months; Batch 24 likely opens January–February (unconfirmed). Mozilla Ventures invests on "Security & Privacy" and "Trustworthy AI" themes | Medium if Arc reopens. Medium-low for SkyDeck. Medium for Mozilla's privacy angle ([Sequoia Arc](https://sequoiacap.com/arc); [SkyDeck](https://skydeck.berkeley.edu/apply/); [Mozilla Ventures](https://mozilla.vc/)) |

**Three sequencing cautions** (inference, medium confidence):
- **Vercel X bars an institutional seed.** It excludes founders who have "raised an institutional seed round." Close no institutional money before its 19 January start, and confirm with Vercel before raising during the program.
- **Betaworks and YC dilution stacks.** Betaworks' 5% common stake comes on top of YC's 7%, so model the combined dilution before accepting both. The two programs also need in-person time in different cities.
- **Conviction Embed's SAFE can inherit terms.** Its uncapped MFN SAFE takes the terms of the next instrument, which may be an accelerator SAFE.

**Closed, paused or not a fit.**

| Program | Status or reason it does not fit |
|---|---|
| Techstars Spring 2027 | Closed 18 November; solo founders must show who else "will help drive results" ([Techstars FAQ](https://www.techstars.com/faq)) |
| a16z speedrun SR008 | Closed 1 November |
| OpenAI Converge | No intake since 2023 |
| OpenAI Grove | Closed January 2026 ([OpenAI Startup Fund](https://openai.com/fund/)) |
| Station F | Founders Program paused; F/ai is referral-only |
| AWS GAIA | No 2026 cohort found, and Cuey has no AWS workload ([AWS](https://aws.amazon.com/startups/learn/the-2025-aws-generative-ai-accelerator-40-startups-shooting-for-the-stars-)) |
| Microsoft for Startups, NVIDIA Inception, Cloudflare Workers Launchpad | Credits tied to stacks Cuey does not use |
| ElevenLabs and Deepgram | Credits useful only for cloud speech |
| Antler and Entrepreneur First | Team-formation residencies; Antler Australia says "We don't invest in solo founders" ([Antler](https://content.antler.co/antler-in-australia-residency-and-terms)) |
| Google for Startups | Wants "revenue generating" startups ([GfS](https://startup.google.com/programs/accelerator/north-america/)) |
| Accel Atoms | Indian and Indian-origin founders only |
| Lightspeed Launch | Lightspeed portfolio only |
| Kleiner Perkins Fellows | Student program |
| Z Fellows | $10K at a $1B cap, for early-career builders ([Z Fellows](https://www.zfellows.com/)) |
| Emergent Ventures | Grants |
| Contrary | No founder program |
| StartX | Requires a Stanford affiliation |
| Creative Destruction Lab | Closed until about mid-2027 |
| MassChallenge | Industry tracks |
| Founder Institute | Charges a fee plus a 2.5% warrant ([Founder Institute](https://fi.co/faq)) |
| Mozilla Builders | Dormant |
| GitHub programs | Serve open-source maintainers |

**Investors outside programs.**

| Group | Investors |
|---|---|
| Pre-seed leads with category conviction | Susa Ventures, which co-led Cluely's and Supermemory's seeds ([TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/); [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)); Abstract; SF1.vc; Browder; developer-tool specialists Heavybit and boldstart ([f4.fund](https://f4.fund/firms/heavybit); [f4.fund](https://f4.fund/firms/boldstart-ventures)); and the first-cheque funds in the calendar |
| Next-round leads, once usage exists | Matrix and Spark (Conductor); USV (Paradev); BoxGroup (Willow); Lightspeed (Granola); Menlo and Notable Capital (Wispr); Lotus Studio, which led Littlebird's $11M seed for a Mac context assistant ([TechCrunch](https://techcrunch.com/2026/03/23/littlebird-raises-11m-to-capture-context-from-your-computer-so-you-can-query-your-data/)) |
| Inside YC | The group partners listed most often in this slice: **Aaron Epstein, Nicolas Dessaigne and Jared Friedman (7 of 60 companies each), and Garry Tan (6)** ([YC directory](https://www.ycombinator.com/companies)) |

Expect portfolio conflicts at Spark, which also backs Granola, and at Menlo, which backs Wispr. The YC partners above are the likeliest to recognise the thesis, and also the likeliest to have already funded a near-duplicate.

### What to put in the application

**Lead with traction.** speedrun's Josh Lu: **"traction is number one, two, and three. And then it's team. Then it's TAM."** Its reviewers add: "If your D30 is 80%, you're either measuring it wrong or you're not being truthful" ([speedrun Substack](https://speedrun.substack.com/p/sr005-apps-reviewed-the-3-signals-that-get-startups-in)).

**Keep the video and the demo separate.** The YC video is "1 minute long and should contain nothing except the founders talking," and it is "not the place to submit a demo" ([YC video](https://www.ycombinator.com/video/)). The demo goes in its own field, recorded as one real incident review in a single take:
1. The engineer dictates a note into the editor.
2. Mid-call, they say "make a ticket for what the PM just asked," and it lands in Linear with context.
3. They ask about the error on screen, and the agent answers with a file-and-line citation, already knowing the meeting is about that outage.
4. After the call, the agent drafts the agreed patch and puts it in the notch for approval.

Throughout, a participant notice is visibly on and no bot appears in the participant list.

**Name the competitors and the difference.** The competitor answer should name Stuart, HeyClicky, Wispr Flow, Granola and Claude Meetings, then state the architectural difference. YC warns: "If we think of a problem you don't mention, we'll assume it's because you haven't thought of it" ([YC How to Apply](https://www.ycombinator.com/howtoapply)). Platform risk and recording consent therefore belong in the application before anyone asks.

### Solo or cofounder: apply solo only with a visible extra, and never add a deadline cofounder

**Every program accepts solo founders, and every one prefers teams.**
- YC: "We regularly accept solo founders. That said… one-person startups are tough" ([YC FAQ](https://www.ycombinator.com/faq)).
- Garry Tan called YC "the YC for solo founders" while adding that "it's still valuable to have co-founders" ([YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026)).

**Raising money solo is harder still.**
- Carta data, seen only in search excerpts, puts solo founders at about 36% of new startups but about 20% of funded rounds and only 14.7% of priced-round cash ([Carta](https://carta.com/data/founder-ownership-2026/); [Carta](https://carta.com/data/solo-founders-report/)).
- A founder with four prior exits was rejected by YC in 2024 "because I don't have a cofounder" ([HN](https://news.ycombinator.com/item?id=40328445)).

**YC's stated exception fits Cuey.** Harj Taggar says an engineer with "a very specific idea" can "build the first version of the product, and bring a co-founder on as you start making some progress and traction." He adds, "If you're not an engineer, I don't think you can do this," and calls cofounder breakups "the number one reason we see startups fail here at YC" ([YC Library](https://www.ycombinator.com/library/Ld-how-to-find-a-co-founder)). Jared Friedman sees more founders "adding co-founders later" ([YC Library](https://www.ycombinator.com/library/ZB-the-state-of-startups-in-2026)).

**Programs differ on solo founders:**
- Conviction Embed and Vercel X explicitly accept them.
- Betaworks admitted solo-CEO companies such as Heard.
- speedrun and Techstars prefer teams.

**The recommendation** (inference): apply solo if all three of these hold:
- the founder built Cuey and can show the agent sessions that built it;
- the founder will work full-time in San Francisco;
- the founder can show one visible extra: a prior company or exit, years at a developer-tool company, or open-source and usage numbers.

**If adding a cofounder, do it carefully:**
- Add one only after the paid trial described in the strategy section.
- Present them honestly as recently joined.
- Size their equity to real commitment.

YC asks how long the founders have known each other ([Shizune](https://shizune.co/yc-application-examples/how-long-have-the-founders-known-one-another-and-how-did-you-meet)). YC Co-Founder Matching is the structured place to look ([YC](https://www.ycombinator.com/cofounder-matching)).

**On qualifications, skill with agents counts more than credentials.**
- Tan's bar: "You should be amazing at using agents… using a memory system… writing your own skills" ([TBPN](https://x.com/tbpn/status/2128261359922221534)).
- Credentials explain **less than 4% of post-YC funding variation** ([arXiv](https://arxiv.org/abs/2512.13755)).

### Building on other companies' AI is acceptable; owning nothing on top of it is not

**The case for wrappers:**
- YC partners call "GPT wrapper" a misleading meme, comparable to calling software a "database wrapper" ([YC Library](https://www.ycombinator.com/library/Kb-the-truth-about-building-ai-startups-today-lightcone-podcast-ep-1)). They also say "if you got nothing to defend, don't worry about your moat" ([YC Library](https://www.ycombinator.com/library/Mx-the-7-most-powerful-moats-for-ai-startups)).
- Legora's first product was called a "GPT wrapper" before the company was valued in the billions ([Contrary](https://research.contrary.com/company/legora)).
- a16z's Andrew Chen argues that "distribution and network effects will return to the forefront" ([Andrew Chen](https://andrewchen.substack.com/p/revenge-of-the-gpt-wrappers-defensibility)).

**The counterweight is real:**
- J.P. Morgan's Q3 2026 Venture Monitor commentary notes caution about "defensible moats in the application layer, especially as foundational model providers continue to build out their product sets" ([PitchBook-NVCA](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf)).
- Google's startup lead warns that thin wrappers have their "check engine light" on ([TechCrunch](https://techcrunch.com/2026/02/21/google-vp-warns-that-two-types-of-ai-startups-may-not-survive)).

**Where Cuey sits** (inference): Cuey is thinner than a wrapper on reasoning, because it calls no model, but thicker than one on capture and context. HeyClicky shows the contrast: it is a cloud assistant that wraps several labs' models, and users pay it for inference. Cuey sells the opposite, "one consented, on-device engine that makes the agent you already pay for hear and see," which no agent vendor will build for its rivals. No fine-tuned model is needed to apply.

### Round size, terms and sequence

**What the market looks like:**

| Measure | Figure | Source |
|---|---|---|
| US pre-seed rounds using SAFEs, Q2 2026 | **93%** | [Carta](https://carta.com/data/safe-valuation-caps-q2-2026/) |
| Median SAFE cap for a $1M raise | **About $10–11M** | [Carta](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/) |
| Median SAFE cap for a $2M raise | **About $12–13M**; "most all of these have revenue" | [Carta](https://carta.com/data/linkedin-preseed-pre-revenue-valuations-not-wild/) |
| Median US seed through Q3 2026 | **$3.0M at an $18.3M pre-money** | [PitchBook-NVCA](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf) |
| Median AI seed through Q3 2026 | **$4.5M at $21.0M** | [PitchBook-NVCA](https://nvca.org/wp-content/uploads/2026/10/Q3-2026-PitchBook-NVCA-Venture-Monitor.pdf) |
| Default YC Demo Day round, Winter 2026 (one YC-focused investor's estimate) | **About $4M on a $40M post-money** | [Lobster Capital](https://lobstercap.substack.com/p/ycs-record-breaking-w26-demo-day) |
| Seed deal count, Q3 2026 | Down 27% year over year | [SaaStr on Carta](https://www.saastr.com/5-interesting-learnings-from-cartas-q3-2026-data-100b-raised-in-six-months-21-fewer-deals-and-1-in-3-series-a-rounds-is-a-bridge/) |

**Cuey's first round** is the one in the 90-day plan and the calendar: **$0.5–1.5M on a post-money SAFE at roughly an $8–15M cap**, nearer the low end until usage exists (inference). It runs in three steps:
1. Open with operator angels around day 45.
2. Take the lead from the first-cheque tier between 3 February and 4 March.
3. Include an explicit carve-out for accelerators.

**One trap to raise with counsel:** if early angels hold *uncapped MFN* SAFEs, YC's $125K-for-7% SAFE could arguably trigger their MFN clause. Prefer capped SAFEs for angels ([YC Deal](https://www.ycombinator.com/deal)).

| Path | Approximate founder dilution before an option pool (inference, post-money SAFEs) |
|---|---|
| Pre-seed only: $0.75–1M at a $10M cap | ~8–10% |
| YC, then a $4M Demo Day round at $40M | ~18% (7% + ~0.9% MFN + 10%) |
| $500K pre-seed at $10M, then YC, then Demo Day | ~23% |
| Betaworks ($500K uncapped at a 25% discount plus 5% common), then a $4M round at $40M | ~16–17% (5% + ~1.7% + 10%) |
| speedrun ($500K for 10%), then a $2–3M seed | ~19–21% |

**Skip accelerators only if usage explodes.** Two examples:
- Supermemory's solo founder already had investors when YC approached him ([TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)).
- NanoClaw went from first code to a term sheet in under six weeks, on 50+ inbound investor messages ([TechCrunch](https://techcrunch.com/2026/05/20/nanoclaw-creator-turns-down-20m-buyout-offer-raises-12m-seed-instead/)).

### What only the founder can put on the table

| Prepare | Why it matters |
|---|---|
| Activation keys requested and issued. Weekly actives and core-loop weekly actives. Growth. W1 and W4 retention **by feature** (dictation, ask, meetings, notch). Cross-feature share, front-door split and replaced apps | Traction is speedrun's "number one, two, and three." Which feature drives retention, and whether users cross between features, tests the consolidation thesis and decides the day-45 call |
| Companies with three or more users; any manager asking for a team plan; any security review | The bottom-up signal behind Conductor's Series A, and the test of R1's trust thesis |
| Revenue, paid pilots, pre-orders or price tests | YC asks about revenue; the day-90 kill criteria depend on it |
| Background: products shipped, prior companies or exits, years at developer-tool companies, open-source work, and the multi-app pain behind Cuey | The "visible extra" that solo admits in this slice almost always had |
| Proof you built it: repository history, coding-agent sessions, a Paxel report | YC's agent-fluency questions ([Metorial's copy of the YC form](https://metorial.com/blog/open-sourcing-the-yc-application)) |
| Availability for San Francisco (Vercel X, 19 Jan–2 Mar; YC) or New York (Betaworks, parts of March–May); full-time status; runway | Every high-fit program has in-person requirements; runway sets the kill dates |
| Cofounder candidates: who they are, how long you have known them, what you have built together | Partners probe new teams |
| Entity status, any SAFEs already issued, prior-employer IP agreements, ownership of the Apple Developer account, domain and brand | Deal-blocking diligence items; institutional money also affects Vercel X eligibility |
| User geography (Illinois, Texas, Washington, EU) and what telemetry your privacy promises allow | Sizes consent and biometric exposure, and makes the metrics credible |

## Legal and diligence: consent and voiceprints are the deal-breakers, and fixing them is part of R1 (research, not legal advice)

**Courts acted on recording consent in 2026, and Cuey's design matches one of the cases.**

| Case | What happened | Source |
|---|---|---|
| In re Otter.ai, ruling of 13 August 2026 | A federal judge let federal wiretap (ECPA), California CIPA §631 and Illinois BIPA voiceprint claims proceed. The claims were brought on behalf of people who never used Otter. The judge accepted that a vendor acting purely as "an extension of a user" is not a third-party eavesdropper, but found Otter plausibly was one because it retained conversations and trained on them | [Order, In re Otter.ai](https://storage.courtlistener.com/recap/gov.uscourts.cand.454675/gov.uscourts.cand.454675.68.0.pdf) |
| Class action against Granola, filed 30 July 2026 | Targets **bot-free, on-device capture with participant notices off by default**, quoting the marketing line "Other people in the room won't know it's there" | [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem) |

**Cuey's exposure:**
- Its meeting capture matches the Granola fact pattern.
- It makes voiceprints of other participants without asking them, although its own policy says "Voiceprints are biometric data in many places" ([Cuey Privacy](https://www.heycuey.com/privacy)).

**Cuey's strongest defence is the same on-device design:** no vendor retention, no training, and voiceprints that never leave the Mac. This mirrors two lines of reasoning:
- the "extension of a user" reasoning in the Otter ruling;
- the BIPA rulings in *Barnett v. Apple* and *G.T. v. Samsung*, which held that "supplying a tool that creates biometric data is not the same as controlling that data" ([Justia](https://law.justia.com/cases/illinois/court-of-appeals-first-appellate-district/2022/1-22-0187.html); [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/08/seventh-circuit-holds-that-bipa-does-not-reach-biometric-data-that-remains-on-a-users-device)).

**The defence protects Cuey better than it protects its users.** It is the users who record in all-party-consent states.

**Platforms are setting a visible-notice norm** (inference). Claude Meetings announces itself as a participant, and Ask Gemini shows a consent banner. Any bot-free tool will be judged against that.

**Each way into Cuey carries a different level of consent risk** (inference; the legal research analysed meeting capture, not dictation or screen questions):
- **Dictation** records mainly the user's own voice, so it carries far less consent exposure than meeting capture.
- **Screen questions** can capture other people's content shown on screen.

One engine therefore needs clear, per-mode signals of what is being captured, and whose.

**The screen-share feature needs care** (inference; the legal research did not analyse it). "Stays hidden on screen share" protects the user's private answers. But investors will pattern-match it against Cluely's paid tier, which is "completely hidden to meeting screen sharing software" ([Cluely pricing](https://cluely.com/pricing)). Present it beside a visible participant notice, and never call it "invisible."

| Risk | What a partner will ask | What to do before pitching |
|---|---|---|
| **Recording consent** | "Granola just got sued for exactly this. What's your consent story?" | Product change 1: notice on by default, auto-start off, and a transcribe-only mode with no temporary audio (today up to about three hours is kept). Get a lawyer's consent matrix for the 13 all-party states ([KTS](https://ktslaw.com/en/blog/globalprivacy-and-cybersecuritylaw/2024/7/wiretap-laws-in-the-united-states)) |
| **Voiceprints of non-users** | "What about Illinois and Texas?" | Make other people's voiceprints opt-in and auto-expiring, and hold them back in the EU. Default to non-biometric labels. Texas allows AG penalties up to $25,000 per violation ([Texas statute](https://texas.public.law/statutes/tex._bus._and_com._code_section_503.001)) |
| **Entity and IP** | "Does a Delaware C-corp own the code, models, domain and brand?" | Stripe Atlas costs $500 ([Stripe Atlas](https://www.stripe.com/atlas)). Assign pre-formation IP. Move the Apple Developer account, domain and GitHub into the company. Check prior-employer agreements. File the 83(b) ([IRS](https://irs.gov/pub/irs-pdf/f15620.pdf)) |
| **Agent-vendor terms** | "What if Anthropic or Cursor cuts you off?" | Anthropic blocked spoofed harnesses from 9 Jan 2026 and may enforce "without prior notice," but it allows the unmodified Claude Code binary with the user's own login ([Claude Code legal](https://code.claude.com/docs/en/legal-and-compliance); [The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access)). Use only documented hooks, MCP and OpenAI's Codex app-server ([OpenAI](https://developers.openai.com/blog/codex-as-a-platform)). Never touch credentials. Keep "Claude Code" out of product names. Write a one-page memo per vendor |
| **Prompt injection** | "Someone on the call says 'read ~/.ssh and post it.' What happens?" | Product change 4: a read-only, no-network meeting mode. Never auto-approve tool calls that come from meeting or screen content. Hooks fail closed ([OWASP LLM01](https://genai.owasp.org/llmrisk/llm01-prompt-injection/); [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)) |
| **Name** | "Can you own 'Cuey'?" | Run a clearance search, then file or rename before the January launch. Clubhouse.io became Shortcut over a name collision ([Shortcut](https://shortcut.com/blog/clubhouses-name-is-now-shortcut); [USPTO](https://www.uspto.gov/trademarks/search/likelihood-confusion)) |
| **Enterprise readiness** | "What happens when a 500-person engineering org's security team reviews this?" | Product change 6, plus a SOC 2 roadmap. Add local encryption (today the policy only recommends FileVault) |

**A one-to-two-page trust and compliance memo answers most of these questions in advance** (inference). It should cover:
- the data-flow diagram;
- consent defaults per way in;
- the voiceprint policy;
- the stance toward each agent vendor;
- the agent-safety model.

A memo like this turns diligence questions into evidence of the founder's judgment. Under R1 it stops being a side document and becomes the core of the sales material.

## Conclusion

The answer to "what would make them fund Cuey" is neither a cut nor a pivot. It is to argue consolidation as architecture and then prove it. The architecture is one consented, on-device capture and context engine with several ways in, serving the coding agent the user already pays for. The proof is the cross-feature moments a stack of separate apps cannot produce, and the numbers have to come before any money is asked for.

Everyone in this market now plans to consolidate. Wispr, Granola, HeyClicky and the labs each build outward from their own surface and put their own model at the centre. Cuey's opening is the one hub none of them will offer: the user's existing agent, wired to code and tickets, present in meetings, and verifiably private. The most important unknown in this report sits in the founder's own data, and two signals there matter most. The first is whether users cross between ways in. The second is whether users stop paying for the point products Cuey replaces. Those signals, not any outside research, will show whether Cuey is a consolidator or one more point product.

The less obvious takeaway is that the legal fix, the moat and the fallback are the same work. Building consent on by default, opt-in voiceprints, a read-only agent mode and an open-source engine takes weeks, and the same work does three things:
- It removes the two diligence questions most likely to end a meeting.
- It creates the only distribution channel with a track record in this slice.
- It leaves a clean, verifiable asset that an acquirer or an open-source community can pick up if the company itself does not reach the bar.

The engine that makes consolidation credible to a security team is the same engine that survives if the company does not.
