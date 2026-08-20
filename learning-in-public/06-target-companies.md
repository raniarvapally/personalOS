# The Target List → Content Map

67 companies. The plan in this repo was built for "AI product leadership" in general. Your list is far
more specific than that, and it changes three things. This file is the reconciliation.

---

## Finding 1 — your three pillars are well-calibrated. Your list validates them.

This is worth saying before the corrections: the three things you named — problem selection & evals,
architectural fluency, monetization & unit economics — are not a generic guess at what AI companies want.
They are almost exactly what your specific list hires for, and each one is load-bearing for a different
part of it.

| Pillar | Reaches | P1s in reach |
|---|---|---|
| **Evals & problem selection** | Frontier labs, applied/vertical AI, agentic dev tools | Anthropic, OpenAI, SSI, Glean, Cursor, Lovable |
| **Architectural fluency** | AI infrastructure, serving, creative/voice AI | NVIDIA, Databricks, Fireworks, ElevenLabs |
| **Unit economics** | Fintech & commerce, applied AI, infra | Stripe, Shopify, Google, Kalshi, Fireworks |

Don't change the pillars. Change what you point them at.

---

## Finding 2 — 67 companies is too many to speak to. Seven clusters, pick three.

Content cannot address robotics safety cases *and* enterprise legal AI *and* payments infrastructure and
read as anything but unfocused. Here is your list reorganized not by what the companies do, but by
**what content reaches the people who hire there.**

### A · Agentic dev tools & PLG infra — 12 companies, 4 P1s
`Cursor` `Lovable` `Vercel` `Replit` `Cognition` `Factory` `Supabase` `PostHog` `Linear` `n8n` `WorkOS` `Hex`

**They hire for:** product taste, PLG instinct, and the ability to judge whether an agent is actually good.
**They live on:** X. Overwhelmingly. Their founders and PMs post daily; LinkedIn is a formality.
**Content that reaches them:** evals of coding agents, PLG teardowns, building in public.
**This is your densest P1 cluster and it holds what looks like your #1 company.**

### B · Frontier labs & model providers — 8 companies, 3 P1s
`Anthropic` `OpenAI` `Safe Superintelligence` `Thinking Machines` `Mistral` `Black Forest Labs` `Liquid AI` `Mercor`

**They hire for:** rigor. Honest reasoning about capability, eval methodology, calibrated uncertainty.
**They live on:** long-form writing and X. LinkedIn is close to irrelevant for this cluster.
**Content that reaches them:** your Substack essays, specifically the eval methodology one. A careful
public essay on judge reliability or human baselines is read very differently here than a LinkedIn post is.

### C · AI infrastructure & serving — 5 companies, 3 P1s
`NVIDIA` `Databricks` `Fireworks` `Fal` `Supabase`

**They hire for:** fluency in cost, latency, and throughput as first-class product concerns.
**Content that reaches them:** the four-ways benchmark is, almost literally, their sales pitch. A PM who
publishes cost-per-correct-answer tables is speaking Fireworks' and Fal's native language.

### D · Applied & vertical AI, enterprise motion — 12 companies, 1 P1
`Glean` `Sierra` `Decagon` `Genspark` `Harvey` `Legora` `Clay` `Basis` `Abridge` `OpenEvidence` `Chai Discovery` `Periodic Labs`

**They hire for:** can you prove the AI is good enough for a buyer who will churn if it isn't. Human
baselines, deployment judgment, outcome accountability.
**They live on:** LinkedIn. Enterprise go-to-market orgs actually use it.
**Content that reaches them:** the human-baseline post, the eval harness, and the outcome-pricing post.
Largest cluster by count — worth more than its single P1 suggests.

### E · Creative, voice & media AI — 8 companies, 1 P1
`ElevenLabs` `Runway` `Gamma` `Granola` `Wispr Flow` `World Labs` `Fal` `Black Forest Labs`

**They hire for:** latency-as-product, consumer taste, and distribution.
**Content that reaches them:** the latency posts. **And this is the one cluster where Instagram and TikTok
genuinely count** — see Finding 3.

### F · Fintech, commerce & platforms — 17 companies, 4 P1s
`Google` `Stripe` `Shopify` `Kalshi` `Revolut` `Airbnb` `Ramp` `Whatnot` `Deel` `Rippling` `Airwallex` `Polymarket` `Mercury` `Handshake` `Base` `Figma` `Notion`

**They hire for:** unit economics at scale, monetization, platform thinking.
**Content that reaches them:** your entire Month 3. Stripe in particular sells usage-based billing
infrastructure — publishing a token P&L model is on-topic for them in a way it isn't for anyone else.
Agentic commerce is the live wedge if you want one.

### G · Robotics & physical AI — 8 companies, 2 P1s
`Waymo` `Figure` `Tesla` `Applied Intuition` `Skild` `Physical Intelligence` `Bedrock Robotics` `Sunday Robotics`

**Your three pillars do not reach this cluster.** Different vocabulary — safety cases, sim-to-real gap,
intervention rates, hardware/software co-design. Token economics is not the constraint; BOM cost and
fleet utilization are.

This is not "drop robotics." It's: **content is the wrong instrument here.** Pursue Waymo and Figure
through network, referral, and applications. If you want content to reach them, that's a separate pillar
and realistically a separate quarter — and I'd only do it if robotics moves up your priority list.

### The recommendation

**Lead with A, C, and D.** That's 29 companies, 8 P1s, and all three of your existing pillars land
without modification. **B comes free** — the Substack essays that serve the labs are the same essays.
**E and F get served incidentally** by the latency and economics months. **G, accept that content
doesn't reach.**

---

## Finding 3 — the channel weighting in `04-playbooks.md` was wrong for *this* list

I built that plan weighting LinkedIn as primary and X as "as needed." That's right for a generic AI PM
audience. It is **wrong for clusters A, B, and C — which hold 10 of your 18 P1s.**

Cursor, Vercel, Replit, Lovable, Fireworks, Fal, Supabase, PostHog, Linear, Anthropic, OpenAI — the
people who make hiring decisions at these companies are on X, and many of them are not meaningfully on
LinkedIn at all. A LinkedIn-primary strategy reaches your cluster D and F targets well and your cluster
A, B, C targets barely.

### Revised weighting

| Channel | Was | Now | Why |
|---|---|---|---|
| **LinkedIn** | Primary, 2x/wk | **Hold at 2x/wk** | Still correct for D and F — 29 companies, 5 P1s |
| **X** | "As needed" | **3-5x/week** | Where A, B, C actually are. 10 P1s. |
| **IG / TikTok** | 2x/wk | **Hold at 2x/wk, new job** | See below |
| **Substack** | 1x/month | **Hold — and it's your best asset for cluster B** | Labs read essays |

**The X increase costs you about 15 minutes a week**, because the posts are extractions from writing that
already exists, not new work. The rule stays: compress, never summarize; no padded threads. What changes
is that you stop waiting for a trigger and start posting the sharp line from every Unit as a matter of
course, plus three substantive replies a week to people in cluster A and B. For a small account on X,
replying is higher-leverage than posting.

### What Instagram and TikTok are actually for

Straight answer: **they will not reach a hiring manager at any company on this list.** Nobody at Glean or
Databricks is finding their next PM on TikTok.

But that isn't the argument for dropping them, because for clusters A and E it isn't the point. Cursor,
Replit, Lovable, Vercel, Gamma, Granola, ElevenLabs, Wispr Flow are product-led companies whose growth
comes from individual users choosing them. **For a PLG company, a PM who has built an audience of
developers and product people is not a candidate with a hobby — they are a candidate carrying
distribution.** That is a hireable asset, and it's precisely what your "PLG Fit" column is circling.

So keep the 2x/week. Just be clear about the job it's doing: it is not lead generation, it is building
the asset that makes cluster A and E want you specifically.

---

## Finding 4 — retarget the artifacts at the list

The single highest-leverage change in this whole file. The artifacts in `02-proof-artifacts.md` were
built on neutral examples. Point them at your actual targets and every one becomes an audition.

| Month | Was | Now | Reaches |
|---|---|---|---|
| **1 · Evals** | Generic golden set | Same harness, **demoed on coding agents** — Cursor vs. Claude Code vs. Replit Agent vs. Devin on 20 identical tasks | **A** (4 P1s) + **B** (rigor) |
| **2 · Architecture** | Document Q&A, four ways | Same, on **enterprise document search** — the exact problem Glean, Sierra and Databricks sell | **C** + **D** |
| **3 · Economics** | Five pricing pages | **Five pricing pages from this list** | **A, C, D, E, F** |

### The Month 3 teardown set — pick five from your own list

These are candidates, not findings; go read the current pages, since pricing on this list changes fast.

- **Sierra** — the reference case for outcome pricing (per resolution). If you write about outcome pricing
  without addressing Sierra, cluster D will notice.
- **Cursor** — changed its pricing and took public heat for it. Your best "what did they change, and what
  does the change reveal about what broke" section.
- **Replit** — moved toward effort/usage-based pricing with similar friction. Cursor and Replit together
  are the whole seat-vs-usage argument, playing out in public, at two companies you've marked P1.
- **Fal** — near-pure per-second inference pricing. The cleanest example of price tracking cost directly.
- **Vercel** or **ElevenLabs** — credit systems, and the predictability problem credits create.
- **Decagon** — the other outcome-priced comparison against Sierra.

Writing this teardown means six of your target companies are, factually, the subject of your best work.
That is a materially different position to be in than "I write about AI pricing."

### The Month 1 coding-agent eval — why it's the swap that matters most

Publishing *"I gave four coding agents the same 20 tasks and measured completion, human intervention rate,
and cost per completed task"* does three things at once:

1. It proves the eval pillar with real rigor — cluster B's actual bar.
2. It is directly about the products of Cursor, Replit, Cognition and Lovable — four companies, four P1s.
3. It is the most X-shareable artifact you could possibly build, which is where those four companies live.

One caveat and it matters: **benchmark the products fairly or don't publish.** Same tasks, same time
budget, published methodology, and name what you couldn't control. A sloppy benchmark of a company's
product is worse than no content — these teams read them closely, and getting it wrong is memorable in
the wrong direction. Publish the harness so anyone can re-run it, and say plainly where you'd expect the
result to be contested.

---

## Finding 5 — the three empty columns

`PM Fit`, `PLG Fit` and `My Fit` are unfilled. My read of what you're reaching for, plus the column I
think is missing:

- **PM Fit (1-5)** — does PM own model behavior here, or does eng? Is there an eval function? Is the PM
  role technical enough to be interesting, and senior enough to decide anything?
- **PLG Fit (1-5)** — self-serve and bottoms-up, or enterprise sales-led? This is the axis your list is
  genuinely split on: cluster A is almost entirely PLG, cluster D almost entirely sales-led. The two
  require different PM skills and you'll interview differently for each.
- **My Fit (1-5)** — real edge: domain overlap, network, existing artifacts that apply.
- **→ Reach (1-5)** *(suggested new column)* — **can my content plausibly get in front of these people?**
  Cluster A and B score 5. Cluster G scores 1. This is the column that connects the sheet to the plan,
  and it tells you which companies need a referral strategy instead of a content strategy.

Tell me if you read those column names differently and I'll rework this section — I'm inferring from the
names.

---

## What I'd actually do first

1. **Score the `Reach` column** across all 67. It takes twenty minutes and it tells you which of these
   companies content can ever reach — and therefore which need a completely different approach.
2. **Swap Month 1's demo case to coding agents.** Everything else in the calendar stands.
3. **Turn X on properly** — the sharp line from every Unit, plus three real replies a week into
   clusters A and B.
4. **Leave robotics out of the content plan** and pursue those two P1s through people instead.
