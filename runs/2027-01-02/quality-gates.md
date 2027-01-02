# Quality gates: run 2027-01-02 (2026-W53)

Checked by the Orchestrator with scripts plus a read-through.

| Gate | Result |
|---|---|
| 1. Citation integrity | PASS with flags |
| 2. Deduplication | PASS with flags |
| 3. CEFR level | PASS (rough heuristic) |
| 4. Diversity | PASS with flags |

## 1. Citation integrity
- All 36 item ids are cited in the body, no cited id is unknown, and every item's source URL is in the reference list.
- Citations are mostly per paragraph, not per sentence. Some section intros and framing sentences have no id.
- **Only 8 of 36 items are `primary-confirmed`** (5 Anthropic, 2 Microsoft, 1 GitHub). 26 rest on search results and 2 on secondary sources. This gate shows that claims trace to collector files, not that those files match the original pages.
- The lead story (Google model code theft) was not read on Google's blog, in the SEC filing, or in any press article.

## 2. Deduplication
- One item was removed: the December 23 Gemini Helium cybersecurity update, already reported in W52.
- Two OpenAI items share the ChatGPT release-notes URL with a W48 item, but report different entries.
- Microsoft's December 30 security post partly recaps its December 23 research, which W52 covered. Only the Storm-3429 part is reported here.

## 3. CEFR level
- Average sentence length is 15.0 words; 18 of 185 sentences exceed 22 words and none exceeds 30. Words of 12 or more letters make up 0.7%. This is not a validated CEFR measurement.
- The body is about 2,700 words, longer than the 1,500 to 2,200 requested for a quiet week.

## 4. Diversity (compared with W49 to W52, read from their open PR branches)
- 21 source domains, against 10 to 25 in the previous four runs. The top four domains supply 33% of items, against 38% to 67%.
- OpenAI and Anthropic supply 11 of 36 items (31%), up from 21% in W52. Anthropic alone has 6.
- METR, UK AISI and Meta AI returned nothing. The one evaluator item is a pre-window Epoch AI estimate, so there is almost no independent evaluator view this week.
- Two of the three wildcard items link to the same blog (Simon Willison).

## Timeliness and dates
- 12 of 36 items are dated inside December 26 to January 2; 20 are earlier and 4 have no confirmed date.
- Dates to verify: both Anthropic help-center notices (no date shown on the page), the Google post (from press accounts), OpenAI financial services (December 11 or 22), and the Turing-affiliated preprint.

## Other notes
- Orchestrator edit to the report: at the reporting agent's request, executive summary bullet 2 was corrected. It had said the device check "collected more than its fraud test needed"; the source says the code was broader than needed.
- Collector agents have no file-writing tool, so the Orchestrator saved their JSON by script. Follow-up calls were merged into the Anthropic and Google DeepMind files, and the fuller Google breach item replaced the first version.
- All agents in this pipeline are Claude models made by Anthropic, which is a subject of two of the main stories. The report discloses this.
