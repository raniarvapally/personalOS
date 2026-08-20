# The Three Flagship Artifacts

One per pillar, one per month. Each is small enough to build in ~6-8 hours of Claude Code time spread
across four weeks, and each generates a month of unredactable, publishable numbers.

**Build them in public.** Week 1 you announce the question. Weeks 2-3 you post the mess. Week 4 you ship
the artifact and the Substack essay. The build *is* the content — you are not building first and posting
after.

All three live in a public repo. Suggested: `github.com/<you>/ai-pm-toolkit`, one folder each.

---

## Artifact 1 — Problem Selection & Evals

### `ai-problem-triage` — the scoring rubric

A one-page rubric that scores any proposed AI use case 0-100 on the dimensions that actually predict
whether it works. Ship it as a markdown scorecard + a fillable sheet.

The six dimensions, weighted:

| Dimension | Question | Weight |
|---|---|---|
| **Ground truth** | Can you tell if the output was right? Who decides, and how fast? | 25 |
| **Error asymmetry** | What does a wrong answer cost vs. a missed answer? Is one recoverable? | 20 |
| **Human baseline** | How good are humans at this today, and do you know the number? | 20 |
| **Volume × margin** | Is there enough repetition to matter, at a cost per task you can afford? | 15 |
| **Tolerance** | Will the user accept 85%? Or is this a domain where 99% is table stakes? | 10 |
| **Data access** | Can the model actually see what it needs to see, at inference time? | 10 |

The insight to lead with: **the top two rows are the whole game.** A use case with no ground truth and
symmetric-catastrophic errors is a bad AI problem no matter how exciting the demo is. Most failed AI
projects failed at row one, in month one, and nobody wrote it down.

### `evals-starter` — the harness

A minimal, readable repo that does exactly four things:

1. Loads a **golden set** of 50 labeled examples from a CSV.
2. Runs N model configs (model × prompt × temperature) against it.
3. Scores with three graders: exact match, a rubric-based LLM-as-judge, and a **human baseline column**.
4. Prints a comparison table + a regression diff against the last run.

Deliberately not a framework. 200 lines someone can read in ten minutes and adapt. The point is not the
code — it's that it forces the reader to confront **"what is your golden set and what is your human
number?"**, which is the question most teams cannot answer.

**Publishable numbers this generates:** model-vs-model accuracy on the same task, judge/human agreement
rate, how much a one-word prompt change moves the score, cost per eval run.

---

## Artifact 2 — Technical Architectural Fluency

### "Same Feature, Four Ways" — the benchmark

Pick **one** narrow, realistic task. Suggested: *"answer questions about a 200-page public document"* —
use an SEC 10-K, a government policy PDF, or an open-source project's full docs. Public source, so every
number is publishable.

Build it four ways against the same 50-question golden set:

| # | Approach | What you're measuring |
|---|---|---|
| 1 | **Stuff the whole thing in context** | accuracy, latency p50/p95, cost/query, behavior as doc grows |
| 2 | **RAG** (chunk + embed + retrieve top-k) | same, plus retrieval hit rate and what happens when retrieval misses |
| 3 | **Fine-tune** a small model on Q&A pairs | same, plus training cost and where it hallucinates confidently |
| 4 | **Agent loop** (search → read → reason → answer) | same, plus step count, token burn, and failure-to-terminate rate |

Publish one table: **accuracy, p50 latency, p95 latency, cost per query, cost per *correct* answer.**

That last column is the one nobody publishes and it is the one that changes minds. Approach 1 often wins
on accuracy and loses catastrophically on cost per correct answer. Approach 3 often loses on accuracy but
wins on latency — which makes it right for a typeahead and wrong for a research tool.

**The takeaway you'll be able to defend:** *fine-tuning teaches behavior, RAG supplies knowledge, long
context buys simplicity, agents buy coverage at the price of variance.* Most teams reach for the wrong
one because they framed it as a capability question instead of a latency and cost question.

**Publishable numbers this generates:** an entire month of them. This is the strongest single artifact
of the three for the "architectural fluency without writing production code" claim, because it proves
you can reason about the tradeoff empirically rather than by vibes.

---

## Artifact 3 — Monetization & Unit Economics

### `token-pnl` — the calculator

A spreadsheet (and a small script) that takes a feature's usage shape and returns whether the business works.

**Inputs:** requests/user/month · input+output tokens per request · model mix and prices · cache hit rate ·
retry rate · % of requests that fail and get re-run by the user · support cost per escalation · price point.

**Outputs:**
- **Cost per successful task** (not cost per call — the retry tax is where margins die)
- Gross margin at **seat**, **usage**, and **outcome** pricing
- **Margin by user decile** — the chart that shows your top 10% of users are unprofitable
- Break-even cache hit rate
- Sensitivity: what happens to margin if token prices fall 5x (they will) or usage triples (it will)

### Five pricing teardowns

Screenshot and analyze the public pricing pages of five real AI companies. Suggested spread: one seat-based,
one pure usage/credits, one hybrid, one outcome-priced, one that visibly changed model mid-year. For each:

- What unit are they charging for, and does it correlate with their cost?
- Where does a power user become unprofitable?
- What does the pricing tell you about their actual gross margin?
- What did they change, and what does the change reveal about what broke?

**The thesis this builds to:** seat-based pricing is a bet that your product makes each seat more
productive. The moment an agent does the work *instead of* the seat, seat pricing prices you against
your own value — you get paid less precisely when you deliver more. That's the sentence people will
quote you on.

**Publishable numbers this generates:** all of them, from public price lists and your own synthetic
usage model. Zero redaction risk.

---

## Build schedule

| Weeks | Artifact | Ships |
|---|---|---|
| 1-4 | `ai-problem-triage` + `evals-starter` | End of Week 4, with Substack #1 |
| 5-8 | Same Feature, Four Ways | End of Week 8, with Substack #2 |
| 9-12 | `token-pnl` + 5 teardowns | End of Week 12, with Substack #3 |

**If a week gets eaten by life:** ship the artifact smaller, not later. A 30-example golden set published
on time beats a 500-example one that never ships. The date is the constraint; the scope is the variable.
