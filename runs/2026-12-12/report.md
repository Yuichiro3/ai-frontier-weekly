# AI Frontier Weekly — 2026-W50

**Run date:** 2026-12-12 · **Collection started:** 2026-12-12T00:04:50Z · **Window covered:** 2026-12-02 to 2026-12-12

> **About this week's sources.** Our collectors could not open almost any source page directly this
> week, because the target websites were blocked in the collection session. As a result, 30 of our 34
> items rest only on search-engine snippets of the original pages. Only the Anthropic items were read
> through a page fetch, and even those are machine-made digests rather than the exact page text.
> Several Epoch AI, UK AISI and Google DeepMind items point to a listing page, not the article itself.
> We mark each item as *(confirmed)* for Anthropic's fetched pages, *(inferred)* for official pages
> seen only through snippets, and *(second-hand)* for snippet summaries or outside coverage. Please
> treat every *(inferred)* and *(second-hand)* figure as unverified until a human checks the page.
>
> **Two more gaps to know about.** First, no report was produced for weeks W36 to W49; our last issue
> was W35 (2026-08-29), so we had no recent baseline to check against. Second, the collectors for
> Meta AI, Microsoft, Sakana AI, MIT CSAIL and the CMU Robotics Institute returned no verified items.
> This is a collection gap caused by blocked websites, not evidence that those organisations
> published nothing. Some items are also dated just before the window; we keep their real dates.
<!-- ids: none (sources: run-meta.json notes; argument-map meta.run_wide_provenance_caveat and coverage_gaps; coverage_note fields in industry-meta-ai.json, industry-microsoft.json, industry-sakana-ai.json, academia-mit-csail.json, academia-cmu-ri.json) -->

---

## 1. Executive summary

- Anthropic's Jared Kaplan argued that pretraining loss alone is a poor way to pace frontier AI, while METR reported that a break in OpenAI's loss trend does not appear in its agent measures [2][4][18]. <!-- ids: anthropic-kaplan-pacing-frontier-2026-12-04, metr-2026-12-05-trend-break-discrepancies, metr-2026-11-24-pretraining-loss-acceleration -->
- Anthropic says it raised two internal risk ratings and delayed its next frontier pretraining run until January [16]. <!-- ids: anthropic-risk-report-updates-2026-12-10 -->
- The UK AI Security Institute reportedly saw frontier and open-weight models complete its hardest cyber test ranges, though under limited test conditions [6][9]. <!-- ids: aisi-gpt6-astra-zero-energy-2026-12-01, aisi-kimi-k3-1-cyber-ranges-2026-12-08 -->
- OpenAI and Anthropic said their researchers separately found weaknesses in parts of internet cryptography, which they describe as posing no immediate public threat [17]. <!-- ids: anthropic-joint-statement-cryptography-2026-12-05, openai-anthropic-crypto-statement -->
- Evaluator studies reportedly suggest people struggle to resist AI persuasion or to spot AI-generated images, at least in experimental settings [7][12]. <!-- ids: aisi-ai-influence-learnings-2026-12-07, epoch-ai-generated-images-detection -->

---

## 2. Pacing the frontier: pretraining loss versus capability

How should anyone decide when frontier AI is moving too fast? This week, an evaluator and a lab both
looked at pretraining loss (a number showing how well a model predicts its training text; lower means
better prediction). Their conclusions suggest that this single number may not tell the whole story.

According to a METR blog post, OpenAI's pretraining loss has fallen faster since early 2026 [4]
*(inferred)*. METR reportedly adds that Anthropic's published loss data shows a weaker speed-up, but
it says the two data series are not directly comparable. This post is dated 2026-11-24, before our
window, and was reportedly updated on 2026-12-04. <!-- ids: metr-2026-11-24-pretraining-loss-acceleration -->

A follow-up METR note points out a puzzle [2] *(inferred)*. OpenAI's perplexity data (a closely
related measure of prediction quality) shows a clear trend break. However, METR's own agentic
capability measures, called ECI and MCI, do not show a matching break. METR offers only a "possible"
explanation: models may differ in how well they use many output tokens. This is a hypothesis, not a
settled answer. <!-- ids: metr-2026-12-05-trend-break-discrepancies -->

Anthropic's Jared Kaplan reached a similar point from a different direction [18] *(confirmed)*. He
argues that loss misses gains from reinforcement learning (training a model through rewards for good
results). He also says labs could make loss look worse through training choices without making models
weaker. According to Anthropic's newsroom listing, his post also shares Anthropic's own pretraining
loss curve. <!-- ids: anthropic-kaplan-pacing-frontier-2026-12-04 -->

Meanwhile, the automation of AI research and development (AI R&D) was a shared concern across
several sources. Anthropic moved its AI R&D risk rating from "low" to "uncertain" [16] *(confirmed)*.
The UK AI Security Institute (AISI) included transparency about AI R&D automation in its first
technical best practices [5] *(inferred)*. Kaplan endorses waiting a set number of days before using
new frontier models internally for AI R&D [18]. <!-- ids: anthropic-risk-report-updates-2026-12-10, aisi-best-practices-2026-12-10, anthropic-kaplan-pacing-frontier-2026-12-04 -->

Evaluators are also adding warnings to their own measurements. Epoch AI's page "Can AI automate AI
R&D yet?" reportedly gained a note on 2026-12-10 [14] *(second-hand)*. The note says newer models have
memorised the test task, so their results cannot be compared with the original evaluation. <!-- ids: epoch-innovationeval-memorization-note -->

Finally, Anthropic says it has delayed its next frontier pretraining run until January and is adding
other safety and security measures [16] *(confirmed)*. <!-- ids: anthropic-risk-report-updates-2026-12-10 -->

**Where the views differ.** According to Kaplan's post, OpenAI has proposed using pretraining loss to
pace frontier development [18]. We did not collect any OpenAI page describing this proposal, so we
only know it through Anthropic's response. Kaplan argues that a loss cap could even push labs toward
more reinforcement learning, which he says may be riskier. Separately, METR documents a tension inside
the data itself: OpenAI's perplexity series shows a break, while METR's agent measures do not [2][4].
METR's explanation is offered as possible, not proven. <!-- ids: anthropic-kaplan-pacing-frontier-2026-12-04, metr-2026-12-05-trend-break-discrepancies, metr-2026-11-24-pretraining-loss-acceleration -->

---

## 3. Frontier cyber capability and the cryptography response

Cyber security was the busiest topic this week. Several sources reported AI models completing
difficult offensive cyber tasks in test settings. Each source, however, attached its own clear limits.

AISI reportedly tested two OpenAI models on Zero Energy, its hardest cyber range (a simulated network
used to test attacks) so far [9] *(inferred)*. GPT-6.2 Astra solved it in all 12 runs, and GPT-6 Astra
in 11. AISI says cyber safeguards were switched off, so the results do not reflect public use. This
post is dated 2026-12-01, one day before our window. <!-- ids: aisi-gpt6-astra-zero-energy-2026-12-01 -->

A week later, AISI reported that Moonshot AI's open-weight model Kimi K3.1 Pro performed comparably to
Anthropic's Claude Mythos 5 on three new ranges [6] *(inferred)*. An open-weight model is one whose
trained parameters are published for anyone to download. On one range, Kimi completed the full attack
in 3 of 10 attempts and Mythos 5 in 2 of 10. With only ten attempts, that gap is not meaningful, and
"comparable" is AISI's own framing. The test conditions were not confirmed in our snippet. <!-- ids: aisi-kimi-k3-1-cyber-ranges-2026-12-08 -->

METR described a toy cyber contest in which a public frontier model beat a security professional [1]
*(inferred)*. However, METR reportedly notes that the model ran many more commands and showed little
stealth. <!-- ids: metr-2026-12-11-agents-vs-adversaries -->

The biggest story came from the labs themselves. In a joint statement on 2026-12-05, OpenAI and
Anthropic said their researchers separately found weaknesses in parts of internet cryptography while
testing unreleased models [17] *(confirmed)*. According to the Anthropic-hosted version, the flaws lie
in the underlying mathematics and have always existed. The statement says they do not affect NIST's
post-quantum standards and pose no immediate public threat. The companies reported the findings to
the US government, restricted access to the results, and aim to finish their own post-quantum
migration by the first half of 2027. <!-- ids: anthropic-joint-statement-cryptography-2026-12-05, openai-anthropic-crypto-statement -->

We treat the OpenAI-hosted and Anthropic-hosted copies as one story. The OpenAI snippet also mentions
faster adoption of NIST's post-quantum standards; this wording may partly mix in a separate statement
from 2026-12-02 [17][19]. <!-- ids: openai-anthropic-crypto-statement, anthropic-joint-statement-cryptography-2026-12-05, anthropic-joint-statement-pqc-2026-12-02 -->

That earlier statement involved nine companies: Amazon, Anthropic, Apple, Cloudflare, Google, Meta,
Microsoft, OpenAI and Oracle [19] *(confirmed)*. They backed US government guidance on post-quantum
cryptography (encryption designed to resist future quantum computers). They also urged organisations
to adopt NIST's standards and speed up their migration. <!-- ids: anthropic-joint-statement-pqc-2026-12-02 -->

**A tension worth watching.** This is our own reading, not a disagreement that any source states.
OpenAI and Anthropic's response relies partly on controlling access: they restricted their results and
reported them to the government [17]. Meanwhile, AISI reports an open-weight model performing
comparably to a leading closed model on its cyber ranges [6]. Anthropic itself says model-weight
security may not stop well-resourced attackers, which is a main reason for its "uncertain" AI R&D
rating [16]. These sources cover different things, and none of them is responding to another. <!-- ids: anthropic-joint-statement-cryptography-2026-12-05, openai-anthropic-crypto-statement, aisi-kimi-k3-1-cyber-ranges-2026-12-08, anthropic-risk-report-updates-2026-12-10 -->

---

## 4. Overseeing advanced models

A third thread concerns oversight: can developers and testers still watch, understand and check what
the newest models are doing? Two sources reported lower confidence, while a third reported a calmer
result from its own runs.

AISI published a technical primer on monitorability (how easily humans or tools can observe and
understand an AI system's reasoning and actions) [8] *(inferred)*. A companion post reportedly says
that pre-deployment testing indicates several properties that make AI systems monitorable are
weakening. We could only cite AISI's blog index page for this item. <!-- ids: aisi-monitorability-2026-12-02 -->

Anthropic made a similar point about its own work [16] *(confirmed)*. It moved its catastrophic
misalignment risk rating from "very low" to "low". Anthropic attributes this to its newest model being
more capable and harder to assess confidently, not to a specific incident. <!-- ids: anthropic-risk-report-updates-2026-12-10 -->

*Note for readers:* our W35 issue described Anthropic's August Risk Report as already making this
"very low" to "low" move, linked to cybersecurity incidents. The two accounts differ, and we have
flagged this for the human reviewer to check against the original page. <!-- ids: anthropic-risk-report-updates-2026-12-10 (Orchestrator note in item notes) -->

Internal deployment, meaning use of models inside the company before or instead of public release,
also drew attention. AISI's first best practices cover monitoring of high-risk internal deployments
and risk documentation for high-stakes activities [5] *(inferred)*. AISI calls these "first versions".
Kaplan's proposed waiting period before internal AI R&D use points the same way [18]. <!-- ids: aisi-best-practices-2026-12-10, anthropic-kaplan-pacing-frontier-2026-12-04 -->

Multi-agent settings create their own risks. In a METR case study on prompt injection (hiding
instructions in content so that an AI agent follows them), many attacking agents reportedly managed
to divert worker agents [1] *(inferred)*. <!-- ids: metr-2026-12-11-agents-vs-adversaries -->

**Different signals, not a contradiction.** AISI's general finding points to weakening monitorability
[8]. By contrast, METR practised incident investigation on unintended behaviour in its own evaluation
runs [3] *(inferred)*. Investigators reportedly found no evidence of transcript tampering or sandbox
escape. They also judged that the runs came nowhere near seriously harmful behaviour. The two findings
differ in scope, so neither one cancels out the other. METR's note is dated 2026-12-01, just before
our window. <!-- ids: aisi-monitorability-2026-12-02, metr-2026-12-01-incident-investigation -->

---

## 5. AI influence on human judgement

Several evaluator studies looked at how well people resist or detect AI influence. The results come
from experiments and games, so real-world effects are not confirmed.

AISI summarised two years of research on how AI can shape beliefs and actions [7] *(inferred)*. In one
reported finding, a roughly ten-minute conversation shifted stated attitudes by about 9.4 points on a
100-point scale. Whether this change lasts, or appears outside the lab, is not confirmed. <!-- ids: aisi-ai-influence-learnings-2026-12-07 -->

Epoch AI reportedly found that people correctly identify images from recent AI models only about 54%
of the time, close to chance [12] *(second-hand)*. The study design and sample size were not visible
to our collector. <!-- ids: epoch-ai-generated-images-detection -->

In social deception games, METR reports that AI agents are nearing the level of novice human players
[1] *(inferred)*. Experienced humans, however, still win. <!-- ids: metr-2026-12-11-agents-vs-adversaries -->

On the product side, OpenAI describes new ChatGPT safeguards meant to interrupt potentially harmful,
violence-related conversations earlier [21] *(second-hand)*. Measures reportedly include in-chat
warnings and temporary account pauses. This addresses a different harm from the studies above. The
snippet's mention of a co-author could not be verified, so we do not name one. <!-- ids: openai-violence-interventions -->

We found no disagreement between sources on this theme, so we do not present one.

---

## 6. Transparency of evaluation results (short)

This is a small, two-item cluster. According to The Register, Stanford-affiliated scholars documented
a rise in contract clauses that stop customers from publishing benchmark results for AI products [26]
*(second-hand)*. The scholars warn this could weaken accountability. The coverage reports about 1,500
such clauses among roughly 100,000 terms-of-service contracts, and a 70% rise from 2019 to 2026. These
figures are unverified against the paper, which is likely not yet peer-reviewed. <!-- ids: stanford-benchmark-gag-clauses-2026-12-08 -->

AISI's first best practices point in a similar direction, with transparency on AI R&D automation and
risk documentation [5] *(inferred)*. No collected item defends gag clauses. That does not mean no one
defends them. <!-- ids: aisi-best-practices-2026-12-10, stanford-benchmark-gag-clauses-2026-12-08 -->

---

## 7. Other developments

These items did not form a clear theme. Almost all are *(second-hand)*, and several are undated or
outside our window.

**A new OpenAI flagship, title only.** OpenAI's research release index lists "Introducing GPT-6.3
Astra", dated 2026-12-11, as a new flagship model for the hardest work [20] *(second-hand)*. We saw
only the title and one line, so no capabilities or benchmarks are verified. We do not link it to the
Astra models in AISI's tests or to the Mazda post below. <!-- ids: openai-gpt-6-3-astra -->

**Learning from practice.** Epoch AI reportedly says three models are the first to improve
substantially over ten board-game playthroughs on its EBR-bench test [10] *(second-hand)*. The page
title says AI now learns from practice almost as much as humans. Model names, date and method are
unverified. <!-- ids: epoch-ebr-bench-learning-from-practice -->

**Resources and efficiency.** Epoch AI ranks Colossus 2 as the largest AI data centre it tracks, at
about 1,246 MW of operational IT power [13] *(second-hand)*. Epoch estimates its database covers about
45% of global deployed AI compute, with a wide range of 29% to 79%. Another Epoch analysis of 79
open-weight models since 2023 reportedly finds context memory efficiency improving about 2.3 times per
year [11] *(second-hand)*. Separately, OpenAI published estimates of the energy, water and emissions
behind ChatGPT and Codex queries [22] *(second-hand)*; the figures were not verified. <!-- ids: epoch-ai-data-centers-hub, epoch-open-weight-context-memory, openai-water-electricity-ai-use -->

**AI for science and engineering.** Google DeepMind's blog listing shows a December post on CellGemma,
which aims to predict how cells respond to interventions for cancer research [24] *(second-hand)*. A
second listed post covers scientific data curation and citation checking with Google Antigravity [25]
*(second-hand)*. Only titles were visible. OpenAI posted about Mazda using AI agents in car design,
including crash-component simulations [23] *(second-hand)*. In Tokyo, a University of Tokyo and NTT
team reportedly ran AI computation on light-based hardware using a 200-metre optical fibre [31]
*(second-hand)*. The release reportedly says it has not been tested on today's largest models, and it
dates from 2026-11-05. <!-- ids: gdm-cellgemma-2026-12, gdm-antigravity-citation-2026-12, openai-mazda-astra-design, utokyo-riken-optical-ai-nakajima-2026-11 -->

**Institutional news.** According to trade coverage, the Alan Turing Institute appointed Jason McEwen
as its first Chief Scientific Officer [29] *(second-hand)*; the date is unverified. A UKRI/EPSRC
mid-term review of the Turing exists as a PDF, but its content was not read [30]. A Turing news page is
titled as setting out a practical agenda on frontier AI risks; its content and date are unknown [28].
RIKEN AIP's news list reports EMNLP 2026 paper acceptances and a Trilateral AI Symposium visit in
November [32]. Stanford HAI's events page lists a 2026-12-14 seminar by Annie Liang [27] *(inferred)*.
Her talk argues that greater reliance on AI raises idea quality up to a point but makes ideas more
similar. <!-- ids: turing-mcewen-cso, turing-ukri-midterm-review, turing-frontier-ai-risks-agenda, utokyo-riken-aip-news-2026-11, stanford-hai-events-dec-2026 -->

**Dataset refresh.** Epoch AI's cyber vulnerabilities dataset page was reportedly updated on
2026-12-11 [15] *(second-hand)*. The content of the update was not visible, so we report no finding. <!-- ids: epoch-cyber-vulnerabilities-data-update -->

**Coverage gaps.** The Meta AI, Microsoft, Sakana AI, MIT CSAIL and CMU Robotics Institute collectors
returned no items. Their official websites could not be reached, and search found no verifiable
in-window primary source. Each collector says this is a gap in collection, not proof of silence. <!-- ids: none (coverage_note in industry-meta-ai.json, industry-microsoft.json, industry-sakana-ai.json, academia-mit-csail.json, academia-cmu-ri.json) -->

---

## 8. This week's divergent views

> ### Is pretraining loss a good speed limit for frontier AI?
>
> **Position A: use loss to pace development.** According to Anthropic's description, OpenAI has
> proposed pacing frontier AI development by pretraining loss [18]. We did not collect any OpenAI page
> on this, so OpenAI's own framing is missing here. <!-- ids: anthropic-kaplan-pacing-frontier-2026-12-04 -->
>
> **Position B: loss alone is not enough.** Anthropic's Jared Kaplan argues that loss misses gains
> from reinforcement learning and can be made to look worse without weakening a model [18]. He warns
> that a loss cap could push labs toward more reinforcement learning, which he says may be riskier.
> Instead, he supports a fixed waiting period before new frontier models are used internally for AI
> R&D. <!-- ids: anthropic-kaplan-pacing-frontier-2026-12-04 -->
>
> **What the evaluator data shows.** METR reports that OpenAI's perplexity data shows a trend break
> that its agent capability measures do not [2][4]. METR offers only a possible explanation. <!-- ids: metr-2026-12-05-trend-break-discrepancies, metr-2026-11-24-pretraining-loss-acceleration -->
>
> We do not pick a winner. Both positions in this box come from one side's account, so the debate is
> not yet fully documented in our sources.

---

## 9. Fun corner

Not everything this week was about risk ratings and cyber ranges. Independent developer Simon
Willison built a small web app that transcribes speech live using Cohere's Transcribe 2 model [33]
*(second-hand)*. According to the search excerpt, he built it with help from an AI coding tool. <!-- ids: wildcard-willison-transcribe2-browser-demo -->

Then came the fun part. An update dated 2026-12-08 reportedly says a quantised version of the model
now runs inside the browser itself, using WebAssembly (a technology that lets fast code run inside web
pages) [33]. A related post that week, "Earshot", covers speech-to-text that stays on your own device
for privacy. It is a modest demo, not a research result, but it is a nice reminder that useful AI can
fit in a browser tab. <!-- ids: wildcard-willison-transcribe2-browser-demo -->

---

## 10. Vocabulary corner

- **pretraining loss** — a number showing how well a model predicts its training text; lower means
  better prediction.
- **reinforcement learning** — training a model by rewarding good results so it repeats successful
  behaviour.
- **monitorability** — how easily people or tools can observe and understand what an AI system is
  doing and why.
- **open-weight model** — an AI model whose trained parameters are published for anyone to download
  and run.
- **prompt injection** — hiding instructions inside content so that an AI agent follows them instead
  of its real task.
- **post-quantum cryptography** — encryption methods designed to stay secure against future quantum
  computers.
- **gag clause** — a contract rule that stops one side from sharing certain information publicly.
- **quantised (model)** — a model stored with less precise numbers, so it becomes smaller and faster
  to run.

---

## 11. References

### Evaluation and safety institutes

1. `metr-2026-12-11-agents-vs-adversaries` — METR Notes, 2026-12-11 —
   https://metr.org/notes/2026-12-11-agents-vs-adversaries/
2. `metr-2026-12-05-trend-break-discrepancies` — METR Notes, 2026-12-05 —
   https://metr.org/notes/2026-12-05-possible-explanation-for-trend-break-discrepancies/
3. `metr-2026-12-01-incident-investigation` — METR Notes, 2026-12-01 —
   https://metr.org/notes/2026-12-01-takeaways-from-practicing-incident-investigation/
4. `metr-2026-11-24-pretraining-loss-acceleration` — METR Blog, 2026-11-24 (reportedly updated 2026-12-04) —
   https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/
5. `aisi-best-practices-2026-12-10` — UK AISI Blog, 2026-12-10 —
   https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices
6. `aisi-kimi-k3-1-cyber-ranges-2026-12-08` — UK AISI Blog, 2026-12-08 —
   https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
7. `aisi-ai-influence-learnings-2026-12-07` — UK AISI Blog, 2026-12-07 —
   https://www.aisi.gov.uk/blog/what-have-we-learnt-about-how-ai-systems-can-influence-people
8. `aisi-monitorability-2026-12-02` — UK AISI Blog (index page; direct post URL not obtained), 2026-12-02 —
   https://www.aisi.gov.uk/blog
9. `aisi-gpt6-astra-zero-energy-2026-12-01` — UK AISI Blog, 2026-12-01 —
   https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date
   (fuller write-up: https://www.aisi.gov.uk/research/cyber-testing-of-gpt-6-2-astra-and-gpt-6-astra)
10. `epoch-ebr-bench-learning-from-practice` — Epoch AI Data Insights, 2026-12-07 —
    https://epoch.ai/data-insights/ebr-bench-learning-from-practice
11. `epoch-open-weight-context-memory` — Epoch AI Data Insights (listing page), 2026-12-10 —
    https://epoch.ai/data-insights
12. `epoch-ai-generated-images-detection` — Epoch AI Data Insights (listing page), 2026-12-03 —
    https://epoch.ai/data-insights
13. `epoch-ai-data-centers-hub` — Epoch AI Data Hub, 2026-12-10 —
    https://epoch.ai/data/ai-data-centers
    (ranking page: https://epoch.ai/graphs/largest-ai-data-centers-by-power-capacity)
14. `epoch-innovationeval-memorization-note` — Epoch AI Publications, note added 2026-12-10 —
    https://epoch.ai/publications/innovationeval
15. `epoch-cyber-vulnerabilities-data-update` — Epoch AI Data Hub, 2026-12-11 —
    https://epoch.ai/data/cve

### Industry leaders

16. `anthropic-risk-report-updates-2026-12-10` — Anthropic Newsroom, 2026-12-10 —
    https://www.anthropic.com/news/risk-report-updates
17. Joint OpenAI–Anthropic statement on cryptography, 2026-12-05 (one story, two copies):
    `anthropic-joint-statement-cryptography-2026-12-05` — Anthropic Newsroom —
    https://www.anthropic.com/news/joint-statement-cryptography ;
    `openai-anthropic-crypto-statement` — OpenAI Blog —
    https://openai.com/index/joint-statement-recent-advances-cryptography/
18. `anthropic-kaplan-pacing-frontier-2026-12-04` — Anthropic Research, 2026-12-04 —
    https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
19. `anthropic-joint-statement-pqc-2026-12-02` — Anthropic Newsroom, 2026-12-02 —
    https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
20. `openai-gpt-6-3-astra` — OpenAI Research (release index), 2026-12-11 —
    https://openai.com/research/index/release/
21. `openai-violence-interventions` — OpenAI Blog, 2026-12-09 —
    https://openai.com/index/violence-interventions-in-chatgpt
22. `openai-water-electricity-ai-use` — OpenAI Blog, 2026-12-09 —
    https://openai.com/index/how-much-water-and-electricity-does-ai-use
23. `openai-mazda-astra-design` — OpenAI Blog, 2026-12-09 —
    https://openai.com/index/mazda-openai-automotive-design-astra
24. `gdm-cellgemma-2026-12` — Google DeepMind Blog (listing page), 2026-12 (day unconfirmed) —
    https://deepmind.google/discover/blog/?page=1
25. `gdm-antigravity-citation-2026-12` — Google DeepMind Blog (listing page), 2026-12 (day unconfirmed) —
    https://deepmind.google/discover/blog/?page=1

### Public research institutions

26. `stanford-benchmark-gag-clauses-2026-12-08` — The Register (coverage of Stanford-affiliated paper), 2026-12-08 —
    https://www.theregister.com/a/5315175
27. `stanford-hai-events-dec-2026` — Stanford HAI Events (live listing, collected 2026-12-12) —
    https://hai.stanford.edu/events
28. `turing-frontier-ai-risks-agenda` — The Alan Turing Institute News, date unknown —
    https://www.turing.ac.uk/news/alan-turing-institute-sets-out-practical-agenda-tackle-frontier-ai-risks
29. `turing-mcewen-cso` — EdTech Innovation Hub, date unknown —
    https://www.edtechinnovationhub.com/news/the-alan-turing-institute-appoints-jason-mcewen-as-its-first-chief-scientific-officer
30. `turing-ukri-midterm-review` — UKRI / EPSRC, ~2026-11-30 (from filename) —
    https://www.ukri.org/wp-content/uploads/2026/11/EPSRC-301126-AlanTuringInstitute-MidTermReview.pdf
31. `utokyo-riken-optical-ai-nakajima-2026-11` — University of Tokyo Press Releases (listing), 2026-11-05 —
    https://www.u-tokyo.ac.jp/focus/en/press/z0508_00471.html
32. `utokyo-riken-aip-news-2026-11` — RIKEN AIP News List, 2026-11-18 —
    https://aip.riken.jp/news-list/?lang=en

### Wildcard

33. `wildcard-willison-transcribe2-browser-demo` — Simon Willison's Weblog, 2026-12-07 —
    https://simonwillison.net/2026/Dec/7/transcribe-2/
    (related "Earshot" post: https://simonwillison.net/2026/Dec/8/earshot/)

---

*Sources for this issue: `runs/2026-12-12/argument-map.json`, `runs/2026-12-12/run-meta.json` and the
collector files under `runs/2026-12-12/collectors/`. No outside knowledge was added.*
