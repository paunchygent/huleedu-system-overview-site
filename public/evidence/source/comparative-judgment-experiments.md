Latest reported comparison completed **September 13, 2026**. These experiments
measure whether Gemma selects the essay with the higher human score. They
examine the judgments used to train RankNet.

## Parser-Stabilized Text — September 13, 2026

Gemma compared the same 504 pairs from 396 essays across 18 writing prompts.
The panel covers human scores from 2.0 to 4.0 and deliberately balances score
regions. It does not represent their natural frequency in the corpus.

This experiment is a robustness check with minimal repairs. Both essays in
each pair were given the text prepared for grammatical analysis; that
preparation makes small repairs. A word whose case alone changed is counted as
changed.

| What changed | Count |
| --- | ---: |
| Words changed of all words | 2,895 of 177,457 (1.6 %) |
| Words changed per essay, median | 5 |
| Words changed per essay, 90th percentile | 17 |
| Words changed per essay, maximum | 50 |
| Essays with at least one change | 358 of 396 |
| Capital letter at the start of a sentence | 849 |
| `i` to `I` | 587 |
| Spelling from the learner dictionary | 544 |
| Contraction spelling | 395 |
| Other spelling and confused words | 236 |
| Grammar rules | 275 |

Each arm contains three repetitions in both A/B orders: 3,024 judgments per
arm. All planned observations were usable. The model was Gemma 4 31B through
OpenRouter's DeepInfra FP8 provider profile.

| Arm | Text shown to Gemma | Agreement with the higher human score |
| --- | --- | ---: |
| Full baseline | Original essay text with the full judging instructions | 76.69% |
| Parser-stabilized | Text prepared for grammatical analysis, with the same judging instructions | 75.96% |

## Difference and Uncertainty

| Measure | Result |
| --- | ---: |
| Parser-stabilized minus full baseline | −0.73 percentage points |
| Bootstrap 95% interval | −2.15 to +0.63 percentage points |
| Changed outcomes relative to the baseline | 334 (156 gains, 178 losses) |

| Human-score comparison | Full baseline | Parser-stabilized |
| --- | ---: | ---: |
| 2.0 versus 2.5 | 71.67% | 69.26% |
| 2.5 versus 3.0 | 79.07% | 80.37% |
| 3.0 versus 3.5 | 72.78% | 71.48% |
| 3.5 versus 4.0 | 60.93% | 59.81% |

The judge's agreement with the human order differed by −0.73 percentage
points, with a 95% interval from −2.15 to +0.63 percentage points.

## Experiment Scope

This page reports the completed comparison between `full-baseline` and
`full-baseline-parser-stabilized`. The broader study includes other instruction
and rubric conditions and separate mechanism probes. That experiment task has
been verified and closed; this page covers only the comparison above.

## Sources

Retained record: the parser-stabilized experiment closeout of
September 13, 2026, and the corresponding ELLIPSE CJ experiment synthesis.
The uncertainty estimate uses 2,000 bootstrap resamples, with a complete prompt
group as the resampling unit.

[The official ELLIPSE test benchmark](/evidence/official-test-benchmark/) reports
agreement with human essay scores. [RankNet acquisition and performance](/evidence/ellipse-cj-ranknet-probe/)
reports the existing pair pool and the effect of different pair budgets.
The [comparison of two judges on the same essays](/evidence/two-judge-comparison/)
is reported separately.
