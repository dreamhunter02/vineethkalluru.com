---
layout: ../../layouts/Post.astro
title: "The Enterprises of the Future: What Survives When the Model Does the Work"
summary: "Enterprise AI is splitting into a clear stack—and money is rushing toward the outcome layer, where moats are thinnest. What survives isn't any single AI product, but an organization built to re-aim every time the model catches up."
date: 2026-11-26T18:00:00Z
image: /media/enterprises-of-the-future/ai-enterprise-stack.jpg
---

I spend my days at NVIDIA helping large enterprises move AI from slide decks into production, and my evenings in my home lab building agent harnesses that coax frontier-level reliability out of small models. On paper, those look like two very different worlds. In practice, they keep forcing me back to the same uncomfortable question:

**When the model can actually do the work, what is a company for?**

For the last two years, most of the industry treated AI like a faster search bar or a smarter autocomplete. That phase is over. According to [Menlo Ventures' 2026 State of Enterprise AI report](https://menlovc.com/reports/), enterprise AI spending surged 5.4x in a single year to roughly $177 billion annualized—and autonomous agents now drive about 80% of model token consumption. We have crossed from *assisting* humans to *executing* work.

To make sense of where value will actually stick, I keep coming back to a simple mental map of the AI economy. At first glance, it has four layers: companies that **build** intelligence, companies that **serve** it, companies that **host** it, and companies that **consume** it to deliver finished outcomes.

The map isn't perfect—in fact, the places where it breaks turn out to be the most revealing part of the whole story.

## The four-layer map (and where the money is moving)

Start with the obvious structure:

1. **Build intelligence (the labs).** Frontier model development has consolidated into an unforgiving scale game. Menlo Ventures estimates that Anthropic (55%), OpenAI (31%), and Google (9%) capture roughly 95% of enterprise LLM API spend. Meanwhile, open-weight ecosystems—led by models like DeepSeek, Qwen, and GLM—account for nearly 19% of enterprise token volume while capturing only around 4% of revenue. Building intelligence has split into two distinct businesses: frontier labs that monetize raw capability, and open-weight ecosystems that commoditize it and push economic value downstream.
2. **Serve intelligence (inference providers and neoclouds).** Running models reliably at low latency and massive concurrency is hard engineering, yet the pure-play serving layer sits in a tough squeeze. Token inference APIs face relentless price compression, while GPU neoclouds carry tens of billions in capital expenditure. Worse, the frontier labs operate the largest serving stacks of all, leaving independent providers to fight over the margin the labs don't care to defend.
3. **Host intelligence (the systems of record).** This is where enterprise state actually lives: Salesforce, ServiceNow, Workday, Microsoft, Atlassian. Tickets, customer histories, payroll, permissions, and audit trails all sit here. Contrary to the "SaaS is dead" narrative, Menlo Ventures found limited evidence of enterprises ripping out core systems of record; 55% of new AI spending is coming from net-new budgets rather than wholesale software replacement.
4. **Consume intelligence (the outcome layer).** These are the breakout companies selling *finished work* instead of software seats. Take [Sierra](https://sierra.ai/blog/our-customers-ambition-is-accelerating-our-growth), which crossed $400 million in ARR—doubling from $200 million in just five months—and now powers customer interactions for nearly half of the Fortune 50, including brands like Sonos and Weight Watchers. Its wedge isn't a nicer chatbot; it's a business model shift. Sierra charges per *resolved outcome*—a closed support issue, a processed claim, a retained subscriber—aligning software spend directly with operational results.

Look across those four layers and a paradox jumps out immediately: **the outcome layer is where budgets are growing fastest, and it is also where the moat is thinnest.**

## Stress-testing the map: why four layers become six

Before taking that four-layer sketch too seriously, it deserves an honest stress test. Three realities break the tidy picture—and expose where real power sits.

![The Six-Layer AI Enterprise Stack: Compute at the foundation, Build, Serve, Host & Govern reaching upward into Consume Outcomes, with Proprietary Data running vertically alongside](/media/enterprises-of-the-future/ai-enterprise-stack.jpg)

**First, the hosts aren't staying passive.** Systems of record saw the outcome wave coming and immediately started reaching upward. ServiceNow didn't sit back and let third-party agents turn it into a dumb database; it spent [$2.85 billion to acquire Moveworks](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-to-extend-leading-agentic-AI-to-every-employee-for-every-corner-of-the-business-with-acquisition-of-Moveworks-03-10-2025-traffic/default.aspx) so it could own the conversational front door inside Slack and Teams and wire it directly into its workflow engine. Workday launched its [Agent System of Record](https://www.workday.com/en-be/artificial-intelligence/agent-system-of-record.html) to register, govern, and audit both Workday-native and third-party agents right alongside human employees. Salesforce pushed Agentforce directly into customer workflows with consumption-based Flex Credits anchored in Data Cloud. In practice, the hosting layer and the outcome layer are colliding—often inside the same vendor.

**Second, the outcome layer barely behaves like a layer at all.** A durable layer in tech has a stable interface, a compounding moat, and defensible margins. Many outcome startups have none of the three. Whenever a frontier lab ships a native agentic product—think coding agents like Claude Code or Codex—dozens of point solutions wake up to find their flagship feature bundled into the base platform. Even well-funded vertical leaders constantly navigate the tension between training specialized models and orchestrating frontier reasoning models that keep leapfrogging bespoke weights.

**Third, the four-layer sketch leaves out the two control points that actually decide the economics.** **Compute** sits underneath everything—[NVIDIA's $215.9 billion in fiscal 2026 revenue at a 71.1% GAAP gross margin](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/) is the clearest proof on earth that silicon and systems remain the bedrock control point of the entire stack. And **proprietary data** runs vertically beside every layer, which is precisely why systems of record are so hard to displace: agents are only as useful as the live enterprise state they are allowed to read, reason over, and mutate.

Add those two back in, and you get the honest six-layer stack: **compute, build, serve, host and govern, consume outcomes, and data.** Every durable company occupies at least two of them.

## The outcomes keep moving

There is one deeper truth about the outcome layer that matters more than any org chart of the industry: **every outcome a company sells today is a temporary arbitrage.**

Think about what happened over the past three years. A capability that required a dedicated startup, a custom UI, and a tangle of prompt glue in 2023 became a native feature of the base model by 2025. Line-by-line code completion turned into full repository-level agents. Basic customer support deflection gave way to multi-system transaction resolution.

![The Moving Frontier: Rising model capability absorbs static wrappers like autocomplete, basic chatbots, and static workflows, while durable enterprises re-aim ahead of the wave toward next outcomes](/media/enterprises-of-the-future/moving-outcome-wave.jpg)

When you define your company as *"the product that does X,"* you are making an implicit bet that the next two generations of frontier models won't learn to do X natively. That is a brutal bet to lose. [Adept AI](https://www.adept.ai/blog/adept-update/) is the textbook cautionary tale: after raising over $400 million to build an action-taking enterprise agent, rapid frontier progress compressed the space until Amazon hired its co-founders and core research team and licensed the technology in June 2024.

> The wrapper getting eaten isn't a flaw in the AI economy. It's the engine of it.

What survives isn't a frozen product. What survives is an **organizational capability to keep finding, framing, and delivering the next outcome** as the old ones get absorbed into the substrate. Every leap in model capability kills yesterday's arbitrage, but it immediately unlocks a harder, higher-value problem that raw models still can't solve alone—one that requires domain judgment, messy system integration, regulatory trust, and tight evaluation loops.

That changes the diligence question I ask about any enterprise AI bet today. I no longer ask, *"Does this workflow have a moat?"* I ask, *"When the base model absorbs this workflow in twelve months, can this organization re-aim fast enough to own the next one?"*

Right now, most enterprises fail that test. [Deloitte's 2026 State of AI in the Enterprise report](https://www.deloitte.com/cz-sk/en/services/consulting/research/the-state-of-ai-in-the-enterprise.html) found a striking disconnect: while 84% of organizations are increasing AI investments, **84% have not redesigned jobs or workflows around AI**. They are falling into the "add, don't subtract" trap—running 2026 intelligence on a 2019 org chart.

## How enterprises should actually use AI

That brings me back to the question executives ask me almost every week: *Okay, so what should we actually do on Monday morning?*

The default enterprise playbook so far has been to buy a seat-based copilot for ten thousand employees and hope productivity magically aggregates. In practice, that just distributes the same legacy work across the same silos—and quietly asks every employee to become a part-time prompt engineer exploring unfinished ideas in isolation.

![Comparison of the 2019 Org with Copilots (bolting AI onto legacy silos leading to unmeasured pilots) versus the Re-Aiming Enterprise (cross-functional pods connected to a governed system of record pointing at measurable outcomes with receipts and feedback)](/media/enterprises-of-the-future/copilot-vs-outcome-org.jpg)

The failure data is already catching up with that approach. Research from [MIT's Project NANDA](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/) found that roughly **95% of enterprise generative AI pilots fail to deliver measurable P&L impact**—not because the underlying models are weak, but because of an integration gap when generic tools are bolted onto unchanged workflows. [Gartner projects](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) that more than **40% of agentic AI projects will be canceled by the end of 2027**, driven by runaway costs, unclear ROI, and "agent washing" without real governance.

The companies actually compounding value operate on a completely different shape:

- **Point intelligence at a specific business metric, not a broad persona.** Don't "give AI to operations." Pick a concrete bottleneck—claims adjudication cycle time, tier-2 incident resolution, contract redline turnaround—and wire the agent directly into the systems of record that own that state.
- **Demand receipts, not demos.** A cool prototype proves nothing. In my own harness work, the single biggest jump in reliability came from refusing to accept any output without verifiable evidence pinned to a source. Enterprises need the same discipline: eval harnesses, audit trails, cost-per-resolution tracking, and hard pass/fail gates before an agent touches production.
- **Organize in small, re-aimable pods.** Deloitte noted that over half of surveyed enterprises are considering flatter, pod-based structures, yet very few have actually made the leap. Small cross-functional teams—domain operator, systems engineer, evaluation owner—can ship an outcome, measure whether the number moved, and pivot to the next frontier when the model catches up, without waiting for an annual reorg.

None of this means the outcome layer is a bad place to build. Quite the opposite: the budgets are real, buyer appetite for outcome-based pricing is real, and the problems worth solving are bigger than ever. It just means the outcome layer is a terrible place to stand still.

**Build for the re-aim, not for the wrapper.**

Four layers at first glance; six when you count the control points honestly. The outcome layer is where the energy and the money are rushing, where static moats evaporate fastest, and where the only durable advantage is an organization designed to keep shipping the *next* outcome. If you're seeing a counterexample inside your own company—or a place where this map still misses the mark—I'd love to hear it.

---

## Sources & Further Reading

- [Menlo Ventures — 2026 State of Enterprise AI](https://menlovc.com/reports/) (enterprise AI spend, agent token share, frontier vs. open-weight share, and SaaS budget dynamics)
- [NVIDIA — Fourth Quarter and Fiscal 2026 Financial Results](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Announces-Financial-Results-for-Fourth-Quarter-and-Fiscal-2026/) (FY2026 revenue and GAAP gross margin)
- [ServiceNow — Acquisition of Moveworks ($2.85B)](https://newsroom.servicenow.com/press-releases/details/2025/ServiceNow-to-extend-leading-agentic-AI-to-every-employee-for-every-corner-of-the-business-with-acquisition-of-Moveworks-03-10-2025-traffic/default.aspx)
- [Workday — Agent System of Record](https://www.workday.com/en-be/artificial-intelligence/agent-system-of-record.html)
- [Sierra — Customer Ambition & Growth](https://sierra.ai/blog/our-customers-ambition-is-accelerating-our-growth) (outcome-based pricing and enterprise scale)
- [Adept AI — Company Update (June 2024)](https://www.adept.ai/blog/adept-update/) (Amazon talent and licensing deal)
- [Deloitte — State of AI in the Enterprise (2026)](https://www.deloitte.com/cz-sk/en/services/consulting/research/the-state-of-ai-in-the-enterprise.html) (84% workflow/job redesign gap and pod-based org trends)
- [Fortune — MIT Project NANDA Report on Enterprise GenAI Pilots](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/) (95% pilot-to-P&L gap)
- [Gartner — Agentic AI Project Cancellation Forecast (June 2025)](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) (40%+ cancellation projection by end of 2027)
