---
layout: ../../layouts/Post.astro
title: "FinanceHarness: Why Fixing the Room Beat Scaling the Model on FinanceBench"
summary: "Accepted to RL4LLM-Agents at ICAIF: how a better harness—not fine-tuning or bigger weights—took Qwen3.5-4B from 37% to 67% on FinanceBench in half the tool calls, and the surprising failure mode that remains."
date: 2026-10-17T18:00:00Z
image: /media/financeharness/trajectories.png
---

Everyone assumes that if a 4-billion-parameter model fails at multi-step financial research, the fix is obvious: buy a bigger model or spend a week fine-tuning the weights.

I spent the last few months testing the opposite hypothesis—what happens if you leave the weights frozen and redesign the **room** the agent works in? On the public 150-question [FinanceBench](https://arxiv.org/abs/2311.11944) benchmark, that single change took Qwen3.5-4B from **37% to 67% accuracy** while cutting its tool calls in half and slashing token usage by 55%.

That side project—built over late evenings on a stubborn hunch that small models mostly suffer from bad environments—was just accepted into the **RL4LLM-Agents workshop at the 7th International Conference on AI in Finance (ICAIF)**:

![Notification of Paper Status: Accept. Financeharness: Engineering a Finance Retrieval Harness for Search Agents Powered by Sub-10B Models, accepted at the RL4LLM-Agents workshop of the 7th International Conference on AI in Finance](/media/financeharness/acceptance.webp)

Here is how we built it, what actually moved the needle, and the humbling failure mode that showed up once retrieval stopped being the bottleneck.

## The short version

- **The bottleneck wasn't reasoning—it was amnesia.** Sub-10B models are cheap and fast to deploy, but on long, messy 10-K research tasks they lose track of what they already searched and loop until they burn out their budget.
- **We fixed the harness, not the weights.** FinanceHarness enforces three rules: search results don't count as evidence, working memory is maintained *for* the model automatically, and final answers are rejected unless every citation maps to a real receipt.
- **Better *and* cheaper.** On the exact same Qwen3.5-4B weights, accuracy jumped from **55 to 100 correct out of 150**, median tool calls dropped from **21 to 7**, and tokens per episode fell **55%**.
- **It transfers cleanly.** Untouched, the same harness achieved **59%–81% accuracy** across Qwen3.5-4B, Qwen3.5-9B, and GLM 5.3 Flash.
- **The surprise:** Once retrieval is fixed, the #1 failure mode isn't hallucination or bad math. It's agents that **find the exact page with the answer and then never submit it**.

## Why a "simple lookup" is six decisions in a trench coat

Consider a classic FinanceBench question: *"What is Activision Blizzard's three-year average of capex as a share of revenue?"*

It reads like a database lookup. In reality, it is six brittle decisions stacked on top of each other: identify the right entity, locate the right SEC filing, confirm which fiscal years are covered inside that filing, find the right financial table, normalize the units, and run the arithmetic. Drop any one of those six steps and the final number is wrong.

Frontier models brute-force their way through this by stuffing an enormous trajectory into a giant context window. A 4B model can't afford that luxury. Within a handful of turns, it forgets which queries already returned nothing, which pages it actually opened, and which figures it verified. So it behaves like anyone who loses their notes mid-task: it searches again. And again.

## Fix the room, not the weights

Rather than fine-tuning the model, I built **FinanceHarness** around three strict environmental invariants:

1. **Discovery is not evidence.** Search snippets are only *candidate locations*. The agent earns a **receipt**—exact source text pinned to a document, page number, and character offsets—only when it explicitly reads the underlying filing.
2. **State is managed, not requested.** The harness maintains a receipt ledger and a compact working memory (past queries, failed paths, pages already inspected) and injects a bounded snapshot of both into every turn. The model never has to remember to call a "memory" tool.
3. **No receipt, no answer.** The submission tool validates the schema and checks that every citation points to a receipt the agent actually collected during the episode. Unbacked claims are rejected on the spot.

![Financeharness architecture: the policy LLM calls discovery, inspection and submission tools through a router; the harness keeps working memory and a receipt ledger and packs a bounded view into each prompt; evaluation happens offline](/media/financeharness/architecture.png)

A few deliberately boring engineering choices paid off more than anything clever:

- **Zero vector databases, zero embeddings, zero pre-indexing.** The agent searches raw PDFs using BM25 and grep. Adding a new filing literally means dropping a PDF into a folder. (Recent work backs this up: plain lexical search is [surprisingly competitive](https://arxiv.org/abs/2602.23368) once an agent can iterate on its own queries.)
- **No calculator tool.** I left arithmetic to the model. As it turned out, math was almost never why episodes failed.
- **Six narrow tools total:**

| Tool | What it returns | Creates a receipt? |
|---|---|---|
| `bm25_search` | Ranked candidate pages | No |
| `search_tables` | Candidate table pages | No |
| `grep_document` | Exact matches inside a filing | Yes |
| `read` | A window of source text | Yes |
| `read_table` | Page text around a financial table | Yes |
| `finish` | Validates schema and receipt citations | No |

## The 48-search loop that gave the game away

Back to Activision Blizzard. Under a minimal baseline harness (search, grep, finish), Qwen3.5-4B went hunting for the FY2017 and FY2018 10-K filings. The search engine kept returning the FY2019 10-K—which already includes comparative financial statements for 2017, 2018, and 2019.

The model's verbatim reasoning:

> "The search is returning the 2019 10-K document. I need to find the actual 2017 and 2018 10-K filings."

It then ran **48 more searches** for filings that didn't exist in the corpus. It never opened a single page. Fifty tool calls, no submission, reward zero.

Now watch the exact same weights inside FinanceHarness: its year-filtered searches came back empty, the harness logged those dead ends into working memory, and on the very next turn the model pivoted. It searched for the income statement and cash-flow statement, read two pages of the FY2019 10-K, and submitted the correct **1.9%** with pinned citations—in **nine calls**.

![The same Qwen3.5-4B on the same question: the minimal harness searches 48 times and runs out of calls; the full harness reads two statement pages and submits the correct answer in nine calls](/media/financeharness/two-harnesses.png)

Nothing in the model's weights changed. It simply stopped suffering from amnesia about its own dead ends.

## Better *and* cheaper: the FinanceBench numbers

Every experimental arm ran all 150 questions of the public FinanceBench release (600 episodes total), scored by a single LLM judge blinded to which harness produced each response.

### Same model, different room (Qwen3.5-4B)

| Metric | Minimal harness | Full harness | Delta |
|---|---|---|---|
| Correct answers | 55 (37%) | **100 (67%)** | +45 |
| Mean reward | 0.41 | **0.67** | +64% |
| Accepted answers | 68 (45%) | **114 (76%)** | +46 |
| Tool calls (mean / median) | 28.2 / 21 | **14.8 / 7** | −48% |
| Hit the 50-call cap | 68 | **24** | −44 |
| Tokens per episode | 233k | **104k** | −55% |

In systems work, you rarely get higher accuracy *and* half the compute bill from the same change. Question by question, the full harness fixed 52 answers and broke 7 (McNemar p < 10⁻⁸).

This trajectory heatmap is my favorite figure from the paper. Each row is one of the 150 questions; each cell is one tool call. On the left, the minimal baseline turns into a wall of blue search calls slamming into the 50-call ceiling. On the right, the exact same 4B model runs a few targeted searches, opens two or three pages, and exits cleanly.

![Every Qwen3.5-4B trajectory on all 150 questions: with minimal tools almost half the episodes search until the 50-call cap; with the full harness most finish within 10 calls; the harness fixes 52 questions and breaks 7](/media/financeharness/trajectories.png)

### Same room, different models

Without changing a single prompt or tool parameter, the harness generalized cleanly across model families and sizes:

| Metric | Qwen3.5-4B | Qwen3.5-9B | GLM 5.3 Flash |
|---|---|---|---|
| Correct answers | 100 (67%) | 89 (59%) | **121 (81%)** |
| Accepted answers | 114 (76%) | 94 (63%) | **141 (94%)** |
| Mean tool calls | 14.8 | 11.7 | **7.7** |

Yes, the 4B model beat the 9B model—which turned out to be the most interesting clue in the entire study.

## The real surprise: they find the answer, then refuse to speak

Top-line accuracy tells you *how often* an agent fails, not *where* it breaks. Because every read in FinanceHarness leaves a verifiable receipt, we could classify every failed episode by its exact first failure stage—finding the filing, opening it, reading the right page, forming an answer, or calling `finish`—mostly without even needing a judge.

What popped out completely flipped my intuition:

![Where each episode first fails, by model, and answer rate against accuracy-when-answering: models differ far more in how often they answer than in how accurate their answers are](/media/financeharness/failure-stages.png)

- **Retrieval is effectively solved.** Every main model surfaced the right filing on **97%** of questions.
- **Silence is the #1 error.** Out of Qwen3.5-4B's 50 misses, 29 were completely unanswered—and in **19 of those 29**, the agent had *already read the exact page containing the answer*.
- **Commitment—not intelligence—separates the models.** Conditional on submitting an answer, Qwen3.5-4B and GLM 5.3 Flash were nearly tied in accuracy (**83% vs. 85%**). GLM won overall simply because it committed far more often (**95% vs. 81%**).

Digging into the unanswered episodes revealed two distinct failure modes:

![Why questions go unanswered: Qwen models over-search until the 50-call cap; Qwen3.5-9B, Gemini and LFM run out of completion tokens or stop without calling finish](/media/financeharness/no-answer.png)

1. **Compulsive over-searching.** In one episode, an agent read the exact page of American Express's 10-K on call #3—where the right answer was "none" for registered debt securities—and then ran **45 more searches** trying to prove a negative. Small agents struggle to accept that "it's not there" is a valid conclusion.
2. **Reasoning truncation.** Qwen3.5-9B frequently spent its entire 1,024-token completion budget thinking out loud. In one run, it opened the exact AMD table it needed and then emitted an empty message. That single quirk explains most of why the 9B trailed the 4B.

A few other humbling observations from the error audit:

- **Arithmetic was almost never the culprit.** Even without a calculator, only **3 of 64 wrong answers** were math errors. The real mistakes were semantic: pulling the wrong line item or entity (16) and misreading the evidence (16).
- **Benchmarks have noise too.** Sixteen "wrong" answers involved reference labels that the judge flagged as erroneous or ambiguous.
- **Tool-calling discipline can be the whole game.** LFM2.5-8B-A1B repeatedly found correct answers in its scratchpad and simply failed to invoke `finish`.

> **The takeaway:** Stop pouring engineering weeks into fancier retrieval when your agent already finds the right page 97% of the time. Invest in **commitment**—surface when the receipt ledger is already sufficient, force a best-effort submission before the step budget expires, and separate reasoning tokens from action tokens.

## Honest caveats

Every benchmark paper has blind spots; here are ours:

- **Single seed per arm.** The paired, question-by-question McNemar comparison is our strongest statistical evidence, not multi-seed variance.
- **LLM judge, not human analysts.** We used Claude consistently across every arm for comparability, but an LLM judge is still an approximation of FinanceBench's original human graders.
- **Bundled intervention.** Comparing minimal vs. full harnesses measures the system as a whole; per-component ablations (memory vs. receipts vs. table tools) are next.
- **Static benchmark limits.** Public SEC filings can appear in pretraining data, and clean filing QA is still a step removed from messy, live market research.

## What's next: training the agent inside the room

Everything above used completely frozen weights. The obvious next step is to train Qwen3.5-4B *inside* FinanceHarness using [GRPO](https://arxiv.org/abs/2402.03300) on freshly generated, receipt-backed questions from out-of-set filings.

Our failure audit tells us exactly how to shape the reward: penalize unanswered timeouts heavily, and reward committing cleanly once the ledger holds sufficient evidence. A naive reward that only pays out for correct final answers quietly teaches models to over-search—and we have already watched them try.

Huge thanks to the RL4LLM-Agents reviewers for the thoughtful feedback. If you're building search agents on sub-10B models and wrestling with the same commitment failures, I'd love to swap notes—reach out on [X](https://x.com/vineethkalluru).
