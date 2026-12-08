Source record: `docs/reference/ref-hule-research-alpha-scorer-results-english-1-and-english-2-v002.md` at HuleEdu revision `b06d9051c8d2535af3b888a2b25be96e98bae8f0`.

## Composition

Two alpha scorers, one for each course, assign grades on the six-step F–A scale to essays from English 1 and English 2. The English 1 scorer is v001; the English 2 scorer is v002, adopted as its alpha scorer on 8 December 2026.

The English 1 scorer combines three sources of evidence: the essay’s position on a comparative judgment (CJ) scale, a 768-dimensional text embedding (DeBERTa v3 base, mean of the last four layers, 512-token limit), and 27 prompt-independent linguistic features. One ridge regression uses the embedding to produce an embedding score; another uses the linguistic features to produce a feature score. The embedding regression is trained on 5,443 ELLIPSE essays and 1,000 Write & Improve essays, with equal total weight given to each corpus; the feature regression is trained on the 5,443 ELLIPSE essays. The embedding score, feature score, and CJ position are combined linearly using non-negative weights, and five cut points on the combined score determine the assigned grade.

The English 2 scorer combines two sources of evidence: the CJ position and the same type of text embedding; no linguistic features are used. A logistic regression applied to the embedding produces an expected grade. For each scored essay, every graded reference essay receives a Gaussian kernel weight based on its distance from the scored essay in the plane defined by standardized CJ position and standardized expected grade. The assigned grade is the weighted median of the reference essays’ grades.

The English 2 scorer v002 is v001 refitted on 82 rows for 82 essays, not 83 rows for the same 82: one essay had been entered from two printings.

## Evaluation

The evaluation holds out one assignment at a time. In each fold, the combination weights and cut points (English 1) and the logistic regression and reference essays (English 2) are obtained from the essays in the remaining assignments of the same course; the essays in the held-out assignment are then graded. In five of the seven English 1 folds, the linguistic-feature score received zero weight.

## Agreement with panel grades

Table 1 reports the agreement between scorer grades and panel grades across all held-out essays in each course. Exact agreement was 75.4% for English 1 and 70.7% for English 2. All remaining scorer–panel differences were one grade step, with no differences of two or more steps.

**Table 1**\
*Agreement between alpha scorer grades (English 1 v001, English 2 v002) and panel grades, by course*

| Measure                             | English 1 | English 2 |
| ----------------------------------- | --------: | --------: |
| Essays, *n*                         |        65 |        82 |
| Assignments, *n*                    |         7 |         8 |
| Exact agreement, *n* (%)            | 49 (75.4) | 58 (70.7) |
| One-step error, *n* (%)             | 16 (24.6) | 24 (29.3) |
| Error of two or more steps, *n* (%) |   0 (0.0) |   0 (0.0) |
| MAE                                 |     0.246 |     0.293 |
| RMSE                                |     0.496 |     0.541 |
| κ<sub>w</sub>, quadratic            |      .953 |      .945 |
| κ<sub>w</sub>, linear               |      .866 |      .841 |

*Note.* MAE = mean absolute error; RMSE = root mean square error; κ<sub>w</sub> = Cohen’s weighted kappa. Errors are measured in grade steps on the scale F, E, D, C, B, A (coded 0–5), where one step is the distance between two adjacent grades. For the agreement and error rows, percentages are shown in parentheses and calculated out of all essays in each course.

The English 1 column is the v001 result. No English 2 figure in Table 1 differs from v001.

## Limits

Across both courses, the evaluated essays are panel exemplars from national exam assignments, each with a recorded grade on the F–A scale. Because these are selected exemplars rather than a random sample of students, the results characterize agreement for these exemplars and assignments rather than estimating agreement in a wider student population.

The source files do not record who assigned the panel grades or by what procedure.
