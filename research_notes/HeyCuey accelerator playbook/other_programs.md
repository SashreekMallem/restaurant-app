# Other accelerators, fellowships and pre-seed programs for Cuey (beyond the YC / Techstars / speedrun set)

Research date: 2026-12-04 (pages fetched about 16:00–16:40 UTC). Scope: programs the earlier notes did **not** cover. YC, Techstars, a16z speedrun, PearX, Neo, HF0, AI Grant, Alchemist, SPC, EF, Antler, 500 Global, Peak XV Surge, Seedcamp, Plug and Play and Google for Startups are excluded. For the Menlo × Anthropic Anthology Fund and Vercel X, this note adds only what `fundraising_mechanics.md` and `fit_and_pitch.md` lack. Neither of those files was modified.

**The case.** Cuey is a free-beta macOS app from a US-based solo founder. It listens to meetings on-device with no bot, and the user's own coding agent (Claude Code, Cursor, Codex, Copilot, Gemini) helps during the call and acts on it afterwards. It has no public traction or pricing. Its website is hosted on Vercel, and its backend runs on Google Cloud and Supabase. (Sources for the hosting are in `heycuey_profile.md`, which cites heycuey.com/privacy §6.1 and Terms §20.) **[SIBLING]**

**Labels**
- **[SAY]**: the program's own words, from its official page as downloaded or fetched today.
- **[SNIPPET]**: seen only in a search-result summary of the cited page, because the page itself blocked or 404'd the fetch. Treat it as lower confidence.
- **[3P]**: third-party aggregator or press. Flagged where it conflicts with official sources.
- **[UNCONFIRMED]**: could not be verified.
- **[SIBLING]**: taken from another note in this folder.
- All **fit ratings are inferences** and are labelled as such.

**Method and access limits**
- Official pages were downloaded with plain `curl` (default user agent) into `/tmp/claude-0/s/115388395357/scratchpad/otherprograms/raw/<name>/` and converted to text with a stdlib parser run under `python3 -I`.
- These sites refused or 404'd: sequoiacap.com/arc (404), mercatus.org/emergent-ventures (403), faq.stationf.co (403), f.inc/apply (403), resources.github.com/github-fund (403), startups.aws.com/programs/generative-ai (404), startx.com/faq (TLS error), fellowship.somacap.com (proxy 502). For these, I relied on search-result summaries or press, and marked each such fact.
- No contact details were collected.

---

## Q1. Developer-tool and AI-platform programs: are they active, what do they offer, and do they fit Cuey?

### Takeaway
- **The one time-critical item:** Vercel's official Vercel X page today reads **"Applications open until Dec 4"**. Its 18 Nov blog post, which the earlier notes relied on, says Nov 29.
  - Cuey's site is hosted on Vercel, so the founder appears to meet the "Vercel customer" rule. **Apply today if at all possible.**
- **The Anthology Fund's own updates add three useful facts:**
  - it writes pre-seed first cheques;
  - it does not require building on Anthropic;
  - its portfolio includes Wispr Flow, a voice app for the Mac.
- **The big-cloud and GPU programs** (AWS GAIA, Microsoft, NVIDIA Inception, Cloudflare Launchpad) are credits and perks programs. Most fit Cuey poorly, because Cuey runs no AI cloud.
- **OpenAI's Converge, the Mozilla Builders Accelerator and the GitHub Accelerator** show no 2026 intake.
- **No coding-agent company (Cursor/Anysphere, Replit) runs a public startup fund** that I could find.

### Cited Findings

**Vercel X (formerly the Vercel AI Accelerator): new and corrected facts only**
- [SAY] The official page, fetched 4 Dec 2026, shows **"Applications open until Dec 4"**. The same text appears at vercel.com/ai-accelerator. — [Vercel X](https://vercel.com/x)
  - This conflicts with the launch post (18 Nov 2026): "Applications close at 11:59 p.m. PT on Sunday, November 29, 2026. Decisions will be released in mid-December." — [Vercel blog](https://vercel.com/blog/vercel-x)
  - **[UNCONFIRMED]** whether Dec 4 is a deliberate extension, and what time of day it closes.
- [SAY] FAQ on the program page:
  - "a six week, in person accelerator for pre-seed stage founders building AI-native companies," held at the Vercel SF office.
  - It runs "January 19, 2027 and ends with Demo Day on March 2, 2027." Founders "must plan to be in San Francisco for the full duration."
  - "Vercel X takes zero equity… The winner of Demo Day will receive a check from Vercel Ventures."
  - "Solo founders and teams of up to three can apply." Founders "from anywhere in the world" may apply.
  - "Over $9M in credits from 30 partners."
  — [Vercel X](https://vercel.com/x)
- [SAY] Eligibility: "You must be a Vercel customer and must not have participated in a traditional VC accelerator or raised an institutional seed round." Applicants must be "at or above the age of majority" and "able to commit to the full six weeks in person." The cohort is 40 teams. — [Vercel blog](https://vercel.com/blog/vercel-x)
- [DATA] **The 2026 Vercel AI Accelerator** (the previous edition):
  - 39 teams, announced 16 Mar 2026, with "$8M+ in partner credits (AWS, Anthropic, OpenAI, Cartesia, ElevenLabs, and more)." — [Vercel, 2026 cohort](https://vercel.com/blog/2026-vercel-ai-accelerator-cohort)
  - Demo Day was April 16. "Three teams took home $100K+ in credits and prizes, and the first-place team also received an investment from Vercel Ventures": that was **Rex** (AI for accounts receivable).
  - Every team got "over $200K to build with." "The 40 alumni from the last cohort have raised over $100M." The 2025 winner was Stably.
  — [Vercel, 2026 recap](https://vercel.com/blog/2026-vercel-ai-accelerator-recap)
- [DATA] **Dev-tool and agent companies in the 2026 cohort** (one-liners in Vercel's words, paraphrased):
  - **CodeYam:** "simulations to create a powerful AI-native software development experience."
  - **Hacktron AI:** an "AI teammate for security" built into the development lifecycle.
  - **Hotfix:** an "AI production operator that connects to your codebase and cloud infrastructure."
  - **Smithery:** "connectivity infrastructure to enable the agent economy."
  - **Grid58:** an "operating system for making software."
  - **Milq:** "Lovable for iOS — a delightful Mac app for building Swift applications."
  - **HiveBase:** "an AI Chief of Staff, a living company brain, and agents that run your code."
  - **Archival:** "how teams are actually using AI."
  — [Vercel, 2026 cohort](https://vercel.com/blog/2026-vercel-ai-accelerator-cohort)

**Menlo × Anthropic Anthology Fund: additions only**
- [SAY] Focus areas on the fund page include:
  - "AI infrastructure – including DevX tools and middleware – that advances the use of Claude and other LLMs";
  - "Consumer AI solutions."
  Perks include "biannual demo days" with Anthropic leaders, "quarterly deep dives," and "fractional workspace in Menlo's San Francisco and Menlo Park offices." The page gives the Anthropic credits as $25,000 in one place and $30,000 in the FAQ. — [Menlo Anthology Fund](https://menlovc.com/anthology-fund/)
- [SAY] The Q2 2025 update describes three cheque types:
  - "First investment (Pre-Seed) for incredibly talented founders building in AI."
  - "Lead or smaller supporting check for Seed/Series A companies."
  - "Supporting investments in companies with strategic benefit to Anthropic."
  It adds: "We do not require companies to use or be built on Anthropic." After a small first cheque, "we usually aim to lead the next round." Menlo had "partnered with more than 30 Anthology companies." — [Menlo, Q2 2025 update](https://menlovc.com/perspective/q2-2025-update-from-the-anthology-fund/)
- [SAY/DATA] The Q3 2025 update reports the "portfolio has now grown to 45+ companies with 12 new additions this quarter."
  - Named graduates: "OpenRouter, Clerk, Goodfire, WisdomAI, **Wispr Flow**, Ndea, Prime Intellect, and Chai Discovery."
  - Menlo claims "nearly 2–3x" higher graduation rates to later rounds. This is Menlo's own statistic and is unverified.
  — [Menlo, Q3 2025 update](https://menlovc.com/perspective/q3-2025-anthology-fund-update/)
- No 2026 Anthology quarterly update was found this session (see Gaps).

**OpenAI Startup Fund / Converge**
- [SAY] The fund's page today shows only: "Investing in startups with big ideas about AI." It lists no program and no application window. — [OpenAI Startup Fund](https://openai.com/fund/)
- [3P] Converge history:
  - Converge 1 ran in early 2023 as a six-week accelerator. Applications for Converge 2 opened in December 2023.
  - Converge 2 "did indeed take place," but OpenAI never announced the cohort.
  - Companies "said to have partaken" in Converge 1 include Cursor.
  — [TechCrunch, 28 Aug 2024](https://techcrunch.com/2024/08/28/openais-converge-2-program-has-been-shrouded-in-mystery/)
- [SNIPPET] **OpenAI Grove**, a separate idea-stage program, had "applications… now closed as of January 12, 2026." — [OpenAI Grove](https://openai.com/index/openai-grove)
- [3P, UNCONFIRMED] An Aug 2026 Form D reportedly disclosed a $400M "OpenAI Startup Fund II." Other coverage says $175M. — [quasa.io](https://quasa.io/insights/openai-files-a-400m-fund-and-strategic-access-is-part-of-the-pitch) (search summary)
- I found no Converge 3 and no 2027 intake.

**AWS Generative AI Accelerator (GAIA)**
- [SAY] **The 2025 cohort:**
  - 40 startups, an "eight-week program" that kicked off "in-person on October 14 in Seattle."
  - Up to $1 million in AWS credits, plus mentorship and go-to-market help.
  - Chosen "from a highly competitive pool of thousands of global applications."
  — [AWS, 2025 GAIA cohort](https://aws.amazon.com/startups/learn/the-2025-aws-generative-ai-accelerator-40-startups-shooting-for-the-stars-)
  - The press release (7 Oct 2025) calls it the third cohort. — [Amazon press](https://press.aboutamazon.com/aws/2025/10/aws-selects-40-promising-ai-startups-from-around-the-world-for-the-2025-generative-ai-accelerator) (search summary)
- [DATA] **Relevant 2025 participants:**
  - Runloop: "batteries-included devboxes and tooling for AI agents."
  - LlamaIndex: agentic document workflows.
  - Jentic: "AI agents with secure sandboxes."
  - Qomplement: a computer-use agent for back-office work.
  - Smallest AI: "foundational voice AI models" for contact centres.
  — [AWS, 2025 GAIA cohort](https://aws.amazon.com/startups/learn/the-2025-aws-generative-ai-accelerator-40-startups-shooting-for-the-stars-)
- [UNCONFIRMED] **2026 status:**
  - The official accelerator URL (aws.amazon.com/startups/generative-ai/accelerator) now loads the 2025 cohort article.
  - startups.aws.com/programs/generative-ai returned 404 today.
  - No 2026 cohort or 2027 call was found.

**Microsoft for Startups (formerly Founders Hub) and Pegasus**
- [SAY] Microsoft for Startups:
  - "Every startup joins… by applying through the website."
  - "Unlock up to $150K in Startup credits over time as your startup demonstrates verified progress, service adoption, and sustained Azure usage."
  - Investor Network referrals "may unlock higher-value benefits earlier."
  — [Microsoft Learn: Microsoft for Startups](https://learn.microsoft.com/en-us/microsoft-for-startups/)
- [SNIPPET] The "Founders Hub" name has been retired. — [Microsoft change notice](https://learn.microsoft.com/en-us/startups/changes-microsoft-for-startups)
- [SNIPPET] Pegasus "is currently invite-only." A startup must be active in Microsoft for Startups and "building with Microsoft technology." It is aimed at B2B startups moving toward product-market fit. — [Microsoft Pegasus](https://www.microsoft.com/en-us/startups/pegasus)

**NVIDIA Inception**
- [SAY]
  - "Inception is a free program."
  - "You can apply… regardless of your company's current funding stage. There are no application fees, deadlines, or cohorts."
  - Benefits: "free cloud credits from NVIDIA and partners," "preferred pricing," training, and investor exposure "through Inception Capital Connect (based on eligibility)."
  — [NVIDIA Startups (markdown)](https://www.nvidia.com/en-us/startups.md)
- [SNIPPET] Eligibility: at least one developer, a working website, incorporated, and under 10 years old. — [NVIDIA Inception FAQ](https://www.nvidia.com/en-eu/startups/faq)

**Cloudflare Workers Launchpad**
- [SAY] The cohort #6 post (Sept 2025):
  - "Since 2022, we've welcomed 145 startups from 23 countries."
  - "applications for Cohort #7 are now open."
  - Cohort #6 included **Byte** ("AI code auditor that translates codebases into natural language") and **Centian** ("MCP-powered AI Agent middleware").
  - Alumnus **Langbase** (cohort #3) runs a "serverless AI cloud for… AI agents."
  — [Cloudflare blog, cohort #6](https://blog.cloudflare.com/workers-launchpad-006/)
- [SAY] Cloudflare aims to "fund more than $2 billion towards Workers-based startups" through partner VCs. No equity, credit amount or dates appear on the current page. — [Workers Launchpad](https://www.cloudflare.com/startups/workers-launchpad/)
- [SAY] "In 2026, Cloudflare is opening our San Francisco, Austin, London, and Lisbon offices" to Launchpad and Cloudflare for Startups participants. — [Cloudflare blog tag](https://blog.cloudflare.com/tag/workers-launchpad/)
- [SNIPPET] Eligibility: "Any startup currently using Cloudflare Workers or other components of the Cloudflare developer platform." One page says "Apply by March 13th" with no year.
- [UNCONFIRMED] No official cohort #7 or #8 announcement was found. One third-party post claims a June 2026 cohort of 28.

**Mozilla Builders, Pioneers and Ventures**
- [SAY] The **Builders Accelerator** gave "up to $100,000 in non-dilutive funding and a focused 12-week curriculum." Its last stated deadlines were July 8 / August 1, **2024**. — [Mozilla Builders programs](https://builders.mozilla.org/programs/)
  - No 2025 or 2026 Builders cohort was found.
- [SAY] **Mozilla Pioneers** (2026) is paid and "isn't an accelerator, and it isn't a traditional residency." Applications ran "Monday, Jan. 26" to "Monday, Feb. 16, 2026." — [Mozilla blog](https://blog.mozilla.org/en/mozilla-new-products/mozilla-pioneers/)
- [SAY] **Mozilla Ventures** invests in "mission driven founders" building "Trustworthy AI," "Healthy Communities" and "Security & Privacy." Recent news on its site: Era raised a $9M seed for "a software platform for AI gadgets," with Mozilla Ventures participating. — [Mozilla Ventures](https://mozilla.vc/)
- [3P] In 2026, Mozilla Ventures participated in Galtea's $3.2M seed (AI testing, March 2026) and Union.ai's Series A (Feb 2026). — [Global Venturing](https://globalventuring.com/corporate/investment/galtea-scores-mozilla-backed-seed-round/) (search summary)

**GitHub (Accelerator, Secure Open Source Fund, GitHub Fund)**
- [SAY] The GitHub Secure Open Source Fund launched in Nov 2024 with $1.25M, for **open-source maintainers** working on security. Its applications closed 7 Jan 2025. Press describes it as an extension of the GitHub Accelerator. — [GitHub blog](https://github.blog/news-insights/company-news/announcing-github-secure-open-source-fund/); [TechCrunch](https://techcrunch.com/2024/11/19/github-launches-1-25m-open-source-fund-with-a-focus-on-security)
- [SNIPPET] In March 2026, GitHub added "$5.5 million in Azure credits and funding" to the fund. — [GitHub blog](https://github.blog/open-source/maintainers/investing-in-the-people-shaping-open-source-and-securing-the-future-together/)
- [SIBLING] GitHub Fund (with M12): "$10 million" for "eight to ten companies each year," with no 2025–26 activity found. Its page returned 403 today. — [GitHub Fund](https://resources.github.com/github-fund)

**Coding-agent company funds (Cursor/Anysphere, Replit, others)**
- A search for an Anysphere/Cursor startup fund returned only Anysphere's own raises, not investments in others. — [TechCrunch search results, e.g. Dec 2024](https://techcrunch.com/2024/12/19/in-just-4-months-ai-coding-assistant-cursor-raised-another-100m-at-a-2-5b-valuation-led-by-thrive-sources-say)
- I found no public startup program from Cursor, Replit or Cognition. See Gaps.

**Voice-platform credit programs**
- [SAY] **ElevenLabs Grants:**
  - "12 months of free access to the full ElevenLabs platform": "over 680 hours of Agents usage. More than $5,500+ in value."
  - "Only applications with a business or monetization strategy should apply," and only from business emails.
  — [ElevenLabs Startup Grants](https://elevenlabs.io/startup-grants)
  - [SNIPPET] Open to companies with fewer than 25 employees; 33M credits; recipients must display the ElevenLabs Grants logo for 12 months. — [ElevenLabs blog](https://elevenlabs.io/blog/elevenlabs-startup-grants-just-got-bigger-now-12-months-and-over-680-hours-of-conversational-ai-audio)
- [SAY] **Deepgram for Startups:**
  - "up to $100,000 in credits over 12 months." Direct applicants start at "$1,000… with opportunities to upgrade to tiers worth up to $100,000."
  - Eligibility: "An AI builder or early-stage startup, in production or looking to launch in the next 6 months."
  — [Deepgram for Startups](https://deepgram.com/startup-program)

### Inferences
- **Vercel X: HIGH fit, and urgent (high confidence on fit; low confidence that it is still open).**
  - Cuey meets every stated rule: a solo founder, a pre-seed AI-native product, a Vercel customer, no accelerator, no institutional seed.
  - It costs no equity and offers a Vercel Ventures cheque for the Demo Day winner.
  - Recent cohorts are full of dev-tool and agent companies (CodeYam, Hotfix, Hacktron, Smithery, Milq).
  - Risk: six weeks in person in SF from 19 Jan 2027. Because it is "not a traditional VC accelerator," it should not block YC or speedrun later. Confirm that reading with Vercel.
- **Anthology: HIGH fit (medium-high confidence).**
  - It offers pre-seed first cheques and names DevX and consumer AI as focus areas.
  - Its portfolio includes Wispr Flow, a Mac voice app, which signals appetite for voice-on-Mac products.
  - Cuey drives Claude Code usage. Building on Anthropic is not required, so Cuey's multi-agent stance is acceptable.
- **OpenAI Startup Fund / Converge: LOW.** There is no open program. Converge is opaque and has had no intake since 2024. Any OpenAI exposure would come through a warm intro to the fund, not an application.
- **AWS GAIA: LOW.** Cuey has no AWS workload. The 2025 cohort skews later-stage (for example LlamaIndex), and the 2026 status is unknown.
- **Microsoft for Startups: LOW (credits only).** Cuey does not use Azure. Pegasus is invite-only and for go-to-market. Joining costs nothing, but it gives no signal.
- **NVIDIA Inception: LOW.** It requires incorporation, and its benefits are GPU-centric while Cuey runs on Apple silicon. Inception Capital Connect is the only possible upside, and only "based on eligibility."
- **Cloudflare Workers Launchpad: LOW.** It requires building on Cloudflare's developer platform, and Cuey uses Vercel, Google Cloud and Supabase. It would only become relevant if Cuey moved its licence and relay servers to Workers.
- **Mozilla Ventures: MEDIUM. Builders and Pioneers: LOW.** Cuey's on-device, no-bot privacy story fits Mozilla Ventures' "Security & Privacy" and "Trustworthy AI" themes. The Builders Accelerator is dormant and was open-source-focused. Pioneers is a paid exploration role, not company funding.
- **GitHub programs: LOW.** They target open-source maintainers and security, and Cuey is closed-source.
- **ElevenLabs and Deepgram: LOW** as funding signals. They only matter if Cuey adds cloud speech-to-text, text-to-speech or a Windows build, since Cuey's speech runs on-device. Both are cheap to apply to if needed.

### Gaps
- Whether Vercel X truly extended to Dec 4, and the cut-off time. Only the page text "Applications open until Dec 4" was seen.
- No Anthology update for 2026 (Q1–Q3 2026) was retrieved, so 2026 dev-tool portfolio names are missing.
- AWS GAIA 2026: no cohort and no 2027 call found.
- Cloudflare Launchpad: no official cohort #7 or #8 dates.
- Cursor/Anysphere, Replit and Cognition: no public startup fund found. Replit was not researched in depth.
- OpenAI Startup Fund II size ($400M vs $175M) is unresolved.

---

## Q2. VC-run pre-seed programs: are they active, what are the terms and windows, and do they fit?

### Takeaway
Three programs stand out for Cuey, all on official terms.
- **Betaworks Camp.** NYC, up to $500K, and a thesis built around voice, interfaces and agents. It just backed Heard (a voice interface for working with agents) and Yaven (Mac-notch AI teammates). Spring 2027 applications open Dec–Jan.
- **Conviction Embed.** $250K uncapped MFN SAFE plus more than $1.2M in credits. Solo founders welcome.
- **Greylock Edge.** Rolling admissions, flexible or no financing, $1M+ in credits.

The rest:
- **Village Global Velocity** (up to $1M, rolling) and **Founders Inc** (up to $250K) are solid second-tier options.
- **Sequoia Arc's official page now returns 404**, so its status is unclear.
- **Accel Atoms** is limited to Indian and Indian-origin founders.
- **Lightspeed's Launch** is only for its portfolio.
- **Kleiner Perkins Fellows** is a student talent program, not for founders.

### Cited Findings

**Betaworks Camp (NYC)**
- [SAY] Program basics:
  - "Camp takes place twice annually. The Spring session runs March through May (applications open Dec - Jan). The Fall session runs August through November (applications open June - July)."
  - "12 weeks 'in-residence'… culminating in a Demo Day." "We typically select a cohort of 8-12 companies."
  - "We don't charge anything to participate." Companies "based anywhere in the world" may apply, but in-person participation is needed for specific portions; "hybrid options are available."
  - A product is "not required, but having something to show like a demo or beta… is highly encouraged."
  - The page also says: "The next Camp application will open soon, submit your project for early consideration."
  — [Betaworks Camp](https://www.betaworks.com/camp)
- [SAY] **Deal terms (Fall '26 camp):**
  - "Each participating company will receive investment up to $500k."
  - "Betaworks Ventures will invest up to $250k on an uncapped SAFE note with a 25% discount, and receive a 5% common stock stake in the business."
  - "Our syndicate partners will be adding up to $250k total on uncapped SAFEs with the same 25% discount."
  - Fall '26 ran "Monday September 14th - Friday November 20, 2026."
  — [Betaworks, Fall '26 call](https://www.betaworks.com/writing/camp-the-new-agentic-economy)
- [SAY] Earlier camps invested "$500k each" (AI Camp: Native Applications, fall 2024). — [Betaworks, Spring '25 call](https://www.betaworks.com/writing/apply-to-betaworks-ai-camp-app-layer-for-500k-in-funding)
- [DATA] **Fall '26 cohort ("The New Agentic Economy", 9 companies; the 15th Demo Day):**
  - **Heard** (CEO Kelly Sun, the only founder listed): "When we each work with 100 agents in the future, we need a voice that comes with context… Building the next voice interface for a billion users."
  - **Yaven**: "AI teammates for companies of one… shows up right where you're working, in your Mac's notch or one key away from any app."
  - Also Ophelia (agent transaction infrastructure), Blobfish (training gyms for agents), Intrinsic Labs, X1 Wealth, Embarcadero Labs, Pakket, and Likert (stealth).
  — [Betaworks, Fall '26 companies](https://www.betaworks.com/writing/meet-the-nine-companies-building-for-the-new-agentic-economy)
- [DATA] **Fall '25 "AI Camp: Interfaces"** (10 companies). The call for applications sought "voice-native tools, ambient agents, novel input/output flows." — [Betaworks Camp](https://www.betaworks.com/camp)
  - **Primitive**: "The agentic OS for founders"; users "brain dump their goals into the system via voice."
  - **Telepath**: a "sensemaking computer" with parallel agents.
  - **Feather**: an "OS-level client" that uses email to run agentic workflows.
  — [Betaworks, Interfaces companies](https://www.betaworks.com/writing/ai-camp-interfaces-meet-the-companies); [TechCrunch, 13 Nov 2025](https://techcrunch.com/2025/11/13/the-10-companies-that-just-launched-from-betaworks-latest-startup-camp/)
- [DATA] Spring 2026 was "Agent Systems" (for example Quome, a multi-cloud PaaS for apps and agents, and Capsule, AI agents for pharma strategy). — [Betaworks, Spring 2026 cohort](https://www.betaworks.com/writing/spring-2026-camp-agent-systems)
- [SAY] Betaworks writes about Granola often: "Granola Has Officially Become a Unicorn" and "Granola's Big Bet on Gravity." It was a Granola seed investor **[SIBLING]**. — [Betaworks writing](https://www.betaworks.com/writing); [TechCrunch, Oct 2024](https://techcrunch.com/2024/10/23/vcs-love-using-the-ai-meeting-notepad-granola-so-they-gave-it-20m)

**Conviction Embed (SF)**
- [SAY] Terms:
  - "$250K investment, uncapped, no-discount MFN SAFE, or at the same price as a round within the last 60 days."
  - "$350K in AWS credits, $350K in Azure credits, $500K+ of other compute/inference/hosting credits: OpenAI, Anthropic, Baseten, Pinecone, Vercel, and Weights & Biases."
  - "Class size of 10-12 companies, highly selective (<1% selection in first batches)."
- [SAY] Solo founders: "If you're a solo founder or actively looking for a cofounder, fill out the Embed application and check the box." Companies that have already raised are also welcome: "It is likely some of our cohort will have raised money already."
- [SAY] Format: in person only for "a weekend of programming… and a demo event." The page shows "Apply early to the 7th cohort" with a "retreat in San Francisco September 11-13th" and "demo day November 12th." **No year is shown**, and the page also says "We've hosted three cohorts so far," so it is partly stale.
- [SAY] Advisors include Guillermo Rauch (Vercel), Harrison Chase (LangChain) and Andrej Karpathy.
- Source for all of the above: [Conviction Embed](https://embed.conviction.com/)
- [3P] The cohort 6 deadline was extended to 23 Feb 2026. — [startupintros](https://startupintros.com/resources/conviction-embed-cohort-6) (search summary)

**Greylock Edge (Bay Area)**
- [SAY] Program:
  - "a bespoke, 3-month company-building program for pre-idea, pre-seed, and seed founders… with fully flexible financing."
  - Offers "direct access to Greylock investors, AI Researchers in Residence, hiring and customer development support, and $1M+ in infra and AI credits."
  - It is "Focused on a small number of founders at a time, on a rolling basis." Greylock says it is not "A scaled startup accelerator."
- [SAY] Financing:
  - "We don't require an investment from Greylock… ranging from a priced seed round to an uncapped SAFE note, to no capital at all."
  - "What's the catch? There isn't one."
  - "There is no standard programming or mandatory meetings."
  - Founders who "have raised pre-seed or seed funding, and/or have participated in a startup accelerator" are eligible. "We take applications on a rolling basis."
- The examples on the page are older (Abnormal, Palo Alto Networks, Snorkel, Neeva). No 2024–26 Edge companies are named.
- Source for all of the above: [Greylock Edge](https://greylock.com/edge/)

**Village Global – Velocity**
- [SAY] Program:
  - "Velocity is our bespoke program for pre-seed founders… Applications are accepted on a rolling basis."
  - "We invest up to $1M in your company." "Founders can join from anywhere in the world."
  - AI perks: "Microsoft Azure credits up to $350K," an "OpenAI credit package of $10K," and "Anthropic API credits of $1.5K."
  - Founders join a mastermind group and the annual retreat.
  — [Village Global Velocity – AI track](https://www.villageglobal.com/velocity/ai-track)

**Founders Inc (SF)**
- [SAY] Offer: "We provide up to $250k, a dedicated workspace, hardware labs." Process: "Tell us what you're building for an opportunity to be invited to campus… We'll get back to you within a month." — [Founders Inc](https://f.inc/)
- [3P, UNCONFIRMED] Equity of 4–7% and a two-week on-campus trial before investing. Third-party sources disagree; f.inc/apply returned 403. — [getaiperks](https://www.getaiperks.com/en/blogs/136-founders-inc-for-founders) (search summary)

**Sequoia Arc**
- [SNIPPET] The official page text (search summary): "Arc, our bi-annual open call for pre-seed and seed stage founders. Founders we partner with receive an early stage investment from Sequoia and an invite to the Arc Intensive, our 4-day company building program." Terms are "company specific." — [Sequoia Arc](https://sequoiacap.com/arc)
- **Status flag:** sequoiacap.com/arc returned **HTTP 404** to both curl and WebFetch on 4 Dec 2026, and arc.sequoiacap.com redirects there. That points to a pause or restructuring, but this is **[UNCONFIRMED]**.
- [3P, conflicting] One listing gives a Fall 2026 Arc of about 12 companies with an Aug 17, 2026 deadline and $500K–$1M. Another gives an Aug 17, **2025** deadline as the last dated call. — [startupintros](https://startupintros.com/resources/sequoia-arc-fall-2026) (search summary)
- [BACKGROUND] An early Arc cohort (2022) was a "seven-week company building program" for 13 companies. — [Sequoia](https://sequoiacap.com/article/vision-grit-growth-introducing-the-next-arc-founders/)

**Accel Atoms**
- [SAY] "a pre-seed scaling program… for Indian & Indian-origin founders building from anywhere." — [Accel Atoms](https://atoms.accel.com/)
- [SAY/DATA] **AI Cohort 2026** (with Google's AI Futures Fund):
  - Five startups, selected "from a global pool of thousands of applicants." The program began 11 Mar 2026 in Bengaluru.
  - **Persistence AI**: "high-fidelity voice AI agents within existing SaaS ecosystems."
  - **Dodge AI**: agents for SAP maintenance.
  - **K-Dense**: an "AI Co-Scientist."
  — [Accel Atoms news](https://atoms.accel.com/news/meet-the-startups-in-ai-cohort-2026)
- [3P] Each startup gets "up to $2 million in co-investment and $350,000 in Google Cloud credits." The program lasts three months. There were 4,000 applicants. — [Accel noteworthies](https://www.accel.com/noteworthies/google-joins-accel-to-turbocharge-ai-founders-with-atoms-ai-cohort-2026); [Analytics India Mag](https://analyticsindiamag.com/ai-news/google-accel-pick-5-ai-startups-from-4000-applicants-for-2026-atoms-cohort) (search summaries)
- No 2027 dates are published. The site shows an "Apply Early" link.

**Lightspeed**
- [SAY] Launch is "our new program for Seed-stage founders… only available to Lightspeed portfolio companies." — [Lightspeed](https://lsvp.com/stories/introducing-launch-for-seed-stage-founders/)
- [3P] Lightspeed's other 2026 programs: India Ascends (Indian deeptech; applications closed 12 Jan 2026) and AI Launch Pad with NYC EDC (for companies with $5M+ revenue or $5M+ raised). — [YourStory](https://yourstory.com/2026/02/lightspeed-selects-4-deeptech-startups-for-its-india-ascends-2026-cohort) (search summary)
- No open US pre-seed program was found.

**Kleiner Perkins Fellows**
- [SAY] "The Kleiner Perkins Fellows Program connects students with opportunities to work with the most innovative companies." It describes a summer placement with "1000+" alumni. **This is a talent program for students, not a founder program.** — [KP Fellows](https://fellows.kleinerperkins.com/)

**General Catalyst / Index / Founders Fund**
- No 2026 founder program or open call was found for any of the three. Index Origin is described as a $200M seed fund, but that comes from an undated aggregator summary and is **[UNCONFIRMED]**.

### Inferences
- **Betaworks Camp: HIGH fit (medium-high confidence).**
  - The fit is unusually direct:
    - it has a voice-native and interfaces thesis;
    - it just backed a solo-CEO voice-interface-for-agents company (Heard) and a Mac-notch assistant (Yaven);
    - it is a Granola insider.
  - The Spring 2027 window should open December–January per its own page, so submit to the "early consideration" form now.
  - Cost: 5% common stock plus an uncapped SAFE at a 25% discount (about $250K from Betaworks, up to $250K more from the syndicate). That is cheaper than YC's 7% plus MFN. Before applying, check whether the Spring '27 theme fits.
- **Conviction Embed: HIGH fit (medium confidence on timing).**
  - It is AI-native, takes solo founders, writes uncapped MFN money (in effect, price is deferred) and offers large credits.
  - The 7th-cohort timing is ambiguous, so watch the page and apply early when a new date appears.
- **Greylock Edge: HIGH fit (medium confidence).**
  - Rolling admissions, no required dilution, and $1M+ in credits.
  - Prior raises and accelerators are allowed, so it stacks with any other path.
  - Selectivity is unknown, and it suits "bespoke" founders that Greylock wants to own early.
- **Village Global Velocity: MEDIUM.** Up to $1M and rolling, but the AI perks are Azure-heavy, which is less useful to Cuey.
- **Founders Inc: MEDIUM.** A first cheque of up to $250K and an SF campus. Its terms are not public.
- **Sequoia Arc: MEDIUM if it reopens; treat it as unclear now.** Monitor the page, since it is a twice-yearly call.
- **Accel Atoms: MEDIUM only if the founder is Indian or Indian-origin; otherwise ineligible.** Its 2026 focus explicitly included "voice."
- **Lightspeed, KP Fellows, GC/Index/FF: LOW** as programs. Lightspeed (Granola's seed lead) remains a seed-round target per `fundraising_mechanics.md`.

### Gaps
- Sequoia Arc's real status. The 404 could be a temporary site change.
- Betaworks Spring '27 theme and exact deadline (not yet posted).
- Embed cohort 7/8 dates and year.
- Founders Inc's equity terms.
- Greylock Edge's 2024–26 participants.
- Published acceptance rates exist only for Embed ("<1%") and Atoms (5 of about 4,000, per press).

---

## Q3. University and nonprofit programs: SkyDeck, StartX, CDL, MassChallenge, Founder Institute

### Takeaway
- Most of these fit Cuey poorly:
  - **StartX** requires a Stanford affiliation.
  - **CDL's** 2026/27 intake closed in July and it favours science-based ventures.
  - **MassChallenge** has moved to industry tracks.
  - **Founder Institute** charges fees plus a 2.5% warrant and is aimed at idea-stage founders.
- **Berkeley SkyDeck** is the only one with a cash cheque ($210K) open to non-affiliated founders worldwide. Its next intake (Batch 24) is not yet dated.

### Cited Findings
- [SAY] **Berkeley SkyDeck:**
  - "Roughly 20 startups are selected every 6 months to receive a $210,000 investment from the Berkeley SkyDeck Fund."
  - "Startups from all over the world are eligible," and "UC-affiliated companies and international startups continue to be a priority."
  - The Cohort track is a "6-month acceleration process." The Pad-13 track (60–80 teams) has no guaranteed investment.
  - Batch 23: "Applications Open July 20, 2026 – August 21, 2026"; "Start & End Dates November 2, 2026 – April 15, 2027." The page has an "Applications for Batch 24" heading but no dates.
  - Members get "$750K+ in-kind" partner resources.
  — [SkyDeck apply](https://skydeck.berkeley.edu/apply/)
- [SAY] **StartX:**
  - "We take no equity and charge no fees."
  - "$1.2M+ in free resources."
  — [StartX](https://startx.com/); [StartX accelerator](https://startx.com/accelerator)
  - [SNIPPET] At least one founder needs a qualifying Stanford affiliation with a significant equity stake. A "Visiting Founder" route needs recommendations from three StartX founders. — [StartX FAQ](https://startx.com/faqs)
  - [3P] The Spring 2027 deadline was 11 Oct 2026 (passed). — [xraise](https://xraise.ai/accelerators/startx-accelerator-spring-2027-palo-alto) (search summary)
- [SAY] **Creative Destruction Lab:**
  - "a nonprofit… objectives-based program for massively scalable, seed-stage, science- and technology-based companies." Sessions are held "every eight weeks."
  - The homepage still says "Applications are now open for the 2026/27 program year."
  — [CDL](https://creativedestructionlab.com/); [CDL program](https://creativedestructionlab.com/program/)
  - [SNIPPET] Stream pages: "no fees… CDL does not take any equity." The application page says the 2026/27 applications closed **July 24, 2026**, which conflicts with the homepage. AI streams exist in Toronto, Paris, Doha and San Sebastián. — [CDL application triage](https://creativedestructionlab.com/application-triage/); [CDL Toronto AI](https://creativedestructionlab.com/streams/ai/cdl-toronto-artificial-intelligence/)
- [SAY] **MassChallenge:**
  - The homepage now lists industry programs: "Industry-specific for mid-to-late stage startups," healthcare and security "Traction" programs, and corporate "Challenge" programs.
  - Its Security & Resiliency accelerator moves to McKinney, Texas, "with programming starting January 2027."
  — [MassChallenge](https://masschallenge.org/)
  - [3P] An equity-free "Early Stage" program still exists in some regions (for example Switzerland). — [EPFL listing](https://memento.epfl.ch/event/masschallenge-switzerland-early-stage-accelerato-2) (search summary)
- [SAY] **Founder Institute:**
  - Applications are open for "Global Silicon Valley Spring 2027" and many city chapters for Spring 2027.
  - A new "Silicon Valley AI Program. 50 founders. Pitch VCs in San Francisco."
  - "FI Agentic Program: 10 sessions plus Funding Day."
  — [Founder Institute](https://fi.co/)
  - [SNIPPET] The Equity Collective warrant is **2.5%** per company, cut from 4% in 2022. It triggers at a qualified financing of $100K or more, or $25K if the company later joins a program like YC. Entrance fees vary by city (for example Sydney A$799 by 8 Dec 2026). — [FI FAQ](https://fi.co/faq)

### Inferences
- **SkyDeck: MEDIUM-LOW.**
  - $210K and global eligibility are attractive. But it lasts six months, and US non-UC founders are not a stated priority.
  - Batch 24 applications probably open around January–February 2027, extrapolating from Batch 23's July–August window and a 6-month cadence. **This date is unconfirmed.**
- **StartX: LOW** unless the founder has a Stanford affiliation.
- **CDL: LOW.** Its bias is toward science-based ventures, the window is closed until about mid-2027, and sessions are held in person in Toronto or Europe.
- **MassChallenge: LOW.** Its tracks are industry or mid-to-late stage.
- **Founder Institute: LOW.** It is idea-stage, charges a fee plus a 2.5% warrant, and gives little signal to dev-tool investors for a product that has already shipped.

### Gaps
- SkyDeck's $210K terms (instrument, cap or ownership) are not on the apply page, and Batch 24 dates are not posted.
- CDL's 2027/28 window.
- FI Silicon Valley fees for Spring 2027.

---

## Q4. Small cheques and fellowships: Z Fellows, Emergent Ventures, Afore, Precursor, Hustle Fund, Soma, Contrary

### Takeaway
- The pre-seed funds **Precursor** (up to $500K, leads rounds of $1M or less), **Afore** ($500K–$2M+, "pre-traction, pre-everything"), **Hustle Fund** ($150K first cheque) and **Soma** ("up to $2M uncapped") all take applications year-round. They are credible first institutional cheques for a solo-founder AI tool with no traction yet.
- **Z Fellows** ($10K at a $1B cap) is a cheap network signal for early-career builders.
- **Emergent Ventures** is grants for individuals, not company rounds.
- **Contrary** runs no open founder fellowship.

### Cited Findings
- [SAY] **Z Fellows:**
  - "A one-week experience bringing together ten builders with founders of billion dollar companies."
  - "You can participate without money or we can give you a $10,000 investment at a $1B valuation cap… will convert into stock at your next priced round."
  - "You can apply solo or with your co-founders."
  - "Applications are reviewed on a rolling basis and there is no deadline… We run multiple cohorts every year."
  - "Cohorts are mostly virtual, with the last day of the program in-person in SF or NYC."
  - It is for "ambitious people early in their journey" (students, dropouts, recent grads).
  — [Z Fellows](https://www.zfellows.com/)
- [SNIPPET] **Emergent Ventures (Mercatus Center):**
  - It is a grant and fellowship programme. 2026 winners were announced in cohorts 51–59 between Jan and Sep 2026.
  - The 59th cohort included a 16-year-old from Long Island working on "AI agents."
  — [Marginal Revolution, 59th cohort](https://marginalrevolution.com/marginalrevolution/2026/09/emergent-ventures-winners-59th-cohort.html); [TechCrunch 2018 launch](https://techcrunch.com/2018/09/13/economist-tyler-cowen-launches-a-fellowship-and-grant-program-for-moon-shot-ideas)
  - The Mercatus page returned 403.
- [SAY] **Afore Capital:**
  - "We're a $500M fund investing $500k - $2M+ with high conviction in pre-traction, pre-everything companies!" The site also promotes a "Founders-in-Residence program." — [Afore](https://www.afore.vc/)
  - [3P] It launched a $185M fourth fund and an "eight-week Founders-in-Residence (FIR) program" for ideation-stage founders, with cohorts of "five to eight founders." It plans "approximately 35 to 40 pre-seed companies" from that fund. — [TechCrunch, 20 Feb 2025](https://techcrunch.com/2025/02/20/pre-seed-firm-afore-capital-has-a-fresh-185m-fund-and-a-new-program-to-help-founders-discover-ideas/)
- [SAY] **Precursor Ventures:**
  - "We invest up to $500K as a first check. We typically invest in pre-seed and seed rounds of $5 million or less. We are happy to lead rounds of $1M or less."
  - "Nothing is too early." "AI is one of our largest and most active investment areas."
  - Decisions are made by "independent checkwriters… No investment committee."
  — [Precursor llms.txt](https://precursorvc.com/llms.txt)
- [SAY] **Hustle Fund:**
  - "Our first check is $150K." "Fund IV is $39M." "Our initial investments are at the pre-seed stage."
  - "We are not an accelerator program." It avoids "restaurants / physical retail," and "there tends to be a lot of SaaS in our portfolio."
  — [Hustle Fund FAQ](https://www.hustlefund.vc/faq)
  - It is "the first check in 70% of the companies we've backed," with a portfolio of "over 700 companies." "We make a decision in 1–2 meetings and wire within the week." — [Hustle Fund](https://www.hustlefund.vc/)
- [SAY] **Soma Capital Fellows:**
  - "Up to $2M uncapped for your startup," with "OpenAI, Anthropic, and other credits" and "office space in SF or NY."
  - Dinners with founders "Soma seeded — Ramp, Cognition, Etched, Mercor."
  — [Soma Fellows](https://somacap.com/fellows)
  - [3P, conflicting] $100K on an uncapped SAFE. — [xraise](https://xraise.ai/blog/soma-capital-fellowship-for-startups-is-it-the-right-choice/) (search summary)
- [SAY] **Contrary:**
  - "A talent and research-driven investment firm… from seed to scale." — [Contrary](https://contrary.com/)
  - [3P] Contrary Talent is a referral-only network for early-career people. Its 2026 programmes are Venture Partner (student scouts) applications and a paid Research Fellowship, neither of which is a founder accelerator. — [Contrary blog](https://contrary.com/blog/venture-partner-apps-2026); [TechCrunch](https://techcrunch.com/2020/07/01/contrary-capital-wants-to-invest-the-next-big-tech-mafia) (search summaries)
  - [SIBLING] Contrary led Marble's $5.5M seed (restaurant AI).

### Inferences
- **Precursor: MEDIUM-HIGH.** It will lead rounds of $1M or less at the idea stage with no investment committee, and AI is a major area. A good first-cheque target for a solo founder.
- **Afore: MEDIUM.** It invests pre-traction, though its $500K–$2M+ main cheques usually want a sharp thesis. FIR is for pre-idea founders, so it does not fit Cuey.
- **Hustle Fund: MEDIUM.** A $150K first cheque, fast decisions and a SaaS tilt. It is a small cheque, so it suits a party round.
- **Soma Fellows: MEDIUM.** The terms conflict ("up to $2M uncapped" vs $100K reported), but an uncapped cheque plus SF/NY space is valuable.
- **Z Fellows: MEDIUM-LOW.** Dilution is negligible (about $10K at $1B), but it targets early-career builders. It is mainly useful if the founder fits that profile.
- **Emergent Ventures and Contrary: LOW** as funding routes for Cuey.

### Gaps
- Emergent Ventures grant sizes (the official page was blocked).
- Soma Fellows' actual cheque size.
- Notable dev-tool or agent companies backed by Precursor, Afore and Hustle Fund in 2024–26 were not researched. Their portfolio pages were not fetched.

---

## Q5. Regional programs (brief): Station F, Startupbootcamp, Wayra

### Takeaway
None of these is a good fit for a US-based solo founder:
- Station F's Founders Program is paused, and F/ai is referral-only.
- Startupbootcamp and Wayra are industry or corporate programs.

### Cited Findings
- [SNIPPET] Station F's FAQ lists "Founders Program 2.0" as "currently on pause." — [Station F FAQ](https://faq.stationf.co/hc/en-us/articles/14706543850130-STATION-F-In-House-Programs) (403 to direct fetch)
  - The old program URL (stationf.co/programs/founders-program) returned 404 today.
  - [3P] One aggregator lists a September 2026 deadline, which contradicts the FAQ.
- [3P] **Station F F/ai:**
  - Launched January 2026; the second batch started September 2026. Selection is "exclusively via recommendations from founders, partners, and investors."
  - It targets "€1 million… within six months" of revenue.
  - Alumni: Alpic (winner of Deel's The Pitch) and Rippletide (winner of the OpenAI Codex Hackathon).
  — [TechCrunch, 6 Jul 2026](https://techcrunch.com/2026/07/06/station-f-ramps-up-as-a-launchpad-for-europes-hottest-ai-startups/)
- [SAY] **Startupbootcamp:** "a global network of industry-focused accelerators." Active cohorts: "Ai & Web3," "Deeptech & Robotics," "Agri & Foodtech." "Apply now: SBC Expand → Georgia I." — [Startupbootcamp](https://www.startupbootcamp.org/)
- [SAY] **Wayra (Telefónica):** "We invest in startups with the potential to generate real impact within Telefónica," in "Spain, Germany, the United Kingdom and Brazil." — [Wayra](https://www.wayra.com/)

### Inferences
- **All three: LOW** for Cuey (US-based solo founder, dev-tool product). F/ai might be worth a recommendation only if Cuey later builds a European presence.

### Gaps
- Station F's official Founders Program status could only be read via a search snippet.
- Wayra and Startupbootcamp cheque sizes for 2026 were not researched.

---

## Q6. What this adds to Cuey's plan: priority list and a 2027 calendar for these programs

### Takeaway
- **Today (4 Dec 2026):** apply to Vercel X if its page still shows an open window.
- **December–January:** Betaworks Spring '27 early consideration, Anthology (rolling) and Greylock Edge (rolling).
- **On a rolling basis:** first-cheque funds (Precursor, Hustle Fund, Village Velocity, Soma, Founders Inc), plus Conviction Embed whenever its next cohort opens.
- **Skip:** the cloud-credit programs unless Cuey's stack changes.

### Cited Findings
- Vercel X shows "Applications open until Dec 4"; decisions come mid-December; the program runs 19 Jan – 2 Mar 2027. — [Vercel X](https://vercel.com/x); [Vercel blog](https://vercel.com/blog/vercel-x)
- Betaworks Spring sessions run "March through May (applications open Dec - Jan)." — [Betaworks Camp](https://www.betaworks.com/camp)
- Rolling, no-deadline programs:
  - Greylock Edge ("rolling basis") — [Greylock Edge](https://greylock.com/edge/)
  - Village Velocity ("rolling basis") — [Village Global](https://www.villageglobal.com/velocity/ai-track)
  - Z Fellows ("no deadline") — [Z Fellows](https://www.zfellows.com/)
  - NVIDIA Inception ("no… deadlines, or cohorts") — [NVIDIA](https://www.nvidia.com/en-us/startups.md)
  - Anthology (rolling, response "within two weeks") **[SIBLING]** — [Menlo](https://menlovc.com/anthology-fund/)
- Vercel X excludes founders who have done "a traditional VC accelerator or raised an institutional seed round." — [Vercel blog](https://vercel.com/blog/vercel-x)
- Embed allows companies that have already raised. — [Embed](https://embed.conviction.com/)
- Greylock Edge allows founders who have raised or done an accelerator. — [Greylock Edge](https://greylock.com/edge/)

### Inferences
- **Recommended order, by fit and timing (medium confidence):**
  1. **Vercel X**: today. No equity; Cuey qualifies.
  2. **Betaworks Spring '27 Camp**: early-consideration form now; full application when it opens (Dec–Jan). It has the closest thesis match of any program in this note.
  3. **Anthology Fund**: now. Rolling and pre-seed.
  4. **Greylock Edge**: now. Rolling, with no required dilution.
  5. **Conviction Embed**: next cohort, when dates are posted.
  6. **First-cheque funds:** Precursor, Hustle Fund, Village Velocity, Soma, Founders Inc. Run these in parallel with the angel SAFE that `fundraising_mechanics.md` suggests.
  7. **Watch list:** Sequoia Arc (if the page returns), SkyDeck Batch 24 (around Jan–Feb 2027, unconfirmed), Mozilla Ventures (privacy angle).
- **Sequencing caution (medium confidence):**
  - Taking an institutional seed before 19 Jan 2027 would break Vercel X eligibility. Vercel's rule names institutional seed rounds, not angel money.
  - Betaworks' 5% common stake plus SAFE stacks with YC's 7%. Model the combined dilution before accepting both.
  - Embed's uncapped MFN SAFE would take the terms of the next priced or capped instrument. That may include accelerator SAFEs; see the MFN caution in `fundraising_mechanics.md` Q6.
- **Fit ratings in this note are all inferences** from the stated program criteria plus Cuey's public profile: solo founder, US-based, Vercel-hosted site, on-device speech, no traction yet.

### Gaps
- Selectivity (acceptance rates) is unpublished for almost every program here, except Embed's "<1% in first batches" and Atoms' 5 of about 4,000 (press).
- None of these programs publishes how many solo founders it admits.
- Programme-level 2027 dates are unconfirmed except Vercel X's program dates and Betaworks' stated seasonal window.
