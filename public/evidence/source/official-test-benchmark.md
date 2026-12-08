The ELLIPSE-trained scorers are no longer intended as scorers in themselves. They are building blocks used in research experiments and in one of [the alpha scorers](/evidence/alpha-scorers/). The alpha scorers are not part of the ELLIPSE benchmark.

In the English 1 alpha scorer, one regression uses a text embedding and is trained on ELLIPSE and Write & Improve essays; another regression on the [linguistic features](/evidence/alpha-scorer-features/) is trained on ELLIPSE essays. The [research-rounds archive](/evidence/research-rounds-1-to-16/) reports the late-fusion experiments that led to the alpha scorers.

## Results

The benchmark was run on 28 August 2026.

**Table 1**\
*Scorer results on the 2,567 official ELLIPSE test essays*

| Arm                   | Method      |    QWK |    MAE |   RMSE |  Exact | Adjacent | >=1.0 | Gross >=1.5 | >=2.0 |
| --------------------- | ----------- | -----: | -----: | -----: | -----: | -------: | ----: | ----------: | ----: |
| Hybrid scorer         | component   | 0.7523 | 0.3091 | 0.4467 | 0.4686 |   0.9162 |   215 |           8 |     0 |
| Embeddings            | component   | 0.7507 | 0.3179 | 0.4589 | 0.4620 |   0.9077 |   237 |          14 |     0 |
| Whitebox              | component   | 0.6575 | 0.3757 | 0.5253 | 0.4059 |   0.8601 |   359 |          42 |     3 |
| Embeddings + whitebox | equal       | 0.7295 | 0.3185 | 0.4672 | 0.4768 |   0.8905 |   281 |          11 |     0 |
| Embeddings + whitebox | learned OOF | 0.7481 | 0.3152 | 0.4540 | 0.4616 |   0.9131 |   223 |          13 |     0 |
| Embeddings + hybrid   | equal       | 0.7535 | 0.3097 | 0.4505 | 0.4733 |   0.9108 |   229 |           9 |     0 |
| Embeddings + hybrid   | learned OOF | 0.7523 | 0.3091 | 0.4467 | 0.4686 |   0.9162 |   215 |           8 |     0 |
| Whitebox + hybrid     | equal       | 0.7282 | 0.3167 | 0.4625 | 0.4741 |   0.8960 |   267 |           9 |     0 |
| Whitebox + hybrid     | learned OOF | 0.7477 | 0.3113 | 0.4464 | 0.4612 |   0.9198 |   206 |           9 |     0 |
| Three-way             | equal       | 0.7506 | 0.3093 | 0.4453 | 0.4655 |   0.9190 |   208 |           8 |     0 |
| Three-way             | learned OOF | 0.7506 | 0.3093 | 0.4453 | 0.4655 |   0.9190 |   208 |           8 |     0 |

*Note.* QWK = quadratic weighted Cohen's kappa; MAE = mean absolute error; RMSE = root mean square error. Exact and adjacent agreement are proportions; the error columns count essays. Adjacent agreement means an absolute error of at most 0.5 grade.
