# Q1 Calendar — 12 Weeks, Every Post

**How to read a week.** The **Unit** is the work. Everything under it is decomposition of that Unit —
you are not thinking of four separate ideas, you are saying one thing four ways to four audiences.

**Weekly slots:** Mon video · Tue LinkedIn A · Thu LinkedIn B · Fri video · X when triggered.

**Retargeted at your list.** Month 1's demo case is coding agents, Month 2's task is enterprise document
search, and Month 3's teardowns are your own target companies — see
[`06-target-companies.md`](06-target-companies.md#finding-4--retarget-the-artifacts-at-the-list) for why.

Hooks below are written to be used, not admired. Edit them into your own voice — but keep the *shape*,
because the shape is what makes them work. Never post a hook that could have been written by someone who
hasn't done the work.

---
---

# MONTH 1 — Problem Selection & Evals

Goal by Week 4: `ai-problem-triage` and `evals-starter` are public — with the harness demoed on **four
coding agents given the same 20 tasks** — and you have said one genuinely uncomfortable true thing about
how AI features get greenlit.

*Reaches: Cursor, Replit, Lovable, Cognition (cluster A) on the demo case; Anthropic, OpenAI, SSI
(cluster B) on the rigor; Glean, Sierra, Decagon (cluster D) on the human-baseline argument.*

## Week 1 — The demo gap

**Unit:** Take a feature you've shipped. Reconstruct what people believed about it from the demo vs. what
the eval eventually said. Write the two numbers down. *(Redact per the rules — ratios, no customers.)*

**LinkedIn A (Tue)** — *the argument*
> The demo worked every single time.
> Then we built the eval set and it scored 61%.
>
> Both of those things were true about the same feature in the same week, and the gap between them is
> the single most expensive thing in AI product development.
>
> Here's what the demo was actually measuring: [...]

Land on the mechanism — a demo is a sample of size ~8, hand-picked by the person who built it, on inputs
they already knew worked. It isn't dishonest. It's just not evidence.

**LinkedIn B (Thu)** — *the counter-argument*
> Unpopular: your eval score going down is usually good news.
>
> It means you finally built an eval that can tell the difference between working and not working.
> Scores that only go up are measuring the wrong thing.

**Video 1 (Mon) — talking head, 30s.** Hook: *"The AI demo that works every time is the most dangerous
artifact in your company."* One idea. Stop.

**Video 2 (Fri) — screen recording, 45s.** Hook: *"I'm going to show you the exact spreadsheet that
killed a feature we were all excited about."* Screen-record a golden-set sheet (synthetic data — build a
clean demo version for filming), scroll through the failure rows, land on the score.

**X trigger:** post LinkedIn A's second line alone, no context, no thread. *"Your AI demo is a sample of
size 8, chosen by the person who built it, on inputs they already knew worked."*

---

## Week 2 — The human baseline nobody measured

**Unit:** Pick any task your product does. Estimate — or actually measure — how accurate a *human* is at
it. Most teams have never done this. Do it, badly, in an hour. That's the Unit.

**LinkedIn A (Tue)**
> "The model is only 82% accurate, we can't ship it."
>
> How accurate are your humans?
>
> Silence. Every time. In [N] years of shipping AI features I have almost never walked into a room where
> anyone knew the human number — and without it, 82% is not a result, it's just a number with an opinion
> attached.

Then: how to measure a human baseline in an afternoon. Sample 50 real cases, have two people do them
independently, measure agreement, spot-check against ground truth. Publish the method, not your company's
result.

**LinkedIn B (Thu)**
> Three ways "accuracy" lies to you in AI products:
> 1. It hides which errors. 90% accurate with the 10% concentrated in your highest-value segment is a 0% product.
> 2. It ignores recoverability. An error the user can spot and fix in 2 seconds is not the same error as one they can't see.
> 3. It has no opinion about cost. 94% at 40x the price is often the worse product.
>
> What I use instead: [task completion rate / escalation rate / time-to-resolution]

**Video 1 (Mon) — talking head, 25s.** Hook: *"Everyone asks how accurate the AI is. Nobody asks how
accurate the humans are. Guess which one is usually worse."*

**Video 2 (Fri) — screen, 60s.** Hook: *"Here's how to measure your human baseline in one afternoon,
with a spreadsheet and 50 rows."* Walk it live.

**X trigger:** *"'The model is 82% accurate, we can't ship.' How accurate are your humans? — has ended
more debates than any other question I know."*

---

## Week 3 — Building the golden set in public

**Unit:** Build the golden set for `evals-starter` — 20 identical coding tasks you'll run against Cursor,
Replit Agent, Devin and Lovable. Post the mess while it's still messy.

**LinkedIn A (Tue)**
> I spent Sunday building a 50-example eval set and I want to tell you about example #34, because it
> broke my entire mental model of the problem.
>
> [The one example where you couldn't decide what the right answer was.]
>
> That's the thing nobody warns you about: half of building an eval set is discovering your team never
> agreed on what "correct" means.

This is the best post of the month. **Labeling disagreement is a product spec problem wearing a data
costume**, and finding it early is worth more than the eval itself.

**LinkedIn B (Thu)**
> Why 50 examples beats 5,000.
>
> 5,000 gets you a statistically tidy number in six weeks. 50 gets you a directionally correct number
> on Sunday, and you will change the prompt eleven times before the 5,000 set is done.
>
> Build the 50. Grow it only where it's blind.

**Video 1 (Mon) — talking head, 35s.** Hook: *"I found the bug in our AI product and it wasn't in the
model. It was that three of us had three different definitions of a correct answer."*

**Video 2 (Fri) — screen, 50s.** Hook: *"50 rows. That's the entire eval set. Let me show you what's in
each column and why."*

**X trigger:** *"Half of building an eval set is discovering your team never agreed on what 'correct'
means. The eval is a byproduct. The disagreement is the finding."*

---

## Week 4 — SHIP + Substack #1

**Unit:** Publish `ai-problem-triage` and `evals-starter`, demoed on the four coding agents. Write the essay.

**Condition:** benchmark fairly or don't publish — identical tasks, identical time budget, published
methodology, and an explicit list of what you couldn't control. These teams read benchmarks of their own
products closely.

**LinkedIn A (Tue) — the launch**
> I published the rubric I use to decide whether something should be an AI feature at all.
>
> Six dimensions. The top two are worth 45 of the 100 points, and if a use case fails them, nothing else
> on the list can save it:
> — Can you tell if the output was right?
> — What does a wrong answer cost vs. a missed one?
>
> Free, no email gate: [link]

**No email gate. Ever.** The artifact's job is credibility, not a list.

**LinkedIn B (Thu) — the uncomfortable one**
> Most AI projects don't fail in production. They fail in the first meeting, when nobody asks how we'll
> know if it worked — and then everyone spends nine months finding out expensively.
>
> Here are the four use cases I've seen get greenlit that were doomed on day one, and the question that
> would have killed each one in ten minutes. [...]

**Video 1 (Mon) — screen, 60s.** Hook: *"I scored four real AI product ideas with this rubric. Three of
them failed on the same line."* Score them live on camera.

**Video 2 (Fri) — talking head, 30s.** Hook: *"If you can't tell whether the answer was right, you don't
have an AI product. You have a demo with a subscription."*

**📬 SUBSTACK #1 — "How to know if your AI feature is actually working"**
~1,500 words. Structure: the demo gap → the human baseline question → building a 50-row golden set →
what the disagreements taught you → the triage rubric → the harness, with a link. End with the specific
next question you're chasing, which sets up Month 2.

---
---

# MONTH 2 — Technical Architectural Fluency

Goal by Week 8: the four-ways benchmark is public with real latency and cost numbers, and you can be
trusted in an architecture conversation without a laptop open.

*Task framing matters: run it on **enterprise document search over a large public corpus** — the exact
problem Glean, Sierra, Databricks and Fireworks sell into. Reaches cluster C (NVIDIA, Databricks,
Fireworks, Fal) and cluster D.*

## Week 5 — Setting up the experiment in public

**Unit:** Announce the four-ways benchmark. Pick a large public corpus — an SEC 10-K set, a policy archive,
a project's full docs — write the 50 questions, define the metrics *before* you have results. Publicly
pre-registering your metrics is itself a credibility move.

**LinkedIn A (Tue)**
> This month I'm answering one question with actual numbers instead of opinions:
>
> For "answer questions about a 200-page document," which is right — long context, RAG, a fine-tune, or
> an agent loop?
>
> Same task. Same 50 questions. Four builds. I'm measuring accuracy, p50 and p95 latency, and cost per
> **correct** answer — that last one is where I expect the ranking to flip.
>
> Predictions in the comments. I'll post the table in three weeks.

Prediction requests are the highest-comment format on LinkedIn that isn't engagement bait, because
answering costs the reader nothing but tells them something about themselves.

**LinkedIn B (Thu)**
> The RAG vs. fine-tuning debate is mostly people answering two different questions.
>
> Fine-tuning changes **behavior** — format, tone, task shape, refusal patterns.
> RAG supplies **knowledge** — facts the model was never trained on, or that changed this morning.
>
> "Our model doesn't know our product" is a RAG problem. "Our model won't stop writing like a chatbot"
> is a fine-tuning problem. Teams reach for the wrong one constantly, and it costs months.

**Video 1 (Mon) — talking head, 30s.** Hook: *"Fine-tuning is not how you teach a model facts. If you
take one thing from me this year, take that."*

**Video 2 (Fri) — screen, 45s.** Hook: *"Four ways to build the same feature. I'm building all of them
and posting the losers too."* Show the four folders, the 50-question sheet.

**X trigger:** *"Fine-tuning changes behavior. RAG supplies knowledge. Most of the RAG-vs-fine-tune
debate is two people answering different questions and thinking they disagree."*

---

## Week 6 — Latency is a product decision

**Unit:** Instrument all four builds for latency. Get p50 and p95. Notice the p95.

**LinkedIn A (Tue)**
> 200ms, 2 seconds, and 20 seconds are not three speeds of the same product. They're three different products.
>
> — Under ~300ms it can live inline, inside the user's flow. It can be a typeahead.
> — Around 2s the user waits, watching. It has to stream or it feels broken.
> — At 20s the user leaves. Now you need a job, a notification, and a completely different UI.
>
> This is why "we'll optimize latency later" is not a performance decision. It's a product decision made
> by not making it.

**LinkedIn B (Thu)**
> Your p50 latency is a vanity metric.
>
> Users don't experience your median. They experience their worst day — the long document, the cold cache,
> the retry. p95 is what your product actually feels like, and in agent systems the gap between p50 and
> p95 is enormous because step count varies.
>
> From my benchmark this week: [approach] had a good p50 and a p95 [N]x worse. [What that ruled out.]

**Video 1 (Mon) — talking head, 30s.** Hook: *"Nobody's product is slow at the median. Everybody's
product is slow on the day it matters."*

**Video 2 (Fri) — screen, 50s.** Hook: *"Watch these four versions answer the same question. One of
them is still going."* Split-screen or sequential real-time recording. **This is the highest-shareability
video of the quarter — make it.**

**X trigger:** *"'We'll optimize latency later' is a product decision made by declining to make it."*

---

## Week 7 — Context windows and the agent tax

**Unit:** Run the context-length sweep. Measure what happens to accuracy and cost as the stuffed context
grows. Count agent steps and find the runaway loops.

**LinkedIn A (Tue)**
> A 1M token context window does not mean you should use 1M tokens.
>
> Three things get worse as you fill it:
> 1. **Attention dilutes.** Facts in the middle get found less reliably than facts at either end.
> 2. **Cost scales with every call** — you re-pay for the whole context on every turn of a conversation.
> 3. **Latency scales too**, and it scales on the p95 more than the p50.
>
> Big context is a great way to *ship v1 fast*. It's an expensive way to *stay*. Here's where my numbers
> crossed over: [...]

**LinkedIn B (Thu)**
> The agent I built to answer document questions worked beautifully, and cost 11x the simplest version.
>
> Not because agents are bad. Because an agent trades **tokens for coverage**: it handles the weird 15%
> of questions the others fail, and it pays for that by burning steps on the easy 85% too.
>
> The fix isn't "don't use agents." It's routing: cheap path first, escalate on low confidence. Here's
> the routing rule that got me [X]% of the agent's accuracy at [Y]% of its cost.

**Video 1 (Mon) — screen, 60s.** Hook: *"I let the agent run without a step limit. It cost me [$X] to
answer one question."* Show the trace, the loop, the counter.

**Video 2 (Fri) — talking head, 35s.** Hook: *"Bigger context windows made me a worse product manager
for about six months. Here's what broke."*

**X trigger:** *"Agents trade tokens for coverage. They handle the weird 15% — and pay for it by burning
steps on the easy 85% too. Route, don't replace."*

---

## Week 8 — SHIP + Substack #2

**Unit:** Publish the benchmark, the table, the repo.

**LinkedIn A (Tue) — the results**
> Three weeks ago I asked which is better for document Q&A: long context, RAG, fine-tune, or an agent.
>
> Here's the table. [Image: the five columns.]
>
> The ranking on accuracy and the ranking on **cost per correct answer** are almost inverted, and that
> single column is the one I'd put in front of an exec.
>
> Full code and the 50-question set: [link]

**Post the table as an image.** Numbers in an image get screenshotted and reshared. Numbers in body
text don't.

**LinkedIn B (Thu) — the decision tree**
> After running all four, here's the decision tree I'd actually use — and it starts somewhere most people
> don't:
>
> 1. **What latency does the UX require?** That eliminates one or two before you discuss anything else.
> 2. Does it need knowledge the model lacks? → retrieval, regardless of what else you do.
> 3. Does it need *behavior* the model won't hold? → fine-tune, and only then.
> 4. Is the task's shape unpredictable? → agent, with a step budget and a cheap-path router.
> 5. Only now: what can you afford per correct answer?
>
> Most teams start at step 5 with a model name already chosen and work backwards to justify it.

**Video 1 (Mon) — screen, 60s.** Hook: *"The results are in and the winner is not the one I'd have bet on."*
Reveal the table row by row.

**Video 2 (Fri) — talking head, 40s.** Hook: *"You don't need to write production code to make this
call. You need to ask four questions in the right order."*

**📬 SUBSTACK #2 — "The same feature, four ways"**
~2,000 words, the definitive version. Methodology → the table → per-approach analysis → where each one
breaks → the decision tree → what you'd do differently. **This is your best interview artifact of the
quarter.** Link it in your LinkedIn About section permanently.

---
---

# MONTH 3 — Monetization & Unit Economics

Goal by Week 12: `token-pnl` is public, you have published five pricing teardowns, and you own a clear,
quotable position on why seat pricing breaks for agents.

## Week 9 — Cost per successful task

**Unit:** Build the core of `token-pnl`. Model the retry tax specifically.

**LinkedIn A (Tue)**
> Every AI cost model I've been shown computes cost per API call. That's the wrong denominator.
>
> The number that decides whether your business works is **cost per successful task** — because between
> the call and the success sit: retries, the user rerunning it because the first answer was bad, the
> fallback to the expensive model, and the human who cleans up the ones that fail anyway.
>
> In my model, a 15% redo rate plus a 5% escalation moves cost per successful task by ~[N]x over cost
> per call. Same feature. Same traffic. Different business.

**LinkedIn B (Thu)**
> AI products don't have SaaS margins and pretending otherwise is how boards get surprised.
>
> Classic SaaS: ~80% gross margin, marginal cost of one more user ≈ 0.
> AI product: 40-60% is normal, and the marginal cost of your best user is *real and growing*.
>
> This changes three things that PMs own: pricing, who you let in the free tier, and which features you
> put behind a limit. Not finance's problem. Yours.

**Video 1 (Mon) — talking head, 30s.** Hook: *"Your AI feature's cost per API call is a made-up number.
Here's the one that isn't."*

**Video 2 (Fri) — screen, 55s.** Hook: *"Watch what a 15% retry rate does to this margin."* Type into
the model live, let the number move on camera. **Live-changing numbers are the single best-performing
screen format.**

**X trigger:** *"Cost per API call is the wrong denominator. Cost per successful task is the business."*

---

## Week 10 — Why seats break

**Unit:** Model the same feature under seat, usage, and outcome pricing. Find the crossover.

**LinkedIn A (Tue)** — *the flagship post of the quarter*
> Seat-based pricing is a bet that your software makes each person more productive.
>
> The moment an agent does the work *instead of* a person, that bet inverts: you now get paid **less**
> exactly when you deliver **more**. Your customer's headcount goes down, your seat count goes down,
> your revenue goes down, and you did this to yourself by succeeding.
>
> This is the whole reason AI pricing is in upheaval right now, and it's not solved. Here's what the
> three alternatives actually cost you: [...]

**LinkedIn B (Thu)**
> Outcome-based pricing sounds obviously right and is operationally brutal. Three problems nobody
> mentions in the LinkedIn posts about it:
>
> 1. **Who adjudicates the outcome?** If the customer decides, you've built a dispute process. If you
>    decide, they don't trust it.
> 2. **Attribution.** The ticket got resolved. By you, or by the customer's human who edited your draft?
> 3. **Revenue you can't forecast**, which your CFO and your board will hate more than a lower number.
>
> It's still often right. Go in knowing what it costs.

**Video 1 (Mon) — talking head, 40s.** Hook: *"Seat-based pricing is a suicide pact if you're building
agents. Let me show you the math."*

**Video 2 (Fri) — screen, 60s.** Hook: *"Same product, three pricing models. Watch what happens to
revenue when the AI gets better at its job."* Toggle the model on camera.

**X trigger:** *"Seat pricing + agents = you get paid less exactly when you deliver more."*

---

## Week 11 — The whale problem and the teardowns

**Unit:** Model margin by user decile. Tear down five pricing pages from your own target list — Sierra,
Cursor, Replit, Fal, and Vercel or ElevenLabs. Read the current pages; pricing on this list moves fast.

**LinkedIn A (Tue)**
> Your most engaged users are losing you the most money, and you're probably celebrating them in the
> Monday metrics review.
>
> AI usage is power-law distributed. In my model, the top decile drives ~[N]x the median's token spend
> and goes gross-margin-negative at [X] requests/month — while showing up in your dashboard as your
> healthiest cohort.
>
> Three fixes that don't feel punitive to the user: [caching / routing / soft limits with an upgrade path]

**LinkedIn B (Thu)**
> I read five AI companies' pricing pages properly this week and one thing showed up in all of them:
> **everybody ends up at credits, and everybody's users hate credits.**
>
> Credits win because they decouple your price from your cost — token prices fall, model mix changes,
> and you don't have to reprice. They lose because a user cannot predict their bill, and unpredictable
> bills kill expansion revenue.
>
> The two companies handling it best do [X]. Teardowns: [link]

**Video 1 (Mon) — screen, 60s.** Hook: *"I ranked five AI companies' pricing pages by how honest they
are about what you'll actually pay."* Screen-record the pages, react. Every one of them is a company you
want to work for — assume they see it.

**Video 2 (Fri) — talking head, 35s.** Hook: *"Your power users are your worst customers and your
dashboard is lying to you about it."*

**X trigger:** *"Everyone lands on credits. Credits decouple price from cost — which is exactly why
users can't predict their bill."*

---

## Week 12 — SHIP + Substack #3 + the quarter's synthesis

**Unit:** Publish `token-pnl`. Write the essay. Write the retrospective.

**LinkedIn A (Tue) — the launch**
> I published the unit economics model I use for AI features.
>
> You put in usage shape, token mix, cache hit rate, and retry rate. It gives you cost per **successful**
> task, gross margin under seat / usage / outcome pricing, and the decile chart that shows which of your
> users you're losing money on.
>
> Free, no gate: [link]

**LinkedIn B (Thu) — the quarter retro.** This is the post that converts everything from the quarter into
a job conversation.
> 12 weeks ago I started publishing the actual numbers behind the AI features I ship. Three artifacts,
> three essays, a lot of things I got wrong in public.
>
> The three things I believe more strongly now than I did in January:
> 1. [evals — the sharpest thing you learned]
> 2. [architecture — the one that surprised you]
> 3. [economics — the one that will be true for years]
>
> The one I've completely changed my mind about: [...]
>
> All three tools are free and linked below. If your team is putting AI in front of real users, I'd like
> to hear what's breaking.

**Video 1 (Mon) — screen, 60s.** Hook: *"Type in your AI feature's usage and this tells you if the
business works."* Demo it live.

**Video 2 (Fri) — talking head, 45s.** Hook: *"Three months of publishing the numbers behind my AI work.
Here's the thing I was most wrong about."* Lead with the mistake. It outperforms the win every time.

**📬 SUBSTACK #3 — "The unit economics of an AI product"**
~2,000 words. Cost per successful task → the retry tax → margin by decile → seat vs usage vs outcome →
the five teardowns → the calculator. Close by announcing Q2's question, so the list has a reason to stay.

---

## Q2 preview — where this goes next

Same 4-week structure, new pillars, artifacts you now have the credibility to attempt:

- **Evals, part 2 — LLM-as-judge reliability.** Measure judge/human agreement, judge drift across model
  versions, and position bias. Artifact: a judge-calibration harness. Nobody has published a good
  practical version of this.
- **Agent orchestration in depth.** Single agent vs. multi-agent on the same task, measuring cost,
  variance, and failure-to-terminate. Artifact: the orchestration comparison.
- **AI product org design.** How the PM/eng/data-labeling loop actually has to work, why "prompt owner"
  becomes a real role, and what a weekly eval review looks like. This is the pillar that moves you from
  *AI PM* to *AI product leader* in how people read you.
- **PLG for AI products** — *added after the target-list review.* Cluster A is almost entirely product-led
  and your sheet has a `PLG Fit` column, but none of the Q1 pillars speak to growth motion. Q2 candidate
  artifact: an activation teardown of five AI products' first-run experiences, measuring time-to-first-value
  and what each one does when the model fails on attempt one. Reaches Cursor, Replit, Lovable, Vercel,
  Linear, Supabase, PostHog — your densest P1 cluster.
