---
layout: ../../layouts/Post.astro
title: "The Enterprises of the Future: What Survives When the Model Does the Work"
summary: "The AI economy splits into four layers: build, serve, host, consume. The outcome layer is where the money is moving and where the moat is thinnest. What survives is not any one outcome, but the ability to keep finding the next one."
date: 2026-11-26T18:00:00Z
---

I spend my days at NVIDIA helping big companies put AI into production, and my evenings in my home lab building agent harnesses that squeeze frontier-level performance out of small models. Both jobs keep asking me the same question: when the models can do the work, what is a company actually for?

I have a mental map for the AI economy that makes the question answerable. There are four kinds of companies. Some build intelligence. Some serve it. Some host it. Some consume it to produce outcomes. Everything else is a footnote. The map is not perfect, and I will tell you exactly where it breaks. But it points at something real: the outcome layer is where the money is moving, where the moat is thinnest, and where the interesting question lives.

## The four layers

Layer one builds intelligence: the labs. This is a scale game with two winners and a long tail. Anthropic is running at about an $81 billion revenue run rate as of October 2026, OpenAI at about $50 billion. Menlo Ventures found in November 2026 that the two hold 55 and 31 percent of enterprise LLM API spend. Open-weight labs matter for token share but capture almost no spend, so building splits into two businesses: frontier labs that monetize capability, and open-weight labs that give intelligence away and push value downstream.

Layer two serves intelligence: inference providers and neoclouds. Fireworks crossed $1 billion in annualized revenue in July 2026. But it is really two businesses: inference APIs at 45 to 50 percent gross margins in a price war, and neoclouds spending $30 billion-plus a year on capex. Groq's valuation was marked down from $6.9 billion to $3.5 billion in August 2026. And the labs are the biggest servers of all, so the pure-play servers live on the margin the labs leave behind.

Layer three hosts intelligence: the systems of record, Salesforce, ServiceNow, Microsoft, Workday, Atlassian. This is where work state lives: the CRM, the tickets, the HR records, the Jira boards. Atlassian's Rovo is now used by 87 percent of its enterprise Cloud customers. Workday's Agent System of Record, generally available since February 2026, registers agents like employees.

Layer four consumes intelligence to generate outcomes. Sierra raised $950 million in May 2026 at a $15.8 billion valuation and passed $400 million in ARR by October. Cursor went from $100 million in ARR in January 2025 to $2 billion by February 2026, then got acquired by SpaceX for $60 billion that August. Cognition is valued at $48 billion, Harvey at $15.5 billion. These are the fastest-growing companies in the economy, and they all sell finished work, not models.

## The stress test: my map is wrong in useful ways

Before I go further, the honest part. My four-layer map is wrong in useful ways, and I would rather say so than have a reader say it for me.

First, the hosts are not staying hosts. Salesforce did not limit itself to hosting agents; it built Agentforce past $1.5 billion in ARR and bought Fin for about $3.6 billion. ServiceNow bought Moveworks for $2.85 billion. The systems of record are building the agent layer and charging for outcomes, which means layer three and layer four are the same companies wearing two hats.

Second, the outcome layer is not really a layer. A layer should have a standard interface, a compounding moat, and a defensible margin. Outcome companies have none of the three. Harvey scrapped its own proprietary legal model after frontier models beat it on its own benchmark, and the labs sell the same outcomes directly: Claude Code, Codex, Sora. When the lab ships your feature, your layer disappears.

Third, the map is missing the two layers that decide who wins. Compute sits underneath everything: NVIDIA did $215.9 billion in revenue in fiscal 2026 at a 71.1 percent gross margin. Data sits beside everything, and it is exactly why the systems of record are defensible: they own the data the agents must operate on.

The honest version has six layers: compute, build, serve, data, host and govern, consume outcomes. And the strongest objection is that the map sorts companies by what they do while value is decided by control points. The labs sell serving and outcomes directly. The hosts build agents. Every durable company occupies two or more layers. A taxonomy describes the org chart of the industry, not its economics. Fair. But an org chart is still useful if you are trying to find the empty desk.

## The outcomes keep moving

There is one more thing the map gets wrong, and it is the most important one for anyone building in the outcome layer. The outcomes keep moving.

Every outcome a company sells today is a temporary arbitrage. The model gets smarter, and the thing that used to need a whole support system around the intelligence gets supported natively by the model itself. Coding assistance became a coding agent. The wrapper gets eaten, and that is not a bug in the outcome layer. It is the defining feature of it.

So a fixed outcome product has no moat, and I am not going to pretend otherwise. The moment you define your company as the thing that does X, the model learns to do X, and your company is a feature in someone else's release notes. Adept learned this the hard way: about $415 million raised, and in 2024 Amazon hired the team and licensed the technology.

What survives is not the outcome. What survives is the capability to keep finding and delivering the next outcome as the old ones get absorbed. New outcomes are born as fast as old ones die, because every capability the model gains creates new work that only an organization pointed at a goal can do. The enterprises that survive are the ones whose orgs can keep re-aiming, fast, without a reorg every time the model gets smarter.

That is the test I would apply to any enterprise bet now: not "does this outcome have a moat," but "can this org find the next outcome when this one is gone?" Most cannot. Deloitte found that 84 percent of companies have not redesigned jobs or workflows around AI at all. They are running a 2026 model on a 2019 org chart.

## How AI should actually be used

That reframes a question I hear constantly inside enterprises: how should we actually use this stuff? The default answer so far has been to give everyone a copilot and let ten thousand employees prompt alone, each one exploring on their own. I think that is the wrong shape. It distributes the same work instead of changing it, and it asks every employee to become an expert at exploring unfinished ideas.

The companies getting real value look different. They point intelligence at a goal that matters, measure whether the number moved, and keep the receipts. The market is already pricing that way: Sierra charges per outcome, Decagon per resolution, Salesforce $2 per resolution for its Help Agent. Buyers have accepted paying for results instead of seats. And the failure data backs up the skepticism: Gartner expects 40 percent or more of agentic projects to be canceled by end of 2027, and MIT found only about 5 percent of pilots extracting measurable value. The gap between pilots and proof is where the next few years will be decided.

None of this means the outcome layer is a bad place to build. It means it is a bad place to stand still. The money is real, the demand is real, and the half-life of any single product in it is short. Build for the re-aim, not for the outcome.

So that is my view of the enterprises of the future. Four layers, or six if you count honestly. The outcome layer is where the money is, the moat is thinnest, and the only durable thing is the ability to keep producing the next outcome. If you have a strong opinion about what survives when the model does the work, or a counterexample that breaks the map, I want to hear it. The map is a draft, and the best way to improve it is to argue with it.

## Sources

- Menlo Ventures, "2026: The State of Enterprise AI," November 3, 2026
- Anthropic amended S-1, filed November 2, 2026; OpenAI financials via Wall Street Journal, August 2026
- Fireworks AI, July 2026; CoreWeave 2025 results; Groq valuation markdown, August 2026
- Sierra Series E, May 2026; Decagon Series D, January 2026; Cursor acquisition by SpaceX, August 2026
- Salesforce Agentforce ARR and Fin acquisition, 2026; ServiceNow Moveworks acquisition, March 2025
- Atlassian fiscal Q1 2027 earnings, November 5, 2026; Workday Agent System of Record, February 2026
- NVIDIA fiscal 2026 results
- KPMG AI Pulse Survey, Q4 2025; Deloitte State of AI in the Enterprise, 2026; McKinsey State of AI, August 2026
- 11x credibility reporting, TechCrunch, March 2025; Adept reverse acqui-hire, June 2024
