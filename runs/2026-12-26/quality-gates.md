# Quality gates: run 2026-12-26 (2026-W52)

Checked by the Orchestrator with scripts plus a read-through. Nothing was silently fixed.

| Gate | Result |
|---|---|
| 1. Citation integrity | PASS with flags |
| 2. Deduplication | PASS |
| 3. CEFR level | PASS (rough heuristic) |
| 4. Diversity | PASS with flags |

## 1. Citation integrity
- All 56 item ids are cited in the report body, no cited id is unknown, and every reference URL matches a collector file.
- Sentences without an inline id: most section intros, the sources note, the vocabulary definitions, and some framing or caveat sentences (for example "This is OpenAI's own account, and our collector did not look for an outside check"). On a read-through they restate cited items or collector notes.
- Section 11: the FastNet and antidepressant-detection figures are the authors' or MIT's own, but the wording does not say so.
- **Only 10 of 56 items are `primary-confirmed`** (6 Anthropic, 2 Microsoft, 2 GitHub). The other 46 rest on search results. The gate shows that claims trace to collector files, not that those files match the original pages.

## 2. Deduplication
- GPT-Ada (OpenAI, Microsoft, Epoch) and Claude Opus/Sonnet 5.6 (Anthropic, Microsoft, Epoch) were merged in the argument map.
- No source URL repeats from the four previous runs (W48 to W51).
- The AISI preprint overlaps with AISI's December 7 review, covered in W50 and W51. The report says so.

## 3. CEFR level
- Average sentence length is 16.3 words; 25 of 210 sentences exceed 22 words and 3 exceed 30. Words of 12 or more letters make up 1.6%. This is not a validated CEFR measurement.

## 4. Diversity (compared with W48 to W51, read from their open PR branches)
- 25 source domains, against 10 to 14 in each of the previous four runs. The top four domains supply 38% of items, against 48% to 67%.
- OpenAI and Anthropic supply 12 of 56 items (21%).
- UK AISI returned one item, and UTokyo/RIKEN AIP returned only pre-window background items.
- Two of the three wildcard items are by the same author (Ethan Mollick).

## Dates to verify
- Conflicting: Google DeepMind security oversight post (December 21 or 22); Muse Charm (December 3, 18 or 21).
- Exact day unknown: Sakana NEDO selection, LongTail-TTS, Turing ethics paper, both CETaS commentaries, Epoch GPT-Ada page.
- Both Mollick items take their date from a related post, not from the repositories.
- Other dates that come only from search summaries are flagged in the collector `notes`.

## Other notes
- The two CETaS references link to a homepage and an author page because the article URLs were not found.
- Collector agents have no file-writing tool, so the Orchestrator extracted their JSON by script, unedited apart from formatting. The evaluator files use `evaluator-collector` as the collector name.
- All agents in this pipeline are Claude models made by Anthropic, which is also a subject of this report. Anthropic's pages were also the only lab announcements read directly, so its coverage is more detailed.
