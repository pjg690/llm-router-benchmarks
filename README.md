# Best LLM Router: What Independent Benchmarks Show, What Each Tool Actually Charges, and When You're Better Off Without One

A router sits between your application and a pool of models and decides, per request, whether the task goes to a frontier model or a cheap one. That sounds like free money, and the research mostly supports the idea — but the details are where vendors quietly differ, and where most "best LLM router" listicles fall apart. I've read the pricing pages, the docs, and the independent benchmark data as of late December 2026, and the honest summary is this: no router wins everything, one cheap single model beat several routers outright on a respected index, and the "best" choice depends on whether you need broad model access, per-prompt quality control, or simple cost right-sizing with a receipt you can audit.

There's also a fee layer almost nobody compares properly. The routing fee stacks on top of what the model itself costs, and at volume that stack is the whole story. I'll go through it with printed rates you can verify on each vendor's page in minutes.

If you already know you want cost-aware routing with per-request billing transparency, the tool I'll spend the most time on is Vynaris. Here's its complete price ladder up front so you can judge the money part first — everything below comes from its own pricing page.

## Vynaris plans at a glance

| Plan | Price | What you get | Buy |
| --- | --- | --- | --- |
| Prepaid credit | $20–$500 top-up, one-time | Pay-as-you-go API credit that never expires; routed calls bill at provider list price + 3% on your first $500 of monthly usage, 1% after that | [Get a Vynaris key](https://vynaris.com/?via=i7m8f9h4) |
| S — monthly | $20/month | $20 of API credit added each renewal; unused credit rolls over; no usage overages | [Start on the S plan](https://vynaris.com/?via=i7m8f9h4) |
| L — monthly | $50/month | $50 credit monthly, plus access to privately hosted uncensored models and the option to pay in Monero | [See the L plan](https://vynaris.com/?via=i7m8f9h4) |
| XL — monthly | $150/month | $150 credit monthly, same hosted-model access and Monero option as L | [See the XL plan](https://vynaris.com/?via=i7m8f9h4) |

Three fine-print points worth knowing before anything else: there is no free signup credit, so you'll fund the account from day one. Requests stop when your balance hits zero rather than billing overages. And a single $500 top-up activates the 1% rate immediately for that calendar month, which matters if you're at all serious about volume. Every link above goes to Vynaris's own site, where you can confirm each number before paying anything.

## First, the uncomfortable data: routing doesn't automatically save money

The most useful thing published on this topic recently isn't a vendor blog. It's the Vals Router Index, which ran routers and single models through the same ~1,250 tasks — finance, coding, legal, and tax work, graded on the same rubric as the main Vals Index. The December 9, 2026 snapshot looked like this:

- Shift-X (Applied Compute): 59.64% accuracy at $1.44 per task
- Nexus Auto with Sol (Fireworks): 58.57% at $1.25
- Router (Ramp): 55.68% at $0.96
- Nexus Auto with Opus (Fireworks): 55.24% at $9.22
- Jev Router (OpenRouter): 54.17% at $5.30
- Auto Router (OpenRouter): 50.28% at $0.82
- Fugu Max (Sakana): 46.32% at $3.91

Two findings matter more than the leaderboard itself. First, Shift-X was the only router that no single model beat on both score and cost — every other router was outperformed outright by at least one model you could just call directly. DeepSeek V4.1 Flash 1017 scored roughly 7 points above Router (Ramp) for about half the cost. Second, the theoretical ceiling is still real: an oracle that always picked the best model per task would beat the best single model by 14 points at roughly 40% lower cost. Routing's promise is genuine; current routers just capture it inconsistently.

The third finding affects anyone building agents. Routing adds a decision step to every request, and it shows. On the coding view of the same index, per-test duration ranged from about 22 minutes for Router (Ramp) to 1 hour 47 minutes for Nexus Auto with Opus. Not Diamond, another commercial router, states in its pricing docs that routing adds 100–150 ms per call. For a chat autocomplete feature, that delay can cost more than the inference savings are worth.

## What routing actually costs, tool by tool

Every number below is a printed rate from the vendor's own pricing page or documentation.

| Router | Routing fee |
| --- | --- |
| Vynaris | No separate router fee; provider list price + 3% of your first $500/month of usage, 1% after |
| OpenRouter Auto Router | None for routing itself; platform fees on credit purchases (5.5% on card, $0.80 minimum; 5% crypto; 8% Business), BYOK free up to $25,000/month of list-price inference, then 5% |
| Microsoft Foundry model router | $0.14 per 1M input tokens (Global), $0.154 Data Zone |
| Amazon Bedrock Intelligent Prompt Routing | $1 per 1,000 requests |
| Not Diamond | $0.05 per 1M tokens routed |
| Griffin | 5% of routed spend after the first $50 |
| LiteLLM auto routing | Free, self-hosted (beta) |
| RouteLLM, NeMo Switchyard, vLLM Semantic Router, Plano | Free, Apache-2.0, self-hosted |

The per-request pricing traps people at scale. Take a plain workload of 10 million requests a month at ~2,000 tokens each (about 15 billion input tokens). Bedrock's $1-per-1,000-requests fee becomes $10,000 a month before you've paid for a single token. Microsoft's model router costs $2,100 on the same volume. Not Diamond lands between $750 and $1,000 depending on whether output tokens count as routed. OpenRouter's Auto Router charges nothing for routing itself — the cost hides in the credit purchase fee instead. Vynaris's cut is percentage-of-spend, so on a $5,000 monthly model bill it's about $60 ($15 on the first $500 at 3%, then 1% on the rest), versus $275 if you bought the same OpenRouter credits on a card at 5.5%.

One honest counterpoint: if you can hold your own provider keys, OpenRouter's BYOK option is free up to $25,000/month of list-price inference, then 5%. Past that threshold, Vynaris's 1% wins; under it, OpenRouter BYOK is the cheaper pipe if your goal is pure aggregation with no routing logic.

## Where Vynaris fits, and where it doesn't

Vynaris is the newest and least established tool in this article, so let me be precise about what it is and isn't.

It's an OpenAI-compatible API gateway (endpoint at `api.vynaris.com/v1/chat/completions`, and the Anthropic Python SDK works via a `base_url` override). You can call its `auto` model and let the router decide, or request a frontier model by name and let it transparently right-size the request to a cheaper model when that's safe — the substitution is disclosed in the response. The mechanism behind the decision isn't published as a benchmarked router model the way some competitors do it. What you get instead is a receipt: every response carries a `vynaris` JSON block with the requested model, the model that actually served it, what you paid, and what the direct equivalent would have cost, plus `x-vynaris-*` headers. The pitch is that you verify savings on your own traffic request by request instead of trusting anyone's benchmark — including mine.

That design has a real consequence you should weigh. If routing rarely substitutes a cheaper model for your workload, you pay slightly more than calling OpenAI or Anthropic directly, because the 1–3% fee buys you nothing. If it substitutes often, the fee is trivial against the savings. The receipt makes that ratio measurable within your first week.

Who should skip it, plainly:

- You need an established vendor with a track record and compliance paperwork (SOC 2, zero data retention agreements). Vynaris is early-stage; if procurement demands those documents, OpenRouter's enterprise tier or a self-hosted option is the safer procurement answer.
- You always want one specific model with no substitution. Right-sizing is the product; without it there's no reason to pay the fee.
- You can't route traffic through a third-party gateway at all. Self-hosting LiteLLM solves that.

One side feature deserves a mention because it's priced separately: the $50 and $150 monthly plans include access to privately hosted uncensored models — Qwen3.6-35B-A3B at $1/$5 per million input/output tokens, Qwen3.8-27B at $1/$7, DeepSeek-V4-Flash at $2/$11, and GLM-5.3 at $5/$20, all with 128K context and no prompt or output retention. These are aimed at authorized security testing; if that's not your use case, ignore them and treat L/XL as plain credit plans with a payment-privacy option (Monero at a 20% surcharge on those two plans).

If the fee structure and receipt model make sense for your stack, 👉 [the signup and pricing live here](https://vynaris.com/?via=i7m8f9h4), and the prepaid top-up route means you can test on real traffic for $20 before committing to anything monthly.

## The rest of the field, honestly

**OpenRouter Auto Router** is the zero-friction option: no routing fee, no setup, one account for hundreds of models across 60+ providers. The trade is quality drift. On RouteBench — a benchmark of 162 held-out app tasks, run once in October 2026 by Griffin's maker, so treat it as one data point with an interested party behind it — Auto's default mode cost $0.42 per 1,000 tasks and passed 74.7%, against 89.5% for always using Claude Opus 5.5 at $9.87. Auto's high setting matched Opus's accuracy at $5.45. On the Vals index, Auto Router scored 50.28% at $0.82 per task, and a cheap model it uses, DeepSeek V4.1 Flash, scored ~16 points higher by itself at half the cost on the coding view. If you want the widest catalog and accept some drift, OpenRouter is fine. If you're at $20,000/month, the 5.5% card fee is $1,100 — plan around crypto deposits (5%) or BYOK.

**LiteLLM auto routing** is the best self-hosted starting point if you already run the LiteLLM proxy. It scores each request's complexity and sends it to one of four tiers (simple, medium, complex, reasoning), with optional keyword rules or an LLM classifier. It's free, the core is MIT-licensed, and it supports 100+ LLMs. It's also beta, and you tune the tiers yourself.

**RouteLLM** (LMSYS) is the research foundation for the whole category — its paper reports learned routers cutting costs by over 2x in certain cases, and its README claims up to 85% lower cost at 95% of GPT-4's performance on MT Bench. But there have been no commits since August 2024. Use it to learn or to train your own router; don't deploy it as-is in production.

**Not Dollar Diamond — sorry, Not Diamond** — is the specialist worth naming correctly: $0.05 per million tokens routed, and unlike most routers it can be trained on your own evaluation data. In 2026 it has narrowed its focus to coding-agent workloads, and it's explicit that it's not a gateway — it sits in front of your existing one. If you have labeled evals and coding agents, it's a strong fit; if you don't have eval data, you can't use its best feature.

**Amazon Bedrock Intelligent Prompt Routing** and **Microsoft Foundry's model router** are the right answers if you're already all-in on AWS or Azure. Bedrock's version is simple and narrow: two models per router from the same family (Nova and Llama options), a quality-difference threshold you control, English only, and $1 per 1,000 requests — great for expensive low-volume calls, punishing at 10M requests/month. Microsoft's routes across 45 models with three modes, and its Balanced mode picks the cheapest model within about 1–2% of best quality per prompt. AWS claims up to 30% cost reduction without accuracy loss; that's a vendor claim, test it yourself.

**Griffin** routes per feature only after a cheaper model has passed replays of your own real calls — a genuinely careful approach — at 5% of routed spend after the first $50. Note the conflict of interest when reading its RouteBench results: it makes both the router and the benchmark.

**Cloudflare's AI Gateway Auto Router** is new and worth watching if your stack is already on Cloudflare, but check its current status and fees before building on it.

Also worth knowing: Martian and Unify, which appear on many older "best router" lists, no longer market themselves as routers — Martian now presents as a research lab and Unify as a continual-learning company.

## How to test any router on your own traffic before paying

Every credible source in this space converges on the same advice, because router rankings shift as vendors update decision logic and models change. Run a paired evaluation on representative production prompts across three arms: your current baseline, a simple rule baseline (regex/keyword), and the candidate router. Use paired statistical tests like McNemar's, and don't trust P99 latency from small samples — 200 requests gives you roughly two data points in the top 1%, so run repeated load tests with real sample sizes.

Two specific failure modes to watch. In agent loops, keep an eye on the "irrelevance" behavior — knowing when *not* to call a tool. In one vendor-disclosed 840-task paired test, routed accuracy dipped about 4 points on exactly that subset while overall accuracy stayed flat, which is precisely the kind of regression overall averages hide. And measure the routing hop's latency separately, because a router that saves 40% on inference while adding seconds per request loses interactive users.

## The decision, in one line each

- Want the widest model catalog today, zero setup, accept some quality drift: OpenRouter Auto.
- Already on Azure or AWS: Foundry's model router or Bedrock's Intelligent Prompt Routing, matched to your volume profile (Bedrock punishes high request counts).
- Have labeled evals and coding agents: Not Diamond.
- Want to own the logic: LiteLLM auto routing (pragmatic) or RouteLLM as a base for your own training.
- Want cost right-sizing with a per-request receipt you can audit, prepaid so overruns are impossible, at 1% over provider list price once past $500/month: 👉 [Vynaris](https://vynaris.com/?via=i7m8f9h4) — with the caveat that it's early-stage, and the honest test is one week of your real traffic against its receipts. If the substitution rate is low on your workload, go direct and save the fee; if it's high, the fee disappears next to the savings.

One final number to keep in your head: the oracle ceiling from the Vals data — 14 points better than the best single model at ~40% lower cost — is what routing *could* deliver. Every tool in this article is a partial approximation of that oracle. Whichever one you pick, the receipt-or-benchmark you run yourself will always beat the listicle you read first, including this one.
