# What would make investors fund Cuey as a mass-market product ("bring the AI you already pay for"): terms, market, comparables, platforms, pricing, risks, investors, ranked strategy and a 90-day plan

Analysis date: 2026-12-04. **This note replaces [fundable_strategy.md](fundable_strategy.md) for the consumer/prosumer thesis.** That note assumed an engineering-team buyer; the founder has corrected this. Where that note's findings still apply (company cleanup, consent defaults, metrics instrumentation, open-source as trust), they are reused here and cited back to it. Evidence base read first: [competitors.md](competitors.md), [cuey_pattern_match.md](cuey_pattern_match.md), [fundraising_mechanics.md](fundraising_mechanics.md), [legal_and_diligence_risks.md](legal_and_diligence_risks.md), [fundable_strategy.md](fundable_strategy.md), [other_programs.md](other_programs.md), [fit_and_pitch.md](fit_and_pitch.md) (restaurant track ignored), and [Accelerator startups 2024 to 2026.md](../../reports/Accelerator%20startups%202024%20to%202026.md). None of them was modified.

**What Cuey is (founder's description, authoritative).** A Mac app that turns the ChatGPT or Claude subscription people already have into an assistant across their whole computer. "Everyone has ChatGPT or Claude on their phone, everyone uses it; it's not for developers — they can log in with the same account on their laptop." Features:
- Listens to meetings on-device with no bot (Zoom, Meet, Teams, Slack) and transcribes with who-said-what. Audio and transcripts do not go to Cuey's server or a cloud AI.
- Notices when someone asks you something, so your AI can help you answer.
- Wispr Flow-style dictation into any app or tab.
- HeyClicky-style "ask about what's on screen or in the meeting" (hold a key and talk, or circle something).
- Prepares before meetings from your calendar; recap, decisions and to-dos afterwards, which your AI can act on.
- Notch notifications for agent Approve/Deny and items needing you; hidden on screen share.
- Runs no AI of its own. Today it connects to Claude Code, Cursor, Codex, Copilot, Gemini or Antigravity.
- **Core value proposition (founder clarification, authoritative):** users should not pay again for tools like Wispr Flow or HeyClicky that use the same underlying models on the backend. "You already pay for ChatGPT/Claude; stop paying for the same AI again." One on-device layer instead of five apps capturing the same mic and screen.
- Status: solo founder, open to a cofounder, free beta since about late Nov 2026. **Founder update: no users yet as of 2026-12-04** ("no one uses it yet"), so the plan in Q11 starts from zero.

**Labels.**
- Every fact carries an inline source. "(search summary)" marks facts read from a search engine's summary rather than the page itself. "(secondary)" marks blogs or aggregators relaying a primary source I could not open.
- **Every recommendation, score, estimate and price is an inference** and carries a confidence label.
- **"Founder-only"** marks things only the founder knows.
- The terms analysis is research, not legal advice. Items marked **[get a lawyer]** need counsel.
- No contact details were collected. Investor names are public professional information.

**Method.** I re-read the evidence base, then ran new searches and fetched primary pages for: OpenAI's Sign in with ChatGPT developer docs, help articles and partner directory; Anthropic's Claude Code legal page, Agent SDK overview and Agent SDK billing help article; Google's Antigravity terms coverage; Raycast's bring-your-own-subscription launch; HeyClicky's site, privacy policy and YC page; Wispr, Granola, Cluely, Otter, Superwhisper and Raycast pricing and AI providers; ChatGPT release notes; Claude Quick Entry; subscriber counts; Gallup and shadow-AI surveys; RevenueCat benchmarks; a16z consumer partners' writing; and Apple platform constraints. After a founder message, I also verified Anthropic's Apr, May and Jun 2026 subscription changes, the GitHub Copilot SDK and Google subscription paths, Wispr's and HeyClicky's cloud data flows, and Anthropic's image-token costs (Q1b). Scratch directories `/tmp/claude-0/s/115388395357/scratchpad/consumer/raw` and `/tmp/claude-0/s/115388395357/scratchpad/consumer/scripts` were created; all material came through the search and fetch tools, so no raw downloads or scripts were needed.

**Bottom line (inference, medium confidence).**
1. **The consumer thesis became technically fundable in the last 70 days, but only on OpenAI.** On Sep 29, 2026 OpenAI turned "Sign in with ChatGPT" into an official way for Go, Plus and Pro subscribers to spend their plan inside third-party apps. Paid or hosted apps must join a waitlist. Anthropic still forbids third-party apps from offering Claude login "unless previously approved". Its 2026 record is a cutoff of OpenClaw-style tools on Apr 4, a metered "Agent SDK credit" announced May 13, and that credit paused on Jun 15 before it took effect (Q1b). Google permits driving its unmodified harness but not reusing its tokens, and has no sanctioned subscription path for third-party apps. Cuey's current integrations (Claude Code, Codex, Cursor and others) are developer tools that a non-developer does not have installed, so **today's architecture contradicts the mass-market pitch.** The first job is to get onto OpenAI's official path and find a compliant Claude path.
2. **"Stop paying twice" is real and checkable.** HeyClicky's own privacy policy names OpenAI, Anthropic and Google. Wispr names OpenAI and Anthropic among its text processors. Granola names OpenAI and Anthropic. A typical stack of ChatGPT Plus plus Wispr, Granola and HeyClicky lists at about $69 a month, against about $28 for Plus plus an $8 Cuey Pro. Raycast made the same bet publicly in Sep 2026, which is both validation and competition.
3. **The objection that will decide the raise is "won't ChatGPT build this?"** OpenAI already ships Record, a Meetings plugin (Pro and Business only), Live Dictation (inside ChatGPT), voice and computer use on desktop. Cuey's defensible gaps are dictation into *any* app, bot-free meetings for Plus and Claude subscribers, on-device privacy and neutrality across vendors. Each gap needs usage proof within 90 days.
4. **The founder's "good for the vendors" answer to platform risk is the right frame, with corrections** (Q1b). Wispr does send every dictation to the cloud. A screenshot costs Claude 1,300–4,800 input tokens, against roughly 150 for a short text request. So an on-device, on-demand design really does use less of a plan. But HeyClicky also only looks at the screen "when you ask", so Cuey's advantage over it is who pays and where speech runs, not "on demand". The founder's account of Anthropic is half right: the May 13 metered credit was announced, then paused on Jun 15. The best "pay the AI company directly" route today is an API key, which on Claude Max, Ultra and Team now comes with included monthly API credits (Oct 7, 2026).
5. **Starting from zero users** (founder update; Q11). The plan is 20 hand-onboarded users by about Dec 18, about 100 by an early-January public launch, and several hundred weekly users with retention data in the YC X27 application (about early Feb, unconfirmed). Before that come Vercel X (page says "until Dec 4") and Betaworks' early form, with no angel or fund pitches until there is usage data. Granola and Wispr show that founder-led onboarding of meeting-heavy, AI-paying professionals is the repeatable way to get the first 100–500 users. The 10K–70K-signup viral launches (HeyClicky, Cluely) came from founders with existing audiences.
6. **Recommended path (R1):** meeting-heavy Mac professionals who already pay for ChatGPT or Claude and at least one add-on. Connect ChatGPT through the official sign-in first. Use dictation as the daily front door, meetings as the reason to pay and screen-ask as the viral demo. Free plus an $8–10 Pro tier, consent-first, distributed through short demo videos and word of mouth among founders and investors. Kill or pivot checkpoints fall at day 45 and day 90.

---

## Q1. Account connection and platform terms: how can a non-developer use a ChatGPT, Claude or Gemini subscription inside a third-party Mac app, in a terms-compliant way, as of Dec 2026?

### Takeaway
- **OpenAI** now has an official program. "Sign in with ChatGPT" with plan usage (launched Sep 29, 2026) lets Go, Plus and Pro users let a third-party app spend their ChatGPT allowance through the Responses API, with per-app caps the user controls. It is open to "open-source projects, personal projects that run locally, and selected private apps". A **paid** app must join a waitlist first. This is the only consumer-grade, terms-blessed "bring your own subscription" path at any lab.
- **Anthropic** forbids third-party apps from offering Claude.ai login or routing requests through consumer plan credentials "unless previously approved". It permits an end user to sign in to the *unmodified Claude Code binary* and permits apps that run that binary, but the Agent SDK page repeats the "unless previously approved" bar. For a non-developer, the clearly compliant Claude routes are: Cuey as an MCP server or desktop extension *inside* the user's Claude app; the user's own API key; or a direct approval from Anthropic.
- **Google** (Antigravity terms, Nov 30, 2026) permits running the unmodified Antigravity harness through supported interfaces, including third-party UIs and headless CLI. It forbids using its OAuth tokens in other software.
- **Who already does this:** Raycast (Claude or ChatGPT accounts in a paid plan since Sep 2026), OpenAI's 16 launch partners (including Conductor, Warp and Notion), and OpenCode (ChatGPT through the official program; Claude through the Agent SDK with claimed but unconfirmed permission).
- **Fallbacks:** the user's own API key (Raycast, Superwhisper and many Mac apps), and local models: Apple's on-device model (free, but a 4,096-token window) or Ollama.

### Cited Findings

**OpenAI: Sign in with ChatGPT and plan usage (primary docs)**
- Timeline:
  - Identity-only sign-in began rolling out on Jul 29, 2026 "across select plugins and partner sites". — [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
  - Plan usage was announced at DevDay on Sep 29, 2026 with 16 launch partners. — [The New Stack](https://thenewstack.io/sign-in-with-chatgpt/) (headline only); [IT Brief, Oct 2, 2026](https://itbrief.com.au/story/openai-launches-chatgpt-sign-in-for-16-partner-tools) (search summary); [WorkOS, Oct 1, 2026](https://workos.com/blog/sign-in-with-chatgpt-plan-usage-scope) (secondary)
- Who may integrate (developer quickstart):
  - "Sign in with ChatGPT is currently available to selected commercial partners through a limited trial."
  - "ChatGPT plan usage is available to all open-source partners and selected private clients."
  - "Eligible ChatGPT Plus and Pro users can use their ChatGPT plan for AI requests in participating apps."
  - Named surfaces are websites, iOS and Android apps, ChatGPT plugins and open-source clients.
  - Source: [OpenAI SIWC quickstart](https://developers.openai.com/siwc/quickstart)
- The open-source desktop guide ("Add ChatGPT sign-in and ChatGPT plan usage to an existing open-source desktop app"):
  - "ChatGPT plan usage is available to open-source projects, personal projects that run locally, and selected private apps."
  - **"If you're building a paid or remotely hosted app, join the waitlist to request access before offering it to users."**
  - Desktop auth is a loopback flow: "The runtime starts a callback listener on `127.0.0.1` and opens the system browser with fresh state, nonce, and PKCE values." "OpenAI registers the client during this flow, so you don't need a client secret or an API key."
  - Inference goes to "the public Responses API with that profile's OAuth access token."
  - Source: [OpenAI cookbook: Sign in with ChatGPT in your open-source app](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt)
- The client-ID request page: "Sign in with ChatGPT is currently offered to a select group of commercial partners." Others "join the waitlist". Apps are submitted for review, tested, then published. No timelines are given. — [OpenAI: request a client ID](https://developers.openai.com/siwc/request-client-id)
- What users get (help center):
  - Plan sharing is for "Go, Plus, and Pro" (and Business with admin permission).
  - "eligible AI requests use the included ChatGPT Work and Codex allowance or applicable credits."
  - "An app limit is a cap - not a separate pool of usage."
  - Credits after the limit are "off by default".
  - "Some capabilities available in ChatGPT or through the OpenAI API may not be available."
  - "We've launched with a limited set of partners."
  - Source: [OpenAI Help: Using your ChatGPT plan in other apps and sites](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites)
- Privacy: for identity sign-in, the app "receives only your name, email address, and profile picture". "Subscription sharing does not give the tool access to your ChatGPT conversations or memory." — [OpenAI Help: Sign in with ChatGPT](https://help.openai.com/en/articles/20001410)
- **Current partner directory:**
  - Plan usage: Amp Code, Conductor, Dactyl, Devin, Hermes Agent, Hyperagent, Kilo Code, Lovable ("coming soon"), Notion, Vercel, Vorflux, Warp.
  - Sign-in only: Airtable, Canva, GitLab, HubSpot, Supabase.
  - Open-source: OpenClaw, OpenCode, Pi, T3.
  - None is a dictation, meeting or screen-assistant app.
  - Source: [ChatGPT: Sign in with ChatGPT partners](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
- Technical constraints, from a secondary developer write-up (WorkOS):
  - The spending scope is `chatgpt.tokens.use.direct`.
  - Plan-funded requests must use `store: false` and `stream: true`.
  - Image generation, file search, Code Interpreter, computer use, hosted MCP connectors and `tool_search` are unavailable.
  - "Plus users share a five-hour limit across all connected apps."
  - Access tokens last an hour and refresh tokens 30 days.
  - A 429 `subscription_sharing_usage_limit_exceeded` can mean the app cap, the five-hour window or the whole plan is exhausted.
  - It calls the allowance "a moving target".
  - Source: [WorkOS](https://workos.com/blog/sign-in-with-chatgpt-plan-usage-scope) (secondary)
- **Codex** offers "Sign in with ChatGPT for subscription access" or an API key. API-key usage is billed at API rates. — [Codex auth docs](https://learn.chatgpt.com/docs/auth)
  - OpenAI publishes the Codex CLI, app-server and SDK as open source. The app-server lets an application "connect to a local Codex process… expose tools, and handle approval requests." — [OpenAI: Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §4
- An earlier unofficial route ("LoginWithChatGPT", reusing Codex device auth) is described as reverse-engineered. — [explainx](https://explainx.ai/blog/openai-sign-in-with-chatgpt-devday-2026) (secondary)

**Anthropic: Claude subscriptions (primary docs)**
- The Claude Code legal page, read 2026-12-04, is undated:
  - OAuth "is intended exclusively for purchasers of Claude Free, Pro, Max, Ultra, Team, and Enterprise subscription plans and is designed to support ordinary use of Claude Code and other native Anthropic applications."
  - "Anthropic does not permit third-party developers to offer Claude.ai login into their own applications, or to route requests through Free, Pro, Max, or Ultra plan credentials on behalf of their users… sign-in to a Claude account must complete through Anthropic's own flow."
  - The restriction does not "prevent an end user from signing in to the unmodified Claude Code binary with their own Claude subscription."
  - Products that preinstall or run Claude Code must accept the Commercial Terms, must not modify the binary, and "may not pay for, resell, or intermediate Claude usage". The Claude Code name may not be part of a product or feature name.
  - "Advertised usage limits for Pro, Max, and Ultra plans assume ordinary, individual usage."
  - Anthropic "may" enforce "without prior notice", and directs questions to sales.
  - Source: [Claude Code: Legal and compliance](https://code.claude.com/docs/en/legal-and-compliance)
- The Agent SDK overview: **"Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products, including agents built on the Claude Agent SDK."**
  - Branding: "Claude Agent" and "{YourAgentName} Powered by Claude" are allowed; "Claude Code" is not.
  - The SDK is governed by the Commercial Terms.
  - Source: [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview.md)
- Billing:
  - Jun 15, 2026: Anthropic "paused previously announced changes"; the Agent SDK, `claude -p` and third-party app usage "still draw from your subscription limits".
  - Oct 7, 2026: Max, Ultra and Team plans include monthly API credits for API-key use. Signed-in SDK use still draws on subscription limits.
  - Source: [Claude Help: Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
- 2026 enforcement history:
  - Jan 9: server-side checks against tools "spoofing the Claude Code harness".
  - Feb 19: docs named the Agent SDK.
  - OpenCode removed Claude subscription support, citing legal requests.
  - Apr 4: OpenClaw and similar tools were moved off subscription limits onto extra usage or API keys.
  - May 13: a metered monthly "Agent SDK credit" was announced, to start by Jun 15.
  - Jun 15: that change was paused.
  - See Q1b for the verified detail.
  - Sources: [The Register](https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md); [The Next Web](https://thenextweb.com/news/anthropic-openclaw-claude-subscription-ban-cost) (search summary); [TechRadar](https://www.techradar.com/pro/bad-news-claude-users-anthropic-says-youll-need-to-pay-to-use-openclaw-now) (search summary)
- Consumer Terms bar access "through automated or non-human means… Except… where we otherwise explicitly permit it." — [Anthropic Consumer Terms §3.7](https://www.anthropic.com/legal/consumer-terms), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md)
- **OpenCode (Oct 30, 2026)** added a "Claude Agent" provider. The user installs and signs in to Claude Code; OpenCode runs the user's installed `claude` through the Agent SDK and "never reads the saved login". The provider's author said "We got permission from Anthropic and everything here is fully tos compliant." Anthropic has not confirmed this publicly. — [CellCog](https://cellcog.ai/blog/opencode-claude-subscription/) (secondary)
- **The inverse route: Cuey inside the user's Claude app.** Claude Desktop installs local MCP servers packaged as `.mcpb` desktop extensions "with one click". The public directory no longer accepts new desktop-extension submissions; local servers are distributed through plugins instead. — [Claude docs: MCPB](https://claude.com/docs/connectors/building/mcpb) (search summary); [Anthropic engineering: Desktop Extensions](https://www.anthropic.com/engineering/desktop-extensions) (search summary)

**Google: Gemini and Antigravity**
- Antigravity terms update, announced Nov 30, 2026 and reported Dec 1:
  - "running the unmodified Antigravity harness through its supported interfaces is permitted" (third-party UIs, headless CLI, MCP servers).
  - Forbidden: using entitlements or credentials "such as OAuth tokens" directly in third-party software; repurposing the harness "to act as a raw model proxy"; "sharing, pooling, or reselling individual entitlements".
  - Penalty: suspension of Antigravity access with an appeal path; "no impact on your broader Google account."
  - Source: [MLQ.ai](https://mlq.ai/news/googles-new-antigravity-terms-limit-bans-to-the-app-not-google-accounts/) (secondary, relaying the terms)
- Developers reported mass suspensions from Feb 2026 when routing Antigravity or Gemini logins through OpenClaw or OpenCode. — [Google AI Developers Forum](https://discuss.ai.google.dev/t/urgent-mass-403-tos-bans-on-gemini-api-antigravity-for-open-source-cli-users-paid-tier/124508) (search summary)
- Google's FAQs point third-party agents to Gemini API keys. One report says the Gemini CLI stopped serving consumer plans on Jun 18, 2026, replaced by an Antigravity CLI. — [i10x](https://i10x.ai/news/google-account-bans-antigravity-third-party-agents-what-terms-allow) (secondary); [Wikipedia: Google Antigravity](https://en.wikipedia.org/wiki/Google_Antigravity) (search summary)

**Products that already "bring your own subscription"**
- **Raycast (Mac launcher, Sep 10, 2026):**
  - "You can now connect your Claude or ChatGPT account to any paid Raycast plan and use those models in AI Chat, Quick AI, and AI Commands… turning AI Chat into your single interface to get the most out of your subscriptions."
  - The manual: "Your subscription, API key, or hardware covers the LLM. Your Raycast plan covers the interface, context, integrations, tools, and execution layer around it."
  - It also offers API keys for OpenAI, Anthropic, Google or OpenRouter, plus Ollama local models.
  - Neither page says how the Claude connection works or whether Anthropic approved it.
  - Sources: [Raycast changelog 2.3](https://raycast.com/changelog/macos/2-3); [Raycast BYOAI manual](https://manual.raycast.com/ai/byoai); [Raycast blog](https://www.raycast.com/blog/changing-how-raycast-ai-is-priced) (search summary for the manual quote)
- **OpenAI's plan-usage partners:** Conductor, Warp, Notion and Vercel among commercial apps; OpenCode and OpenClaw among open-source. — [partner directory](https://learn.chatgpt.com/docs/sign-in-with-chatgpt)
- **Open-source Mac precedent:** "murmur", a "native macOS notetaker + HUD powered by your own Codex Subscription" via the Codex app-server, had 0 stars. — [GitHub](https://github.com/H0tP0cket/oblivion), via [competitors.md](competitors.md)

**Local fallbacks**
- Apple's on-device foundation model has "a context window of 4096 tokens per session", shared by input and output. — [Apple: managing the context window](https://developer.apple.com/documentation/foundationmodels/managing-the-context-window.md) (search summary)
- A developer blog says the framework gives "free, private, on-device AI inference — no API key, no cloud bill." I did not verify this against Apple's licence terms. — [DEV Community](https://dev.to/jovan_chan_9500711396d4e6/apple-foundation-models-for-developers-in-2026-on-device-swift-ai-xcode-263-agentic-coding-and-1gpa) (secondary)
- Raycast lets users "run models on your own machine through Ollama, with nothing leaving your computer." — [Raycast BYOAI](https://manual.raycast.com/ai/byoai)

### Inferences
**Terms matrix for a mass-market Cuey** (medium confidence; research, not legal advice **[get a lawyer]**):

| Path | What it is | Allowed? | Non-developer UX | Scale risk | Use it for |
|---|---|---|---|---|---|
| **A. Sign in with ChatGPT plan usage** | Cuey calls the Responses API with the user's OAuth token; usage comes from the user's Go/Plus/Pro allowance | **Yes, explicitly**, once approved. A paid closed-source app must join the waitlist. A free, locally run app's status is ambiguous; ask OpenAI | Best: browser sign-in, no install | Medium: shared allowance, Plus 5-hour window, feature gaps, OpenAI can change limits | **Primary path. Apply day 1.** |
| B. Drive Codex (app-server) under the user's ChatGPT login | Cuey talks to a locally installed Codex | Documented and endorsed for embedding | Poor: user must install Codex | Medium-low | Early adopters while A is pending |
| C. Cuey as an MCP server or desktop extension inside Claude Desktop | The user's own Claude app calls Cuey's tools | Yes: documented consumer feature | Good, but answers appear in Claude, not in Cuey's notch | Low terms risk; loses proactive in-meeting UX | **Compliant Claude path now** |
| D. Run the unmodified Claude Code binary under the user's login | What Cuey does today | Allowed on the legal page; "unless previously approved" on the Agent SDK page; "ordinary, individual usage" applies | Poor: a CLI install and terminal sign-in | **High**: enforcement "without prior notice" | Developers only |
| E. Anthropic approval for in-app Claude login | Raycast-style | Only with approval | Best | Depends on the deal | **Ask early** |
| F. Antigravity harness (Gemini) | Run the unmodified harness headless | Allowed (Nov 30, 2026 terms) | Poor: install needed | Medium | Later |
| G. User's own API key (OpenAI, Anthropic, Google, OpenRouter) | BYOK | Yes | Poor for non-developers; extra cost, except that Claude Max, Ultra and Team now include monthly API credits (Oct 7, 2026; Q1b) | Low | Power users, companies, heavy use ("pay the AI company directly") |
| H. Local model (Apple on-device, Ollama) | On-device inference | Yes | Good (Apple: nothing to install) | None; quality and 4K context limits | Dictation cleanup, short asks, offline privacy mode |
| **Never** | Extracting tokens, spoofing a harness, reverse-engineered "login with ChatGPT", pooling accounts | Prohibited by all three vendors | — | Account bans for users; existential for Cuey | — |

- **The contradiction to fix first** (high confidence). The founder says Cuey is "not for developers", but every integration it ships today (Claude Code, Cursor, Codex, Copilot, Gemini/Antigravity) is a developer tool that a typical ChatGPT Plus subscriber does not have. The mass-market version needs Path A for ChatGPT and Path C (plus E) for Claude. Until then, the honest description is "for people who already use AI coding tools."
- **Path A changes the investor answer** (medium-high confidence). Before Sep 29, 2026, "use your subscription in our app" meant grey-zone token reuse. Now OpenAI publicly invites it, with user-controlled caps. That is the best evidence that at least one lab *wants* subscriptions to power third-party apps. A Cuey listing in OpenAI's partner directory would also be distribution.
- **Path A does not make inference free** (high confidence). Cuey's usage draws down the same "Work and Codex allowance" the user already spends. Plus users reportedly share a five-hour window across all connected apps. Cuey must be thrifty: on-device transcription and speaker labels, local cleanup where possible, and short, targeted model calls.
- **Feature fit with Path A is unverified** (medium confidence). Text and streaming are fine. Whether plan-funded requests accept screenshots (images) or audio is not documented in what I read, and "computer use" is listed as unavailable. Cuey's on-device transcription avoids the audio question. Test screenshot input on day 1.
- **Open-sourcing changes eligibility** (medium confidence). OpenAI's docs grant plan usage to "open-source projects" without a waitlist. An open-source Cuey client, or an open-source core that does the AI calls, could qualify immediately and also strengthen the privacy claim, as Cline sold auditability ([fundable_strategy.md](fundable_strategy.md) Q2). Whether an open-source app with a paid Pro tier counts as a "paid app" needing the waitlist is unclear. Ask OpenAI in writing.
- **Anthropic is the binding constraint for "Claude users"** (medium confidence). The founder's thesis names Claude, and Claude's paid base more than doubled in 2026 (Q3). But no public, approved consumer path into a third-party app exists except MCP inside Claude Desktop. Raycast shows that an approval or partnership may exist (unverified). Request one through Anthropic sales early. A Menlo × Anthropic Anthology relationship could help (Q8).

### Gaps
- No primary source says how Raycast connects Claude accounts or whether Anthropic approved it. The same is true of OpenCode's claimed permission.
- OpenAI's eligibility for a *free, closed-source* desktop app distributed to the public is not stated. Review timelines for the waitlist are not published.
- Whether plan-usage requests accept image (screenshot) input, the exact Plus five-hour mechanics, and per-plan request limits come only from a secondary source or are undocumented.
- Whether the Claude desktop app's "Code" tab installs a `claude` binary that a third-party app may drive is unknown.
- I did not read Google's Antigravity terms text directly (secondary relay only) or Microsoft Copilot's consumer terms.

---

## Q1b. The founder's answer to platform risk ("done right, Cuey is good for OpenAI, Anthropic and Google"): what is confirmed, what other vendors offer, and whether Cuey really uses less AI per user

The founder's model, summarised from the coordinator's message (the founder's view, not verified fact):
- **How money flows today.** Wispr Flow, HeyClicky and Granola pay the AI company per request at API prices, plus cloud speech, and bury that cost and their margin in their own subscription.
- **How it flows with Cuey.** The user pays the AI company through the plan they already have. Cuey's own cost per user is near zero, because speech runs on the Mac and "soon typing" will too.
- **Why vendors gain:**
  - plans become worth more, which means more subscribers, upgrades and less churn;
  - users run more of the vendors' own agents (Claude Code, Codex);
  - usage stays metered.
- **The vendors' worry.** A flat $20 plan driven nonstop by another app can cost more than it earns.
- **Founder's history claim.** Anthropic cut off tools like OpenClaw in April 2026, saying subscriptions "weren't built for" that use, then reopened access in May 2026 with a separate metered Agent SDK credit.
- **Founder's policy:**
  - call AI only when the user asks;
  - show users their usage;
  - respect each vendor's limits;
  - offer an API-key option for heavy users and companies;
  - support several vendors (Claude, ChatGPT, Copilot) so that one rule change cannot kill Cuey.

### Takeaway
1. **The Anthropic history is half right.**
   - *Confirmed:* the Apr 4, 2026 cutoff, and the "weren't built for" quote from Boris Cherny, Anthropic's head of Claude Code, on X.
   - *Confirmed:* the May 13, 2026 announcement of a metered monthly "Agent SDK credit" for programmatic and third-party use, billed at API rates.
   - *Contradicted as current policy:* Anthropic **paused** that credit on Jun 15, 2026, before it took effect. Its help center says the Agent SDK, `claude -p` and "third-party app usage still draw from your subscription limits." The bar on third-party apps offering Claude login "unless previously approved" still stands.
   - *New and useful:* since Oct 7, 2026, Max, Ultra and Team plans include monthly **API credits** usable with an API key. That is a vendor-endorsed "pay the AI company directly" route.
2. **Other vendors.**
   - *OpenAI* has the most complete metered, approved path: Sign in with ChatGPT plan usage, with per-app caps and paid credits off by default (Q1).
   - *GitHub Copilot* has a documented SDK in public preview where "each prompt counts toward your premium request quota". It does not say whether a distributed consumer app may spend end users' quotas, and Copilot is a developer subscription.
   - *Google* has no sanctioned path for a third-party app to use a Google AI Pro or Ultra subscription; it points developers to API keys.
3. **Per-user usage.**
   - *Wispr:* "processes dictated audio in the cloud" for transcription, and the founder's claim holds.
   - *HeyClicky:* the claim is only partly supported. HeyClicky sends screenshots "when you ask for help" and only looks at the screen "when you ask it to". That is also on-demand; the policy does not say "every turn".
   - *Token cost:* a screenshot costs Claude 1,296–4,784 input tokens, so screen-asks are the expensive call wherever they run. Cuey's real saving is on-device speech (meetings and dictation), not on-demand calling as such.

### Cited Findings

**Anthropic, verified against press and Anthropic's own help center**
- **Apr 4, 2026 cutoff: confirmed.**
  - InfoWorld (Apr 6, 2026): the change "took effect April 4". Third-party harnesses like OpenClaw draw from "extra usage instead of from your subscription".
  - Subscribers received a one-time credit equal to their monthly price, redeemable by Apr 17, plus pre-purchase extra-usage bundles at up to 30% off.
  - Boris Cherny on X: "our subscriptions weren't built for the usage patterns of these third-party tools".
  - Sources: [InfoWorld](https://www.infoworld.com/article/4154435/anthropic-cuts-openclaw-access-from-claude-subscriptions-offers-credits-to-ease-transition.html); [The Next Web](https://thenextweb.com/news/anthropic-openclaw-claude-subscription-ban-cost) (search summary)
  - Cherny's announcement: "Starting tomorrow at 12pm PT, Claude subscriptions will no longer cover usage on third-party tools like OpenClaw." — [AIToolsReview](https://aitoolsreview.co.uk/insights/anthropic-blocks-openclaw-policy-shift) (secondary, Apr 11, 2026, updated Nov 2026)
  - **The quote is confirmed** (wording: "our/Anthropic's subscriptions weren't built for the usage patterns of these third-party tools").
- **May 13, 2026 metered credit: confirmed as announced.** VentureBeat (May 13, 2026), citing Anthropic's @ClaudeDevs account on X:
  - Monthly "Agent SDK" credits on top of subscriptions: Pro $20; Max 5x $100; Max 20x $200; Team Premium $100/seat; Enterprise Premium $200/seat.
  - The credits cover the Agent SDK, `claude -p`, GitHub Actions and third-party tools like OpenClaw. Interactive use stays on normal subscription limits.
  - Credits are "billed at API rates" and do not roll over. When they run out, programmatic use stops unless extra usage, at pay-as-you-go API rates, is enabled.
  - Lydia Hallie (Anthropic): "you don't pay extra. It's the same subscription, same price per month."
  - Cherny called third-party services "really hard for us to do sustainably."
  - "By June 15, the 'agentic' era for Claude subscribers will be a metered one."
  - Source: [VentureBeat](https://venturebeat.com/technology/anthropic-reinstates-openclaw-and-third-party-agent-usage-on-claude-subscriptions-with-a-catch)
- **Jun 15, 2026: the credit was paused, which contradicts the founder's account as current policy.**
  - Anthropic's help center: "We've paused the previously-announced changes to Claude Agent SDK usage. For now, nothing has changed: Claude Agent SDK, `claude -p`, and third-party app usage still draw from your subscription limits."
  - Oct 7, 2026: "Claude Max, Ultra, and Team plans now include monthly API credits." They cover "the Claude API, Claude Managed Agents, and the Claude Agent SDK and `claude -p` when you run them with an API key from your linked Claude Console organization."
  - Signed-in use "still draw[s] from your subscription limits". The page gives no credit amounts.
  - Source: [Claude Help: Agent SDK with your Claude plan](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)
  - Press reports of the pause: Anthropic is working to align the plan with usage patterns and gave no timeline; DevOps.com advises treating it as "delayed, not dead". — [The Decoder](https://the-decoder.com/anthropic-backs-off-unpopular-billing-overhaul-as-price-war-with-openai-looms/) (search summary); [DevOps.com](https://devops.com/anthropic-hits-pause-on-claude-agent-sdk-billing-change-for-now/) (search summary)
- **The login restriction is unchanged.** "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits for their products." — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview.md); see also the [legal page](https://code.claude.com/docs/en/legal-and-compliance) quoted in Q1.

**Other vendors' metered or approved paths**
- **OpenAI:**
  - Plan usage in third-party apps comes from "the included ChatGPT Work and Codex allowance".
  - Users set a per-app cap, and "An app limit is a cap - not a separate pool of usage".
  - Credits beyond the plan are "off by default".
  - Paid apps join a waitlist.
  - Sources: [OpenAI Help](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites); [OpenAI cookbook](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt)
- **GitHub Copilot:**
  - The Copilot SDK entered public preview on Apr 2, 2026. It "is available to all Copilot and non-Copilot subscribers", including Copilot Free for personal use and BYOK.
  - "Each prompt counts toward your premium request quota for Copilot subscribers."
  - The changelog does not address third-party apps spending end users' subscriptions.
  - Source: [GitHub changelog](https://blog.github.com/changelog/2026-04-02-copilot-sdk-in-public-preview/)
  - After premium requests run out, users fall back to a base model for the month, and unused requests do not carry over. — [GitHub Docs: premium requests](https://docs.github.com/en/billing/concepts/product-billing/github-copilot-premium-requests) (search summary)
- **Google:**
  - Developer-forum threads ask for, and do not find, an "official way for a third-party desktop app to use a user's Google AI Pro/Ultra subscription". Gemini API calls are billed through a Cloud project.
  - Google's Gemini CLI FAQ (as relayed) calls piggybacking on its OAuth login a terms violation and points to Vertex AI or AI Studio API keys.
  - Sources: [Google AI Developers Forum](https://discuss.ai.google.dev/t/question-official-way-for-a-third-party-desktop-app-to-use-a-users-google-ai-pro-ultra-subscription-with-gemini/199349) (search summary); [Google AI Developers Forum](https://discuss.ai.google.dev/t/gemini-subscription-access-for-third-party-apps-is-a-sanctioned-program-planned/175577) (search summary); [bringyoursubs](https://bringyoursubs.com/guides/can-i-use-my-gemini-subscription-in-other-apps) (secondary)
  - The Antigravity harness exception is in Q1.

**Per-user AI usage: what competitors send to the cloud**
- **Wispr Flow:**
  - "Wispr Flow processes dictated audio in the cloud to turn speech into text"; "Wispr Flow is a cloud service, not an on-premise deployment".
  - No offline mode is described.
  - With data sharing off, it keeps "only metadata, such as timing, word counts and the app or website used".
  - Source: [Wispr security FAQ](https://docs.wisprflow.ai/articles/3467817258-security-and-compliance-faq)
  - Privacy Mode is zero *retention*, not local processing: "your voice audio is processed for transcription and immediately discarded." — [Wispr docs](https://docs.wisprflow.ai/articles/6274675613-privacy-mode-data-retention) (search summary)
- **HeyClicky** (privacy policy, Nov 10, 2026):
  - Users share "screenshots and the content on your screen when you ask for help, along with what you type or dictate".
  - "heyclicky only looks at your screen when you ask it to"; screenshots are not stored on its servers, but "Our AI providers may keep them briefly".
  - Dictation uses "Cerebras, Groq and Deepgram", all cloud providers.
  - "Some requests go directly from the app to our AI providers, using short-lived access that we issue."
  - Locally, it runs "a few lightweight checks, like noticing when you're on a call".
  - The policy does **not** say whether a screenshot goes with every turn.
  - Source: [HeyClicky Privacy](https://heyclicky.com/privacy)
- **Token cost of a screenshot (Anthropic docs):**
  - "An image… costs ⌈width / 28⌉ × ⌈height / 28⌉ visual tokens."
  - A 1920×1080 screenshot is 1,560 tokens on standard-tier models and 2,691 on Claude 4.7+ high-resolution models; a 4K screen is up to 4,784; a 1000×1000 image is 1,296.
  - "High-resolution images can use up to roughly three times more visual tokens."
  - Source: [Claude docs: Vision](https://platform.claude.com/docs/en/build-with-claude/vision)
- **Cuey's own design:** it transcribes on the Mac and its audio and transcripts "don't go to Cuey's server or to a cloud AI" (founder description). Its privacy policy documents on-device transcription. — [Cuey Privacy](https://www.heycuey.com/privacy), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md)

### Inferences
**Claim-by-claim verdict** (medium-high confidence unless noted):

| Founder claim | Verdict | Evidence | How to say it to investors |
|---|---|---|---|
| Anthropic cut off OpenClaw-style tools in April 2026, saying subscriptions "weren't built for" that use | **Confirmed** | InfoWorld; Cherny on X | Accurate as stated |
| Anthropic reopened access in May 2026 with a separate metered Agent SDK credit | **Partly confirmed, now outdated.** Announced May 13 at API rates for Jun 15, then **paused** on Jun 15. Third-party app usage currently draws on subscription limits; the "unless previously approved" login bar remains | VentureBeat; Claude help center | "Anthropic has said subscriptions weren't built for third-party tools, tried a metered credit, and paused it. The rules are still moving, so we built for metered and approved paths from day one." |
| Competitors pay API prices plus cloud speech and bury it in their subscription | **Supported** for Wispr, Granola and HeyClicky (cloud AI and speech vendors named; Q2). Their actual per-request prices and any negotiated discounts are unknown | Q2 provider table; Wispr and HeyClicky docs | Fine, without asserting specific margins |
| Cuey's per-user cost is near zero | **Plausible.** Transcription is on-device; Cuey pays only for activation and relay servers (Q6). Unverified until the founder shows real cost data | Cuey Privacy | Show actual monthly server cost per active user in the data room |
| HeyClicky sends a screenshot per turn | **Not confirmed.** Policy says screenshots are sent "when you ask for help", which is also on-demand | HeyClicky Privacy | Drop "per turn". Say "screen-asks send a screenshot to a cloud model, wherever they run; Cuey does the same, but through your plan" |
| Wispr sends every dictation to the cloud | **Confirmed** for audio transcription | Wispr security FAQ | Accurate. Cuey's contrast holds *only* if its own dictation cleanup is local or very light; otherwise each dictation becomes a plan request |
| Cuey is "friendlier" to vendors' plans | **Directionally right for speech, weak for screen-asks.** Meetings and dictation transcription never touch the plan. A recap of a one-hour meeting is one text request. Screen-asks cost the same tokens in Cuey as in HeyClicky | Anthropic vision docs; architecture | "The heavy, continuous work (listening, transcribing, speaker labels) runs on your Mac. Your AI is only called when you ask, and we show you every call." |
| Cuey is good for the vendors (more valuable plans, upgrades, metered usage) | **Plausible for OpenAI, which built a program for exactly this. Unproven for Anthropic and Google**, whose public actions point the other way for consumer plans. Low-medium confidence | SIWC docs; Anthropic and Google restrictions | Frame as a hypothesis backed by usage data: "x% of our users upgraded their ChatGPT plan"; "median Cuey usage is y% of a Plus allowance" |

- **Rough per-user usage arithmetic** (low-medium confidence; illustrative assumptions, not measured).
  - *Assumptions:* a typical Cuey user makes 10 screen-asks a day with one screenshot each (about 1,500–2,700 input tokens each), 5 meeting recaps a week (about 9,000 words, roughly 12,000 tokens for an hour), and 50 dictations a day at about 40 words each.
  - *If dictation cleanup is local:* daily plan usage is about 25–35K input tokens, mostly screenshots, spread over about 10–12 requests.
  - *If each dictation is cleaned up by the user's plan:* request count rises about fivefold to around 60 a day, which is what would trip a Plus five-hour window.
  - **Design consequence** (high confidence): do dictation cleanup on-device (Apple's on-device model or a local model) and keep cloud calls to explicit asks and recaps. The founder's "soon typing locally too" is therefore not a nice-to-have; it is what makes the vendor-friendly claim true.
  - These numbers rest on assumed speaking rates and usage; replace them with telemetry before quoting them.
- **The best "pay the AI company directly" phrasing is now concrete** (medium-high confidence). Offer an API-key mode with this copy: *"Heavy user or company? Connect an API key and pay OpenAI or Anthropic directly at their price, not through an app's markup."* For Claude Max, Ultra and Team subscribers, add: *"Your plan's included monthly API credits are used first."* This is accurate under Anthropic's Oct 7, 2026 help-center note. Cuey never handles or resells usage, so it is consistent with "may not pay for, resell, or intermediate Claude usage" on the legal page.
- **Multi-vendor is real insurance, but uneven** (medium confidence):
  - OpenAI is the only lab with a consumer plan-usage program.
  - Copilot's SDK is metered per premium request but aimed at developers, and is silent on distributed apps.
  - Google has no subscription path, so Gemini users need API keys.
  - In practice, "several vendors" means ChatGPT (plan) + Claude (in-Claude extension, approval request, or API key with included credits) + any lab via API key + local models.
  - Say this accurately rather than "works with your Gemini/Copilot subscription".
- **How the founder's policy maps onto vendor rules** (medium-high confidence). Each element answers a documented vendor concern:

| Founder policy | Vendor concern it answers |
|---|---|
| "AI only on demand" | Anthropic: limits "assume ordinary, individual usage" |
| "Show users their usage" | OpenAI's per-app caps; 429 limit errors |
| "Respect limits" | OpenAI's "app limit is a cap" |
| "API key for heavy use" | Anthropic's metered direction and the Oct 7 API credits |

  Publish these as a one-page "Fair use of your AI plan" policy. It is cheap, and it is exactly the artefact a vendor partnership team or Anthology partner would want to see.

### Gaps
- No Anthropic primary source (help center or blog) for the May 13 announcement itself was retrieved. It is confirmed through VentureBeat's report of Anthropic's X posts, and the Jun 15 help-center update refers back to it.
- It is unclear whether the Apr 4 OpenClaw cutoff was effectively reversed by the Jun 15 note that "third-party app usage still draw[s] from your subscription limits", or whether that phrase covers only apps running Anthropic's own binary or SDK. Ask Anthropic.
- The amounts of the Oct 7 monthly API credits by plan were not found.
- No public data on HeyClicky's or Wispr's per-user inference cost, or whether HeyClicky attaches a screenshot to follow-up turns.
- GitHub's terms for third-party consumer apps using end users' Copilot quotas were not found. Microsoft 365 Copilot (consumer) has no comparable SDK path in what I read.
- No public statement from any lab that bring-your-own-subscription apps increase subscriptions or reduce churn. The "good for vendors" claim is the founder's hypothesis, testable only with Cuey's own data (e.g., plan upgrades among users).

---

## Q2. "Stop paying for the same AI twice": which models the paid desktop-AI tools use, what they cost, and a stacked-subscription comparison (founder's clarification)

### Takeaway
The founder's claim holds for the *language-model* layer of the leading add-ons:
- **HeyClicky:** OpenAI, Anthropic and Google, plus Cerebras, Groq and Deepgram for dictation.
- **Wispr Flow:** OpenAI, Anthropic, Cerebras, Baseten and Fireworks, plus fine-tuned Llama models and its own new "Canto" model.
- **Granola:** OpenAI and Anthropic, plus Deepgram and AssemblyAI for transcription.
- **Raycast:** resells models from "all leading providers" and now also accepts the user's own Claude or ChatGPT account.

The claim is weaker for speech recognition. Wispr and Granola use specialist speech-to-text vendors, and Wispr is building its own model, which Cuey would replace with on-device transcription, not with the user's ChatGPT.

At list prices, a prosumer paying for ChatGPT Plus plus Wispr Flow, Granola and HeyClicky spends about **$69 a month**. The same person with Plus plus an $8 Cuey Pro would spend about **$28**, roughly 60% less. The caveat is that each add-on also offers things Cuey does not (mobile apps, Windows, team sharing, background agents).

### Cited Findings

**AI providers named by the tools themselves**

| Tool | What it does | AI and speech providers it names | Source |
|---|---|---|---|
| HeyClicky | Hotkey screen assistant that draws on your screen; "heyclicky agent" runs tasks | "AI: OpenAI, Anthropic and Google, to understand your requests and respond"; "Cerebras, Groq and Deepgram for dictation." "Our AI providers… don't train their models on it." It notices "when you're on a call so it doesn't interrupt you." Policy updated Nov 10, 2026 | [HeyClicky Privacy](https://heyclicky.com/privacy) |
| Wispr Flow | Dictation into any app; now a notetaker | Subprocessor page (Mar 6, 2026): OpenAI, Anthropic, Cerebras, Baseten and Fireworks AI for text processing. Baseten says Wispr fine-tunes open-source Llama models. In Aug 2026 Wispr launched its own model, Canto, to cut error rates "from 30% to less than 10%" | [Wispr docs](https://docs.wisprflow.ai/articles/5375461355-subprocessors-third-party-security) (search summary); [Baseten case study](https://www.baseten.co/resources/customers/wispr-flow/) (search summary); [TechCrunch, Aug 17 2026](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/) |
| Granola | Bot-free meeting notes | "transcription providers (like Deepgram and Assembly) and AI providers (like OpenAI and Anthropic) to summarize your meeting" | [Granola security](https://granola.ai/security) (search summary) |
| Raycast AI | Launcher with AI chat and commands | Includes models such as Claude Sonnet 5, GPT-5.6 Terra and frontier tiers; BYO Claude/ChatGPT account, API key or Ollama | [Raycast blog, Sep 10 2026](https://www.raycast.com/blog/changing-how-raycast-ai-is-priced) |
| Superwhisper | Dictation | Local Whisper models free; Pro adds Superwhisper cloud models and optional BYO keys | [Superwhisper docs](https://superwhisper.com/docs/billing/plans.md) (search summary); [Voibe](https://www.getvoibe.com/resources/superwhisper-pricing/) (secondary) |
| Cluely | Meeting/screen overlay | Pricing page says only "Unlimited access to latest AI models"; no providers named | [Cluely pricing](https://cluely.com/pricing) |
| Otter | Meeting notes | Providers not verified this session | — |

**Prices, read 2026-12-04 unless noted** (monthly; annual equivalent in brackets)

| Product | Free tier | Paid tiers | Source |
|---|---|---|---|
| ChatGPT | Free | Go $8; Plus $20 (no annual billing); Pro $100 / $200 / $500 | [MacRumors, Jan 16 2026](https://www.macrumors.com/2026/01/16/chatgpt-go-now-available-worldwide/) (search summary); [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) (Pro 100/200/500) |
| Claude | Free | Pro $20 ($17); Max $100; Ultra $200 (Max 5x/20x renamed Oct 30, 2026) | [BuildMVPFast](https://www.buildmvpfast.com/blog/claude-max-plan-changes-ultra-5-hour-limit-2026) (secondary); [tech-insider](https://tech-insider.org/claude-pro-vs-max-vs-ultra-plans-opus-5-5-api-credits-2026/) (secondary) |
| HeyClicky | Free: "limited daily usage", 2 connected apps | Pro $20 ($16); Max $100 ($80) | [heyclicky.com](https://heyclicky.com) |
| Wispr Flow | Free | Pro $15 ($12); Growth $23–33/seat | [Wispr pricing](https://wisprflow.ai/pricing), via [competitors.md](competitors.md) |
| Granola | Basic $0 (30-day history) | Business $14/user ("individuals or small teams"); Enterprise $35 | [Granola pricing](https://www.granola.ai/pricing) |
| Otter | Basic | Pro $16.99 ($8.49 promo); Business $30 | [Otter pricing](https://otter.ai/pricing), via [competitors.md](competitors.md) |
| Cluely | Starter | Pro $66.99 regular / $24.99 holiday sale; Pro + Undetectability $499.99 / $129.99 | [Cluely pricing](https://cluely.com/pricing) |
| Superwhisper | Free (local) | Pro $8.49; lifetime $249.99 | [Voibe](https://www.getvoibe.com/resources/superwhisper-pricing/) (secondary; one blog claims a higher lifetime price) |
| Raycast | Free | Pro $10 (500 credits); Pro+ $20; Max $50 | [Raycast blog](https://www.raycast.com/blog/changing-how-raycast-ai-is-priced) |

**Inference cost is a real burden for add-ons that resell models**
- Raycast, Sep 10, 2026: "The cost of supporting these workflows has increased, while our subscription prices haven't" and "we can't subsidize it the way the big model labs can, and it leaves less money for building Raycast itself." It moved to credits; from Dec 17, 2026, "When your credits reach 0, Raycast AI stops." — [Raycast blog](https://www.raycast.com/blog/changing-how-raycast-ai-is-priced); [AlternativeTo](https://alternativeto.net/news/2026/9/raycast-shifts-ai-plans-to-credits-and-adds-max-for-heavy-use/) (search summary)
- Bessemer (Feb 2026): AI apps run "50-60% gross margins vs. 80-90% for SaaS." — [BVP](https://www.bvp.com/atlas/the-ai-pricing-and-monetization-playbook), via [fundable_strategy.md](fundable_strategy.md)
- Cline: "inference cannot be the business model." — [Cline blog](https://cline.bot/blog/cline-raises-32m-series-a-and-seed-funding-building-the-open-source-ai-coding-agent-that-enterprises-trust), via [fundable_strategy.md](fundable_strategy.md)

### Inferences
**Stacked-subscription comparison** (arithmetic on the list prices above; the Cuey price is a proposal; illustrative, medium confidence):

| Persona | Today's stack (monthly list) | Monthly total | Plan + Cuey | Monthly total | Saving |
|---|---|---|---|---|---|
| Prosumer, monthly billing | ChatGPT Plus $20 + Wispr Pro $15 + Granola Business $14 + HeyClicky Pro $20 | **$69** ($828/yr) | Plus $20 + Cuey Pro $8 | **$28** ($336/yr) | $41/mo (−59%) |
| Same, annual billing where offered | $20 + $12 + $14 + $16 | $62 | $20 + Cuey annual ≈ $6.60 ($79/yr) | ≈ $26.60 | ≈ $35/mo |
| Meeting-copilot user | Plus $20 + Otter Pro $16.99 + Cluely Pro $24.99 (sale) + Wispr $15 | $76.98 (sale); $118.98 at Cluely's regular price | Plus $20 + Cuey Pro $8 | $28 | $49–91/mo |
| Heavy Claude user | Claude Max $100 + Wispr $15 + Granola $14 + HeyClicky Max $100 | $229 | Max $100 + Cuey Pro $8 | $108 | $121/mo, but heavy screen-asks now draw on the Claude plan's limits |
| Budget user | ChatGPT Go $8 + Superwhisper Pro $8.49 + Granola Basic $0 | $16.49 | Go $8 + Cuey Free $0 | $8 | $8.49/mo |

- **Where the claim is strong** (medium-high confidence). For screen Q&A (HeyClicky), meeting summaries and chat (Granola, Cluely) and dictation clean-up (Wispr's LLM pass), the add-on is reselling the same frontier models the user already pays OpenAI or Anthropic for.
- **Where it is weaker** (medium confidence). Speech recognition (Deepgram, AssemblyAI, Wispr's Canto) is specialised. Cuey replaces it with on-device models, so Cuey must *match* their accuracy, not just route to ChatGPT. Wispr's 2026 quality complaints (TechCrunch) show users notice.
- **Honest caveats for the pitch** (high confidence):
  1. The user's plan is not unlimited. Cuey's calls share the Plus allowance and its five-hour window.
  2. Each add-on has things Cuey lacks: mobile and Windows (Wispr, HeyClicky), team notes (Granola), agents (HeyClicky).
  3. Many users stay on free tiers (Granola Basic, Wispr Free), so the "saving" applies only to people who actually pay for add-ons. How many do is unknown (Gaps).
- **A measurable proof point** (medium-high confidence). Track "add-on subscriptions cancelled" and "$ saved per paying user". If true, this is a sharper consumer metric than WAU alone, and it is the founder's thesis made falsifiable.

### Gaps
- Otter's and Cluely's model providers were not verified.
- No public data on how many ChatGPT or Claude subscribers also pay for one or more desktop AI add-ons. The stack personas are illustrative, not measured.
- Superwhisper's current lifetime price and whether BYO keys apply to it conflict across secondary sources.

---

## Q3. Market: how many people pay for ChatGPT, Claude and Gemini, how many use desktop apps, and what surveys say about AI at work, in meetings and on laptops

### Takeaway
The paying base is large and growing:
- **ChatGPT:** more than 100M paying subscribers and 1.2B weekly users (Dec 2, 2026; includes business plans). It had 50M consumer subscribers in Feb 2026.
- **Claude:** paid subscriptions "more than doubled" in early 2026, but there is no absolute count.
- **Gemini:** passed 1B monthly users (Q3 2026); its paid count is undisclosed.

At work, 32% of US employees use AI a few times a week or more and 16% daily (Gallup, Aug 2026). Workers widely use *personal* AI accounts for work, which supports "bring your own AI" demand but collides with employer policy. I found no public count of desktop-app or Mac users, so Cuey's Mac-only reachable market cannot be sourced; that is the biggest sizing gap.

### Cited Findings
- **ChatGPT:**
  - "more than 100 million paying subscribers and 1.2 billion weekly active users" (OpenAI via TechCrunch, Dec 2, 2026).
  - The Feb 27, 2026 figures were 900M weekly users and 50M consumer subscribers.
  - The new count includes business plans, and the 1.2B may include products beyond ChatGPT.
  - Sources: [FourWeekMBA](https://fourweekmba.com/ai-chatgpt-tops-100m-paying-subscribers-double-februarys-50m/) (search summary); [Archyde](https://www.archyde.com/openai-says-chatgpt-paid-users-surpass-100-million-roughly-doubling-since-february/) (search summary)
- **Claude:**
  - A spokesperson told TechCrunch "Claude paid subscriptions have more than doubled this year".
  - Most new subscribers chose Pro at $20.
  - The growth analysis came from card data covering about 28M US consumers (Indagari).
  - An aggregator's 11.8M figure is unverified.
  - Sources: [TechCrunch, Mar 28 2026](https://techcrunch.com/2026/03/28/anthropics-claude-popularity-with-paying-consumers-is-skyrocketing/) (search summary); [presenc.ai](https://presenc.ai/research/claude-usage-statistics) (unverified)
- **Gemini:** 950M monthly users (Jul 2026), then "1B+" (Q3 2026, Oct 28). No paid AI Pro/Ultra counts are disclosed. — [TechCrunch, Jul 23 2026](https://techcrunch.com/2026/07/23/google-closes-in-on-another-billion-user-product-with-gemini/) (search summary); [PPC Land](https://ppc.land/gemini-app-gains-350m-users-in-a-year-to-pass-1bn-alphabet-says/) (search summary)
- **Desktop apps:**
  - The new ChatGPT desktop app combining Chat, Work and Codex launched globally for macOS and Windows on Jul 9, 2026. — [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
  - Claude's Mac Quick Entry is available on every plan. — [Claude Help](https://support.claude.com/en/articles/12626668-use-quick-entry-with-claude-desktop-on-mac)
  - a16z's Top 100 notes that desktop apps are missing from its web and mobile rankings. — [a16z Top 100, 7th edition](https://a16z.com/100-gen-ai-apps-7/) (search summary)
  - No usage-share or Mac-user figures were found.
- **AI at work (Gallup Q3 2026, fielded Aug 5–19, n=21,648):** 53% of US employees use AI at least a few times a year, 32% "frequently" (a few times a week or more) and 16% daily. Q1 2026 was 28% and 13%. — [Gallup AI indicator](https://www.gallup.com/699797/indicator-artificial-intelligence.aspx) (search summary)
- **Personal AI at work:**
  - Gartner (Q1 2026, 12,004 respondents in 40 countries): 88% of employees with an employer-provided AI tool also use a personal one for work.
  - Verizon 2026 DBIR telemetry: 67% of AI users access it through personal, unsanctioned accounts on corporate devices.
  - Sources: both via [Deel](https://www.deel.com/deel-works/shadow-ai-workplace) (search summary)
  - PagerDuty (1,250 office workers, Apr 2026): 89% of workers who use AI at work started in their personal lives. — [PagerDuty](https://www.pagerduty.com/fr/blog/ai/shadow-ai-workplace-survey-2026/) (search summary)
- **Meetings:**
  - Microsoft 365 telemetry: workers are interrupted about every two minutes (275 times a day). Teams meetings are up about 3x since 2020. The top quartile spends about 7.5 hours a week in calls. — [Microsoft Work Trend Index 2025](https://microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday) (search summary)
  - 33.4% of employed US adults say an AI notetaker has been in their meetings (Jul 2026, n=500). — [Stacker](https://stacker.com/stories/business-economy/ai-notetakers-have-sat-1-3-us-workers-meetings-only-third-say-they-were), via [fundable_strategy.md](fundable_strategy.md)
  - Otter has had "40M users to date" and crossed $100M ARR in 2025. — [TechCrunch](https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/), via [competitors.md](competitors.md)

### Inferences
- **Market framing for a deck** (medium confidence). Lead with the base already paying a lab: 100M+ ChatGPT subscribers plus Claude's doubling. Then show the share who also pay for an add-on, measured by Cuey's own onboarding survey. Investors discount top-down totals; a bottoms-up line such as "x% of our signups pay for 2+ AI subscriptions" is more persuasive.
- **Illustrative sizing** (low confidence; both inputs are assumptions, not sourced). If 10M of today's paying subscribers work on Macs and 2% pay Cuey $8 a month, that is about $19M ARR. Present it only as arithmetic. The real number to show is the conversion rate.
- **Mac-only is a real ceiling** (medium confidence). HeyClicky ships Mac and Windows; Wispr ships Mac, Windows, iOS and Android. Investors will ask about Windows. Answer with Mac-first focus plus Windows as a use of funds.
- **Shadow AI cuts both ways** (medium confidence). It proves people bring personal AI to work, which is Cuey's thesis. But meeting capture on a work laptop is exactly what employers are starting to restrict ([legal_and_diligence_risks.md](legal_and_diligence_risks.md) §1). Lead with individual professionals, founders and freelancers who control their own tools.

### Gaps
- No source gives the Mac share of paying ChatGPT or Claude subscribers, or desktop-app usage counts.
- Claude's absolute subscriber count and Google AI Pro/Ultra counts are not public.
- No 2026 survey specifically measures AI use *during* meetings by individuals.

---

## Q4. Funded consumer/prosumer desktop-AI comparables 2024–2026: who backed them, at what stage, on what signal, and how they grew

### Takeaway
Three growth patterns recur:
- **Investor-insider word of mouth:** Granola, Wispr.
- **Viral short-form demos and controversy:** HeyClicky on Instagram; Cluely on X.
- **Build-in-public momentum:** a16z's Bryan Kim says "momentum is the moat."

The closest analog is **HeyClicky**: YC Spring 2026 (Aaron Epstein primary partner), Founders Inc and Pioneer Fund. It was "4-weeks old" and "gone super viral on Instagram" at YC, now claims 80,000+ users, and charges $20/$100 for cloud AI from OpenAI, Anthropic and Google. That is Cuey's foil: same audience and job, but HeyClicky pays for inference. At growth stage, Granola ($1.5B) and Wispr ($2B) prove this category produces big outcomes. Limitless/Rewind's sale to Meta shows always-on capture can end in absorption.

### Cited Findings

| Company | What | Backers and stage | Signal at raise | Growth channel | Source |
|---|---|---|---|---|---|
| **HeyClicky** (Humansongs, Inc.) | Mac and Windows assistant by your cursor; screen-aware voice; draws on screen; spawns agents; quiet on calls | YC Spring 2026 (primary partner Aaron Epstein); Founders Inc; Pioneer Fund. Amount reported as $500K (FundUp) or $125K (Dealroom), unconfirmed | YC page: "4-weeks old", "gone super viral on Instagram", users include "children making games", founders, doctors and creators. Site: "80,000+ happy users" | Instagram virality; posts shown on its site from Greg Brockman, Lenny Rachitsky, Josh Pigford and Aaron Epstein | [YC](https://www.ycombinator.com/companies/heyclicky); [heyclicky.com](https://heyclicky.com); [Founders Inc](https://f.inc/portfolio/heyclicky/) (search summary); [FundUp](https://fundup.ai/recently-funded-startups/company/5309ad373b27a7a60590bc5ff3601540ae09bcab64edee323ff1157827bee815/heyclicky) (search summary) |
| **Wispr Flow** | Dictation in any app; notetaker (2026) | $30M A led by Menlo (Jun 2025; Matt Kraning to the board; NEA, 8VC); $25M led by Notable (Nov 2025); $280M B led by Menlo at $2B (Aug 2026); $361M total | User base growing "50% month-over-month" (Jun 2025); ">30% of users have a nontechnical background"; 104 languages | "every single tier one venture fund in the valley uses Wispr Flow" (CEO); founder-onboarded influential users | [TechCrunch, Jun 2025](https://techcrunch.com/2025/06/24/wispr-flow-raises-30m-from-menlo-ventures-for-its-ai-powered-dictation-app/); [TechCrunch, Aug 2026](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/); [Postbeam](https://www.postbeam.ai/blog/how-wisprflow-grows) (secondary) |
| **Granola** | Bot-free meeting notes | AI Grant; Betaworks among seed investors; $20M (Oct 2024); $43M B led by NFDG (May 2025); $125M C led by Index and Kleiner Perkins at $1.5B (Mar 2026) | "10% every week since launch" | "VCs love using" it; investor and founder word of mouth | [TechCrunch, May 2025](https://techcrunch.com/2025/05/14/ai-note-taking-app-granola-raises-43m-at-250m-valuation-launches-collaborative-features); [TechCrunch, Oct 2024](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m); [TechCrunch, Mar 2026](https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/), via [competitors.md](competitors.md) |
| **Cluely** | "Undetectable" screen and audio overlay | $5.3M seed co-led by Abstract and Susa; $15M A led by a16z (Bryan Kim), Jun 2025 | Viral launch; claimed $7M ARR, which the CEO admitted in Mar 2026 was false | Controversy marketing on X ("cheat on everything") | [TechCrunch, Jun 2025](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/); [TechCrunch, Mar 5 2026](https://techcrunch.com/2026/03/05/cluely-ceo-roy-lee-admits-to-publicly-lying-about-revenue-numbers-last-year/) (search summary) |
| **Highlight AI** | Contextual desktop assistant (spun out of Medal) | $10M seed led by General Catalyst (Valor, SV Angel, Conviction Embed), Oct 2024; $40M A led by Khosla (Mar 24, 2026; General Catalyst, Valor, 359 Capital) | Medal founders' track record | — | [TechCrunch, Oct 2024](https://techcrunch.com/2024/10/22/desktop-ai-assistant-app-highlight-spins-out-of-medal-with-10m-in-funding) (search summary); [BusinessWire](https://www.businesswire.com/news/home/20260324500318/en) (search summary) |
| **Raycast** | Mac launcher with AI; BYO subscription since Sep 2026 | $15M A led by Accel and Coatue; $30M B led by Atomico (Sep 2024; Accel, Coatue, YC) | Mac power-user base | Power-user word of mouth, extension store | [TechCrunch](https://techcrunch.com/2024/09/25/raycast-raises-30m-to-bring-its-mac-productivity-app-to-windows-and-ios) (search summary); [Raycast blog](https://raycast.com/blog/series-a) (search summary) |
| **Limitless (formerly Rewind)** | Desktop memory app, then pendant | Acquired by Meta (Dec 2025). The Rewind desktop app and desktop recording were wound down | — | — | [TechCrunch, Dec 5 2025](https://www.techcrunch.com/2025/12/05/meta-acquires-ai-device-startup-limitless/) (search summary) |
| **OpenWhispr** | Open-source notetaker and dictation | a16z speedrun SR007 | "10,00+ [sic] daily active users… 30% MoM… $120K+ ARR" | Open source | [speedrun](https://speedrun.a16z.com/companies/openwhispr), via [fundraising_mechanics.md](fundraising_mechanics.md) |
| **Willow** | Voice keyboard (Mac, iOS) | YC X25 (pivot); BoxGroup-led seed of about $4.2–4.5M | Pivoted after acceptance | — | [TechCrunch](https://techcrunch.com/2025/11/12/willows-voice-keyboard-lets-you-type-across-all-your-ios-apps-and-actually-edit-what-you-said); [Dealroom](https://dealroom.co/news/146403-willow-voice-raises-4-2m-seed-to-turn-voice-into-a-computer-interface/) (search summary), via [competitors.md](competitors.md) |
| **Otter** | Meeting notes | $320M from General Catalyst's Customer Value Fund (non-dilutive, Oct 2026) | $100M+ ARR (2025); 40M users to date | — | [TechCrunch](https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/), via [competitors.md](competitors.md) |
| **Yaven, Heard** | Mac-notch AI teammates; voice interface for agents | Betaworks Camp Fall '26 | — | — | [Betaworks](https://www.betaworks.com/writing/meet-the-nine-companies-building-for-the-new-agentic-economy), via [other_programs.md](other_programs.md) |

- **Other names:**
  - Sana: a tech.eu listing headline reads "Workday to acquire Sana for $1.1 billion"; no detail was retrieved. — [tech.eu](https://tech.eu/tag/accel/) (search summary)
  - Superwhisper: no funding found.
  - Perplexity desktop products: no 2026 results found.
- **What investors say about this category:**
  - Bryan Kim (a16z, Jun 11, 2025): "How do you build a moat in consumer AI? Right now, sorry to say, there is none." "what matters is velocity: how fast you can launch, gain traction, and seize mindshare." "Paid acquisition and SEO… rarely create lasting retention anymore." Build-in-public posts are "endorsements of the product by people with credibility." — [a16z: Momentum is the moat](https://a16z.com/momentum-as-ai-moat/)
  - Olivia Moore (a16z, Oct 9, 2026): "Almost all of what we think of as consumer AI, I would argue, is prosumer AI." Companies like Gamma, ElevenLabs and Cursor "start as consumer and within 18 months become majority-enterprise businesses." — [TechCrunch](https://techcrunch.com/2026/10/09/a16zs-olivia-moore-on-the-state-of-consumer-ai/)
  - Anish Acharya (a16z, Jan 8, 2026): "a bad assumption is that the apps layer will be subsumed by models." Apps win in "domains that benefit from being multi-model". — [a16z: Notes on AI apps in 2026](https://a16z.com/notes-on-ai-apps-in-2026/)
- **Acceptance patterns:**
  - Consumer companies have the lowest share of domain-expert founders (31%) in the YC sample.
  - The fastest-revenue 2025 YC companies were consumer and crypto, for example RealRoots and Pingo.
  - Source: [Accelerator startups 2024 to 2026.md](../../reports/Accelerator%20startups%202024%20to%202026.md)

### Inferences
- **Pattern for Cuey** (medium confidence). At pre-seed in this slice, the signals that worked were:
  - (1) visible virality or a fast user curve within weeks (HeyClicky, Cluely);
  - (2) usage by investors themselves (Granola, Wispr);
  - (3) open-source DAU plus early revenue (OpenWhispr).

  A solo founder with no traction needs (1) or (2) within 60 days to be competitive. YC accepted HeyClicky at four weeks old on Instagram pull, but its founder already had an audience. With zero users and no audience (founder update), (2) is the realistic route, through founder-led onboarding of investors, founders and operators (Granola, Wispr). Q11 sets out the evidence on how fast each comparable got its first users.
- **HeyClicky is Cuey's foil and the "why not them?" question** (high confidence). Cuey's answer has three parts:
  - (a) zero inference cost, so a cheaper, unmetered free tier;
  - (b) on-device meeting capture, which HeyClicky explicitly avoids ("doesn't interrupt you" on calls);
  - (c) it uses the plan the user already pays for.

  HeyClicky could add "connect your ChatGPT" through the same OpenAI program at any time, so the gap is execution speed, not a moat.
- **Exits are real but include absorption** (medium confidence). Granola and Wispr show this category can reach $1.5–2B. Limitless/Rewind to Meta, Conductor to Meta and HumanLayer to Factory ([cuey_pattern_match.md](cuey_pattern_match.md)) show many end as team acquisitions.

### Gaps
- HeyClicky's revenue, paid conversion and exact round size are not public. Founder identity beyond "Farza" on its site was not confirmed from a primary source.
- Superwhisper's funding, Cluely's real 2026 revenue and Highlight's usage were not found.
- No pre-seed consumer desktop-AI company disclosed D30 retention.

---

## Q5. Platform competition: what ChatGPT, Claude, Gemini, Microsoft, Apple and the meeting platforms already do, and the gaps a cross-vendor on-device layer fills

### Takeaway
The labs have moved fast onto the Mac:
- **ChatGPT desktop:** Record (Plus, 2025); a Meetings plugin (Sep 29, 2026, **Pro and Business only**); Live Dictation (Nov 18, 2026, **inside ChatGPT**); Voice (Jul 2026); Work with local files and desktop apps (Jul 2026); Computer History (Aug 2026, Pro and above).
- **Claude Desktop:** Quick Entry with screenshots, window sharing and Caps Lock dictation **into Claude** (all plans); Claude Meetings, a participant bot on Google Meet for Team and Enterprise.
- **Apple:** macOS 27 gives Siri on-screen awareness and Call Context.

The remaining gaps are narrower than a year ago but real:
1. dictation that types into *any* app using the user's own AI;
2. bot-free meeting capture across Zoom, Meet, Teams and Slack for **Plus and Claude Pro** users;
3. on-device audio with no cloud transcription;
4. one layer across ChatGPT, Claude and local models.

### Cited Findings

**OpenAI (ChatGPT desktop)**
- Record mode reached ChatGPT Plus on macOS in Jul 2025. It captures microphone and system audio, has a 120-minute limit, and deletes the audio after transcription. — [MacRumors](https://www.macrumors.com/2025/07/17/chatgpt-plus-gets-record-mode-macos/) (search summary)
- 2026 release notes:
  - Jul 9: the new desktop app (Chat, Work, Codex) launched for macOS and Windows; "On desktop, Work can use local files and desktop apps with your permission."
  - Jul 23: Voice in Work and Codex on desktop.
  - Aug 13: Computer History, "off by default", for Pro, Business and Enterprise.
  - Sep 29: **Meetings plugin** "in beta in the ChatGPT desktop app on macOS to Pro and Business users."
  - Nov 18: Live Dictation on all plans, in ChatGPT.
  - Atlas browser retired Aug 9.
  - Source: [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- A claim of "Appshots" screen context in desktop voice is unverified. — [Fello AI](https://felloai.com/chatgpt-mac-app-update/) (single secondary source)

**Anthropic (Claude Desktop)**
- Quick Entry (updated Nov 2, 2026): double-tap Option "from any app"; "Capture screenshots or click application windows"; "Press Caps Lock to dictate your message to Claude." Available on "Free, Pro, Max, Ultra, Team, and Enterprise plans." Dictated text "is sent to Claude as part of your message." — [Claude Help: Quick Entry](https://support.claude.com/en/articles/12626668-use-quick-entry-with-claude-desktop-on-mac)
- Claude Meetings beta (Nov 12, 2026): joins Google Meet as a participant and announces itself; Team and Enterprise only; free until Feb 10, 2027. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings), via [fundable_strategy.md](fundable_strategy.md)
- Claude Code has hold-to-talk voice dictation. — [Claude Code docs](https://code.claude.com/docs/en/voice-dictation), via [fundable_strategy.md](fundable_strategy.md)

**Google, Microsoft, Apple, video platforms**
- The Gemini app passed 1B monthly users (Q3 2026). — [PPC Land](https://ppc.land/gemini-app-gains-350m-users-in-a-year-to-pass-1bn-alphabet-says/) (search summary)
- Ask Gemini in Meet shows a consent banner and is on for Business and Enterprise tiers. — [Workspace Updates](https://workspaceupdates.googleblog.com/2025/09/ask-gemini-in-google-meet.html), via [fundable_strategy.md](fundable_strategy.md)
- Microsoft Teams Facilitator "answers questions" and needs a Microsoft 365 Copilot licence. — [Microsoft support](https://support.microsoft.com/en-us/office/facilitator-in-microsoft-teams-meetings-37657f91-39b5-40eb-9421-45141e3ce9f6), via [fundable_strategy.md](fundable_strategy.md)
- Zoom AI Companion 3.0 is $10 a month standalone. — [SiliconANGLE](https://siliconangle.com/2025/12/15/zoom-rolls-ai-companion-3-0-browser-access-agentic-automation/), via [fundable_strategy.md](fundable_strategy.md)
- macOS 27:
  - Siri can "understand your screen".
  - "Call Context" surfaces relevant information from other apps when calling a business.
  - No system-wide call recording or transcription feature was found.
  - Apple reportedly signed a multi-year deal to use Gemini models for Apple Foundation Models (pre-launch reporting).
  - Sources: [Apple: What's new in macOS 27](https://support.apple.com/en-gb/127257) (search summary); [9to5Mac](https://9to5mac.com/2026/09/17/macos-27-golden-gate-siri-ai-top-features-apples-assistant-finally-comes-to-life-video/) (search summary)

### Inferences
**Gap map** (medium confidence; "covered" means the platform ships it for that user today):

| Job | ChatGPT Plus user | ChatGPT Pro user | Claude Pro user | Cuey's gap |
|---|---|---|---|---|
| Dictate into any app (Mail, Slack, Docs) | Not covered (Live Dictation goes into ChatGPT) | Not covered | Not covered (Caps Lock dictation goes into Claude) | **Real gap.** macOS's own dictation exists, but without AI cleanup |
| Ask about the screen | Partly (desktop app, screenshot or voice) | Partly | **Covered** (Quick Entry screenshots and window sharing, free) | Thin: HeyClicky-style pointing and drawing, hold-and-talk anywhere |
| Bot-free notes for any call | Record (if still in the new app) | Meetings plugin (beta) | Not covered (Claude Meetings is a Meet participant bot for Team/Enterprise only) | **Real gap for Plus and Claude Pro** |
| Live "someone asked you something" help | Not covered | Not clear | Not covered | **Real gap**, but the riskiest (consent, Cluely optics) |
| Audio never leaves the Mac | Not covered (cloud) | Not covered | n/a | **Real gap for privacy-sensitive users** |
| One layer across ChatGPT, Claude and local models | Never (single vendor) | Never | Never | **Structural gap**, valuable only to users of more than one vendor |

- **Odds that the labs close the gaps** (low-medium confidence). OpenAI could plausibly ship system-wide dictation and Meetings for Plus within 12 months, since all the pieces exist in Pro. Anthropic is moving more slowly on consumer meetings (Team and Enterprise first). Apple is the wildcard for system dictation with AI cleanup.
- **The defensible core is the combination** (medium confidence): on-device, any app, any lab, every call platform, at a price below one add-on. No single lab will support its competitor's subscription, and none runs audio on-device today. This is Acharya's "multi-model" app advantage applied to the desktop. Its weakness is that most consumers pay for *one* lab, which makes neutrality a nice-to-have unless Cuey shows a meaningful share of users connecting two (Q11 kill criterion).

### Gaps
- Whether ChatGPT Record survives in the Jul 2026 desktop app for Plus users is not confirmed.
- How Gemini's desktop presence (a Mac app, Chrome) handles meetings or dictation was not researched in depth.
- Apple's macOS 27 dictation features beyond Siri were not checked.

---

## Q6. Business model: how to price a layer on top of a subscription the user already pays for; conversion benchmarks; the zero-inference margin

### Takeaway
Charge for **the layer, not the model.** Raycast says it plainly: "Your subscription… covers the LLM. Your Raycast plan covers the interface, context, integrations, tools, and execution layer around it." Because Cuey carries no inference and its transcription runs on the user's Mac, it can:
- offer a generous, *unmetered* free tier (HeyClicky's free tier is "limited daily usage");
- price Pro at **$8–10 a month or $79–99 a year**, below every add-on it replaces;
- still earn roughly the gross profit per user that a $15 inference-reselling app earns.

Benchmarks to plan against:
- freemium conversion: 3–5% good, 8–12% great;
- AI apps' median trial-to-paid conversion: 8.5%;
- AI apps' 12-month subscriber retention: only 21.1%, against 30.7% for non-AI apps;
- a16z: top consumer apps' D30 is above 30%.

### Cited Findings
- **Raycast** keeps a paid plan (Pro $10) as the price of bringing your own Claude or ChatGPT subscription: "Bring Your Own AI features require a paid Raycast plan: Pro, Pro+, or Max." — [Raycast BYOAI manual](https://manual.raycast.com/ai/byoai)
- **Benchmarks:**
  - Freemium "Good = 3-5%… Great = 8-12%"; trials requiring a card convert at about 30%. — Kyle Poyar, via [fundraising_mechanics.md](fundraising_mechanics.md)
  - RevenueCat SOSA 2026: AI apps' trial-to-paid median is 8.5% (5.6% non-AI); 12-month retention 21.1% (30.7% non-AI); "20% higher refund rates" (summary). — [TechCrunch, Mar 10 2026](https://techcrunch.com/2026/03/10/ai-powered-apps-struggle-with-long-term-retention-new-report-shows) (search summary); [RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2026/)
  - Among 3,519 AI apps, high-retention apps keep 13.9% of paid subscriptions after a year at the median. — [RevenueCat AI retention study](https://www.revenuecat.com/blog/growth/ai-app-retention-study) (search summary)
  - a16z: D30 above 30% for top consumer apps; 30–40% year-1 user and revenue retention is "best in class". — via [fundraising_mechanics.md](fundraising_mechanics.md) (search summaries)
  - Wispr is reported at about 19% paid conversion and about 70% 12-month retention. This is secondary and unverified. — [Tenet](https://www.wearetenet.com/blog/wispr-flow-statistics) (low reliability)
- **Moore (a16z):** "Almost all of the AI revenue thus far has come from subscriptions and then token usage." She is interested in consumers monetised "in a way that isn't subscription dollars out of their own pocket" (e.g., ads). — [TechCrunch](https://techcrunch.com/2026/10/09/a16zs-olivia-moore-on-the-state-of-consumer-ai/)
- **Lifetime pricing exists in Mac utilities:** Superwhisper lifetime is $249.99. — [Voibe](https://www.getvoibe.com/resources/superwhisper-pricing/) (secondary)
- **Margins:** AI apps run 50–60% gross margin against 80–90% for SaaS (Bessemer). — via [fundable_strategy.md](fundable_strategy.md)
- **Cuey's own costs:**
  - Cuey is a notarised DMG outside the App Store, so there is no App Store commission.
  - Its server handles activation and relays.
  - It transcribes on the Mac.
  - Sources: [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §4; [Cuey Privacy](https://www.heycuey.com/privacy)

### Inferences
**Pricing options** (medium confidence):

| Option | Description | For | Against | Verdict |
|---|---|---|---|---|
| **Free + Pro subscription** | Free: on-device meetings (short history), dictation, screen-ask via your own AI, consent tools. Pro $8–10/mo or $79–99/yr: unlimited history and search, pre-meeting briefs, live "asked you" assists, multi-AI switching, custom dictation styles, priority models or local fallbacks | Recurring revenue investors can model; priced under every add-on | Must find features worth paying for beyond "routing" | **Recommend** |
| Founding lifetime licence (capped, e.g. first 500 at $99–149) | One-time payment | Fits "stop paying subscriptions"; quick cash and a willingness-to-pay signal | Not recurring; can depress later conversion | **Optional, capped**, as a demand test only |
| Lifetime only | — | — | No recurring revenue; weak at seed | Avoid |
| Usage-based | Meter asks or minutes | Matches cost | Cuey has no per-use cost; feels like double-charging, since the lab already meters | Avoid |
| Free with ads | — | Moore's view on consumer ads | Contradicts the privacy and on-device positioning | Avoid |
| Team plan (later) | Shared meeting notes, admin consent policy | Moore's "consumer to enterprise in 18 months" path | Too early for a solo founder | After month 6 |

- **Unit-economics illustration** (arithmetic; competitor margins assume Bessemer's range):
  - A $15/month inference-reselling add-on at 50–60% gross margin earns about **$7.50–9.00** gross profit per paying user.
  - Cuey Pro at $8/month, after card fees (about 2.9% + $0.30 ≈ $0.53) and small server costs, earns about **$7.00–7.30** (≈ 88–91% margin).
  - So Cuey can charge about half and keep similar gross profit dollars, while its *free* users cost almost nothing. That is the real margin weapon: an unmetered free tier competitors cannot afford.
- **Never paywall consent features** (high confidence): participant notice, indicators and "forget me". This carries over from [fundable_strategy.md](fundable_strategy.md) Q2–Q3.
- **Annual-first pricing** (medium confidence). AI apps churn faster (RevenueCat). Push annual billing ($79) with a 7-day Pro trial; RevenueCat says 7-day trials are more common among high-retention AI apps.

### Gaps
- No BYO-subscription consumer app has published conversion or retention data. Raycast's BYO conversion is unknown.
- Whether users accept paying for a layer when "my ChatGPT already does it" is untested. It is the key 90-day pricing experiment.

---

## Q7. Consumer-specific risks: recording consent for non-technical users, voiceprints, "hidden on screen share", trust and security

### Takeaway
Consumer scale magnifies the risks the earlier legal note found.
- **Consent.** Non-technical users will not know that about 13 US states and the EU require everyone's consent. *Chamberlain v. Granola* (Jul 30, 2026) attacks exactly bot-free, invisible capture.
- **Voiceprints.** Voiceprints of non-users are BIPA material, though on-device storage is a court-tested mitigation.
- **"Hidden on screen share"** combined with "notices when someone asks you something so your AI can help you answer" is functionally Cluely's interview-cheating feature set. It will be read that way. It may not even work reliably: developers report that macOS 15.4+ ScreenCaptureKit still captures windows marked as hidden.
- **Trust.** Microsoft Recall's 2024 backlash shows how fast "it watches your screen" becomes a security story. Cuey's unencrypted local transcripts are a Recall-style exposure.

### Cited Findings
- **Consent:**
  - Kilpatrick Townsend lists 13 all-party states.
  - The Otter order (Aug 13, 2026) let wiretap, CIPA and BIPA claims by non-users proceed.
  - The Granola complaint quotes "Other people in the room won't know it's there."
  - Granola's notice features were off by default.
  - Sources: [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §1, citing [Kilpatrick Townsend](https://ktslaw.com/en/blog/globalprivacy-and-cybersecuritylaw/2024/7/wiretap-laws-in-the-united-states), [Order, ECF 68](https://storage.courtlistener.com/recap/gov.uscourts.cand.454675/gov.uscourts.cand.454675.68.0.pdf) and [National Law Review](https://natlawreview.com/article/ai-note-taking-tools-silent-recording-and-consent-problem)
- **Cuey's current defaults:**
  - Voiceprints are made "for other participants too… Cuey does not ask those participants for permission."
  - A temporary recording of up to about 3 hours is kept.
  - "Cuey does not add its own encryption to local meeting files."
  - The Terms put consent duties on the user.
  - Source: [Cuey Privacy](https://www.heycuey.com/privacy), via [legal_and_diligence_risks.md](legal_and_diligence_risks.md)
- **Voiceprints:**
  - BIPA liquidated damages are $1,000 or $5,000 per violation.
  - *G.T. v. Samsung* (7th Cir., 2026) and *Barnett v. Apple* hold that on-device templates the vendor cannot access are not "possessed" by the vendor.
  - Source: [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §2, citing [Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2026/08/seventh-circuit-holds-that-bipa-does-not-reach-biometric-data-that-remains-on-a-users-device)
- **Cluely:**
  - Its site described a "completely undetectable desktop assistant that sees your screen and hears your audio."
  - The cofounder was suspended by Columbia over an interview-cheating tool.
  - Detection startups (Truely, Proctaroo) launched to catch it.
  - Cluely later "scrubbed references to cheating on exams and job interviews".
  - Its "Pro + Undetectability" tier is still sold.
  - Sources: [TechCrunch, Apr 29 2025](https://techcrunch.com/2025/04/29/startups-launch-products-to-catch-people-using-ai-cheating-app-cluely/) (search summary); [TechCrunch, Jul 9 2025](https://techcrunch.com/2025/07/09/why-cluelys-roy-lee-isnt-sweating-cheating-detectors/) (search summary); [Cluely pricing](https://cluely.com/pricing)
  - The CEO admitted in Mar 2026 to publicly lying about revenue, a trust lesson investors now apply to this category. — [TechCrunch](https://techcrunch.com/2026/03/05/cluely-ceo-roy-lee-admits-to-publicly-lying-about-revenue-numbers-last-year/) (search summary)
- **Hiding windows on macOS:** "On macOS 15.4+, NSWindow with kCGWindowSharingStateSharingNone still captured by ScreenCaptureKit." A second thread reports the same on macOS 26.3.1. These are developer forum reports, not an Apple statement. — [Apple Developer Forums](https://developer.apple.com/forums/thread/792152) (search summary); [Product Hunt explainer](https://www.producthunt.com/p/jobpath/how-apps-hide-windows-from-screen-capture-and-what-broke-in-macos-15) (secondary)
- **Microsoft Recall:**
  - It was announced May 20, 2024.
  - A researcher's "TotalRecall" tool showed its screenshot store could be extracted easily.
  - Microsoft made it opt-in (Jun 7) and then delayed it to Windows Insiders.
  - The UK ICO wrote to Microsoft.
  - Sources: [Malwarebytes](https://www.malwarebytes.com/blog/news/2024/06/microsoft-recall-delayed-after-privacy-and-security-concerns) (search summary); [ITPro](https://www.itpro.com/security/microsoft-delays-roll-out-of-windows-recall-feature-after-pressure-from-security-community) (search summary)
- **Apple guideline 2.5.14** requires "a clear visual and/or audible indication when recording" (App Store apps only). — via [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §4
- **HeyClicky's YC page cites "children making games"** among users. — [YC](https://www.ycombinator.com/companies/heyclicky)

### Inferences
**Consumer risk register and fixes** (medium-high confidence on direction; **[get a lawyer]** on specifics):

| Risk | Severity for a consumer launch | Fix before public launch |
|---|---|---|
| Users record people without consent in all-party states or the EU | High | Notice on by default: a one-tap "Cuey is taking notes" chat message, auto-added invite text, a visible on-screen indicator, a per-call "everyone knows" confirmation in all-party regions, auto-start off. Plain-English consent coach in onboarding. Do not use "no one will know"-style copy |
| Voiceprints of non-users | High (BIPA) | Voiceprints opt-in, auto-expiring; label speakers from call-app indicators and calendar names by default; published retention policy |
| "Hidden on screen share" read as Cluely; detection failing | High for reputation; medium for function | Rename it "private answers stay off your shared screen"; test it on Zoom, Meet and Teams under macOS 15.4+ and 26; if it is unreliable, *warn the user* rather than promise. Never market undetectability |
| Live "help me answer" used for interviews and exams | Medium-high | Disable live answer assist when the calendar or call title suggests an interview or exam, or show a visible reminder; write it into the acceptable-use policy; avoid student marketing |
| Local transcript store readable by malware (Recall pattern) | Medium-high | Encrypt the meeting store with a Keychain-held key; Touch ID to open history; transcribe-only mode with no audio written to disk; easy delete |
| Mic, screen and Accessibility permissions scare non-technical users | Medium | Ask for permissions one at a time, just in time; dictation first (mic + Accessibility), meetings later |
| Minors | Medium | 18+ terms (labs' own terms vary); no school marketing |
| Employer bans on personal AI at work | Medium | Lead with founders, freelancers and small teams who own their tools; an admin profile later |
| Vendor terms (Q1) | High | Only documented paths; never touch credentials; written confirmation from OpenAI and Anthropic |

### Gaps
- No court has ruled on a bot-free, on-device notetaker's own liability. Granola's case status after the Oct 2026 amended complaint is unknown.
- Whether Zoom, Meet and Teams on macOS 26 use ScreenCaptureKit in a way that defeats window exclusion was not tested.
- COPPA or education-law exposure was not researched.

---

## Q8. Investors: who backs consumer and prosumer desktop AI at pre-seed and seed in 2025–2026, what they look for, and conflicts

### Takeaway
The most relevant early backers:
- **YC:** Aaron Epstein, primary partner on HeyClicky, who also repeatedly backs Cuey's adjacent slice.
- **Founders Inc and Pioneer Fund:** HeyClicky.
- **Abstract and Susa:** Cluely's seed.
- **a16z consumer:** Bryan Kim (Cluely's Series A), Olivia Moore, Anish Acharya; plus speedrun (OpenWhispr).
- **Betaworks Camp:** voice and interfaces theses; backed Granola's seed and the Mac-notch Yaven.
- **Menlo's Anthology Fund:** lists "consumer AI solutions" as a focus; Menlo led Wispr's A and B.
- **Conviction Embed:** in Highlight's seed.
- **BoxGroup:** Willow.

They say they look for **momentum** (launch velocity, visible traction, credible endorsements), retention above tourist levels, and early proof that consumers pay. Several are conflicted: Menlo with Wispr, a16z with Cluely, Betaworks with Granola, and YC, Founders Inc and Pioneer with HeyClicky. A pitch framed as "stop paying for Wispr and HeyClicky" will land differently at each.

### Cited Findings
- **YC:**
  - HeyClicky is YC Spring 2026 with primary partner Aaron Epstein. — [YC](https://www.ycombinator.com/companies/heyclicky)
  - Epstein, Friedman and Dessaigne each back 7 companies in Cuey's earlier comparable set. — [cuey_pattern_match.md](cuey_pattern_match.md)
  - YC is accepting late W27 applications; the X27 deadline is estimated around early Feb 2027 (unconfirmed). — [fit_and_pitch.md](fit_and_pitch.md) Q1
- **a16z:**
  - Kim: velocity and momentum; endorsements "by people with credibility". — [a16z](https://a16z.com/momentum-as-ai-moat/)
  - Moore: prosumer becomes enterprise within 18 months. — [TechCrunch](https://techcrunch.com/2026/10/09/a16zs-olivia-moore-on-the-state-of-consumer-ai/)
  - Acharya: apps are not subsumed; multi-model is an advantage. — [a16z](https://a16z.com/notes-on-ai-apps-in-2026/)
  - Kim's listed themes include productivity, with Cluely named. — [London Tech Week bio](https://londontechweek.com/speakers/bryan-kim) (search summary)
- **speedrun:**
  - SR009 starts late July 2027; out-of-window applications are reviewed for the next residency; answers come in 4–6 weeks; $500K for 10%.
  - "traction is number one, two, and three."
  - Sources: [speedrun FAQ](https://speedrun.a16z.com/faq), via [fit_and_pitch.md](fit_and_pitch.md); [speedrun Substack](https://speedrun.substack.com/p/sr005-apps-reviewed-the-3-signals-that-get-startups-in), via [fundraising_mechanics.md](fundraising_mechanics.md)
- **Betaworks Camp:**
  - Spring sessions run March–May, with "applications open Dec - Jan".
  - Up to $500K: Betaworks invests up to $250K on an uncapped SAFE at a 25% discount and takes 5% common.
  - Its Fall '25 "Interfaces" call sought "voice-native tools, ambient agents, novel input/output flows."
  - Fall '26 backed Yaven ("in your Mac's notch") and Heard.
  - It was a Granola seed investor.
  - The Spring '27 theme was not posted as of search.
  - Sources: [Betaworks Camp](https://www.betaworks.com/camp), via [other_programs.md](other_programs.md); [Betaworks search](https://betaworks.com/camp) (search summary)
- **Menlo × Anthropic Anthology Fund:**
  - Rolling, about a 2-week response, from $100K.
  - Focus areas include "Consumer AI solutions"; "We do not require companies to use or be built on Anthropic."
  - Menlo led Wispr's $30M A and $280M B.
  - Sources: [Menlo Anthology](https://menlovc.com/anthology-fund/), via [other_programs.md](other_programs.md); [TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/)
- **Others:**
  - Abstract and Susa co-led Cluely's $5.3M seed; Susa led Supermemory's seed. — [TechCrunch](https://techcrunch.com/2025/06/20/cluely-a-startup-that-helps-cheat-on-everything-raises-15m-from-a16z/); [TechCrunch](https://techcrunch.com/2025/10/06/a-19-year-old-nabs-backing-from-google-execs-for-his-ai-memory-startup-supermemory/)
  - Founders Inc and Pioneer Fund backed HeyClicky. — [Founders Inc](https://f.inc/portfolio/heyclicky/) (search summary); [Dealroom](https://app.dealroom.co/companies/heyclicky) (search summary)
  - Conviction Embed ($250K uncapped MFN SAFE; solo founders welcome) participated in Highlight's seed. — [Conviction Embed](https://embed.conviction.com/), via [other_programs.md](other_programs.md); [TechCrunch](https://techcrunch.com/2024/10/22/desktop-ai-assistant-app-highlight-spins-out-of-medal-with-10m-in-funding) (search summary)
  - BoxGroup led Willow's seed. — via [competitors.md](competitors.md)
  - Growth-stage backers in the category: NFDG, Index and Kleiner (Granola); Notable, NEA, 8VC and Forerunner (Wispr); General Catalyst and Khosla (Highlight); Atomico, Accel and Coatue (Raycast). — via [competitors.md](competitors.md) and the Q4 sources
  - Year-round first-cheque funds: Precursor, Hustle Fund ($150K, "decision in 1–2 meetings") and Afore. — via [other_programs.md](other_programs.md)

### Inferences
**Investor fit for the consumer thesis** (medium confidence):

| Investor | Fit | Watch-out |
|---|---|---|
| YC (Epstein et al.) | High: backed HeyClicky at 4 weeks on Instagram pull | Will ask "why not HeyClicky + Sign in with ChatGPT?" Needs Cuey's on-device meetings and zero-cost answer |
| Founders Inc, Pioneer Fund | Medium-high: small cheques, consumer AI | HeyClicky conflict |
| Abstract, Susa | High: consumer desktop overlay seed (Cluely) | Will compare to Cluely's virality; expect a growth-curve ask |
| a16z consumer / speedrun | High thesis fit (Kim: momentum) | Cluely conflict for Kim; speedrun wants traction; SR009 is summer 2027 |
| Betaworks Camp | High: interfaces/voice theses; Granola and Yaven history | Theme TBA; NYC in-person; Granola conflict is minor |
| Menlo Anthology | Medium: "consumer AI" focus plus an Anthropic relationship. The vendor-ecosystem pitch fits: Cuey makes Claude plans worth more, keeps heavy use on metered or API-credit paths, and publishes a fair-use policy (Q1b) | **Menlo led Wispr twice.** A "replace Wispr" pitch may be awkward; position as "the layer for your Claude subscription". An Anthology cheque is *not* terms approval; still request approval from Anthropic directly |
| Conviction Embed | Medium | Cohort timing unclear |
| Precursor, Hustle Fund | Medium: fast, small, early | Generalists; less signal value |

- **Lead with momentum, not features** (high confidence). Every consumer investor quoted values velocity and visible traction over feature lists. Cuey's deck should open with a growth chart and a "subscriptions cancelled" number.

### Gaps
- Lead partners for Founders Inc's, Pioneer's and Betaworks' consumer deals, and their stated criteria, were not found.
- Anthology's 2026 portfolio and consumer bar were not retrieved.

---

## Q9. The three investor objections, answered with evidence

### Takeaway
1. **"What do you charge for?"** The on-device layer: capture, transcription, speaker labels, dictation everywhere, screen-ask, memory and cross-vendor routing. That is the exact line Raycast now draws, with Cline's "inference cannot be the business model" behind it.
2. **"Will OpenAI and Anthropic allow subscriptions to power a third-party app at scale?"** OpenAI: yes, officially since Sep 29, 2026, through a waitlist for paid apps and with user-set caps. Anthropic: not without approval. Google: harness only. So the answer is "ChatGPT now, Claude via the documented in-Claude route plus an approval request."
3. **"Won't ChatGPT or Claude build this?"** They are building pieces, each inside their own app and mostly for higher tiers. Cuey's answer is the cross-app, cross-vendor, on-device combination, proven with usage before the labs close the gap.

### Cited Findings
- See Q1 (terms), Q2 (providers and prices), Q5 (platform features) and Q6 (pricing precedents). Key lines:
  - Raycast: "Your subscription… covers the LLM. Your Raycast plan covers the interface, context, integrations, tools, and execution layer around it." — [Raycast BYOAI](https://manual.raycast.com/ai/byoai) (search summary)
  - OpenAI: "If you're building a paid or remotely hosted app, join the waitlist." — [OpenAI cookbook](https://developers.openai.com/cookbook/articles/sign-in-with-chatgpt)
  - Anthropic: "Unless previously approved, Anthropic does not allow third party developers to offer claude.ai login or rate limits." — [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview.md)
  - ChatGPT Meetings plugin: "Pro and Business users"; Claude dictation goes "to Claude as part of your message". — [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes); [Claude Help](https://support.claude.com/en/articles/12626668-use-quick-entry-with-claude-desktop-on-mac)

### Inferences
**Suggested answers** (proposal; medium confidence; replace bracketed numbers with Cuey data):

| Objection | Evidence-based answer | What must be true by day 60–90 |
|---|---|---|
| "What do you charge for?" | "Your ChatGPT pays for the thinking; Cuey Pro pays for everything around it: on-device meeting memory, dictation in every app, screen-ask, briefs and recaps. It costs $8, less than any single app it replaces. Raycast made the same split in Sept." | ≥3% free→paid, or ≥8% trial→paid; [x]% of payers cancelled an add-on |
| "Will the labs allow it at scale?" | "Done right, we're good for them. Today Wispr and HeyClicky pay API prices for cloud speech and models and mark them up inside their own subscription. With Cuey the user's money goes to OpenAI or Anthropic through the plan they already pay for. The constant work (listening, transcribing, speaker labels) runs on the Mac, so the plan is only called when you ask, and we show every call. OpenAI built a program for exactly this (Sept 29), with per-app caps users control; we're [approved / on the waitlist]. Anthropic said in April that subscriptions 'weren't built for' third-party tools and tried, then paused, a metered credit, so we built for metered paths: Claude inside the Claude app, an approval request, and an API-key mode where heavy users pay the AI company directly at their price, not through an app's markup (Max, Ultra and Team plans now include monthly API credits). We support several vendors, so one rule change can't kill us. We never touch credentials." | SIWC approval or a written answer; <10% of active users hitting plan limits; median Cuey usage as a share of a Plus allowance measured; a Claude path non-developers complete; a published fair-use policy |
| "Won't ChatGPT/Claude build it?" | "They're building their version for their own app and top tiers: Meetings is Pro/Business only; dictation types into ChatGPT, not your email; Claude Meetings is a bot in Meet for Teams. Neither will ever work with the other's subscription or keep audio on-device. Our users [x]% use Cuey daily in apps the labs don't reach, and [y]% connect more than one AI." | Week-4 retention ≥30% in the first cohort (≥15–20% across cohorts by ~Mar 4); ≥60% of weekly actives dictate into non-AI apps; a measured multi-AI share |

- **Candour** (high confidence). Answer 3 is the weakest. If OpenAI brings Meetings and system-wide dictation to Plus, Cuey's differentiation narrows to privacy and multi-vendor support. That is why the plan includes a platform kill criterion.

### Gaps
- No public statement from OpenAI or Anthropic on whether they would *list* or partner with a desktop layer that competes with their own desktop features.

---

## Q10. Option comparison, ranked recommendation and paths to avoid

### Takeaway
**Recommend R1, "Stop paying twice," for Mac professionals who live in meetings:**
- **Segment:** meeting-heavy knowledge workers and founders who already pay for ChatGPT or Claude, especially those who also pay for an add-on.
- **Connection:** ChatGPT first through the official sign-in program; Claude through an in-Claude extension plus an approval request; local fallback.
- **Front doors:** dictation into any app (daily habit, activation); meetings as the paid reason (weekly, differentiated); screen-ask as the viral demo.
- **Price:** Free + Pro at $8–10 a month or $79–99 a year.
- **Distribution:** founder-led onboarding of the first 20–100 users from the founder's network, then word of mouth. After that: short demos of moments that combine features ("I cancelled $X of AI apps"), an early-January Show HN, Product Hunt and X launch, and, if approved, OpenAI's partner directory.
- **Vendor-friendly usage policy (the founder's, adopted):**
  - AI is called only on explicit asks and recaps.
  - Dictation cleanup runs on-device.
  - An in-app usage meter, with OpenAI's per-app cap respected.
  - An API-key mode for heavy users and companies ("pay the AI company directly at their price").
  - Several vendors supported.
  - A public "fair use of your AI plan" page (Q1b).

**Hedges:**
- **R2:** open-source the client to qualify for OpenAI's open-source track and win on verifiable privacy.
- **R3:** a developers-first fallback using today's coding-agent integrations, if non-developer activation or approvals fail.

**Avoid:** students first; "everyone" with all nine features; undetectability marketing; Claude login tricks; lifetime-only, usage or ad pricing; Windows before Mac proof.

### Cited Findings
- Option evidence is in Q1–Q9. Additional anchors:
  - 45% of the YC comparable set changed product; normal pivots narrow to the most-used feature. — [cuey_pattern_match.md](cuey_pattern_match.md)
  - Dictation is crowded: Wispr's competitors include "Willow, Monologue, Aqua, and Superwhisper"; Granola gives voice typing away free. — [TechCrunch](https://techcrunch.com/2026/08/17/wispr-raises-280m-at-2b-valuation-as-it-looks-beyond-dictation/); [Granola pricing](https://www.granola.ai/pricing)
  - Students: Cluely's academic-cheating backlash and detection tools. — [TechCrunch](https://techcrunch.com/2025/04/29/startups-launch-products-to-catch-people-using-ai-cheating-app-cluely/) (search summary)

### Inferences
**Scoring.** Each criterion is 1–5, where 5 is best for Cuey: (a) funded-comparable signal; (b) willingness to pay; (c) crowding (5 = least); (d) platform and terms risk (5 = least); (e1) fit with what Cuey has built; (e2) time to proof in 90 days for a solo founder; (f) lift to the investor story. Maximum 35. These are judgments; treat 1–2 point differences as noise (overall medium-low confidence).

**Segments**

| Segment | a | b | c | d | e1 | e2 | f | Total | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| **Meeting-heavy professionals and founders who already pay for AI (+ add-ons)** | 5 | 4 | 2 | 2 | 5 | 4 | 4 | **26** | **Lead** |
| Developers first, then everyone | 4 | 3 | 1 | 4 | 5 | 4 | 2 | 23 | Fallback (R3); contradicts the founder's thesis; crowded ([fundable_strategy.md](fundable_strategy.md)) |
| Everyone (all Mac AI subscribers) | 4 | 4 | 1 | 1 | 4 | 2 | 3 | 19 | Later; message too broad for 90 days |
| Students | 3 | 1 | 2 | 2 | 3 | 3 | 1 | 15 | Avoid: low WTP, cheating optics, minors, lecture-consent issues |

**Front-door feature**

| Front door | a | b | c | d | e1 | e2 | f | Total | Role |
|---|---|---|---|---|---|---|---|---|---|
| Meetings (bot-free notes + "asked you") | 5 | 4 | 2 | 2 | 5 | 3 | 4 | 25 | **Reason to pay; differentiator** |
| Dictation into any app | 5 | 4 | 1 | 3 | 4 | 5 | 2 | 24 | **Activation and daily habit** |
| "One hotkey for everything" bundle | 3 | 4 | 2 | 2 | 5 | 3 | 4 | 23 | The pitch's frame, not the onboarding |
| Screen ask | 4 | 3 | 2 | 2 | 4 | 4 | 3 | 22 | **Viral demo** (HeyClicky shows it spreads on Instagram) |

**Connection path:** A (Sign in with ChatGPT) > C (Cuey inside Claude Desktop) ≈ E (Anthropic approval) > H (local) > B (Codex app-server) > G (API key) > D (Claude Code binary, developers only) > F (Antigravity). See the Q1 matrix.

**Pricing:** Free + Pro ($8–10/mo, $79–99/yr) > capped founding lifetime as a test > Team later. Avoid lifetime-only, usage pricing and ads (Q6).

**Distribution** (ranked):

| Rank | Channel | Why | Proof metric |
|---|---|---|---|
| 1 | **Founder-led onboarding**, then word of mouth among founders, operators and investors (first 20 → 100 users) | Granola (year-long hand-onboarded beta of ~100–150, mostly VCs) and Wispr (CEO reportedly onboarded the first 500 on Google Meet); these users are meeting-heavy Mac users who pay for AI (Q11) | Onboarded → activated → week-4 retained; invites per user |
| 2 | Short demo videos (X, LinkedIn, Instagram) of moments that combine features, plus the "cancel your AI add-ons" hook | HeyClicky's 3M-view clip; Kim's "momentum". Upside, not the base case, for a founder with no audience | Installs per post (not views) |
| 3 | Product Hunt launch in January (the New Year "subscription audit") | Consumer launches matter more here than for dev tools | Day-1 installs, activation |
| 4 | OpenAI partner directory (if approved); Claude plugins | Distribution where the user already pays | Installs from directory |
| 5 | Referral programme (a month of Pro per activated invite) | Measurable K-factor | Invites per active user; K |
| 6 | Comparison pages ("Wispr Flow alternative") | Slow SEO | — |

**Ranked paths**

| Path | What | Total (est.) | Verdict |
|---|---|---|---|
| **R1: "Stop paying twice" for meeting-heavy Mac professionals** | Segment + Path A/C/E + dictation→meetings→screen-ask + Free/Pro $8 + video and word of mouth + consent-first | ~26 | **Primary** |
| **R2: Open-source Cuey client** | Same product, MIT client; qualifies for OpenAI's open-source plan usage; verifiable privacy (OpenWhispr, Meetily precedent); Pro features or support paid | ~23 | **Hedge; decide by day 20 if SIWC commercial approval is slow** |
| R3: Developers first, then everyone | Today's integrations; compliant Claude Code path | ~22 | Fallback if non-developer activation fails at day 45 |
| Everyone + nine features | Status quo | ~17 | Avoid |
| Students / interview helper | Cluely-adjacent | ~14 | **Avoid** |

**Why R1** (medium confidence):
1. It matches the founder's thesis and the most investable consumer evidence: HeyClicky at YC, and Granola and Wispr through investor use.
2. It is the only segment where "stop paying twice" is concrete, because these people pay for add-ons today.
3. Meetings give weekly recurrence for retention, and dictation gives daily recurrence for D1/D7.
4. It keeps Cuey's real technical edge (on-device capture and speaker labels) at the centre, where HeyClicky does not go.
5. It turns platform risk into a pitch. Light, on-demand use of the user's plan, a usage meter and an API-key mode for heavy users answer the labs' stated concern that subscriptions "weren't built for" third-party usage patterns (Q1b). That gives investors, and Anthology in particular, a vendor-ecosystem story rather than a grey-zone one.

**Paths to avoid, and why** (medium-high confidence):
- **Marketing "undetectable"** or leaning on "hidden on screen share". It is Cluely's reputational trap, and it may not work on macOS 15.4+.
- **Claude login without approval, or any token reuse.** Anthropic enforces "without prior notice", and its 2026 enforcement record is real.
- **Students-first.** Low willingness to pay, cheating optics, minors.
- **Shipping all nine features in the pitch.** Partners remember the commoditised ones (notch, dictation).
- **Windows now.** It is a use of funds, not a 90-day task for a solo founder.
- **Developer framing in consumer channels.** "Claude Code / Cursor / Copilot" on the homepage signals "not for me" to the target user.

**Cofounder** (medium confidence). For R1, the profile that most changes the odds is a **consumer growth and content cofounder**: someone with a track record of short-form virality or consumer subscription growth. A designer-founder for onboarding is second. This replaces the DevRel profile recommended in [fundable_strategy.md](fundable_strategy.md) Q5, whose advice on how to add a cofounder still applies: a paid trial project, honest dates and equity sized to commitment.

**Honest odds** (low confidence). Consumer raises the variance. Over 24 months, roughly: stall or absorption 45–55%, narrower pivot 20–30%, accelerator or pre-seed backed on evidence 15–25%, breakout ≤5–7%. The earlier dev-team estimate was 40–50% / 25–35% / 15–20% / ≤5% ([fundable_strategy.md](fundable_strategy.md) Q6). The plan's value is learning which branch Cuey is on by early March 2027.

### Gaps
- The scores are judgments; no dataset weights these criteria.
- Founder-only inputs could change the ranking: beta usage by feature, the founder's audience or social reach, runway, and whether the founder can create video content.

---

## Q11. Proposed pitch, a 90-day plan from zero users, consumer metric targets for a solo founder, application order and kill criteria

### Takeaway
**Founder update (authoritative):** Cuey has no users as of 2026-12-04 ("no one uses it yet"). The plan therefore starts from zero, with three milestones:
- **20 hand-onboarded users** by about Dec 18;
- **about 100 users** by a public launch in the first full working week of January (Show HN, Product Hunt and X);
- **several hundred weekly users, with 3–5 weeks of retention data**, in the YC Spring 2027 (X27) application. That deadline is estimated for early February and is unconfirmed.

**What comparables show about early users.**
- *Founder-led onboarding:*
  - Granola ran a closed beta of about 100–150 users for a year, onboarded by hand and mostly VCs.
  - Wispr's CEO reportedly onboarded the first 500 users one by one; growth then became about 90% organic.
- *One viral demo:*
  - HeyClicky had a 3M-view clip and reached #6 on Product Hunt. Months later it had about 20K downloads and 10K monthly users.
  - Cluely got about 70K first-week signups from a 10M+ view launch film, with high churn.
- *Implication:* the viral cases relied on founders with existing audiences and content operations. **A zero-audience solo founder should plan on the founder-led path and treat virality as upside.**

**Application order:**
1. **Vercel X today**, if still open; its page says "until Dec 4".
2. **Betaworks early-consideration form** now, and the full Spring application when it opens.
3. **YC X27** with whatever traction exists. If rejected, reapply to the next batch with progress.
4. **No angel or fund pitches before usage data.** This is the founder's instruction. Anthology, first-cheque funds and any pre-seed move to after about 4+ weeks of retention data (from mid-February).

### Cited Findings

**Calendar and program rules**
- **Vercel X:**
  - The official page, fetched Dec 4, 2026, reads "Applications open until Dec 4". The Nov 18 launch post said Nov 29.
  - Eligibility: "must be a Vercel customer and must not have participated in a traditional VC accelerator or raised an institutional seed round".
  - Six weeks in person in San Francisco, Jan 19 – Mar 2, 2027; no equity; 40 teams.
  - Cuey's website is hosted on Vercel.
  - Sources: [Vercel X](https://vercel.com/x) and [Vercel blog](https://vercel.com/blog/vercel-x), via [other_programs.md](other_programs.md); [heycuey_profile.md](heycuey_profile.md)
- **Betaworks Camp:** "The next Camp application will open soon, submit your project for early consideration." Spring applications open Dec–Jan; sessions run Mar–May in NYC. — [Betaworks Camp](https://www.betaworks.com/camp), via [other_programs.md](other_programs.md)
- **YC:**
  - The X27 deadline is estimated at about early Feb 2027 (unconfirmed). Late W27 applications are accepted.
  - The form asks "What changed since the previous application?"
  - Founders accepted on a later try had added 6–12 weeks of measurable change.
  - Source: [fit_and_pitch.md](fit_and_pitch.md) Q1, Q4
- **speedrun SR009** starts late July 2027, and out-of-window applications are reviewed. **Anthology** is rolling, with about a 2-week response and reapplication after "at least three months". — [speedrun FAQ](https://speedrun.a16z.com/faq), via [fit_and_pitch.md](fit_and_pitch.md); [Menlo](https://menlovc.com/anthology-fund/), via [fundraising_mechanics.md](fundraising_mechanics.md)
- **Platform clock:** Claude Meetings is free until Feb 10, 2027. — [VentureBeat](https://venturebeat.com/technology/anthropic-brings-claude-into-google-meet-to-draft-documents-and-whiteboards-during-your-meetings)

**How comparables got their first users** (mostly secondary or self-reported; treat the numbers as approximate)
- **Granola:**
  - "a year-long beta with 150 users"; "Manual onboarding only, to a small, carefully chosen group of target users"; "No public launch. No landing page. No documentation."
  - "VCs became their early customers." It spread through Lightspeed, Lux, Benchmark, Sequoia, Accel, USV, Firstminute and Betaworks, then to founders and their teams.
  - The team judged habit with a per-user dot-plot of meetings per day.
  - After launching in spring 2024 it grew "10% every week since launch"; "70% weekly retention" is reported without a date.
  - Source: [The Epicenter, May 4, 2026](https://www.epicenter.to/p/building-a-wrapper-that-lasts) (secondary, no primary cited)
  - Another account: "starting with just three users and growing to about a hundred" over the year. — [Okara](https://okara.ai/blog/how-granola-grew) (search summary)
- **Wispr Flow:**
  - Pivoted from hardware to software in Aug 2024; Kothari dates product-market fit to Jan 2025.
  - About 90% of growth was organic, from users posting on YouTube, Twitter and LinkedIn.
  - "Both user growth and ARR growth this year have been growing about 50% month over month."
  - About 20% freemium-to-paid conversion, with the paywall after 2,000 words a week and no card needed.
  - Source: [Product Market Fit Show, Jul 28, 2025](https://www.pmf.show/blog/wispr-flow-tanay-kothari-product-market-fit) (summary of a CEO interview)
  - The CEO reportedly "personally onboarded the first five hundred users" over Google Meet, and usage grew "from five users to hundreds to thousands within two months". — [Frontlines podcast](https://www.frontlines.io/podcasts/tanay-kothari/) (search summary; the page returned 429)
- **HeyClicky:**
  - Launch post Apr 7, 2026, built during YC Spring 2026. The launch clip did "around 3 million views", and posts across Instagram, X and LinkedIn passed 15M views.
  - The code went to GitHub under MIT "the very next morning"; Product Hunt #6 Product of the Day.
  - A later metrics video reported about 20,000 downloads, half a million messages, about 10,000 monthly users and WAU growing about 10% a week. The founder showed a "choppy" weekly chart, framed as "is my product trash?"
  - The founder already ran a YouTube channel and had used livestream launches.
  - Source: [Neat Prompts, Sep 12, 2026](https://www.neatprompts.com/p/heyclicky-15m-views-arguing-against-itself) (secondary)
  - YC's page says it was "4-weeks old" and "gone super viral on Instagram". — [YC](https://www.ycombinator.com/companies/heyclicky)
- **Cluely:**
  - Launched Apr 20, 2025 with about 70,000 first-week signups. The launch film had about 10–13M views on X; churn was "probably very high".
  - The $5.3M seed was announced Apr 21, 2025.
  - Sources: [Wikipedia](https://en.wikipedia.org/wiki/Cluely) (search summary); [Postbeam](https://www.postbeam.ai/blog/how-cluely-grows) (search summary); [viral.app](https://viral.app/blog/insights/cluely-viral-strategy) (search summary)
  - Views are not installs: the founder reportedly wrote that one UGC video got 49M views and fewer than 100 downloads (search summary of the same coverage; anecdotal).
- **OpenWhispr:**
  - Open source; its desktop app launched on Product Hunt in 2025; Show HN submissions in Mar and Sep 2026; about 5,500–9,600 GitHub stars in Aug–Oct 2026. — [cheaperthan directory](https://cheaperthan.vercel.app/en/projects/openwhispr-openwhispr/) (search summary)
  - At speedrun: "10,00+ [sic] daily active users, growing 30% MoM, and $120K+ in ARR"; "Downloaded by 150k+ users". — [speedrun](https://speedrun.a16z.com/companies/openwhispr); [openwhispr.com](https://openwhispr.com/), via [competitors.md](competitors.md)

**Benchmarks**
- YC W26 averaged about 14% weekly growth. PG's guidance is 5–7% a week, with 10% exceptional. — via [fundraising_mechanics.md](fundraising_mechanics.md) Q2
- a16z: top consumer apps' D30 is above 30%. — via [fundraising_mechanics.md](fundraising_mechanics.md) Q2
- Freemium conversion: 3–5% good, 8–12% great. AI apps' trial-to-paid median is 8.5%. — via [fundraising_mechanics.md](fundraising_mechanics.md); [TechCrunch on RevenueCat](https://techcrunch.com/2026/03/10/ai-powered-apps-struggle-with-long-term-retention-new-report-shows) (search summary)
- **Round norms:** a realistic first round is $500K–$1.5M on a post-money SAFE with an $8–15M cap. YC is $125K for 7% plus a $375K MFN SAFE; Betaworks invests up to $250K on an uncapped SAFE at a 25% discount plus 5% common. — [fundraising_mechanics.md](fundraising_mechanics.md) Q1; [other_programs.md](other_programs.md)
- **Company steps** carry over: Delaware C-corp, IP assignment, 83(b), trademark check or rename, and the entity named in the Terms. — [fundable_strategy.md](fundable_strategy.md) Q5; [legal_and_diligence_risks.md](legal_and_diligence_risks.md) §3, §5

### Inferences

**Proposed pitch** (a proposal, not a description of today's company; every bracketed number must come from Cuey's own data; medium confidence):

> Over 100 million people now pay for ChatGPT, and Claude's paid base more than doubled this year. Then many of them pay again: $15 for Wispr to dictate, $14 for Granola to take notes, $20 for HeyClicky to ask about their screen. Those apps send the same words and screenshots to the same OpenAI and Anthropic models. Cuey is one Mac app that turns the AI you already pay for into an assistant across your whole computer. You can dictate into any app, ask about anything on screen, and get bot-free notes and live help in every Zoom, Meet or Teams call. Your audio is transcribed on your Mac, and the thinking is done by your own ChatGPT or Claude through their official sign-in. Because we run no inference, a free user costs us almost nothing. So we give the everyday layer away and charge $8 a month for Pro, less than any one app we replace. Your AI is called only when you ask, you see every call, and heavy users can plug in an API key and pay the AI company directly at its price, not through an app's markup. We started from zero on Dec 4. In [N] weeks, [X] people use Cuey every week, [Y]% of our first users still use it a month later, and [Z] told us which paid AI app they cancelled.

Notes on the pitch:
- Say "official sign-in" only for providers that have approved Cuey. Until Anthropic approves, say "inside your Claude app" for Claude.
- With small numbers, lead with retention and the weekly-check quotes, not totals. HeyClicky's honest "choppy chart" video is the model.
- Never say "undetectable" or "no one will know."

**What the comparables imply for a solo founder with no users** (medium confidence)
- **The founder-led path is the one that repeats.** Granola and Wispr both got their first ~100–500 users by onboarding people one at a time. Those people were dense networks of meeting-heavy, AI-paying professionals (VCs and founders), and word of mouth carried it from there. One founder can run about 3–5 onboarding calls a day: about 20 users in two weeks, and about 100 in five weeks with referrals. Granola took a year to reach about 100–150, so 100 in five weeks is ambitious but feasible with a shorter onboarding. (Estimate, medium-low confidence.)
- **The viral path produced 10K–70K signups in days, but only for founders who already had audiences.** HeyClicky's founder had a YouTube channel and launch livestreams; Cluely ran a deliberate content operation. Cluely's first-week signups also churned heavily. For a founder with no audience, a realistic launch week is **hundreds to low thousands of downloads**. (Low-medium confidence.)
- **Open source buys attention, not users.** HeyClicky's MIT release and OpenWhispr's repos drew thousands of stars and contributors. Open-sourcing the on-device engine (R2) is a good Show HN hook for launch day, but it does not replace onboarding.
- **YC rewards a small, honest, retained base over a spike.** HeyClicky got in at four weeks old, but with 3M views behind it. Without that, the best X27 evidence is several hundred weekly users, strong week-4 retention in the hand-onboarded cohort, steady weekly growth after launch, and written "what it replaced" answers.

**The weekly check: "What did you use it for, and what did it replace?"**
- *What it is:*
  - Every Friday, a two-question in-app card, or a short email for hand-onboarded users.
  - (1) "What did you use Cuey for this week?" Options: dictation / screen-ask / meeting notes / live help / recap and to-dos / didn't use it, plus free text.
  - (2) "What did it replace?" Options: nothing / Wispr / Granola / Otter / HeyClicky / Cluely / ChatGPT or Claude app / typing / notes by hand.
  - Follow-up: "Did you cancel, downgrade or not renew a paid plan because of Cuey?"
- *What it measures:*
  - **Retention.** Answering counts as self-reported weekly use; check it against opt-in, content-free telemetry WAU.
  - **The thesis.** Track cumulative cancelled, downgraded or not-renewed paid tools, and "$ saved" at list price (Q2).
  - **Product focus.** Feature use per week shows which front door actually sticks.
- *Guardrails:*
  - Self-reports overstate, so report them separately from telemetry.
  - Never collect payment details or screenshots of bills.
  - Publish only aggregates, with consent.

**Demo videos of moments that combine features** (15–45 seconds; screen recording with a face cam; the consent notice visible in frame):
1. In a Zoom call, someone asks "what was Q3 churn?" Cuey notices the question; you hold the key and circle the dashboard, and your ChatGPT answers privately in the notch.
2. After the call, the recap's to-do "email Sam the pricing" becomes an email you dictate into Gmail, using what was said in the meeting.
3. Before a meeting, the calendar brief appears in the notch. You ask "what did we decide last time?"
4. "I cancelled $41 a month of AI apps": Wispr + Granola + HeyClicky against ChatGPT + Cuey, side by side.
5. A privacy moment: Wi-Fi off, and transcription and speaker labels still work.

Post about three a week on X, LinkedIn and Instagram. Keep the format of whichever clip gets the best installs per view, not the most views.

**90-day plan from zero users (Dec 4, 2026 to about Mar 4, 2027).** Targets are calibrated for a solo founder with no users and no audience. They are estimates, medium-low confidence on exact numbers.

| Phase | Dates | Build and company | Users and distribution | Targets at end of phase | Applications and investors |
|---|---|---|---|---|---|
| **0. Today and week 1** | Dec 4–11 | **Today:** apply to Vercel X if it still accepts; confirm the cut-off and that the founder can be in SF Jan 19 – Mar 2. **Remove the activation-key gate** (public download). Opt-in, content-free telemetry: install → AI connected → first dictation, ask or meeting; daily and weekly actives; feature used; plan-limit errors. Consent defaults on (Q7). Usage meter. Join OpenAI's Sign in with ChatGPT waitlist; ask Anthropic for approval; start the Claude Desktop extension path. Start entity, IP and 83(b) work. | List 60–80 people from the founder's network who live in meetings and pay for ChatGPT or Claude (founders, PMs, consultants, VCs, recruiters). Book 20–30 minute onboarding calls: install together, connect their AI, use it once in a real meeting. | 10 users hand-onboarded | Vercel X (today). Betaworks early-consideration form with a 60-second demo |
| **1. First 20** | Dec 12–18 | Fix what the calls reveal, daily (Granola's "sit next to the user"). Ship the weekly check. On-device dictation cleanup. | 20 hand-onboarded; ask each for 2–3 colleagues | ≥15 of 20 activated (AI connected and first real use); ≥10 of 20 active in week 2; ≥5 name a tool Cuey replaced | — |
| **2. To about 100** | Dec 19 – Jan 8 | Onboarding that works without the founder; referral invite (a month of Pro for each activated friend); landing page with the "stop paying twice" calculator; record 10–15 demo clips. R2 decision by about Dec 24: open-source the on-device engine for launch? | Referrals from the first 20; about three clips a week; a launch waitlist. Holidays are quiet for meetings, so use them for content and onboarding sessions across time zones | About 100 installs; 60–80 activated; WAU 40–60; week-2 retention of the first 20 ≥50%; ≥15 weekly-check answers naming a replaced tool | Betaworks full Spring application when it opens (Dec–Jan), with whatever exists. Draft YC answers. **No angel or fund pitches** |
| **3. Public launch** | First full working week of January (about Jan 11–15) | Launch build; public changelog | Show HN (the on-device engine, ideally open source); Product Hunt; an X thread with the best clip; the ~100 users asked to share | 500–2,000 downloads in launch week; self-serve activation ≥35%; WAU 150–300 by about Jan 22 | — |
| **4. Retention data, then YC** | Jan 16 – about Feb 8 | Fix the two biggest activation drop-offs; meetings v2 (briefs, recaps the user's AI acts on). The paywall can wait | About three clips a week; a second beat in HeyClicky's honest-metrics style ("is my product any good? here are the numbers") | **At YC submission:** WAU 200–500; week-4 retention of the December hand-onboarded cohort ≥30%; launch-cohort week-1 retention ≥30%; weekly WAU growth ≥7–10% for 3 weeks after the spike; ≥30 users naming a replaced tool and ≥10 reporting a cancelled or downgraded paid plan | **YC X27** with whatever traction exists (confirm the deadline): the honest numbers, weekly-check quotes and a 60-second clip of a moment that combines features |
| **5. Proof, or reapply** | About Feb 9 – Mar 4 | Pro paywall ($8 a month, $79 a year) with a 7-day trial; "fair use of your AI plan" page (Q1b). Windows and Team deferred | Referral programme; creators for the best-performing clip format | WAU 400–1,000; D30 of the January launch cohort ≥15–20%; free→paid ≥3% of 30-day actives after 3+ weeks of paywall; referral K ≥0.2 | **If YC rejects:** reapply to the next batch, answering "What changed?" with 6–12 weeks of new data. **Only now**, with 4+ weeks of retention data: Anthology (vendor-ecosystem framing, Q1b), speedrun SR009 out-of-window, then first-cheque funds and angels (Founders Inc, Pioneer, Precursor, Hustle Fund). A pre-seed ($0.5–1.5M) only if the retention bars are met |

**Metric definitions and targets** (estimates calibrated to the evidence above; medium-low confidence)

| Metric | Definition | ~Dec 18 (20 users) | ~Jan 8 (~100) | YC submission (~Feb 8) | ~Mar 4 |
|---|---|---|---|---|---|
| Installs | Downloads that launch the app | 20 | ~100 | 1,000–2,500 | 2,000–5,000 |
| Activation | AI connected, plus a first dictation, ask or meeting within 24h | ≥75% (with the founder's help) | ≥60% | ≥35–40% (self-serve) | ≥40% |
| Week-1 retention (D7) | Active in days 7–13 after install | ≥60% | ≥40% | ≥25–30% | ≥25% |
| Week-4 retention (D30) | Active in week 4 | — | — | ≥30% of December cohort | ≥15–20% across cohorts |
| WAU | Distinct users with ≥1 real use in 7 days (telemetry) | 15+ | 40–60 | 200–500 | 400–1,000 |
| Weekly growth | WAU week over week | n/a | n/a | ≥7–10% for 3 weeks after the spike | ≥7% |
| Referral | Activated invitees per activated user (K) | — | ≥0.3 | ≥0.2 | ≥0.2–0.3 |
| Replaced / cancelled | Weekly check (self-reported) | ≥5 name a replaced tool | ≥15 | ≥30 replaced; ≥10 cancelled or downgraded a paid plan | ≥25% of payers cancelled an add-on |
| Free→paid | Payers ÷ 30-day actives | — | — | optional | ≥3% |
| Plan-limit hits | Share of ChatGPT Plus users hitting a limit weekly because of Cuey | track | track | <10% | <10% |

These are an order of magnitude below the earlier plan (WAU 3,000–5,000 by YC), which wrongly assumed an existing beta base. For a team with no audience, the bar YC weighs is steady growth and retention (5–10% a week; D30 heading toward 30%), not totals.

**Plan notes**
- **Time split until launch** (high confidence): about 50% users (onboarding calls, the weekly check, clips); 40% product (onboarding, reliability, dictation cleanup); 10% approvals and applications. A solo founder cannot also build Windows or Team.
- **Accelerator applications are fine; pitching investors is not, yet.** Vercel X, Betaworks and YC are designed for idea and pre-seed teams, and reapplying with progress is normal. Pitching angels or funds with no data wastes a first impression (founder's instruction, consistent with [fit_and_pitch.md](fit_and_pitch.md) Q4).
- **Vercel X has a sequencing catch:** it excludes anyone who has "raised an institutional seed round". Close no institutional money before its decision, and if accepted, plan the January launch around the SF programme (Jan 19 – Mar 2).
- **Keep the vendors on side** (medium-high confidence). Use documented paths only, keep written correspondence, and follow the branding rules: no "Claude Code" in names; "Powered by Claude" only as Anthropic permits.

**Kill and pivot criteria** (medium confidence on thresholds; the point is to set them before seeing the data)

*Day 14 (about Dec 18):*
- Fewer than 12 of 20 hand-onboarded users activate, or fewer than 8 still use it in week 2. The core loop does not work even with the founder's help. Narrow to the single most-used feature before going wider.

*Day 35 (about Jan 8, before launch):*
- Fewer than 60 installs or WAU under 30, or fewer than 10 weekly-check answers name a replaced tool. Postpone the public launch by two weeks and reposition: privacy and on-device meetings, or developers first (R3).
- **Connection blocked.** No approved or clearly compliant ChatGPT path that a non-developer can finish in under 2 minutes, and no answer from OpenAI. Use R2 (OpenAI's open-source track) if it qualifies; otherwise R3.

*Day 60 (about Feb 2):*
- Launch brought fewer than 300 downloads, or self-serve activation is under 25%, or launch-cohort week-1 retention is under 15%. Still apply to YC with honest numbers, but switch the strategy to R2 or R3.

*Day 90 (about Mar 4):*
- **Retention.** Week-4 retention under 10% across cohorts. There is no habit.
- **Growth.** WAU under 150 and flat (under 5% weekly) for four weeks, with under 20% of new users from referral or organic posts. No repeatable channel.
- **Thesis.** No user reports cancelling or downgrading a paid AI tool, or free→paid is under 1% after four weeks of paywall. "Stop paying twice" does not monetise.
- **Allowance pain.** More than 25% of active ChatGPT Plus users hit plan limits weekly because of Cuey. Move heavy work on-device or reprice.
- **Platform.** OpenAI ships system-wide dictation *and* bot-free meetings to Plus, and fewer than 15% of Cuey users connect more than one AI source. Pivot to the privacy niche or seek a team acquisition.
- **Terms.** Any written objection from OpenAI, Anthropic or Google to Cuey's integration. Stop that path immediately and reassess.

*If several criteria trip, the realistic options are:*
1. R2, the open-source on-device engine (the OpenWhispr and Meetily pattern);
2. R3, developers first, with the coding-agent integrations Cuey already has (see [fundable_strategy.md](fundable_strategy.md) R1);
3. a team acquisition. Meta–Limitless, Meta–Conductor and Factory–HumanLayer show acquirers buy teams in this slice, and the clean entity and IP from phase 0 make that possible.

### Gaps
- All metric targets are estimates. No bring-your-own-subscription consumer app has published early metrics. The comparables' early numbers are mostly secondary or self-reported, and their exact dates differ across sources.
- The Wispr "first 500 onboarded" claim comes only from a podcast-page search summary; the page itself returned 429. Granola's beta size is given as about 100 or 150 depending on the source.
- Dates to confirm before acting: the Vercel X cut-off (the page and blog conflict), the X27 deadline, the next YC batch for reapplication, Betaworks Spring '27 dates and theme, and the SR009 window.
- Founder-only inputs that would reset the plan: the size of the founder's network of meeting-heavy AI subscribers, social reach, ability to produce video, runway, ability to attend in SF (Vercel X, YC) or NYC (Betaworks), and cofounder candidates.
