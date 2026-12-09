Source record: `docs/reference/ref-hule-research-what-research-rounds-1-to-16-tested-and-found-scale-linking.md` at HuleEdu revision `d579c729bebdc584218123336571fb6d729acb6f`.

## What the rounds were for

Rounds 1 to 16 examined whether comparative judgment (CJ) scale linking, donor corpora, text representations and fusion rules could improve English 1 and English 2 essay grade prediction beyond the scorers trained and judged within each course. The early work ranked 27 candidates and answered five questions from the probe results; the later work reproduced and froze the alpha scorers, tested further linked and native recipes on the same held essays, diagnosed the remaining alpha misses and prepared a rated-panel proposal. The fixed held set was 65 English 1 and 82 English 2 essays in the scale-linking rounds. This document reports the archive findings only.

## What the experiments tested

Scale linking addresses a practical shortage: the pool of graded Swedish essays is small. Large public collections of graded essays exist, but they use other scales and rubrics. The experiments ask whether a model judge's comparisons can put them on one scale, so the outside essays can help predict grades.

In comparative judgment (CJ), a model judge compares essays in pairs. An outside essay used as evidence is a donor. A control is the matched comparison used to judge a change. Mean grade error is the average distance between a predicted grade and the reference grade in grade steps; lower values are better.

### Borrowing essays from the other course

The small pool limits the range of essays available for comparison in each course. The question is whether graded writing from the other course can widen that range and improve grade prediction. The tests added or replaced comparison essays with graded writing from the other course. When the other course supplied the comparison essays, error was higher than with same-course references. Using fewer comparisons did not change that ordering.

![A vertical essay scale holds grey course essays with accent-coloured outside essays slotted among them.](/evidence/rounds/fam-1-borrowing-course-essays.svg)

*Graded essays from another course are placed among a course’s own essays to widen the comparison range.*

### Converting grades and adding comparisons

A grade's meaning depends on the collection's scale. The question is whether a conversion rule can make them comparable, and whether added comparisons can separate close levels. The tests converted one collection's scores directly, through an intermediate scale, or with a changed slope, then added comparisons to distinguish close grade steps. The conversion rules produced the same English 1 error, while indirect conversion lowered English 2 error against direct conversion. Added comparisons improved the scorer using converted grades, but original-grade training still gave lower error.

![Arrows map dots on an outside grade scale onto a course grade scale, while two essay cards are paired for comparison.](/evidence/rounds/fam-2-converting-grades-comparisons.svg)

*Essay grades are converted between scales, and extra pairwise comparisons are added to separate close levels.*

### Sharing learning across collections

Collections differ in their scales, rubrics, and writing tasks. The question is whether the model should treat them as one collection or keep some adjustments separate. The tests varied how much the collections shared and whether all essays were placed on one scale. Keeping some adjustments separate lowered English 1 error and raised English 2 error. Treating all collections as one raised error in both courses. When all essays were placed on one scale without adjustment, the combined scorer's final grades did not change.

![Course and outside essay collections feed a shared scale through separate adjustment points above a sharing slider.](/evidence/rounds/fam-3-sharing-across-collections.svg)

*Collections share part of their learning while keeping some adjustments separate rather than pooling everything.*

### Choosing grades for borrowed essays

A converted donor grade carries uncertainty. The question is whether a range of possible grades handles that uncertainty better than one converted grade. The tests gave donors one converted grade or a range of possible grades, and compared original with converted grades on the same essays. A range of grades lowered English 1 error against one converted grade. When the same essays kept their original grades instead, error was lower in both courses.

![Two identical outside essay cards stand beside scales, one carrying a single dot and the other a connected spread of three dots.](/evidence/rounds/fam-4-borrowed-essay-grade-labels.svg)

*A borrowed essay carries either one converted grade or a spread of possible grades.*

### How many outside essays to use, and where

Outside essays bring extra evidence, but they also bring scales and rubrics from another collection. The question is how much influence they should have and whether they should be used for every essay or only lower grades. The tests mixed essays from published collections in different proportions and sent outside examples only to lower English 2 grades. Giving donors full influence increased error, and an early English 1 improvement from mixing collections did not recur. Sending donors to lower grades reduced English 2 error against the matched comparison.

![A cluster of outside essays passes through an amount slider toward the lower end of a course scale.](/evidence/rounds/fam-5-targeting-outside-essays.svg)

*Outside essays are varied in amount and directed toward the lower end of the course scale.*

### Grade cutoffs and turning scores into grades

A grade cutoff is the border between two grades. The question is whether essays near that border need a separate rule, and whether adding donors requires a new way of turning scores into grades. The tests used a separate comparison rule near a cutoff. After adding donors, they also changed or blended the rules that turned numerical scores into grades. At one English 2 cutoff, the linked rule performed the same as the same-course rule. The English 1 blend matched the existing scorer, while the English 2 blends raised error against their controls.

![A horizontal score line crosses a grade cutoff, with a dashed border zone and arrows into lower and higher grade boxes.](/evidence/rounds/fam-6-grade-cutoffs-scores.svg)

*Scores cross grade cutoffs through boundary rules before they are turned into final grades.*

### Combining scores and describing essays numerically

The final scorer combines several numerical signals. The question is whether the combination or the numerical description of the essay is the part that needs changing. The tests swapped individual score components and compared two numerical descriptions of an essay. One compressed the writing into numbers, while the other used a model trained on another collection's grade order. Early swaps changed few English 1 grades and no English 2 grades. Training on another collection's grade order lowered English 2 error compared with the compressed description. That approach also produced more errors of two or more steps than the established scorer.

![An essay splits into two numerical descriptions that feed a signal combiner and then a score scale.](/evidence/rounds/fam-7-combining-score-signals.svg)

*An essay is described in different numerical ways before several signals are combined into a score.*

### Adding judge comparisons

The judge's pairwise choices are evidence separate from final grades. The question is whether adding more pairwise choices, or choosing them more carefully, improves training. The tests added judge choices to training and varied the number of comparisons. Adding judge choices aimed at selected pairs raised error. More comparisons left English 1 unchanged and raised English 2 error.

![Three essay pairs with chosen winners feed arrows into a shared scale.](/evidence/rounds/fam-8-adding-judge-comparisons.svg)

*A judge’s choices between essay pairs are added as training evidence for the shared scale.*

## What the results show

Some controls remove donors. Others keep the same essays but use original rather than converted grades. The numbers in the table are mean grade error.

| Matched control comparison | Changed | Control |
| --- | ---: | ---: |
| English 2 conversion through an intermediate scale | .427 | .439 with direct conversion |
| English 1 donors given a range of grades instead of a single converted grade | .523 | .985 with a single grade |
| English 2 earlier conversion on the same essays | .2805 | .3659 with original grades |

In the last row, the earlier conversion lowered error without changing the count of errors of two or more grade steps. A later test using converted grades lowered error against its original-grade control, but not against the established scorer. More comparisons left the tested English 1 scorer unchanged and increased English 2 error when the grade cutoffs were not changed.

The table asks whether a range of donor grades beats one converted grade, while the first figure compares the same range with original grades. In English 1, the range has lower error in the first comparison and higher error in the second.

The first figure shows limited sharing helping English 1, lower-grade targeting helping English 2, donor grade ranges hurting both courses, and the revised conversion improving on the earlier conversion.

![Seven paired rows compare mean grade error. Limited sharing has lower error than its matched comparison in English 1 and higher error in English 2. A range of donor grades has higher error in both courses, especially English 2. Targeted lower grades in English 2 have lower error than their comparison. The revised scale conversion has lower error than the conversion before the refit in both courses.](/evidence/rounds/fig-matched-grade-error.svg)

*Solid circles mark the changed method. Open circles mark the matched comparison, and each line joins one pair. In the first five rows, the comparison uses original grades in the receiving course. In the final two rows, it uses the earlier conversion.*

In the second figure, look for all three English 2 points left of zero, with only the earlier conversion interval lying fully below zero.

![Three English 2 comparisons are shown. The Write & Improve point lies below zero, and its interval crosses zero. The Round 13 converted-grade comparison also has lower error than original grades, with an interval ending at zero. The earlier conversion check has lower error than original grades, and its whole interval lies below zero.](/evidence/rounds/fig-grade-error-differences.svg)

*Points mark differences from the corresponding control. Bars mark intervals, and negative values mean lower error. The first row uses training on ELLIPSE alone as its control. The other two rows compare converted grades with original grades.*

Human judges have linked writing scales and test years. Model work has calibrated scores within one rubric and linked screening waves that used the same rubric traits. Published work has not linked collections with different scales and rubrics through a model judge.

| Published comparison | Reported result |
| --- | --- |
| [ELLIPSE within-collection rubric calibration with comparative judgment](https://doi.org/10.2139/ssrn.7549240) | Quadratic weighted kappa .552 for comparative judgment versus .526 for direct scoring, using the same 20 human-scored references |
| [ELLIPSE adaptive pairing for comparative judgment](https://ssrn.com/abstract=7681477) | Pearson correlation roughly .63–.65 across the reported 16-comparisons-per-essay and dense conditions |
| [School-writing screening with model-scaled comparisons](https://doi.org/10.35542/osf.io/4k9r8_v2) | Correlation .67 for Gemma 4 31B |

## Choosing donor essays by assignment fit

Two independent labelers rated assignment fit before donor essays were used.
Each used the writing prompt, typical lengths, and up to three sample essays spanning lower, middle and upper performance.
They judged what the assignment asked for and the writing it elicited against course examples, without seeing donor origin, grades, or the other labeler's ratings.
Genre and task mode, topic level, length, structure, and thinking and language demand were scored 0–2 against each course.
The five scores yielded 0–10 per course and labeler, and the two labelers' totals were averaged.
Each assignment was also classified as English 1 type, English 2 type, or other.

The labelers chose the same type for 103 of 110 assignments.
Their total fit ratings were within one point for 101 of 110 assignments in English 2 and 91 of 110 in English 1.

Round 4 and Round 7 use matched random controls, while Round 17 uses a low-fit control.
In Round 17, donor share is the fraction of eight same-course comparisons replaced with donor comparisons.
Table differences are fit-selected minus random in Round 7 and high-fit minus low-fit in Round 17.

| Run/course | Donor share | Fit-selected error | Random or low-fit error | No-donor error | Difference [interval] |
| --- | ---: | ---: | ---: | ---: | ---: |
| Round 4, English 1 (fit ≥7, upper references) | 4/12 | .636 | .523 | .364 | — |
| Round 4, English 2 (fit ≥9, upper references) | ~1% | .415 | .414 | .415 | — |
| Round 4, English 2 (fit ≥8, upper references) | ~1% | .402 | .414 | .415 | — |
| Round 7, English 1 (fit ≥9, text representation) | — | .369 | .468 | .369 | −.098 [−.169, −.036] |
| Round 7, English 2 (fit ≥9, text representation) | — | .634 | .545 | .427 | — |
| Round 17, English 1 (fit ≥8 vs ≤5) | 12.5% | .673 | .653 | .612 | +.020 [−.087, +.118] |
| Round 17, English 1 (same thresholds) | 25% | .660 | .723 | .638 | −.064 [−.282, +.146] |

In ELLIPSE training, 175 essays at fit ≥9 or 252 at fit ≥8, both against English 2, were added to 3,170 essays, and error fell among highest-scoring essays.
Fit-selected donors gave no advantage over the same number randomly selected there, and a matched random draw reproduced the fit ≥8 improvement in English 2 Round 4.
English 1 fit selection gave lower error than random in Round 7 and tied no donors, while the high–low contrast reversed direction at the larger Round 17 donor share.

## Placement of upper PERSUADE and Write & Improve essays

A scout run on 5 December 2026, before the rounds reported above, tested whether the model judge places upper PERSUADE and Write & Improve essays above the top ELLIPSE reference. It took 12 essays per level, 84 in all, and the judge decided 1,176 pairs once each, with 5 ties.

The top ELLIPSE reference is at 1.58 on the fitted scale. PERSUADE levels 4, 5 and 6 are at 1.24, 5.45 and 7.86; the 2.5th percentile of level 6 over 4,000 bootstrap replicates is 6.40. Write & Improve B2, C1, C1+ and C2 are at −0.77, 3.94, 5.07 and 6.41; the 2.5th percentile of C2 is 5.05. Both corpora keep their native order.

## Alpha scorer misses

The current research recipes miss 40 of 147 placed essays: 16 of 65 in English 1 and 24 of 82 in English 2. All 40 misses are one grade step; there is no error of two or more steps.

On 37 of the 40 misses, comparative judgment and embeddings both lean toward the wrong letter relative to the same-grade complement. By course this is 14 of 16 English 1 misses and 23 of 24 English 2 misses. The two sources agree in the wrong direction; the miss does not come from one extreme source.

Other counted patterns are narrow. In English 1, the whitebox score itself leans toward the miss on 12 of 16 misses, and all three scores lean that way on 10 of 16. In English 2, the diagnostic whitebox leans in the wrong direction alongside comparative judgment and embeddings on 22 of 24 misses, although it has no weight in the joint recipe. English 1 misses 6 of 23 cases above the embedding token cap and 10 of 42 at or below it; English 2 misses 6 of 35 above and 18 of 47 at or below. In English 2, 15 of 24 misses come from three families with opposing directions, and 9 of 17 recorded C grades are missed, six toward D and three toward B.

## Grade boundaries

Round 16 tabulates the crossed boundaries of the alpha v001 one-step misses as follows.

| Course                                  | F/E | E/D | D/C | C/B | B/A |
| --------------------------------------- | --: | --: | --: | --: | --: |
| English 1 |   4 |   3 |   3 |   1 |   5 |
| English 2 |   4 |   5 |   8 |   4 |   3 |

By true grade, the one-step archived errors were 2/8, 4/16, 2/9, 3/14, 2/8 and 3/10 for F, E, D, C, B and A in English 1, and 2/10, 5/20, 4/14, 9/17, 3/8 and 1/13 in English 2; the report warns that these grade-specific counts are small and selection-enriched.

## What is not independently confirmed

The same 147 selected panel exemplars are reused and repeatedly inspected across the rounds, so no result is an independent confirmation: they are not independent replications, prospective test cases, new students or a random sample. Round 13 adds that all scorer comparisons reuse held families and that the comparison signal is not causal teacher-grade signal.

## The Round 16 proposal

The proposal is an English 2-first calibration pilot of 72 authentic essays across four verified existing assignment families, with six course-qualified raters and three independent marks per new essay. It chooses independent criterion-based marking, not a full comparative-judgment exercise or formal national standard setting. If English 1 is commissioned, the same design would run separately, prioritizing F/E and B/A.

Within each family, the design allocates 4 scripts near each of two priority cuts, 6 scripts around the other three cuts, and 4 clear benchmark or bridge scripts, for 18 distinct scripts per family and 72 across four families. Every reader rates nine essays per family; there are 12 common controls per course and two hidden repeat readings per reader.

The pilot can estimate agreement, stable brackets and transport failure modes; it is not powered to certify a course-wide accuracy increment. The report gives an optimistic standard error of .707 for 8 scripts versus .500 for 16 scripts in cut location before slope, graph, rater and family error. If only three families or about 9–10 scripts per family are accessible, the smaller design is to be called a diagnostic, not 72-script calibration.

The planned workload is 216 fresh marks, 72 shared-control marks and 12 hidden repeat marks, or 300 reading events and 50 per rater, excluding training and adjudication; up to 48 additional reading events are a planning allowance for disputed cases. At a scenario of 6–10 minutes per event, 300 events are 30–50 reader-hours; for 72 scripts, the reference workload is 684–720 human decisions compared with 300 standard/QA reading events of different duration.

The proposal is not commissioned: the report is a research proposal, not authority to begin rating or change a scorer, and its targets are not a request to commission either course now. No new comparisons, panel readings, adopted fits, catalog edits or deployments were performed.

## Why the earlier hybrid scorer was retired

The earlier hybrid scorer was retired because it is harder to combine with CJ. It also fuses in one model what is better kept separate for late-fusion experiments, including the experiments that led to the alpha scorers. Parts that should not depend on each other are kept decoupled.
