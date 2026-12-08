Source record: `docs/reference/ref-hule-research-comparison-of-two-comparative-judgment-judges-on-the-same.md` at HuleEdu revision `dedf02ffaf9bc551f9d1cfb44a17748bb1e37bb5`.

## Purpose and runs

This reference records the already-run comparison of two comparative judgment (CJ) judges on the same ELLIPSE training pairs.

The two judges are the hosted GPT-5.4 training run and Gemma 4 31B QAT Q4_0.

The source labels the hosted side `Hosted (GPT-5.4)` and the Gemma side `Gemma` in its comparison columns.

The hosted run judged all 4,500 unordered pairs in the local plan, each in the plan's first-named order.

The hosted run has 4,500 judgments, one order per pair.

Gemma judged each pair in both orders, for 9,000 judgments.

The human order is `Overall`; pairs with equal human scores are left out of the agreement figures.

## Agreement with the human order

The side-by-side source table labels its columns `Hosted (GPT-5.4)`, `Gemma, all 9,000 judgments` and `Gemma, hosted orientation (one order)`.

On the 3,304 pairs with a human winner, agreement with the human order was 77.69 % (2,567 of 3,304) for Hosted (GPT-5.4) and 76.06 % (2,513 of 3,304) for Gemma in the hosted orientation.

The 95 % Wilson interval was 76.24 to 79.08 for Hosted (GPT-5.4) and 74.57 to 77.48 for Gemma in the hosted orientation.

For Gemma over all 9,000 judgments, agreement with the human order was 75.79 % (5,008 of 6,608), with a 95 % Wilson interval of 74.74 to 76.80.

By human score gap, Hosted (GPT-5.4) agreement was 68.50 % (1,231 of 1,797) for a gap of 0.5 up to 1, 83.92 % (830 of 989) for a gap of 1 up to 1.5 and 97.68 % (506 of 518) for a gap of 1.5 or more.

By the same human score gaps, Gemma in the hosted orientation agreed in 67.00 % (1,204 of 1,797), 82.20 % (813 of 989) and 95.75 % (496 of 518) of the cases.

By the same human score gaps, Gemma over all judgments agreed in 66.61 % (2,394 of 3,594), 82.10 % (1,624 of 1,978) and 95.56 % (990 of 1,036) of the cases.

## Paired comparison

The paired comparison uses the hosted order and Gemma's hosted-orientation judgment of the same pair, restricted to pairs with a human winner.

| Outcome or test                                       | Pairs or p value |
| ----------------------------------------------------- | ---------------: |
| Hosted (GPT-5.4) right, Gemma wrong                   |              413 |
| Gemma right, Hosted (GPT-5.4) wrong                   |              359 |
| Both right                                            |            2,154 |
| Both wrong                                            |              378 |
| Exact two-sided p (binomial 413 against 359, p = 0.5) |           0.0564 |

The difference of 54 pairs, 1.63 percentage points, is not significant at the 0.05 level in this test.

The two judges named the same winner on 3,328 of 4,500 pairs, and on 2,532 of the 3,304 pairs with a human winner.

## Score and ranking results

For the calibrated CJ score against human grades on the 282 training essays, cross-fitted quadratic weighted kappa was 0.7274 for Hosted (GPT-5.4), 0.6649 for Gemma over all judgments and 0.6481 for Gemma in the hosted orientation.

The MAE and RMSE of that score were 0.3121 and 0.4315 for Hosted (GPT-5.4), 0.3404 and 0.4632 for Gemma over all judgments, and 0.3528 and 0.4736 for Gemma in the hosted orientation.

Exact and adjacent agreement of that score were 0.4362 and 0.9397 for Hosted (GPT-5.4), 0.4043 and 0.9184 for Gemma over all judgments, and 0.3830 and 0.9184 for Gemma in the hosted orientation.

There were 17 errors of one grade or more for Hosted (GPT-5.4), 23 for Gemma over all judgments and 23 for Gemma in the hosted orientation.

Spearman rank correlation was 0.7682 for Hosted (GPT-5.4), 0.6936 for Gemma over all judgments and 0.6762 for Gemma in the hosted orientation.

Kendall tau-b was 0.6177 for Hosted (GPT-5.4), 0.5527 for Gemma over all judgments and 0.5371 for Gemma in the hosted orientation.

Score-band movement was 43.43 for Hosted (GPT-5.4), 48.00 for Gemma over all judgments and 49.46 for Gemma in the hosted orientation.

Quadratic weighted kappa of the post-run diagnostics projection, in sample, was 0.7505 for Hosted (GPT-5.4), 0.6882 for Gemma over all judgments and 0.6659 for Gemma in the hosted orientation.

The winner-to-loser graph had 9 strongly connected components for Hosted (GPT-5.4), with component sizes beginning 254, 15, 5, 3, 1, 1; 3 for Gemma over all judgments, with sizes 280, 1, 1; and 11 for Gemma in the hosted orientation, with component sizes beginning 272, 1, 1, 1, 1, 1.

For Hosted (GPT-5.4), 0 essays won every judgment and 1 essay lost every judgment; for Gemma over all judgments, the counts were 1 and 1; for Gemma in the hosted orientation, they were 2 and 1.

The first-named essay won 55.31 % (2,489 of 4,500) of Hosted (GPT-5.4) judgments, 49.59 % (4,463 of 9,000) of all Gemma judgments and 49.04 % (2,207 of 4,500) of Gemma judgments in the hosted orientation.

The hosted column reproduces figures of the earlier hosted comparison: 77.69 %, 0.7274, MAE 0.3121, tau 0.6177 and 17 errors; the hosted test figure reproduces 0.7537.

Refitting the journal rows reproduces the recorded Gemma ranks in both the all-judgments and one-order views, and Gemma and hosted ranks correlate at Spearman 0.8306 over all judgments.

Quadratic weighted kappa is 0.0625 below the hosted 0.7274 over all judgments and 0.0793 below it in the one-order view.

Against Gemma's own earlier training pairs, not recomputed in this source, the same judge scored agreement of 82.46 % over all judgments and 82.31 % in the first order, and kappa of 0.6970 and 0.6916; on the hosted pairs the corresponding figures are 75.79 %, 76.06 %, 0.6649 and 0.6481.

No pair was judged by only one run.

Gap-mix standardisation changes nothing because the two runs have the same pairs; the decisive-pair gap mix is 54.4 %, 29.9 % and 15.7 %.

The source also reports agreement by list position.

## Limits

No significance test of the quadratic weighted kappa difference was run.

No test of difference between list positions was run.

Position and essay identity were not separated by a per-essay control.

The source states that win share per position is not a measure of position bias on its own because win share depends on essay quality and the plan was not balanced for that.
