# Quality gates — run 2026-12-19 (2026-W51)

Collection timestamp: 2026-12-19T00:04Z. Checks run by the Orchestrator per CLAUDE.md §7.
Nothing was silently fixed; results are reported as found.

| Gate | Result | Detail |
|---|---|---|
| 1. Citation integrity | PASS (with flag) | All 37 collector item ids are cited in the report; 0 cited ids are missing from collector files. 25 of 64 body paragraphs carry no inline item id: these are the "How to read" box, coverage/caveat bullets (sourced from collector `coverage_note` fields and run metadata), theme intro paragraphs that summarize the cited paragraphs below them, the "Why both can be true" framing, the Fun-corner note, and the vocabulary list. A reviewer should confirm the theme intros add no new claims. |
| 2. Deduplication | PASS (with flag) | GPT-6.3 Astra appears in both `openai-gpt-6-3-astra-secondary` and `epoch-gpt63-astra-eci`; the report merges them into one paragraph. Their release dates differ (Dec 11 vs ~Dec 12, unconfirmed). Four Epoch items share the generic URL `https://epoch.ai/latest` — distinct stories, but they cannot be told apart by URL. |
| 3. CEFR level | PASS | 276 sentences, average 13.2 words, 2 sentences over 30 words, long-word (≥11 letters) ratio 2.4%. Within the B2–C1 target. |
| 4. Diversity | FLAG | Four domains (anthropic.com, epoch.ai, metr.org, aisi.gov.uk) supply 23 of 37 items (~62%). Evaluators supply 17 of 37. Academia contributes 5 items, all secondary-source governance/event news; MIT CSAIL, CMU RI and UTokyo/RIKEN AIP returned zero items. UTokyo/RIKEN AIP has been empty for 3 tracked runs in a row. Compared with W33 and W35 (only 2 prior runs exist, not 4). |

## Other issues for the reviewer
- **Network egress is still blocked** for nearly all source domains (third run in a row). Only 3 of 37 items are `primary-confirmed`; most rely on search-engine snippets.
- **12 items fall before the collection window**, and 8 have unknown or unverified dates. The report labels them *(background)* or "date unknown".
- **Conflicting figures kept side by side**: Epoch ECI 175 (model page) vs 172 (benchmark-quality piece); Meta Muse Ember pricing ($0.07/$0.35 per OpenTools vs $0.10/$0.50 on Meta's developer page for the original Ember).
- **Collector outputs were saved by the Orchestrator**, because collector agents have no file-write tool. The JSON was saved verbatim except for one change: a sentence saying "collector could not write files" was dropped from the top-level `notes` of `industry-anthropic.json`. Two collectors (`industry-openai.json`, `industry-sakana-ai.json`) add top-level fields beyond the §5.1 schema (`notes`, `collection_timestamp`). One item, `openai-gpt-6-3-astra-secondary`, has `published_date: null`.
- **Gap**: no reports exist for 2026-W36 to 2026-W50.
