# PM Pulse: Weekly Digest — Dec 18, 2026

26 articles from 13 feeds | Dec 11 – Dec 18, 2026

---

## This Week

**This week's writers focus on how AI agents are changing how teams build software, sell B2B products, and redefine PM roles, alongside a renewed emphasis on discovery fundamentals.**

Tunguz and Gupta's Product Growth pieces describe agent swarms and software factories as the next stage of team-scale AI work. Poyar and Verna predict AI-native B2B go-to-market shifts, with Verna expecting services-led adoption. Gupta and Julie Zhuo argue PM roles are blurring into a product builder role.

- **Agents moving to team-scale work** — Holmes describes software factories and agentic ontologies, while Tunguz argues exploratory agent swarms need missions and guardrails. Rachitsky's How I AI episode reports strong autonomous engineering but weak product judgment. *Continuing thread: Extends prior parallel-agent threads from individual setups toward organizational verification and exploration.* Sources: [Department of Product: Software Factories in Practice](https://departmentofproduct.substack.com/p/software-factories-in-practice) · [Tomasz Tunguz](https://tomtunguz.com/from-chat-to-agents-to-exploration/) · [Department of Product: Agentic Ontologies Explained](https://departmentofproduct.substack.com/p/agentic-ontologies-explained) · [Lenny's Newsletter: 🎙️ How I AI: GPT-6.3 Astra review + How…](https://www.lennysnewsletter.com/p/how-i-ai-gpt-63-astra-review-how) · [Lenny's Newsletter: Google is cooking: Inside DeepMind’s…](https://www.lennysnewsletter.com/p/google-is-cooking)
- **AI-native GTM and SaaS economics** — Kyle Poyar's Growth Unhinged argues most GTM teams bolted AI onto old processes, while Verna predicts services-led adoption. Poyar's ChartMogul analysis argues SaaS fears are overstated, and Gupta argues AI spend should be optimized. *Continuing thread: Usage-pricing and buyer-AI threads now extend into self-driving workflows and AI cost optimization.* Sources: [Growth Unhinged: Self-driving GTM?](https://www.growthunhinged.com/p/self-driving-gtm) · [Elena's Growth Scoop](https://www.elenaverna.com/p/my-predictions-for-b2b-in-2027) · [Growth Unhinged: The SaaSpocalypse, by the numbers](https://www.growthunhinged.com/p/saas-growth-benchmarks-2026) · [Product Growth](https://www.news.aakashg.com/p/how-to-cut-your-ai-bill)
- **Product builder role convergence** — Gupta argues PMs must prototype and ship, and that the builder role is largely inevitable if specialists remain where needed. Zhuo asks where people keep agency, and Winters and Torres-Wille describe personal AI experiments. *Continuing thread: Hiring and AI-era roles thread now centers on builder skills rather than PM demand alone.* Sources: [Product Growth: The Rise of the Full-Stack Builder](https://www.news.aakashg.com/p/product-builder-keynote) · [Product Growth: The Roadmap to Becoming a Product Builder…](https://www.news.aakashg.com/p/product-builder-roadmap-2027) · [The Looking Glass](https://lg.substack.com/p/agency-in-the-age-of-agents) · [Product Talk](https://www.producttalk.org/2026-retro-ai-experiments-all-things-product-podcast-with-teresa-torres-petra-wille/)
- **Discovery and fundamentals over output** — Torres argues discovery can start from a solution or outcome and that teams earn broader scope through narrower delivery. Patton argues AI mostly lets teams repeat their existing mistakes faster, so outcomes should matter more than output. *Continuing thread: Discovery thread shifts from stakeholder scope toward fundamentals versus AI-driven output.* Sources: [Product Talk: Product Discovery Can Start from a Solution…](https://www.producttalk.org/where-discovery-starts/) · [Product Talk: Discussion Guide: Product Discovery Can…](https://www.producttalk.org/where-discovery-starts-discussion-guide/) · [Lenny's Newsletter](https://www.lennysnewsletter.com/p/a-grounding-conversation-on-what)

---

## Must-Read

### 1. [The Rise of the Full-Stack Builder](https://www.news.aakashg.com/p/product-builder-keynote)
*Product Growth* — Aakash Gupta — Dec 16, 2026  `#Org Design`  `#AI Strategy`

Aakash Gupta argues that AI removes the assumption that writing code is the scarcest resource, so PM, design, and engineering roles are merging into a single builder role. He claims this shift is largely inevitable. He adds that it works only when specialists remain where needed, judgment matters more than skills, and teams adopt shared context and feature-level ownership.

**Why it matters**: Directly shapes PM, design, and engineering org design as roles blur into builders.

- **Replace the linear handoff with a cyclical loop.** Stop sequencing PRD, then mockup, then engineering, and build in a loop where PMs, designers, and engineers prototype and refine together.
- **Assign a captain to every feature.** Choose an engineering captain for architecturally heavy work, a design captain for interaction-heavy work, and a PM captain where customer understanding and business context matter most.
- **Hire for review ability, not just output.** As AI raises shipping velocity, defects scale with it, so screen candidates by asking them to show how they use AI tools like Claude Code live during the interview.
- **Build a shared team operating system.** Create a CLAUDE.md-style routing file and structured folders that give humans and agents the same context, so every decision carries its reasoning into the work.
- **Keep specialists where the stakes are high.** Retain dedicated experts for areas like security, compliance, trust and safety, and healthcare decisions, and don't assume a builder can replace their judgment.

[Read article →](https://www.news.aakashg.com/p/product-builder-keynote)

---

### 3. [The Ultimate Guide to Cutting Your AI Bill](https://www.news.aakashg.com/p/how-to-cut-your-ai-bill)
*Product Growth* — Aakash Gupta — Dec 12, 2026  `#AI Tools`  `#Metrics`

Gupta argues AI spending should be optimized rather than minimized, starting with raising output quality through evals and then cutting cost while holding quality steady. He shows that most of a Claude Code bill comes from cached input rather than expensive output. He suggests the biggest savings come from targeting those buckets and using seat-based plans through a swappable harness.

**Why it matters**: Gives concrete levers for controlling AI spend while protecting output quality.

- **Break your bill into its four components** (input, cache write, cache read, output) and price them at current API list rates, since the token mix matters more than the raw token count.
- **Target the largest cost buckets first.** Cache reads and writes made up 87% of his spend, so trimming re-read conversation context saves more than optimizing the pricier output tokens, which were only 13%.
- **Run the AI Hike method:** raise quality with evals first, then step down to cheaper models or configurations only while your quality baseline holds.
- **Baseline cost and quality before changing anything.** Use a prompt to sum usage by model and token type over 30 days, and rate your top 10 task categories on a 1-10 scale to create a quality bar.
- **Build a harness that can swap between seat-based plans.** When one account runs out of included usage, switch to another account instead of paying API overage fees, which carry much less subsidy.

[Read article →](https://www.news.aakashg.com/p/how-to-cut-your-ai-bill)

---

### 2. [Self-driving GTM?](https://www.growthunhinged.com/p/self-driving-gtm)
*Growth Unhinged* — Kyle Poyar (featuring Maja Voje) — Dec 16, 2026  `#PLG`  `#AI Strategy`

Kyle Poyar, featuring Maja Voje, argues most GTM teams have bolted AI onto existing processes, which boosts productivity but rarely moves pipeline or revenue. The teams getting real results, they claim, build AI-native workflows that use richer company context. These self-driving workflows run and improve on their own.

**Why it matters**: Explains how AI-native GTM workflows could move pipeline, not just productivity.

- **Invest in the research and context layer, not volume outreach.** Survey respondents report that AI-generated sequences at volume lowered reply rates, while the real leverage is in research, market intelligence, and context.
- **Keep your context and skills portable.** Seven of this year's top 10 'must try' GTM tools were new, so store prompts, skills, and shared context in files you can move to the next tool in minutes rather than months.
- **Assess your AI maturity against the L0 to L4 framework.** Most teams sit at L1 or L2, so move toward centralized infrastructure (L3) such as shared evals, a skills library, and a deployment platform before pursuing self-improving systems.
- **Put a token budget and spend guardrails in place.** Only about one in five teams caps AI spend below $100 per person per month, and roughly half have already cut GTM spend, so tie AI spending to measurable pipeline impact.
- **Expect to rebuild agent workflows several times.** monday's RevAI team rebuilt its agent workflows at least four times in a year, and the payoff was tens of thousands of leads handled and demo response times cut from 24 hours to under 2 minutes.

[Read article →](https://www.growthunhinged.com/p/self-driving-gtm)

---

## All Articles

**4.** [The SaaSpocalypse, by the numbers](https://www.growthunhinged.com/p/saas-growth-benchmarks-2026) — *Growth Unhinged* · Dec 15, 2026  `#Market Trends`  `#Metrics`

Using ChartMogul data from 2,755 software companies, the article argues that the SaaSpocalypse fears are overstated: SaaS companies are still growing, though more slowly than last year. Early-stage startups are hurting most, while mature companies with $5M+ ARR, especially those with larger deals and AI products, are holding up better.

- **Benchmark your growth against the right percentile and stage.** Median ARR growth is 10-15%, and top-quartile companies grow 40%+. Early-stage companies ($250k-$1M ARR) should treat 11% as average and 48% as top quartile, and growth-stage companies ($5M-$20M) should treat 18% as average and 40% as top quartile.
- **Judge growth by retention of last year's rate.** Holding about 80% of prior-year growth is already best-in-class growth endurance, so a decline in growth rate is not necessarily a sign of failure.
- **Shift investment toward larger deals and mission-critical products.** The article identifies larger deals and mission-critical products as the path to resilience, and companies with $5M+ ARR have stayed stable or grown by investing in new products and monetizing AI offerings that complement their core SaaS.
- **Plan for tighter early-stage funding.** Early-stage SaaS faces a negative feedback loop of low valuations, less investor interest, and less capital for growth. Founders should plan for slower growth and focus on reaching traction with capital efficiency in mind.
- **Use real performance data over self-reported metrics.** The article's credibility rests on actual performance data rather than self-reported figures, so teams should benchmark against comparable ARR bands and deal-size buckets (under $30, $30-$299, and $300-$2,999 per month) rather than headline industry narratives.

**5.** [My predictions for B2B in 2027](https://www.elenaverna.com/p/my-predictions-for-b2b-in-2027) — *Elena's Growth Scoop* · Dec 17, 2026  `#Market Trends`  `#Competitive Strategy`

Elena Verna's 2027 B2B predictions argue that services and human-led adoption will become a major revenue source for AI companies, that growth teams must learn to serve non-human users, and that AI companies will face sharper tension between subsidized growth and profitability. She also expects companies to build more of their own intelligence layer and to compete with almost everyone, including their partners and customers.

- **Plan for services as a real revenue line.** If you sell AI software, budget for forward-deployed staff who operationalize adoption inside customer accounts, and price that work deliberately rather than treating it as overhead.
- **Instrument for non-human users now.** Track agent-driven usage separately from human logins, and don't read declining DAU as a retention failure until you know whether agents are getting value from the product.
- **Model unit economics against your most engaged customers.** Calculate the cost to serve heavy AI usage and identify which high-usage accounts are unprofitable before finance asks, so you can adjust pricing or limits early.
- **Evaluate whether frontier models are overkill for each task.** Map which product features truly need frontier-level intelligence and test smaller, open-weight, or fine-tuned models on your own data and feedback for the rest.
- **Redefine competition around customer ownership.** Review your competitive set to include integration partners, infrastructure providers, and customers who could build in-house, and focus strategy on owning the customer relationship rather than a fixed category.

**6.** [Agentic Ontologies Explained](https://departmentofproduct.substack.com/p/agentic-ontologies-explained) — *Department of Product* · Dec 15, 2026  `#Enterprise`  `#Agentic`

Agentic ontologies are structured models of concepts, relationships, and rules that give AI agents a shared understanding of a business domain. The article explains how they work, how to start building one, and how companies such as Netflix, Databricks, and Snowflake use them.

- **Map your core domain entities first.** List the key objects your agents will act on (customers, orders, content, subscriptions) and the relationships between them before writing any agent logic.
- **Define explicit rules and constraints in the ontology.** Write down what each entity means, what actions are allowed, and what conditions must hold, so agents reason from the same definitions instead of guessing.
- **Start with one narrow workflow and expand.** Pick a single high-value process, model only the concepts it needs, test agent behavior against it, and grow the ontology from there.
- **Study the Netflix, Databricks, and Snowflake examples for patterns.** Note how each organizes its data and semantics, then adapt the pattern that fits your product's data model.
- **Treat the ontology as a living product artifact.** Assign an owner, version it, and update it as agent behavior reveals gaps or ambiguous terms.

**7.** [Software Factories in Practice](https://departmentofproduct.substack.com/p/software-factories-in-practice) — *Department of Product* · Dec 17, 2026  `#Dev Tools`  `#Agentic`

The article explains what software factories are and how companies are actually using them, drawing on 35+ examples from companies including Slack, Ramp, Linear, and GitLab. It frames these factories as a practical, real-world approach to building software with AI agents rather than a theoretical concept.

- **Define what a software factory means for your team** before adopting one, since the term is used loosely and practices vary widely across the companies profiled.
- **Study concrete examples from peers like Slack, Ramp, Linear, and GitLab** to identify which workflow patterns (agent-driven coding, review pipelines, automated shipping) fit your product and org size.
- **Start with one bounded workflow to automate** such as routine bug fixes or small feature PRs, measure throughput and quality, then expand scope once the process is reliable.
- **Invest in review and quality gates alongside automation** so that faster output from AI coding agents doesn't translate into more defects or unreviewed changes reaching production.
- **Track the metrics that show whether the factory is working**, such as PRs shipped, cycle time, and rework rate, so you can compare your setup against the examples in the article.

**8.** [The Roadmap to Becoming a Product Builder (PB)](https://www.news.aakashg.com/p/product-builder-roadmap-2027) — *Product Growth* · Dec 15, 2026  `#Hiring`  `#Org Design`

The article argues that the PM role is evolving into a "Product Builder" role that requires prototyping, shipping, and building with AI, not just writing specs. Drawing on 1,081 PM job postings and 81 interview loops, it provides a practical guide to landing these roles, including pay data, real career moves, and resume advice.

- **Start building a visible prototype now.** Builder roles now make up about 22% of PM postings and 39% of AI PM postings, so showing a working product matters more than a spec. Sapnil built a live tool on the side and used it to earn inbounds and offers.
- **Rewrite your resume to show PM, engineering, and design skills together.** Include implementation detail in your bullets (what you built and how) rather than only outcomes like "led" or "drove."
- **Target AI PM roles to capture the pay premium.** Builder roles pay about the same as other PM roles, but AI PM roles pay roughly 8% more, so building is the entry ticket to the higher-paying AI seat.
- **Bring a live prototype to your interviews.** Iris built a working prototype with Claude during her final interview and received an offer four business days after her first HR call.
- **Study the job postings and interview loops before you apply.** Check which companies are hiring builders (for example, Perplexity, Anthropic, Glean, Mercor, Snowflake) and which are not (Coinbase and Roblox had zero builder asks), then tailor your pitch to each.

**9.** [Product Discovery Can Start from a Solution, a Need, or an Outcome (Here's How)](https://www.producttalk.org/where-discovery-starts/) — *Product Talk* · Dec 16, 2026  `#Discovery`  `#Leadership`

Teresa Torres argues that the discovery habits work at any scope, not just outcome-level strategy. Teams given a solution or a narrow task can still apply relevant discovery practices, and they earn broader scope by delivering on narrower work and building leadership trust.

- **Start discovery at the scope you are given.** If leaders hand you a solution, story map it; if you get an outcome, use customer interviews and opportunity mapping.
- **Run story mapping with the stakeholders who proposed the idea.** Working through the customer steps together lets them see gaps themselves, which is more effective than arguing that the idea won't work.
- **Break the solution into single-step assumptions.** Generate assumptions for each story-map step separately, since narrow assumptions are quicker to test.
- **Earn broader scope by excelling at narrower work.** Show leaders you can deliver on focused outcomes so they trust you to choose what to build over time.
- **Test the riskiest assumptions before committing.** Design and run small assumption tests to evaluate and remove risk, even when the solution was prescribed.

**10.** [Discussion Guide: Product Discovery Can Start from a Solution, a Need, or an Outcome](https://www.producttalk.org/where-discovery-starts-discussion-guide/) — *Product Talk* · Dec 16, 2026  `#Discovery`  `#Roadmapping`

Product discovery doesn't have to begin with a customer problem. Teams may be handed a solution, a need, or an outcome, and each starting point calls for a different response. This discussion guide helps readers apply that idea to their own situation through a guided conversation with an AI.

- **Identify your starting point** by asking whether you were given a solution, a customer need, an outcome, or a full product, since each calls for a different discovery approach.
- **Understand why leaders hand you solutions** before pushing back, so you can see the business pressure behind the request and respond to it constructively.
- **Work through a leader's idea together** rather than arguing against it, by framing it as a shared hypothesis to explore with evidence.
- **Pick one discovery habit to start with** and follow the linked Product Talk resources to learn it, instead of trying to overhaul your process at once.
- **Earn trust incrementally** by delivering small, visible wins, so you can gain permission to work on broader outcomes over time.

**11.** [A grounding conversation on what AI is not changing | Jeff Patton](https://www.lennysnewsletter.com/p/a-grounding-conversation-on-what) — *Lenny's Newsletter* · Dec 13, 2026  `#Discovery`  `#Leadership`

Jeff Patton argues that the fundamentals of building great products haven't changed with AI, and that AI mostly lets teams make their existing mistakes faster. He urges teams to focus on outcomes and impact over output, and to revisit practices like user story formats and the original Agile and waterfall history.

- **Measure outcomes and impact, not output.** Shipping more features faster doesn't matter unless it changes customer behavior or business results, so define success in those terms before building.
- **Check whether AI is amplifying a bad process.** If your team has weak discovery or unclear goals, AI will help you build the wrong things faster, so fix the underlying process first.
- **Look for the two traits of great product teams Jeff describes.** Evaluate your team against them and focus coaching or hiring on closing the gaps.
- **Be skeptical of AI products that are all surface.** Avoid "dancing bearware" that looks impressive but doesn't solve a real user problem. Validate the core value before polishing the interface.
- **Stop writing user stories as "As a user, I want...".** Use a format that centers the goal and context, and keep stories tied to the whole user journey, as in user story mapping.

**12.** [A Violent Rotation Beneath the Surface](https://tomtunguz.com/half-of-software-gained-no-value-in-2026/) — *Tomasz Tunguz* · Dec 18, 2026  `#Market Trends`  `#Competitive Strategy`

Although the median public software company gained no value in 2026, the flat result hides a large rotation of capital away from semiconductors and seat-based application software and toward hyperscalers and security companies. The author argues this shift reflects where durable value accrues as AI agents expand attack surfaces and infrastructure spend.

- **Separate seat-based exposure from usage-based exposure:** Application software lost about 36% of its value in 2026 because it is priced per seat, so review your pricing model and assess how much revenue depends on human headcount that agents may reduce.
- **Treat security as the clearest growth bet for 2027:** Security was the only group where every company gained value, and agent-driven growth in machine identities and APIs suggests demand will scale faster than human security teams can handle.
- **Position products on infrastructure that captures AI workloads:** Data, observability, and cloud companies gained because they capture spend as AI usage grows, so consider whether your product sits in the data or monitoring path of AI systems.
- **Watch developer tools closely as AI coding assistants reshape workflows:** The 15% decline in developer tools shows that even well-known platforms can lose value when AI changes how work gets done, so validate your tool's position against coding assistants.
- **Use total return data to avoid misleading medians:** A flat median can conceal large sector-level movements, so segment your market or portfolio by category and examine net enterprise value changes before drawing conclusions.

**13.** [🎙️ How I AI: GPT-6.3 Astra review + How Metaview hit 90% AI adoption company-wide](https://www.lennysnewsletter.com/p/how-i-ai-gpt-63-astra-review-how) — *Lenny's Newsletter* · Dec 14, 2026  `#AI Tools`  `#Metrics`

This How I AI episode covers two segments: Claire Vo's 72-hour test of GPT-6.3 Astra and Codex Persistent Mode, which shows strong autonomous engineering but weak product judgment, and Nick Mayhew's account of how Metaview took AI adoption from under 20% to nearly 90% by making usage measurable and turning internal tools into a hands-on education program.

- **Match the model to the task type.** Use long-running agents like Codex Persistent Mode for well-defined specs and overnight cleanup, but avoid them for simple requests, where they overwork, and don't rely on them to decide what product to build.
- **Use agents to pay down prototype debt.** Run scoped, overnight cleanup jobs that remove dead code, duplicate logic, and old UI, and require the test suite to stay green before merging.
- **Track usage by person, department, and tool instead of counting licenses.** Usage data reveals who gets value and who needs more support, which a license report cannot show.
- **Replace fragile master spreadsheets with queryable systems.** Move hidden, undocumented logic into a database connected via MCP or a connector so anyone can ask questions without depending on one expert.
- **Encode creative or workflow styles as reusable skills.** Once a visual style or process is captured in a skill, it can be applied across new projects, and precise domain vocabulary often improves output more than extra prompting.

**14.** [From Chat to Agents to Exploration](https://tomtunguz.com/from-chat-to-agents-to-exploration/) — *Tomasz Tunguz* · Dec 17, 2026  `#Agentic`  `#AI Strategy`

AI use is evolving from single-turn chat to parallelized agents and now to exploratory swarms that search for new opportunities on their own. Tunguz argues that exploration needs clear missions, evaluation criteria, shared learnings, a balance of exploration and exploitation, and strict write guardrails, and he reports running five such swarms.

- **Define a bounded mission for each exploration swarm.** Give agents a clear objective and boundary so they know which problem to solve and when to stop.
- **Write explicit pass/fail evaluation criteria.** Agents need concrete rules to judge candidate solutions instead of relying on subjective impressions.
- **Maintain a persistent log of what worked and what failed.** Shared learnings let the swarm build on past results rather than repeating dead ends.
- **Balance exploration against exploitation.** Use a strategy such as Thompson sampling so the swarm does not lock onto the first decent answer.
- **Restrict write access by default.** Let agents explore in read-only mode and require explicit approval before they change live systems.

**15.** [Google is cooking: Inside DeepMind’s non-stop push to win the frontier](https://www.lennysnewsletter.com/p/google-is-cooking) — *Lenny's Newsletter* · Dec 15, 2026  `#AI Strategy`  `#Platform Strategy`

Google DeepMind's Gemini post-training lead Melvin Johnson explains how Google turned around its frontier model position, detailing the behavior goals behind Gemini 4 Neon, how post-training shapes model taste and judgment, and how Google uses harsh public feedback and internal designers to improve the model. The conversation also covers recursive self-improvement and alignment.

- **Treat harsh critics as a free evaluation source:** Johnson watches every minute of his harshest critics' YouTube reviews to find real failure modes. Set up a routine to review negative user and creator feedback on your product and log each complaint as a testable behavior.
- **Define specific behavior goals before tuning:** Neon's success came from explicit behavior targets for taste and judgment rather than generic quality. Write down the concrete behaviors you want your AI feature to exhibit and the ones it must avoid, then measure against them.
- **Bring domain experts into the feedback loop:** Google works with internal designers to teach Gemini better design judgment. Identify the people with the deepest craft knowledge in your product area and have them write examples, critiques, or evals for the model.
- **Understand post-training as a product lever:** Post-training shapes how a model behaves after its base capabilities are set, so it directly determines the user experience. Ask your AI vendor or engineering team what post-training was done and what behaviors it targeted.
- **Build for the speed of frontier model change:** Google went from being written off to leading in months, showing how quickly the competitive landscape shifts. Keep your AI feature architecture model-agnostic so you can swap in a better model quickly and re-run your evals on each release.

**16.** [The machines are here. Can we be more human at work now?](https://www.elenaverna.com/p/the-machines-are-here-can-we-be-more) — *Elena's Growth Scoop* · Dec 15, 2026  `#Leadership`  `#Org Design`

Elena Verna argues that corporate norms inherited from an era of standardization and conformity demand emotional suppression that no longer makes sense, especially now that machines handle that kind of work. She makes the case for letting people be fully human at work: showing emotion, admitting mistakes, saying no, disagreeing openly, and having lives outside the job.

- **Normalize admitting mistakes and changing your mind.** Say "That was a terrible idea, and it was mine" in retrospectives, and update your position openly when new evidence arrives, especially in fast-moving fields like AI.
- **Say "I don't know" instead of bluffing.** Admit knowledge gaps in meetings rather than speaking at length without substance, since colleagues don't need another source of confident hallucinations.
- **Separate disagreement from relationship quality.** Voice disagreement directly about the idea in the meeting, rather than cushioning it with compliments or moving the real debate into private Slack messages afterward.
- **Give people room to process disappointment and set performance expectations realistically.** Allow a few days to absorb setbacks like a lost promotion or deprioritized project, and judge contributions over time rather than demanding linear quarter-over-quarter growth.
- **Design flexibility on both ends of the workday.** If after-hours Slack replies are expected, allow midday personal commitments like workouts or childcare, so flexibility doesn't just create a longer workday.

**17.** [2026 Retro: AI Experiments - All Things Product Podcast with Teresa Torres & Petra Wille](https://www.producttalk.org/2026-retro-ai-experiments-all-things-product-podcast-with-teresa-torres-petra-wille/) — *Product Talk* · Dec 15, 2026  `#AI Tools`  `#Leadership`

In their 2026 year-end retro, Teresa Torres and Petra Wille share the personal AI experiments they ran for themselves rather than clients, including replacing a 13-year-old invoicing tool and building small personal apps. Their central lesson is that the most useful experiments start from your own frustration and are kept simple, built for one user, and guided by a clear goal.

- **Name the goal before you experiment.** Decide whether you are learning and playing with the technology or chasing efficiency gains, since each produces different outcomes and requires different measures of success.
- **Watch your vendors for exit signals.** When a tool is acquired and moved into maintenance mode, treat it as a prompt to plan your migration, as Petra did when she left Harvest.
- **Build for one user and don't over-design.** Keep personal tools simple and skip scaling, edge cases, and other users, since this is what keeps them useful and low-maintenance.
- **Write a real spec even for personal builds.** Teresa's under-specified road-trip app needed a week of rework because Claude guessed at product decisions, so approach the build like a PM rather than a frustrated consumer.
- **Use small, project-scoped skills and plan for maintenance.** Reusable skills like commit, backlog, and release log keep Claude consistent across many projects, and model upgrades usually require more than a prompt swap because APIs and features change.

**18.** [🔵 CEO calls this “the hardest year in Canva’s history”](https://departmentofproduct.substack.com/p/ceo-calls-this-the-hardest-year-in) — *Department of Product* · Dec 13, 2026  `#Competitive Strategy`  `#AI Tools`

Canva's CEO describes this as the hardest year in the company's history. The newsletter edition also covers OpenAI's GPT-6.3 Astra reviews, a Figma agent that builds prototypes, and Meta's brain-scan-based reconstruction of what people watched.

- **Plan for a hard year, not a fast one.** Treat leadership's framing of difficulty as a signal to re-check runway, priorities, and which bets to cut before they are forced on you.
- **Benchmark new frontier models on your own tasks.** Reviews of GPT-6.3 Astra are enthusiastic, so run your real workflows through it side by side with your current model before changing your stack.
- **Evaluate agent-driven prototyping against your design process.** Figma's agent building prototypes can shorten discovery, so test whether it produces usable artifacts for your team before committing to it.
- **Watch how consumer AI and neuroscience-adjacent tools handle personal data.** Meta's brain-scan reconstruction raises privacy and consent questions that product teams should consider early when building similar features.

**19.** [Agency in the age of agents](https://lg.substack.com/p/agency-in-the-age-of-agents) — *The Looking Glass* · Dec 16, 2026  `#Leadership`  `#Agentic`

The article, titled "Agency in the age of agents," appears to examine where a person should position themselves within a "Choice Matrix" to keep meaningful control as AI agents take on more work. The provided text contains only the heading, so this summary is inferred from the title.

- **Map your current decisions on the Choice Matrix:** List the recurring decisions in your work and sort each by how much it matters and whether an agent could make it, to see where your judgment is essential.
- **Keep human judgment on high-stakes, ambiguous calls:** Reserve final decisions on priorities, tradeoffs, and anything hard to reverse for yourself, and delegate routine, well-defined choices to agents.
- **Set explicit guardrails before delegating:** Define the goals, constraints, and approval checkpoints an agent must respect so that your intent stays in control of its outputs.
- **Review outcomes, not just outputs:** Check whether agent-driven work actually meets your goals, and adjust your position on the matrix when the results show that an agent is over- or under-trusted.
- **Build the skills that preserve agency:** Practice framing problems, evaluating options, and spotting errors, since these keep you in the decision seat as execution becomes automated.

**20.** [New Podcast with my old Colleague Silvia](https://www.caseyaccidental.com/p/new-podcast-with-my-old-colleague) — *Casey Accidental* · Dec 15, 2026  `#Startups`  `#Leadership`

In a podcast with former Pinterest colleague Silvia, who is now building her own startup, the conversation covers learning to slow down so that AI use still builds real understanding, finding a co-founder, co-founder dynamics, and handling disagreements with co-workers.

- **Slow down deliberately when learning with AI.** Treat AI output as something to interrogate and understand before moving on, so you build real skill instead of just getting answers faster.
- **Vet co-founders on working dynamics, not just the idea.** Look closely at how you handle disagreement, decision-making, and division of responsibility before committing.
- **Set explicit ground rules for co-founder disagreements.** Agree early on how conflicts get resolved so tension over decisions doesn't turn into personal friction.
- **Address co-worker disagreements directly and early.** Raise the disagreement in the open, focus on the specific decision, and aim for a shared resolution rather than letting it fester.

**21.** [Building at Cyera Speed](https://www.sequoiacap.com/article/building-at-cyera-speed) — *Sequoia Capital* · Dec 16, 2026  `#Startups`  `#Market Trends`

Cyera's founders started their cybersecurity company in an area they knew well, and the work now feels existential. The piece frames building in this market as a high-stakes response to the speed of change.

- **Build from your domain expertise.** Start in a security or technical area you already understand deeply, since that knowledge lets you move faster and make sharper early bets.
- **Treat the pace of change as the main constraint.** Plan releases and decisions around how quickly the threat and AI landscape shifts, not around a fixed roadmap.
- **Recognize when the stakes are existential.** When the problem is critical to customers, set a clear bar for quality and urgency rather than optimizing for incremental progress.
- **Keep the founding team tightly aligned.** Cofounders with complementary roles and shared conviction can make high-pressure decisions together without losing focus.

**22.** [Conviction in the Problem](https://runthebusiness.substack.com/p/conviction-in-the-problem) — *Run the Business* · Dec 14, 2026  `#Hiring`

The article argues that people moving into product management from a data background have distinct strengths they can leverage. It focuses on how that background shapes the transition into PM and how to use it to advantage.

- **Map your data skills to PM work:** List the analytical habits you already have, such as hypothesis testing, metric design, and SQL-driven investigation, and identify where each one directly supports product decisions.
- **Build conviction through the problem, not the solution:** Spend time defining the user problem with evidence before proposing features, since data professionals are well-suited to validating whether a problem is real and worth solving.
- **Translate analysis into decisions:** Practice turning data findings into clear recommendations with a stated tradeoff, because PMs are judged on what they decide and ship, not only on the insights they surface.
- **Close the stakeholder gap early:** Learn to explain your reasoning to non-technical partners in plain language, and make your confidence visible by stating what would change your mind.
- **Pair data rigor with user contact:** Schedule regular customer conversations alongside your dashboards so quantitative patterns are grounded in why users behave the way they do.

**23.** [TBM 456: Making Sense of Our Differences at Work (Post + Free Community Event)](https://cutlefish.substack.com/p/tbm-456-making-sense-of-our-differences) — *The Beautiful Mess* · Dec 13, 2026  `#Leadership`

This edition of The Beautiful Mess pairs a written post about making sense of differences at work with an invitation to a free community event where readers can explore those ideas together. The excerpt provided contains only this introduction, so the post's specific arguments aren't visible.

- **Treat differences in working styles as information, not noise.** When a colleague's approach frustrates you, ask what they are optimizing for before deciding they are wrong.
- **Name the assumptions behind your disagreements.** Write down what you believe about how work should happen, then check whether teammates share those assumptions.
- **Bring the conversation to a live setting.** Use the community event format to test your own perspective against peers instead of working through workplace differences alone.
- **Avoid sorting colleagues into fixed categories.** Describe behaviors in specific situations rather than labeling people by type, which keeps room for change and understanding.

**24.** [🧠 Community Wisdom: Feeling underwater after a promotion to director, recruiting B2B research participants, posting about a layoff on LinkedIn, and more](https://www.lennysnewsletter.com/p/community-wisdom-feeling-underwater) — *Lenny's Newsletter* · Dec 12, 2026  `#Leadership`  `#Hiring`

This edition of Lenny's Community Wisdom digest, a subscriber-only weekly email, shares helpful discussions from the members-only Slack community. The provided text covers only the intro, so the topics below come from the article title: a new director feeling overwhelmed, recruiting B2B research participants, and posting about a layoff on LinkedIn.

- **Set boundaries early as a new director:** Feeling underwater after a promotion is common, so audit which work only you can do and delegate or drop the rest.
- **Recruit B2B research participants through your own network first:** Ask customers, former colleagues, and warm contacts for referrals, since cold outreach to busy business buyers tends to get low response rates.
- **Frame layoff posts around gratitude and next steps:** Keep a LinkedIn post about being laid off brief, thank your team and former company, and state clearly what you're looking for next.
- **Lean on peer communities during career transitions:** Bring specific situations to a trusted peer group to get concrete, tested advice rather than generic guidance.

**25.** [I want your feedback](https://www.lennysnewsletter.com/p/we-want-your-feedback) — *Lenny's Newsletter* · Dec 15, 2026  `#Leadership`

Lenny Rachitsky asks readers to complete a short 2026 readers' survey so he can better understand his audience and improve the newsletter. He notes that past feedback led to a slower publishing cadence, more guests from outside Silicon Valley, and top takeaways for each podcast.

- **Complete the 2026 readers' survey** in under 5 minutes to shape what Lenny's Newsletter does next.
- **Act fast for the early mug:** the first 10 respondents get a limited-edition mug, while 10 randomly chosen respondents after close win a free month of Lenny's Newsletter.
- **Share specific feedback on cadence and content**, since the last survey directly led to a slower newsletter schedule, more non-Silicon Valley podcast guests, and added podcast takeaways.
- **Recognize that reader input drives changes:** feedback is used to decide what to adjust, so detailed answers about what you want more or less of are most useful.

**26.** [Drawing the Next Card](https://debliu.substack.com/p/drawing-the-next-card) — *Perspectives (Deb Liu)* · Dec 18, 2026  `#Leadership`

Based only on the title and subtitle (the article body was not included), this piece frames a personal health scare that turned out not to be cancer as a different kind of challenge that still requires active effort to face. The full argument cannot be determined from the material provided.

- **Name the new challenge specifically.** Write down what this challenge demands (time, energy, decisions, or emotional load) so it can be planned for rather than absorbed vaguely.
- **Separate relief from resolution.** A cleared scare doesn't end the difficulty; set a concrete next step, such as scheduling a follow-up or a check-in with a doctor, friend, or coach.
- **Ask for help early.** Tell one or two people what you're facing and what kind of support you need, so you aren't carrying it alone.
- **Protect your recovery routine.** Keep sleep, movement, and work boundaries stable during the transition, since prolonged stress tends to erode decision-making.


## Trending on GitHub

**[walidboulanouar/freefall](https://github.com/walidboulanouar/freefall)** (⭐ 29,925 · Python)
The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS that works with any model.
*Open-source voice and screen agent for macOS that works with any model, signaling strong demand for model-agnostic desktop AI that users control by talking.*

**[saadkamal/opensky](https://github.com/saadkamal/opensky)** (⭐ 5,554 · JavaScript)
The best open-source alternative to OpenAI Skydive for macOS, Windows and Linux. Control your desktop by voice or text with ChatGPT or Gemini Live, or run offline with Ollama and Whisper.
*Cross-platform desktop control by voice or text, mixing cloud models with offline Ollama, showing buyers expect flexible deployment including fully local options.*

**[anthropics/rattle](https://github.com/anthropics/rattle)** (⭐ 3,282 · Rust)
No description
*Anthropic's rattle repo has no public description, so its purpose is unclear; treat it as a watch item rather than a confirmed signal until its scope is documented.*

**[lymvista/DeskDive](https://github.com/lymvista/DeskDive)** (⭐ 3,102 · Rust)
Open-source ~17 MB Rust alternative to OpenAI Skydive for Linux, Windows & macOS. <6 ms capture, DeepSeek / Gemini Live / Ollama / any model + stdio MCP.
*A ~17 MB Rust desktop agent with sub-6ms screen capture and stdio MCP support, showing that lightweight, model-agnostic local tooling is becoming a competitive baseline.*

**[anomalyco/blood](https://github.com/anomalyco/blood)** (⭐ 2,461 · N/A)
A safe systems programming language with zero unsafe, typed effects, value semantics, and a self-hosting compiler.
*A systems language with zero unsafe code, typed effects, and a self-hosting compiler, signaling growing demand for memory-safe low-level tools that cut security risk.*


## Trending on Hacker News

**[The end of Anna's Archive](https://annas-archive.gl/)** (▲ 3,957 · 💬 1,102) — [discussion](https://news.ycombinator.com/item?id=50924202)
*Shutdown of a major shadow library signals rising legal pressure on data aggregators, a risk for any product built on scraped or licensed content.*

**[Internet Friends](https://xkcd.com/3338/)** (▲ 3,187 · 💬 669) — [discussion](https://news.ycombinator.com/item?id=50924121)
*Popular discussion on online friendships underscores that community and social connection drive retention, a reminder to design for belonging, not just features.*

**[Researcher releases iOS zero-day after no response from Apple](https://github.com/lostfnm/hotd0g)** (▲ 2,517 · 💬 1,282) — [discussion](https://news.ycombinator.com/item?id=50906571)
*A researcher publicly dropping an unpatched iOS exploit after Apple's silence highlights vendor disclosure failures, raising platform security and trust risks for enterprises.*

**[Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980)** (▲ 2,480 · 💬 1,068) — [discussion](https://news.ycombinator.com/item?id=50927980)
*Canada's newly passed privacy bill, reportedly pushing companies out, shows regulatory divergence can force product and data-residency decisions; audit your compliance exposure early.*

**[DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/)** (▲ 2,371 · 💬 1,014) — [discussion](https://news.ycombinator.com/item?id=50889013)
*A new fast DeepSeek model release adds pressure on frontier-model pricing, meaning product teams should expect cheaper inference and reassess model vendor lock-in.*

