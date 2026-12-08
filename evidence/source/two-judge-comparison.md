Source record: `docs/reference/ref-hule-research-comparison-of-two-comparative-judgment-judges-on-the-same.md` at HuleEdu revision `d708cb786ad893c4250606450ece49dad22caaac`.

Two comparative judgment (CJ) judges judged the same 4,500 pairs of ELLIPSE training essays, drawn from 282 essays: a hosted GPT-5.4 run and Gemma 4 31B QAT Q4_0. The hosted run judged each pair once, in the plan's first-named order, giving 4,500 judgments. Gemma judged each pair in both orders, giving 9,000 judgments. Agreement is measured against the human order, the essays' ELLIPSE overall scores; the 3,304 pairs with a human winner are counted and pairs with equal human scores are left out.

## Agreement with the human order

**Table 1**\
*Agreement with the human order, by judge and human score gap*

| Pairs                         |                          Hosted GPT-5.4 |             Gemma, same order as hosted |                      Gemma, both orders |
| ----------------------------- | --------------------------------------: | --------------------------------------: | --------------------------------------: |
| All pairs with a human winner | 77.69 % (2,567 of 3,304) [76.24, 79.08] | 76.06 % (2,513 of 3,304) [74.57, 77.48] | 75.79 % (5,008 of 6,608) [74.74, 76.80] |
| Score gap 0.5 to under 1      |                68.50 % (1,231 of 1,797) |                67.00 % (1,204 of 1,797) |                66.61 % (2,394 of 3,594) |
| Score gap 1 to under 1.5      |                    83.92 % (830 of 989) |                    82.20 % (813 of 989) |                82.10 % (1,624 of 1,978) |
| Score gap 1.5 or more         |                    97.68 % (506 of 518) |                    95.75 % (496 of 518) |                  95.56 % (990 of 1,036) |

*Note.* Square brackets give 95 % Wilson intervals.

## The two judges on the same pairs

The paired comparison takes the hosted judgment and Gemma's judgment of the same pair in the same order, on the pairs with a human winner.

**Table 2**\
*Paired outcomes on the 3,304 pairs with a human winner*

| Outcome                             | Pairs |
| ----------------------------------- | ----: |
| Hosted (GPT-5.4) right, Gemma wrong |   413 |
| Gemma right, Hosted (GPT-5.4) wrong |   359 |
| Both right                          | 2,154 |
| Both wrong                          |   378 |

The hosted judge was right on 54 more pairs, 1.63 percentage points; an exact two-sided binomial test of 413 against 359 gives p = 0.0564. The two judges named the same winner on 3,328 of the 4,500 pairs, and on 2,532 of the 3,304 with a human winner.

## Scores and rankings

Table 3 compares the calibrated CJ score with the human grades of the 282 essays.

**Table 3**\
*Calibrated CJ score against human grades, 282 essays*

| Measure                                                    |           Hosted GPT-5.4 |       Gemma, both orders | Gemma, same order as hosted |
| ---------------------------------------------------------- | -----------------------: | -----------------------: | --------------------------: |
| Quadratic weighted kappa, cross-fitted                     |                   0.7274 |                   0.6649 |                      0.6481 |
| MAE                                                        |                   0.3121 |                   0.3404 |                      0.3528 |
| RMSE                                                       |                   0.4315 |                   0.4632 |                      0.4736 |
| Exact agreement                                            |                   0.4362 |                   0.4043 |                      0.3830 |
| Adjacent agreement                                         |                   0.9397 |                   0.9184 |                      0.9184 |
| Errors of one grade or more                                |                       17 |                       23 |                          23 |
| Spearman rank correlation                                  |                   0.7682 |                   0.6936 |                      0.6762 |
| Kendall tau-b                                              |                   0.6177 |                   0.5527 |                      0.5371 |
| Score-band movement                                        |                    43.43 |                    48.00 |                       49.46 |
| Quadratic weighted kappa, in sample                        |                   0.7505 |                   0.6882 |                      0.6659 |
| Strongly connected components in the winner-to-loser graph |                        9 |                        3 |                          11 |
| Essays that won every judgment                             |                        0 |                        1 |                           2 |
| Essays that lost every judgment                            |                        1 |                        1 |                           1 |
| First-named essay won                                      | 55.31 % (2,489 of 4,500) | 49.59 % (4,463 of 9,000) |    49.04 % (2,207 of 4,500) |

Gemma's cross-fitted kappa is 0.0625 below the hosted judge's over both orders and 0.0793 below it in the same order. The two judges' essay ranks correlate at Spearman 0.8306.

The hosted column reproduces the figures of the earlier hosted comparison.

## Gemma on these pairs and on its own earlier pairs

On its own earlier training pairs, Gemma agreed with the human order in 82.46 % of judgments over both orders and 82.31 % in the first order, with kappa 0.6970 and 0.6916. On the hosted pairs the same figures are 75.79 %, 76.06 %, 0.6649 and 0.6481. The earlier figures are not recomputed here.
