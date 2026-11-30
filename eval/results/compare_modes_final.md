# Persona vs plain guide

Paired comparison on the same held-out questions, matched by exhibit and question id. Source: `eval/results/answers_results_final.json` (run 2026-11-30T04:00:49+00:00, model openai/gpt-oss-120b, 8 passages per question). Correct means grounded, as scored by eval_answers.py.

| | Questions | Persona | Plain guide | Difference (points) | 95% interval (points) | Both correct | Persona only | Plain guide only | Both wrong | Exact McNemar p |
|---|---|---|---|---|---|---|---|---|---|---|
| All | 30 | 0.567 (17) | 0.567 (17) | +0.0 | -8.8 to +8.8 | 16 | 1 | 1 | 12 | 1.00 |
| t-rex | 15 | 0.667 (10) | 0.667 (10) | +0.0 | -17.8 to +17.8 | 9 | 1 | 1 | 4 | 1.00 |
| van-gogh | 15 | 0.467 (7) | 0.467 (7) | +0.0 | -1.4 to +1.4 | 7 | 0 | 0 | 8 | 1.00 |

**Conclusion.** No evidence of a difference (p = 1.00). The modes disagreed on only 2 questions, and even a 2 to 0 split would give p = 0.500, so this sample is too small to show a difference either way. The 95% interval for the gap runs from -8.8 to +8.8 points (persona minus plain guide).

## Questions where the modes disagree

| Exhibit | Question | Persona | Plain guide |
|---|---|---|---|
| t-rex | vst-tr-02: What do you sound like? | wrong | right |
| t-rex | vst-tr-06: What were the species of animals/birds/etc. that were alive during your time? | right | wrong |

## Limitations

- Each mode answered each question once, so run-to-run variation of the model is not measured.
- The test treats questions as independent and uses only the questions where the modes disagree.
- The questions were written by the team, so they may not match what visitors really ask.
