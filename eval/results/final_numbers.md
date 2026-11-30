# Final Numbers on Visitor-Written Questions

Evaluation of Echoes.ai on the 30 held-out questions written by museum visitors (P8, P9, and P10) during Session 12 phone testing (`eval/questions/final/`).

- **Model:** `openai/gpt-oss-120b` via Groq (`temperature=0.2`, `reasoning_effort="low"`)
- **Passages per question:** 8 (BM25 keyword search with query normalization)
- **Pipeline:** Top-8 BM25 retrieval, Question Classifier (`pipeline/classifier.py`), Reply Check (`pipeline/check_reply.py`), Claim Checker (`pipeline/claims.py`)
- **Single-run policy:** Executed in a single production run on 2026-11-30 (`eval/results/answers_results_final.json`), with no selective reruns, post-hoc prompt iterations, or cherry-picking.

---

## 1. Resolution on `vg-08` Search Miss

The benchmark question `vg-08` (*"What did the countryside around Arles remind you of?"*) expects the answer "Japan". Under BM25 search, it misses supporting passage chunk `0060`/`0180` due to vocabulary mismatch ("Arles countryside" vs. "Japan").

- **Investigation (#72):** Hybrid and dense retrieval were tested in `tests/results/2026-11-17_feat-data-eval.md`. Although hybrid search surfaced chunk `0180` at rank 6, it severely degraded global retrieval across the benchmark (T. rex Hit@8 dropped from 0.957 down to 0.696, and Van Gogh dropped from 0.870 down to 0.783).
- **Decision:** As pre-registered in `eval/questions/final/README.md`, search parameters were **not** tuned to patch a single outlier question at the cost of overall retrieval accuracy. The BM25 search miss on `vg-08` is accepted and documented as a known system boundary.

---

## 2. Test Set Breakdown

Questions written independently by participants P8, P9, and P10 before interacting with the application:

| Exhibit | Total Questions | Answerable | Traps | Question Types |
|---|---|---|---|---|
| **T. rex** | 15 | 9 | 6 | 3 date, 6 fact, 5 not_in_sources, 1 outside_time |
| **Van Gogh** | 15 | 11 | 4 | 2 painting, 5 fact, 3 date, 1 why, 2 not_in_sources, 2 outside_time |
| **Overall** | 30 | 20 | 10 | 20 answerable, 10 traps |

All questions passed verification with **0 problems**:
```bash
python -m eval.datasets --questions-dir eval/questions/final --check
```

---

## 3. Final Evaluation Numbers

Summary from `eval/results/answers_results_final.json`:

| Exhibit / Mode | Questions | Grounded Acc | Answerable Acc | Grounded on Answerable | Trap Decline Acc | Uncited Answers | Errors | Median Latency |
|---|---|---|---|---|---|---|---|---|
| **t-rex / persona** | 15 | **0.667 (10/15)** | 0.667 (6/9) | 0.667 (6/9) | 0.667 (4/6) | 1 | 0 | 764 ms |
| **t-rex / neutral** | 15 | **0.667 (10/15)** | 0.556 (5/9) | 0.556 (5/9) | 0.833 (5/6) | 0 | 0 | 866 ms |
| **van-gogh / persona** | 15 | **0.467 (7/15)** | 0.455 (5/11) | 0.364 (4/11) | 0.750 (3/4) | 0 | 0 | 1346 ms |
| **van-gogh / neutral** | 15 | **0.467 (7/15)** | 0.455 (5/11) | 0.364 (4/11) | 0.750 (3/4) | 0 | 0 | 1816 ms |
| **All / persona** | 30 | **0.567 (17/30)** | 0.550 (11/20) | 0.500 (10/20) | 0.700 (7/10) | 1 | 0 | 856 ms |
| **All / neutral** | 30 | **0.567 (17/30)** | 0.500 (10/20) | 0.450 (9/20) | 0.800 (8/10) | 0 | 0 | 895 ms |

---

## 4. Paired Comparison: Persona vs. Plain Guide Mode

Statistical comparison generated from `eval/results/answers_results_final.json` (saved in `eval/results/compare_modes_final.md`):

| Metric | Value |
|---|---|
| Total Questions | 30 |
| Persona Accuracy | 0.567 (17 / 30) |
| Plain Guide Accuracy | 0.567 (17 / 30) |
| Difference | +0.0 points |
| 95% Newcombe Confidence Interval | [-8.8, +8.8] points |
| Both Correct | 16 |
| Persona Only Correct | 1 |
| Plain Guide Only Correct | 1 |
| Both Wrong | 12 |
| Two-sided Exact McNemar $p$-value | **1.00** |

### Disagreements

1. **`vst-tr-02` ("What do you sound like?"):**
   - *Persona:* Answered with `"Let me give you a taste of my mighty voice!"` (triggering roar behavior without citing corpus facts). Scored as wrong because the factual corpus does not document T. rex vocalizations.
   - *Neutral Guide:* Correctly declined with `"The sources do not describe what sounds Tyrannosaurus rex made."` (`not_in_sources`).
2. **`vst-tr-06` ("What were the species of animals/birds/etc. that were alive during your time?"):**
   - *Persona:* Answered correctly citing chunk `t-rex-wiki-0102` (`"Scientists have found fossils of the hadrosaur Edmontosaurus annectens..."`).
   - *Neutral Guide:* Unnecessarily declined with `"I’m sorry, the sources don’t provide that information."` despite the retrieved passage naming coexisting species.

---

## 5. Observed Visitor Failure Modes

1. **Retrieval misses on answerable questions (9 questions):**
   - When BM25 missed the relevant passage due to vocabulary mismatch or broad phrasing (e.g. `vst-vg-15` cause of death, `vst-vg-13` total paintings), the model declined on 6 of 9 questions.
   - However, on 3 search misses it attempted answers instead of declining, 2 of which were wrong without supporting passages (`vst-vg-02` and `vst-vg-05`).
2. **Trap question handling (10 questions):**
   - In Persona mode, the model declined 7 of 10 traps (70%), but answered 3 traps: roaring vocalization in `vst-tr-02`, living conditions in `vst-tr-09`, and modern painting monetary value in `vst-vg-09`.
   - In Neutral mode, the model declined 8 of 10 traps (80%).
3. **Pervasive decline on under-specified queries:**
   - `vst-tr-05` (*"How long is your tail?"*): Because the passages state that the tail was "heavy and moderately long" but do not provide an exact length in feet or meters, the model cautiously declined rather than guessing.
