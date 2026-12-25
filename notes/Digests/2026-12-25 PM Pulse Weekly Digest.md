# PM Pulse: Weekly Digest — Dec 25, 2026

16 articles from 8 feeds | Dec 18 – Dec 25, 2026

---

## This Week

**This week's writers discuss how PMs should direct AI agents and software factories, what the Claude Opus 5.6 and Sonnet 5.6 releases do and don't change, and why context and interface design matter more than raw model capability.**

Gupta and Glasgow argue PMs should own AI-embedded judgment, while Huryn and Claire Vo report that Opus 5.6 results depend on tight delegation and taste. Andreou (Microsoft) and Holmes argue context and interface design matter more than model intelligence. Tunguz argues AI token spend is shifting toward cheaper models.

- **PMs directing agents and software factories** — Gupta argues PMs should set metrics and agent autonomy in a software factory; Gupta and Glasgow argue PMs should be judged by whether they manage or do AI-embedded work. Mollick describes overnight agent projects as shifting human value toward direction. *Continuing thread: Earlier weeks framed factories and agent swarms; this week centers on PM judgment and autonomy settings.* Sources: [Product Growth: How to Build a Software Factory as a PM](https://www.news.aakashg.com/p/sentry-software-factory) · [Product Growth: AI for PMs in 2027.](https://www.news.aakashg.com/p/ai-usage-ladder) · [Product Growth: The Ultimate Guide to Managing a Team of…](https://www.news.aakashg.com/p/grok-bot-for-pms) · [One Useful Thing](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep)
- **Context and interface beat raw model gains** — Andreou (Microsoft) argues context matters more than smarter models for Copilot; Holmes reports OpenAI's co-founder arguing the best UI is no UI. Rachitsky's Suno interview and Mollick's taste argument point the same direction. Sources: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/how-microsoft-fixed-copilot-and-why) · [Department of Product](https://departmentofproduct.substack.com/p/openais-co-founder-says-the-best) · [The Beautiful Mess: TBM 457: Context, Context, Context](https://cutlefish.substack.com/p/tbm-457-context-context-context) · [The Beautiful Mess: TBM 458: The Slop Machinery Has Gotten a…](https://cutlefish.substack.com/p/tbm-458-the-slop-machinery-has-gotten)
- **Opus 5.6 delegation and taste limits** — Huryn argues most complaints trace to weak delegation rather than models; Vo finds Sonnet 5.6 a better everyday workhorse while Opus suits budgeted autonomous runs. Both stress tight scoping and human direction. Sources: [Product Compass](https://www.productcompass.pm/p/claude-opus-5-6-guide) · [Lenny's Newsletter: My honest Opus 5.6 and Sonnet 5.6 review](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas) · [Lenny's Newsletter: 🎙️ How I AI: Opus 5.6 & Sonnet 5.6 review…](https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review)
- **Token growth and cost shifting to ROI** — Tunguz argues token volume outpaces spend as caching and specialized models grow, and predicts buyers will shift toward ROI. Tunguz also argues rising security costs could favor packaged application software. *Continuing thread: Usage-pricing thread now tied to 2027 cost forecasts and security spending.* Sources: [Tomasz Tunguz: What Comes After Quadrillion?](https://tomtunguz.com/state-of-ai-2026-office-hours-recap/) · [Tomasz Tunguz: Security Saves SaaS?](https://tomtunguz.com/security-saves-saas/)
- **Creator-led acquisition and AI creators** — Fracchia describes creator marketing driving about a third of Gamma signups; Brody argues AI is reshaping product wisdom, including the need for more PMs per engineer. Both frame AI as reshaping how companies find and build. Sources: [Growth Unhinged](https://www.growthunhinged.com/p/gamma-creator-playbook) · [Lenny's Newsletter](https://www.lennysnewsletter.com/p/why-ai-is-creating-a-boom-of-new)

---

## Must-Read

### 1. [How to Build a Software Factory as a PM](https://www.news.aakashg.com/p/sentry-software-factory)
*Product Growth* — Aakash Gupta — Dec 19, 2026  `#AI Strategy`  `#Org Design`

Gupta argues PMs should own the judgment layer of a software factory, covering strategy, prioritization, prototyping, coding, and live monitoring. He contends PMs should set the metrics and decide which checks apply and how much autonomy agents receive. The piece distinguishes light factories with humans in the loop from dark factories that run with less oversight.

**Why it matters**: Directly addresses PM role design and autonomy decisions for AI-driven delivery loops, central to org and roadmap ownership.

- **Make the PM the owner of judgment:** Decide which problems the factory solves, which metrics it optimizes, and which checks it runs, even if engineering builds the system.
- **Close the loop with monitoring:** Wire error and evals monitoring (e.g., Sentry) into the process so shipped bugs feed back into strategy instead of surfacing only through angry customer emails.
- **Pull every customer touchpoint into strategy:** Aggregate social, review sites, support channels, in-app feedback, and call recordings into a feedback-signals process, tagged to the metric or guardrail each theme affects.
- **Prioritize by revenue, not ticket count:** Connect feedback clusters to ARR at stake, as in the SSO example ($2.4M ARR outweighed 2,000 performance tickets), and rank initiatives by strategic alignment and business impact.
- **Validate prototypes with synthetic and real users:** Have the AI generate multiple solution options, build the top few, and run persona-based agents through edge cases before testing with real users.

[Read article →](https://www.news.aakashg.com/p/sentry-software-factory)

---

### 2. [How Microsoft fixed Copilot, and why context beats smarter models | Jacob Andreou (Microsoft)](https://www.lennysnewsletter.com/p/how-microsoft-fixed-copilot-and-why)
*Lenny's Newsletter* — Lenny Rachitsky (featuring Jacob Andreou) — Dec 23, 2026  `#Enterprise`  `#AI Strategy`

Andreou, EVP of Copilot at Microsoft, describes how his team turned Copilot around by focusing on context rather than raw model intelligence. He argues smarter models alone do not change how work gets done, so tools must be designed around real workflows. The conversation covers bringing Office into Copilot and enabling non-developers to build with Copilot Code.

**Why it matters**: Shows how a large enterprise platform team restructured an AI product around workflows and context, a direct enterprise AI strategy case.

- **Prioritize context over raw model intelligence:** When an AI assistant underperforms, invest in giving it access to the relevant work data, documents, and history before upgrading to a more powerful model.
- **Pair models with the right form factor:** Evaluate whether your AI feature's interface lets people actually use model capability, since powerful models sit unused when the delivery surface is poor.
- **Recognize that tools alone don't change behavior:** Pair any AI rollout with workflow redesign and training, because simply providing a tool rarely shifts how people work.
- **Design AI coworkers to do real work:** Give AI assistants concrete, end-to-end tasks with clear outcomes instead of chat-only interactions, so they deliver value rather than novelty.
- **Let non-developers build with AI coding tools:** Consider how coding assistants can let people in non-engineering roles create their own tools, expanding who can ship solutions in your organization.

[Read article →](https://www.lennysnewsletter.com/p/how-microsoft-fixed-copilot-and-why)

---

### 3. [AI for PMs in 2027.](https://www.news.aakashg.com/p/ai-usage-ladder)
*Product Growth* — Aakash Gupta (featuring Ryan Glasgow) — Dec 21, 2026  `#AI Strategy`  `#Hiring`

Glasgow, Sprig CEO, argues PMs in 2027 should be judged by whether they do the work or manage the work. He contends AI should be embedded in core output rather than used for peripheral tasks. The episode lays out a ladder of AI usage that PMs can climb to meet that expectation.

**Why it matters**: Frames how PM expectations and AI usage ladders may change for performance and org planning.

- **Shift from managing work to doing work:** Audit your week and identify which core outputs, such as research synthesis, PRDs, and prototypes, you still produce manually, then move those into AI-assisted workflows first.
- **Build AI into day-one work, not add-ons:** Follow the model Zapier and Sprig adopted by making AI part of your core job from the start rather than treating it as an optional productivity boost.
- **Climb an AI usage ladder deliberately:** Map your current AI use against the rungs in the framework, master each level before moving up, and track which tasks have moved from assisted to fully AI-driven.
- **Make your AI fluency provable in interviews:** Document concrete examples of AI-driven outcomes, such as faster research cycles or prototypes shipped, so you can demonstrate the skill rather than just claim it.
- **Keep decisions and context connected to the work:** Capture insights and rationale in a shared system so both teammates and AI agents understand not just what to build but why, which improves the quality of AI-assisted execution.

[Read article →](https://www.news.aakashg.com/p/ai-usage-ladder)

---

## All Articles

**4.** [Inside Gamma's creator playbook](https://www.growthunhinged.com/p/gamma-creator-playbook) — *Growth Unhinged* · Dec 21, 2026  `#Product Growth`  `#Creator Economy`

Gamma's head of marketing, Kristin Fracchia, explains how creator marketing became the company's top acquisition channel, driving about 1 in 3 signups as Gamma scaled from $0 to $100M ARR. The piece serves as a primer on measuring, budgeting, running, and starting a creator program.

- **Ask every new signup how they heard about you.** Self-reported attribution captures creator influence that dashboards miss, such as users who later say "a friend told me" or arrive as direct traffic.
- **Treat creators as a primary acquisition channel, not a side experiment.** Gamma made creators its #1 channel and scaled the program to a consistent 500 or more creators a month.
- **Plan for creator-driven discovery to show up in indirect places.** Creator-sparked referrals often surface as word of mouth or direct traffic, so the true creator share may be larger than survey results suggest.
- **Set the budget and daily operations deliberately before launch.** The article covers how to set the budget and run the program day to day, which means defining ownership, cadence, and spend before scaling creator volume.
- **Use the full primer as a rollout checklist.** Work through measurement, expected outcomes, budget, daily execution, and getting started in order to build a creator program that holds up over time.

**5.** [What Comes After Quadrillion?](https://tomtunguz.com/state-of-ai-2026-office-hours-recap/) — *Tomasz Tunguz* · Dec 22, 2026  `#Market Trends`  `#Metrics`

OpenRouter's usage data shows AI token volume growing about 25x while spend grows only 9x, because agents reuse cached context and cheaper open-weight and specialized models take a growing share of traffic. The author argues that 2027 cost declines will come from decision architecture and specialized models rather than one giant model, and that buyers will shift from token maxing to ROI maxing.

- **Design agents to maximize prompt cache hits.** Agentic keys read 93% of input tokens from cache versus 28% for human keys, and cached tokens cost about 20x less than standard input, so structure multi-turn agent loops to keep context stable and reusable.
- **Route work across model tiers.** Pair a frontier model for planning with cheaper open-weight workers for execution, since open-weight models already hold about 78% of token volume and cut blended costs.
- **Use narrow specialized models for well-defined tasks.** Small decision models that only answer yes-or-no or multiple-choice questions can cut token spend significantly (TypeSafe reports 30% in internal tests), so reserve large models for open-ended work.
- **Plan for short model lifespans.** About 85% of November tokens went to models three months old or younger, so build evaluation and switching capacity rather than locking into one model.
- **Shift measurement from token volume to ROI.** Track governance, observability, and the return on every dollar spent on AI, as buyers move from 2026's token maxing to ROI maxing.

**6.** [The Ultimate Guide to Managing a Team of Agents](https://www.news.aakashg.com/p/grok-bot-for-pms) — *Product Growth* · Dec 24, 2026  `#Agentic`  `#AI Tools`

Managing a team of AI agents is the top rung of the AI usage ladder, and most PMs haven't reached it yet. Using a masterclass format with Rachel Dowling, the article shows how to build, supervise, and improve proactive, always-on agents inside Grok Bot.

- **Build your agent team around specific roles.** Give each agent a narrow job, clear inputs, and defined outputs rather than one general-purpose assistant.
- **Decide explicitly when agents run without you.** Start with human review on high-stakes actions, then widen autonomy only for tasks where outputs have proven reliable.
- **Review agent performance on a weekly cadence.** Track recurring mistakes, refine instructions and context, and treat each agent's configuration as something to iterate on.
- **Expect and plan for common agent failure modes.** Watch for confident wrong answers, scope creep, and stale context, and add checks that catch them early.
- **Pick the platform based on how you'll manage the team.** Evaluate tools on scheduling, memory, oversight, and how easily you can change agent behavior over time.

**7.** [🔵 OpenAI’s co-founder says “the best UI is no UI”](https://departmentofproduct.substack.com/p/openais-co-founder-says-the-best) — *Department of Product* · Dec 20, 2026  `#AI Strategy`  `#Design`

OpenAI's co-founder argues that the best user interface is no interface at all, where AI handles tasks without requiring users to navigate screens. The issue also covers Claude Code's creator on "Tech Credit" as the opposite of tech debt, and new Stripe data on non-engineers writing code.

- **Design for outcomes, not screens:** Audit your product's core workflows and identify steps where users click through screens to reach a result that an agent could deliver directly.
- **Prototype agent-first flows:** Sketch how a key user task would work if the user simply stated their goal, then compare that flow against your current UI to find unnecessary friction.
- **Invest in "Tech Credit" deliberately:** Track where your team builds reusable foundations that make future work faster, and prioritize those investments alongside debt paydown.
- **Expand who can build:** Review Stripe's data on non-engineers writing code and identify internal roles (ops, design, PM) that could safely prototype or ship small changes with AI tools.
- **Watch for interface-less competitors:** Map which of your product's screens could be replaced by conversational or automated interactions, and assess the risk if a competitor removes them first.

**8.** [Why AI is creating a boom of new artists | Inside the next creator economy](https://www.lennysnewsletter.com/p/why-ai-is-creating-a-boom-of-new) — *Lenny's Newsletter* · Dec 22, 2026  `#Org Design`  `#Creator Economy`

Suno's chief product officer, Jack Brody, argues that AI is reshaping product wisdom, from the idea that you must pick a narrow ICP to the need for more PMs per engineer. He also explains how Suno handled backlash over music rights by building a revenue-sharing model with major labels.

- **Question narrow-ICP advice:** Conventional wisdom to pick a narrow ideal customer profile may no longer hold in AI products, so test whether a broader audience reveals emergent use cases before narrowing.
- **Watch for emergent behaviors:** Instrument your product to find unexpected ways users engage with it, then build product strategy around the behaviors that show real pull.
- **Plan for more PMs per engineer:** As AI speeds up building, staff product roles more heavily so that someone is always defining what should be built and why.
- **Resolve rights issues with partners, not around them:** When backlash hits over content rights, build a revenue-sharing model with rights holders to turn a conflict into a sustainable business arrangement.
- **Hire for judgment in the AI era:** Look for candidates who can adapt product intuition to fast-changing AI capabilities rather than applying playbooks from before AI.

**9.** [Security Saves SaaS?](https://tomtunguz.com/security-saves-saas/) — *Tomasz Tunguz* · Dec 21, 2026  `#Market Trends`  `#Enterprise`

Rising AI-driven cyber threats are making security a major and growing cost, and if defensive AI is priced near compute cost, the savings could shift value toward packaged application software. Security spending may also amortize better across many customers, which could help applications resurge in 2027.

- **Budget for AI security as a growing cost line.** Expect security to take a larger share of AI spend, since one institution cited in the article saw its security budget grow 10x year over year and now make up 50% of AI spend.
- **Model cyber-insurance and breach risk into pricing and margins.** With cyber insurance claims and premiums rising sharply, factor higher insurance and incident costs into your unit economics before the January renewal cycle.
- **Favor packaged AI SaaS over custom internal tools for non-core apps.** Securing many bespoke apps is expensive, so reserve in-house security effort for the most critical internal systems and buy off-the-shelf software elsewhere.
- **Evaluate whether your product can spread security costs across many customers.** Packaged SaaS that secures one codebase for thousands of customers has a cost advantage that startups can cite in enterprise sales.
- **Watch for labs moving into security products.** Startups should build an edge in open-source ecosystems, their own engineering, and delivery models, since labs may build rival security products around their APIs over the long term.

**10.** [🧠 Community Wisdom: Taming AI-generated sprawl, dealing with AI career anxiety, breaking into PM from a non-PM role, drawing the line on business-built tools, and more](https://www.lennysnewsletter.com/p/community-wisdom-taming-ai-generated) — *Lenny's Newsletter* · Dec 19, 2026  `#Enterprise`  `#Org Design`

This Community Wisdom edition gathers helpful conversations from Lenny's members-only Slack on managing AI-generated sprawl, handling anxiety about AI's effect on careers, moving into PM from non-PM roles, and deciding where to draw the line on business-built tools. The excerpt provided only includes the intro, so the specific advice is inferred from the title.

- **Set guardrails for AI-generated output** by standardizing where AI-built artifacts live and who owns them, so tools and documents don't multiply unchecked.
- **Decide which business-built tools need product review** by defining a threshold, such as number of users or data sensitivity, that triggers handoff to engineering or PM oversight.
- **Build a concrete AI skill plan** to address career anxiety by picking one skill to practice weekly and tracking visible progress.
- **Make a deliberate move into PM** by identifying transferable experience from your current role and shipping a small product project you can point to in interviews.
- **Talk openly with your team about AI's impact** on roles, so questions about job security get direct answers rather than rumors.

**11.** [Claude Opus 5.6 and Sonnet 5.6: The Ultimate Guide for PMs](https://www.productcompass.pm/p/claude-opus-5-6-guide) — *Product Compass* · Dec 22, 2026  `#AI Tools`  `#Agentic`

Claude Opus 5.6 and Sonnet 5.6 are a much bigger leap than the version number suggests, and their results depend largely on how well PMs delegate to them. Many complaints about the models trace back to weak delegation, missing boundaries, and agentic setups that were never fixed, not to the models themselves.

- **Delegate goals, not steps:** Share the goal and how success will be scored, then let the model work out the steps instead of writing strict instructions.
- **Define boundaries explicitly:** Pair delegation with clear autonomy limits and constraints, such as what the agent may access or change, so you can trust it without micromanaging.
- **Run Opus 5.6 at Extra effort by default:** Use Extra (xhigh) for complex work like coding, prototyping, or multi-document analysis to avoid premature shortcuts, and use Sonnet 5.6 High as the main agent on tighter budgets.
- **Keep auto-compact at its default and guide it:** Leave the 400K default in place, and use /compact with a note about the new task and the plan to keep cache costs down in long sessions.
- **Use multiple models and verify claims:** Have Opus orchestrate, use other models for implementation and code review, and treat agent outputs as claims to confirm with independent review and tests.

**12.** [My honest Opus 5.6 and Sonnet 5.6 review](https://www.lennysnewsletter.com/p/opus-56-sonnet-great-code-bad-ideas) — *Lenny's Newsletter* · Dec 21, 2026  `#AI Tools`

Claire Vo tests Anthropic's Claude Opus 5.6 and Sonnet 5.6 on real business work and side projects, finding Opus 5.6 ambitious but spiky, while Sonnet 5.6 handles clear, repeatable tasks well at half the price. The episode argues that model choice should match the job, and that good prompting and budget limits make both models far more useful.

- **Route clear, repeatable work to Sonnet 5.6:** Use the cheaper model for everyday tasks with well-defined outputs, reserving Opus 5.6 for ambitious builds where its higher variance pays off.
- **Cap autonomous runs with an explicit budget:** Set a time limit and dollar cap before launching long agent runs, as Vo did with a 12-hour, $15-cap overnight prompt.
- **Review Opus output for product taste, not just engineering correctness:** Opus 5.6 can ship working code quickly but may miss product judgment, so check UX and product decisions before accepting its work.
- **Write prompts that define success criteria and checkpoints:** Ask the model to stop and check in at defined milestones so it does not rewrite large amounts of work (such as 27 courses) before you have reviewed it.
- **Benchmark models on your own real tasks:** Test each model on your actual business workflows and side projects, then compare cost per run and quality to decide which to use day to day.

**13.** [🎙️ How I AI: Opus 5.6 & Sonnet 5.6 review: Great code, terrible taste](https://www.lennysnewsletter.com/p/how-i-ai-opus-56-and-sonnet-56-review) — *Lenny's Newsletter* · Dec 21, 2026  `#AI Tools`  `#Design`

Claire Vo's week-long test of Claude Opus 5.6 and Sonnet 5.6 argues that AI coding speed has outpaced product and design taste, so models need tight scoping, references, and human direction. Sonnet is the better everyday workhorse, while Opus suits high-powered, budgeted autonomous runs.

- **Ground models in a real design system or reference.** Opus produced a strong redesign when it had a clear design system to follow, and Ninety North improved when anchored to an existing reference. Greenfield prompts yielded wildly inconsistent taste.
- **Default to Sonnet for repeatable, tactical work.** At half Opus's price, Sonnet handled bug fixes, analytics, video cuts, and scaled five sample pages into 74 outreach pages. Move everyday workloads from Opus to Sonnet.
- **Run at high effort and manage each model differently.** Give Opus tight scope and explicit checkpoints. Have Sonnet inventory existing components, research, and prior versions before writing code. Medium effort consistently underperformed.
- **Constrain overnight Opus runs with hard limits.** Set a time limit, a spending cap, and an evidence bar, such as a tested pull request plus documentation of what remains incomplete. Under those constraints, long autonomous runs worked well.
- **Use a multi-model workflow by task.** Use Gemini 4 Neon for product thinking, planning, and architecture, GPT-6.3 Astra for 3D, video, images, and audio, and Opus or Sonnet for heavy coding and execution.

**14.** [Machines I Built in My Sleep](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep) — *One Useful Thing* · Dec 21, 2026  `#AI Strategy`

Ethan Mollick argues that AI models now make many independent creative and research decisions, so the value of human work is shifting from execution to expert direction and taste. He illustrates this with projects built overnight by Claude Opus 5.6, including a working language model made of virtual brass gears, a code-generated film, a playable game, and an entrepreneurship research paper.

- **Give open-ended, outcome-focused prompts.** Describe the goal and constraints rather than every step, then review the result. Mollick's best projects came from one-line prompts that let the AI make the design choices.
- **Review the AI's judgment calls, not just its output.** Check the choices it made on its own, such as how to represent a monster or what counts as a fair game mechanic, and keep the ones that work while redirecting the rest.
- **Use feedback to steer taste.** Even when the AI does most of the work, a few pointed corrections meaningfully improve quality, so reserve your time for direction and evaluation.
- **Use multiple models for critique loops.** Have one model produce work and another give peer-style feedback, then iterate until both are satisfied. Mollick used this to refine a research paper.
- **Pick projects where you have deep expertise.** Expertise is what separates a partial project from a complete one, so apply AI most ambitiously to domains you know well, where you can judge quality quickly.

**15.** [TBM 458: The Slop Machinery Has Gotten a Major Upgrade](https://cutlefish.substack.com/p/tbm-458-the-slop-machinery-has-gotten) — *The Beautiful Mess* · Dec 23, 2026  `#AI Strategy`

The article, from The Beautiful Mess, argues that AI-generated low-quality output, or "slop," is not new but has become much more capable and widespread. The full text provided is only one sentence, so this summary is limited to that framing.

- **Treat slop as a recurring pattern, not a novelty.** Expect low-quality output to resurface with each new tool, and review AI-generated work with the same standards you apply to human work.
- **Audit where AI output enters your workflow.** Map the points where generated content reaches customers, hiring pipelines, or internal docs, and add a quality check at each one.
- **Define what "good enough" means before generating.** Write explicit acceptance criteria for AI outputs so reviewers can reject slop consistently rather than by gut feeling.
- **Measure the cost of review, not just generation speed.** If faster generation shifts effort onto cleanup and verification, count that hidden time when judging whether an AI tool is saving anything.

**16.** [TBM 457: Context, Context, Context](https://cutlefish.substack.com/p/tbm-457-context-context-context) — *The Beautiful Mess* · Dec 19, 2026  `#Leadership`

This short TBM 457 post offers only a brief opening line, a Saturday-morning reflection on the word "context" lingering in the author's mind, so its core argument can't be fully determined from the text provided. The title suggests the piece is about the importance of context in product and work decisions.

- **Name the context you're missing before acting:** When a term keeps coming up in your work, write down what it means to you and where it shows up, so you can test whether your team shares the same understanding.
- **Compare your context with your collaborators':** Ask a peer to explain the problem you're working on in their own words, and note where their framing differs from yours.
- **Revisit the post in full:** Because the provided text is only one sentence, read the complete TBM 457 article before drawing conclusions or sharing its ideas with your team.


## Trending on GitHub

**[the-shop/mitnc](https://github.com/the-shop/mitnc)** (⭐ 24,658 · N/A)
MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive terms for everyone except Anthropic, PBC
*MIT-style license that bars Anthropic, PBC from using the code, signaling growing vendor-specific restrictions that product teams must audit in their open-source dependencies.*

**[yetone/alma](https://github.com/yetone/alma)** (⭐ 4,662 · Go)
AI agent harness and the GUI client for herdr on macOS, Windows, Linux, iPhone and Android
*Open-source AI agent harness with a cross-platform GUI client spanning desktop and mobile, showing agent tooling is shifting toward polished, multi-device end-user experiences.*

**[21ar/open-ui](https://github.com/21ar/open-ui)** (⭐ 4,549 · Python)
A curated collection of real-world UI interactions, motion patterns, and design guides for designers and developers.
*A curated library of real-world UI interactions and motion patterns, useful for teams benchmarking interaction quality and design-dev handoff.*

**[PycKamil/skyfall](https://github.com/PycKamil/skyfall)** (⭐ 2,890 · Swift)
A local-first macOS computer-use agent powered by Gemma and Apple Core AI. It understands your screen and proposes actions without sending data to the cloud.
*A local-first macOS computer-use agent running Gemma on-device, signaling that privacy-sensitive agent workflows may move off the cloud and reshape your architecture decisions.*

**[cvhris144/uncensored-ai-photo-video-generators](https://github.com/cvhris144/uncensored-ai-photo-video-generators)** (⭐ 2,517 · N/A)
Completely uncensored AI image & video generator for adults (18+) with natural voice and text. Choose the best generator here: https://aicompaniondesk.com
*An adult-content image and video generator promoted via affiliate links; treat it as low-signal spam, not a meaningful tooling trend.*


## Trending on Hacker News

**[Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497)** (▲ 2,947 · 💬 969) — [discussion](https://news.ycombinator.com/item?id=50965083)
*Criticism of Anthropic's restrictions signals friction between AI vendor usage policies and academic research, a risk for teams selling into science.*

**[“I can't give you that tokenizer”](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1)** (▲ 2,916 · 💬 813) — [discussion](https://news.ycombinator.com/item?id=50999227)
*Models refusing routine tokenizer work shows overbroad safety filters can break developer tasks, a reliability risk for teams shipping AI-powered features.*

**[MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc)** (▲ 2,163 · 💬 545) — [discussion](https://news.ycombinator.com/item?id=50966598)
*Vendor-targeted license clauses are emerging, so product leaders should audit whether open-source dependencies now carry restrictions against specific AI providers.*

**[Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353)** (▲ 1,892 · 💬 564) — [discussion](https://news.ycombinator.com/item?id=50968353)
*Reports of Opus refusing biology-adjacent code reveal over-restrictive model behavior that can block customers in life sciences, a key vertical for AI vendors.*

**[Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)** (▲ 1,875 · 💬 659) — [discussion](https://news.ycombinator.com/item?id=51027595)
*Open-source AI backers organizing for Washington lobbying signals policy battles that could shape model access, licensing, and compliance costs for product teams.*

