# HeyCuey (heycuey.com): product profile and how an accelerator partner would see it on a first look

Research date: 2026-12-04. Sources: every page the site serves (home, /privacy, /terms), the site's JavaScript bundle (where all homepage copy lives), the download endpoint's HTTP headers, and web searches for "HeyCuey", "heycuey.com", "Hey Cuey" and "Cuey" with product terms. Raw downloads were saved under /tmp/claude-0/s/115388395357/scratchpad/heycuey/raw.

**Read this first.** heycuey.com is **not a restaurant product.** The brand on the site is **"Cuey"**. The word "HeyCuey" appears only in domain names (heycuey.com, api.heycuey.com, privacy@heycuey.com). Cuey is a **macOS meeting assistant for software developers**. It listens to calls on your Mac and passes questions to the AI coding agent you already use (Claude Code, Cursor, Codex and others). The site never mentions restaurants, POS systems, delivery platforms, phone ordering or reservations. The research folder this note sits in is named "restaurant-app", but nothing in that repo mentions Cuey. If the founder meant a different product, it is not the one at heycuey.com. One similarly named product does answer phones for local businesses: "HeyCue Pro" from heycue.ai, a different company (see the last section).

How the site is built: heycuey.com is a single-page React app hosted on Vercel. The HTML contains only a title, a meta description and an empty `<div id="root">`. All visible copy is rendered by JavaScript. robots.txt and sitemap.xml both return 404. The only routes are `/`, `/privacy` and `/terms`. The site has no separate pricing, blog, about, team or careers page. The homepage HTML was last modified 2026-12-04 14:28 GMT, which is the day of this research.

---

## 1. What exactly does HeyCuey (Cuey) do: product, features, customer, user, problem, self-description

### Takeaway
Cuey is a Mac app that lives in the notch area at the top of the screen. During a call it transcribes the audio on-device, works out who is speaking, spots questions aimed at you, and hands them to your own coding agent. The agent then answers privately using your repo, tickets and notes. Between calls you hold Control+Option to talk to that agent. The target user is an individual software engineer who already uses an AI coding agent and sits in engineering meetings. Every example on the site is an engineering incident review. Nothing relates to restaurants.

### Cited Findings
**How it describes itself**
- Page title: "Cuey — bring your agent into the meeting". Meta description: "Cuey listens to your calls on your Mac and spots the questions meant for you. The coding agent you already use answers them, privately, at the top of your screen. Between calls, hold two keys and ask it anything." — [heycuey.com home HTML](https://heycuey.com)
- The H1 is "Bring your agent / *into the meeting.*" Directly under it is the line "Free beta · macOS 14.4+ · Apple Silicon · needs an activation key" and a prompt: "Try it: hover just under the notch". — [heycuey.com (copy in site JS bundle)](https://www.heycuey.com/assets/index-CsxmEgHw.js)
- The scroll-driven story beats read: "It hears the call, *on your Mac.*" / "It knows when a question *is for you.*" / "Your agent takes it, *with your repo, tickets and notes.*" / "The answer, with its sources. *Private to you.*" / "You said it. *Your agent found it.*" — [heycuey.com](https://heycuey.com)
- The footer tagline reads "Cuey brings your coding agent into your calls." The privacy policy calls it "a macOS meeting assistant". — [heycuey.com](https://heycuey.com); [Privacy Policy](https://www.heycuey.com/privacy)
- Section headings, in order: "Every word, cleaned up as it's written." / "Open the island. It's the whole app." / "Before the call, during it, after it, and next week." / "Between calls, your agent is two keys away." / "Bring your agent: Claude Code, Cursor, Codex, GitHub Copilot, Gemini or Antigravity" / "Your agent. Your Mac. Your meeting." (privacy) / "Next: a meeting for your team's agents." / "Questions" (FAQ) / "Bring your agent into the meeting." (early-access call to action). — [heycuey.com](https://heycuey.com)

**Core features (as the site describes them)**
- **Before the call:** "Cuey reads your calendar and readies your agent before you join: what was decided last time, what's still open, who's coming." The agent "reads the invite and tickets before each meeting." It "also starts on its own when the call does." — [heycuey.com](https://heycuey.com)
- **During the call:**
  - "Cuey writes the call down on your Mac, tells the voices apart, spots the questions for you and keeps each decision as it's made."
  - The transcript is "cleaned up as it's written". Fillers and false starts are removed, punctuation is added, names follow the spelling in the invite, and "the raw words are kept".
  - Answers appear "under the notch, only for you", "with its steps and sources".
  - You can add notes (#todo, #decision), screenshots and files. There is also an "Answer this" button for questions Cuey did not catch. — [heycuey.com](https://heycuey.com)
- **After the call:** "your agent reads the whole meeting once and writes down what was decided, what's still open and what was said." The recap can be copied or saved as .md. "Your agent can draft the change from what it found. You read it and copy the patch; applying it from Cuey is off during the beta." — [heycuey.com](https://heycuey.com)
- **Next week (memory):** "Your agent searches past decisions through Cuey's memory, so 'didn't we already decide this?' gets a real answer." The app also offers search across meetings and to-dos tracked across meetings. — [heycuey.com](https://heycuey.com)
- **Between calls:** "Hold Control and Option anywhere on your Mac and talk… Let go, and your own agent answers. Circle something while you hold, and it sees what you circled." Also: "nothing goes to your agent until you tap Send." — [heycuey.com](https://heycuey.com)
- **Agent monitor:** "The coding agents you start yourself show beside the notch: what each one is working on, and which one needs you." You can approve or deny Claude Code and Codex permission prompts from the notch. — [heycuey.com](https://heycuey.com)
- **How the agent reads the meeting:** Cuey registers a read-only "cuey-memory" tool server in the agent's settings. It listens only on the Mac and requires a secret token. — [Privacy Policy §4.10](https://www.heycuey.com/privacy)
- **Roadmap:** "We're working toward a room where your team's agents meet, each one with its owner's context. Your team keeps the agent it already uses." The mockup shows "A question goes to the right person's agent." — [heycuey.com](https://heycuey.com)
- **A nuance on answering:** the homepage says the agent "answers" the questions Cuey spots. The privacy policy says "By default Cuey does not answer detected questions automatically." — [heycuey.com](https://heycuey.com); [Privacy Policy §5](https://www.heycuey.com/privacy)

**Problem, customer and user**
- Every demo scenario is an engineering meeting. A "Checkout incident review" with Maya, Dev and Sam traces checkout 502 errors to commit 4f2a1c9 in retry.ts, with Linear tickets (CHK-218), CI, and a patch to retry.ts. — [heycuey.com](https://heycuey.com)
- The Terms allow organisational use: "If you use Cuey for an organisation, you confirm that you have authority to bind it." The licence is "for your own internal business or personal use". — [Terms §1, §3](https://www.heycuey.com/terms)
- No restaurant, hospitality, POS, delivery or ordering content appears anywhere on the site, the privacy policy or the terms. — [heycuey.com](https://heycuey.com); [Privacy](https://www.heycuey.com/privacy); [Terms](https://www.heycuey.com/terms)

### Inferences
- (Inference) The problem being solved: engineers get asked questions in meetings that their coding agent could answer from the repo, tickets and history, but the agent is not in the room. Afterwards they have to relay meeting context back to the agent by hand. Cuey removes that relay step in both directions.
- (Inference) The buyer and the user are the same person today: an individual developer on an Apple-silicon Mac who already pays for a coding agent. The team or organisation buyer is a roadmap item, not the current product.
- (Inference) The brand is "Cuey" and the domain prefix "hey" is a domain workaround. An outsider who searches "HeyCuey" will not find the brand name used that way on the site.

### Gaps
- The site does not state what fraction of detected questions are answered automatically versus on request. The marketing copy and the privacy policy differ slightly, as noted above.
- I could not see the real app. Every UI shown on the site is a scripted simulation ("The words are scripted here. In Cuey, they're yours."). I did not download or run the roughly 100 MB DMG.

---

## 2. Business model: pricing, plans, trial, integrations, onboarding, platforms

### Takeaway
Cuey is free during the beta, has no published pricing, and is gated by activation keys you request by email. It runs only on macOS 14.4+ with Apple silicon and is distributed as a self-updating DMG. It has no web, iOS, Android or Windows version. Its integrations are developer tools: six coding agents, Google and Microsoft calendars, and GitHub, Linear, Jira and Notion. Cuey runs no AI of its own. The user's agent does all the language-model work under the user's own account.

### Cited Findings
**Pricing and plans**
- "Free beta, for Macs with Apple silicon. Cuey needs an activation key, and it updates itself. No key yet? Write to us for one." The link is a mailto with the subject "Cuey early access". — [heycuey.com](https://heycuey.com)
- "The beta is free. We may start charging after the beta. Paid plans will have separate terms that you must accept before you pay." — [Terms §4](https://www.heycuey.com/terms)
- The server's licence record stores "plan, seat limit, period, status". — [Privacy Policy §4.1](https://www.heycuey.com/privacy)
- Activation renews about once a day. With no server contact the app has "a short grace period (about three days)". — [Terms §3](https://www.heycuey.com/terms)

**Platforms and distribution**
- Requirements are macOS 14.4+ and Apple Silicon. — [heycuey.com](https://heycuey.com)
- The download is `https://api.heycuey.com/download/Cuey.dmg`: about 99.7 MB (content-length 99,660,220 bytes), last modified 2026-11-28. — [Cuey.dmg (HTTP headers)](https://api.heycuey.com/download/Cuey.dmg)
- Apple "Notarises the app so macOS will open it". — [Privacy Policy §6.1](https://www.heycuey.com/privacy)
- On-device models (speech, speaker recognition, question detection) are "About 700 MB in total. They stay on this Mac." Models download from Cuey's server, Hugging Face and GitHub releases. — [heycuey.com](https://heycuey.com); [Privacy Policy §4.3](https://www.heycuey.com/privacy)

**Integrations**
- **Agents:** "Claude Code, Cursor, Codex, GitHub Copilot, Gemini and Antigravity." The privacy policy names Gemini CLI. "Your agent keeps its own tools. Cuey adds the meeting." — [heycuey.com](https://heycuey.com); [Privacy Policy §2](https://www.heycuey.com/privacy)
- **Calendars:** Google Calendar and Microsoft. **Work tools:** GitHub, Linear, Atlassian (Jira) and Notion. — [Privacy Policy §4.5, §6.2](https://www.heycuey.com/privacy); [Terms §8](https://www.heycuey.com/terms)
- **Call apps:** "it doesn't plug into any one call app". Cuey reads the active-speaker indicator from Zoom, Google Meet or Microsoft Teams through macOS Accessibility. — [heycuey.com FAQ](https://heycuey.com); [Privacy Policy §4.7](https://www.heycuey.com/privacy)
- **Infrastructure:** Google Cloud (Compute Engine us-central1), Supabase (Postgres, AWS us-east-2), Vercel for the website, Microsoft 365 via GoDaddy for email. — [Privacy Policy §6.1](https://www.heycuey.com/privacy)

**Onboarding (as shown in the site's simulated app UI and the legal pages)**
- First you get an activation code. You then accept the Terms by clicking when Cuey first runs. — [Terms §1, §3](https://www.heycuey.com/terms)
- The simulated setup screen lists "Microphone and call audio", the model download "· about 700 MB", and screen access "· only for screenshots". It also says "Two things make Cuey useful from the first call", including "Connect a calendar so your agent can read invites before meetings (Google Calendar / Microsoft)". — [heycuey.com](https://heycuey.com)
- Cuey needs the Accessibility permission for speaker detection. Hold-to-talk and Point-and-say are on by default. — [Privacy Policy §4.7, §4.9](https://www.heycuey.com/privacy)

### Inferences
- (Inference) The "plan, seat limit" fields suggest seat-based paid plans are planned. No price points are public.
- (Inference) Because users bring their own agent and model, Cuey's variable inference cost is close to zero. That is good for margins. It also means Cuey sits on top of other companies' agents, which raises questions about how much value it can capture.
- (Inference) Email-gated activation keys keep the beta controlled. They also slow top-of-funnel growth and add friction for anyone trying the product.

### Gaps
- No price, plan names or trial-to-paid terms are published.
- Windows and Intel Mac support are not mentioned, nor is any plan for them.

---

## 3. Visible public proof: logos, testimonials, numbers, press, launches, app stores, social, team, jobs

### Takeaway
I found no public proof of traction. The site shows no customer logos, testimonials, case studies, user counts, press, launch posts, social links, team page or job posts. Web searches for "HeyCuey", "heycuey.com" and "Cuey" with product terms returned no third-party mention of this product. The visible signs suggest it went public within the last week or so: the DMG is dated Nov 28, the legal pages are effective Nov 30 and Dec 1, and the site was updated Dec 4, 2026.

### Cited Findings
- **The site itself:** the JS bundle contains only one external URL, the DMG download. It links to no X, LinkedIn, GitHub, Discord, Product Hunt or Instagram account, and the HTML has no Open Graph image or Twitter card tags. The footer links only to "How it works", "Between calls", "Privacy", "Early access", "Privacy policy" and "Terms". — [heycuey.com (bundle)](https://www.heycuey.com/assets/index-CsxmEgHw.js)
- **Dates:**
  - The privacy policy took effect 2026-11-30 and was last updated 2026-12-01.
  - The Terms took effect and were last updated 2026-11-30.
  - The DMG was last modified 2026-11-28.
  - Both documents describe the beta: "Cuey is in beta, and this policy describes the beta." — [Privacy](https://www.heycuey.com/privacy); [Terms](https://www.heycuey.com/terms); [Cuey.dmg](https://api.heycuey.com/download/Cuey.dmg)
- **Analytics:** "No analytics, cookies, crash reporting or ads. Usage counts are off unless you turn them on." — [Privacy Policy §2](https://www.heycuey.com/privacy)
- **Web search:** "HeyCuey" returned only Spanish slang ("güey") and unrelated usernames, with no page about this product. — [SpanishDict "hey guey"](https://www.spanishdict.com/answers/168991/hey-guey)
- **Product Hunt:** listings named "Cuey" belong to other products: a webhook and cron scheduler, and a Chrome extension that cross-checks ChatGPT, Claude and Gemini answers (cuey.io). Product Hunt returned a Cloudflare 403 to direct fetches, so I saw these only through search results. — [Product Hunt: Cuey](https://www.producthunt.com/products/cuey); [Product Hunt: cuey-2](https://producthunt.com/products/cuey-2); [cuey.io](https://cuey.io/)
- **App stores:** there is no App Store or Mac App Store listing. The app is a notarised DMG download, so no store ratings exist. — [Privacy Policy §6.1](https://www.heycuey.com/privacy); [heycuey.com](https://heycuey.com)
- **Company:**
  - The Terms name the contracting party only as "Cuey" ("Cuey", "we", "us"), with no Inc. or LLC suffix.
  - Governing law is "the State of Georgia, USA". Cuey "is based in the United States".
  - The contact is a mailing address in Georgia, USA (not reproduced here) and the role address privacy@heycuey.com.
  - No founder or team names appear on the site. — [Terms §1, §17, §20](https://www.heycuey.com/terms); [Privacy Policy §1, §7](https://www.heycuey.com/privacy)

### Inferences
- (Inference) A partner will see no proof of traction at all on the public surface. Any user, usage or retention numbers will have to come from the application itself.
- (Inference) The Terms name no legal entity, and governing law is Georgia rather than Delaware. A partner may ask whether the company is incorporated, and whether it is a Delaware C-corp, which YC-style investments normally require. This is a reading of the legal pages, not a confirmed fact about the company's legal status.
- (Inference) The client-rendered site, the missing robots.txt and sitemap, and the absent social links make the product hard to find through search. A partner who searches "HeyCuey" will mostly find unrelated results.

### Gaps
- I could not check LinkedIn or X directly. Web search surfaced no company pages on either. Brand-new pages may simply not be indexed yet.
- No usage, waitlist, activation-key or download numbers are public.
- I did not check Hacker News "Show HN" or Reddit beyond general web search. Nothing turned up there.

---

## 4. Is the product AI-centric, and how?

### Takeaway
Yes, but in an unusual way. Cuey is an AI-native agent interface that deliberately runs no large language model of its own. It runs on-device ML models for speech-to-text, speaker recognition and question detection. All reasoning, answering, summarising and code drafting is delegated to the user's existing coding agent. It is not a restaurant voice agent or chatbot. It is a meeting-context layer and voice interface for developer coding agents.

### Cited Findings
- "Cuey runs no AI cloud of its own. Your agent does the thinking, with the provider you already chose." — [heycuey.com](https://heycuey.com)
- "Cuey does not run its own AI. It hands meeting content to the coding agent you chose and installed." The agent "sends it to its own provider under your account and that provider's terms". — [Privacy Policy §2](https://www.heycuey.com/privacy)
- "Speech-to-text, telling voices apart and spotting the questions meant for you all run on your Mac." — [heycuey.com FAQ](https://heycuey.com)
- Voiceprints are created on-device for each speaker, including other participants, and "are stored only on your Mac". — [Privacy Policy §2, §4.7](https://www.heycuey.com/privacy)
- After each meeting Cuey sends the full transcript to the agent by default, so the agent can write "a summary, decisions, to-dos, a cleaned transcript and suggested speaker names". — [Privacy Policy §5](https://www.heycuey.com/privacy)
- The kinds of AI involved, as the site describes them:
  - live question detection, with answers routed to the agent;
  - push-to-talk voice queries plus screen-circling for visual context ("Point and say");
  - a meeting memory exposed to agents as read-only tools;
  - agent-drafted code patches (applying them is disabled in the beta);
  - monitoring and permission approval for running coding agents. — [heycuey.com](https://heycuey.com); [Privacy Policy §4.9, §4.10](https://www.heycuey.com/privacy)
- "No bot joins your call. Cuey listens through your Mac's own audio." — [heycuey.com](https://heycuey.com)

### Inferences
- (Inference) This "bring your own agent" design makes Cuey a complement to Claude Code, Codex, Cursor and similar agents rather than a competitor. It also leaves Cuey exposed if those agent vendors add meeting or voice context themselves.
- (Inference) The custom on-device stack (STT, diarization, voiceprints, question detection) is the main technical moat the site shows. A partner would likely probe how much of it is proprietary and how much is off-the-shelf open models.

### Gaps
- The site does not name the on-device models or vendors (only that they come from Hugging Face and GitHub releases), and gives no accuracy figures for question detection or speaker labels.

---

## 5. First-impression audit from an accelerator partner's point of view

### Takeaway
(Mostly inference, grounded in the cited site content.)

- **Clarity:** a technical partner will get the core idea within 10 seconds: your AI coding agent, inside your meetings, privately. A non-technical partner may stumble on "your agent".
- **Customer:** obvious from the demo (engineers using coding agents), but not stated in a words-of-one-line ICP.
- **Traction:** there is no visible evidence of any kind.
- **Main doubts:** monetisation, platform risk from the agent vendors and incumbents, distribution limits (Mac-only, key-gated, very hard to find by search, crowded name), recording and biometric legal exposure, and who the team is.
- **Strengths:** product craft, a clear "why now", privacy-first architecture with near-zero inference cost, and a team-agents vision that tells a bigger-market story.

### Cited Findings
**What a partner sees in the first 10 seconds**
- The title, H1 and subhead are listed in Q1. The first concrete facts shown are "Free beta · macOS 14.4+ · Apple Silicon · needs an activation key". — [heycuey.com](https://heycuey.com)
- The subhead says "The coding agent you already use", and the agent list names Claude Code, Cursor, Codex, GitHub Copilot, Gemini and Antigravity. — [heycuey.com](https://heycuey.com)
- The site is a scroll-driven interactive demo with a simulated notch "island" ("Try it: hover just under the notch"; "Try it: touch and hold the screen, then circle the spike"). — [heycuey.com](https://heycuey.com)

**Facts a partner would flag**
- **Monetisation:** free beta, "We may start charging after the beta". — [Terms §4](https://www.heycuey.com/terms)
- **Access:** activation key required, requested by email. Apple silicon only. — [heycuey.com](https://heycuey.com)
- **Agent capability:** "Applying changes from Cuey is off during the beta." — [heycuey.com](https://heycuey.com)
- **Legal exposure:**
  - The Terms put recording-consent duties on the user. They say many places "require the consent of everyone on a call", and the user must "Tell every participant".
  - The privacy policy says voiceprints of other participants are made without asking them, and that "Voiceprints are biometric data in many places (for example in Illinois, Texas, Washington, California, Colorado and under the GDPR)". — [Terms §6](https://www.heycuey.com/terms); [Privacy Policy §4.7](https://www.heycuey.com/privacy)
- **Security:** the Terms warn that meeting, ticket or invite text "could be crafted to mislead an agent". They also say the agent "can also read and write files, run commands and use tools under its own permissions." — [Terms §7](https://www.heycuey.com/terms)
- **Vision:** "Next: a meeting for your team's agents." — [heycuey.com](https://heycuey.com)

**Name collisions a partner will hit when searching**
- getcuey.com is "Cuey: Teleprompter App for Mac" (also macOS 14+). — [getcuey.com](https://getcuey.com/)
- cuey.io is "Cuey | De-risk AI answers without leaving ChatGPT, Claude, or Gemini". — [cuey.io](https://cuey.io/)
- cuey.ai is "Cuey - The Support Platform That Understands Smart Devices". — [cuey.ai](https://cuey.ai/)
- Product Hunt has a separate "Cuey" for scheduling webhooks and crons. — [Product Hunt: Cuey](https://www.producthunt.com/products/cuey)
- heycue.io ("Cue") describes itself as "Cue for Mac and Windows: dictate text, ask about chosen material, give Agent a task and record meetings with permission". That overlaps both the name and the category. — [heycue.io](https://heycue.io/)
- heycue.ai ("HeyCue") is an AI assistant from RippleCue, LLC. According to a search result summary I did not verify, it includes a "HeyCue Pro" tier that answers a local business's phone. — [heycue.ai](https://heycue.ai/)

**Similar products a partner may pattern-match to** (incidental finds, not a full competitor map)
- Coding-agent notch apps: AgentPeek ("Your coding agents, in the Mac notch"), AgentNotch, Pushary ("Every agent accessible via your Mac's notch") and Vibe Island. — [AgentPeek](https://www.producthunt.com/p/agentpeek/agentpeek-2); [AgentNotch](https://www.producthunt.com/posts/agentnotch); [Pushary](https://www.producthunt.com/p/pushary/pushary-5); [Vibe Island](https://github.com/vibeislandapp/vibe-island)
- AgentCall lets AI agents such as Claude Code and Cursor join Meet, Zoom or Teams as a participant. That is the opposite of Cuey's no-bot approach. — [AgentCall](https://agentcall.dev/)

### Inferences
**How clear the pitch is in 10 seconds** (inference)
- Clear to a technical partner: "Bring your agent into the meeting" plus "the coding agent you already use answers them, privately" is a crisp, novel one-liner.
- Less clear to a generalist: "agent" is ambiguous, and the visual demo works best on a desktop. The page never states the ICP outright (for example, "for engineers who use Claude Code/Cursor"). The example does all that work.

**Is the customer obvious?** (inference)
- The user is obvious: a developer on a Mac.
- The paying customer is not. Does the individual developer pay, or the engineering org? Team plans exist only as a roadmap item.

**Evidence of traction** (inference)
- None is publicly visible. A partner would rely entirely on the application: weekly active users, meetings captured, questions answered, retention, and any paid or committed pilots.

**Questions a partner would likely ask** (inference)
1. How many people have activation keys, and how many use it weekly? What are the week-4 retention, meetings per user per week, and questions answered per meeting?
2. Who pays, how much, and when? With no inference COGS, what is the pricing hypothesis: per seat, per team, or premium memory?
3. Platform risk: what stops Anthropic, OpenAI, Cursor or GitHub from adding meeting context or voice to their agents? What stops meeting-notes incumbents from adding agent hand-off? Why do they need Cuey?
4. Is the wedge "agent answers in meetings", "push-to-talk to your agent" or "agent monitor in the notch"? The site shows all three. The last two overlap with several notch apps launched recently.
5. Distribution: how will a Mac-only, Apple-silicon-only, key-gated beta reach developers? Is there a community, launch or content plan? There is currently no social presence.
6. Legal and enterprise: how will enterprises handle all-party consent and on-device voiceprints of non-users (BIPA-type exposure)? How will security teams view an always-listening app that feeds live meeting text to an agent with shell access, given the prompt-injection risk the Terms themselves note?
7. Team: who is building it, full-time or not, and with what background in on-device speech/ML and developer tools? The site shows no names.
8. Company: is there an incorporated entity? The Terms name only "Cuey" with Georgia governing law.
9. Name: the "Cuey"/"Cue" space is crowded (at least five similarly named products). Is there trademark risk, and how will people find it by search?

**Strengths a partner would likely credit** (inference)
- A strong "why now": it rides the 2025–26 spread of coding agents and exposes meeting memory to them as tools.
- Product craft and specificity: a polished interactive demo, and unusually detailed privacy and terms pages that show engineering depth (on-device STT, diarization, a read-only memory tool server, a content-free relay server).
- A privacy-first, no-bot design. This is a real differentiator against bot-based notetakers.
- A business model with near-zero inference COGS.
- A credible path from a single-player tool to a multiplayer "team agents' meeting", which is a bigger-market story.

### Gaps
- I could not verify any metrics, team details or funding, because none are public.
- Competitor details for the lookalike products come mostly from search-result snippets and page titles. I did not research them in depth (a separate task).
- I did not run the app, so I could not judge real product quality, question-detection accuracy or latency.
