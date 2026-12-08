Source record: `docs/reference/ref-hule-research-the-27-linguistic-features-of-the-english-1-alpha-scorer.md` at HuleEdu revision `b06d9051c8d2535af3b888a2b25be96e98bae8f0`.

The [English 1 alpha scorer (v001)](/evidence/alpha-scorers/) uses 27 prompt-independent linguistic features as one of its three sources; a ridge regression on these features, trained on 5,443 ELLIPSE essays, gives the feature score. The English 2 alpha scorer uses no linguistic features.

This record lists the 27 features in their stored order and gives each a plain one-line description. It defines the scorer input only; it does not evaluate the features.

## The features

| # | Feature | Plain description |
| --: | --- | --- |
| 1 | `grammar_errors_per_100_words` | Grammar errors in the final automated count of writing errors, per 100 words. |
| 2 | `non_core_spelling_issues_per_100_words` | Spelling corrections proposed by the LanguageTool writing checker and applied in the analyzed text, per 100 words. |
| 3 | `core_l2_spelling_issues_per_100_words` | Applied spelling corrections from the second-language spelling dictionary, per 100 words, where an ordinary English spellchecker did not give the same single best correction. |
| 4 | `punctuation_errors_per_100_words` | Punctuation errors in the final automated count of writing errors, per 100 words. |
| 5 | `smog` | A readability score estimating the years of education a reader needs to understand the parsed essay text. |
| 6 | `coleman_liau` | A readability index estimating a school-grade level from sentence and word length in the parsed essay text. |
| 7 | `ari` | A readability index estimating a school-grade level from characters per word and words per sentence. |
| 8 | `avg_sentence_length` | The mean number of words per sentence. |
| 9 | `ttr` | The type-token ratio: distinct lowercased word forms divided by all words. |
| 10 | `word_count` | The number of word tokens, excluding spaces and punctuation. |
| 11 | `avg_word_length` | The mean number of characters per word. |
| 12 | `parse_tree_depth` | The average, across sentences, of each sentence's maximum dependency depth. |
| 13 | `passive_ratio` | Passive auxiliary constructions divided by verbs. |
| 14 | `dep_distance` | The average distance in tokens between a dependent token and its head. |
| 15 | `sent_similarity_variance` | The variance of pairwise cosine similarities between the essay's sentence embeddings. |
| 16 | `procedural_or_event_head_complex_np_density_log1p` | The logarithm of one plus the count, per 100 words, of complex noun phrases whose head nouns name processes or events. A noun phrase is complex when its head has a prepositional or adjectival modifier, a compound element, a participial or finite relative clause, or a nominal complement. |
| 17 | `tier3_rst_gum_primary_tree_same_unit_internal_rate` | In the essay's Rhetorical Structure Theory tree, the share of internal nodes marked same-unit, a structural link between parts of one textual unit. |
| 18 | `tier3_rst_gum_primary_tree_satellite_relation_rate` | In the essay's Rhetorical Structure Theory tree, the share of non-same-unit internal nodes whose relation has a satellite. The satellite is the less central part of a nucleus-satellite relation. |
| 19 | `dependent_clauses_per_t_unit` | Finite dependent clauses attached to a T-unit in the dependency parse, divided by the number of T-units. |
| 20 | `clauses_per_t_unit` | T-units plus those attached finite dependent clauses, divided by the number of T-units. |
| 21 | `words_per_t_unit` | Alphabetic words divided by the number of T-units. |
| 22 | `p_lex_lambda` | A P_Lex score: the Poisson rate that best fits the counts of non-proper-noun words outside the 1,000 most frequent word forms in wordfreq, counted in complete, consecutive, non-overlapping ten-word segments. |
| 23 | `advanced_guiraud` | Distinct non-proper-noun word forms outside the 1,000 most frequent word forms in wordfreq, divided by the square root of the number of alphabetic word tokens. |
| 24 | `mean_log_contextual_diversity` | The mean of log10(one plus the number of corpus films containing the word) over alphabetic word tokens found in SUBTLEX-US, counted per occurrence. |
| 25 | `mean_contextual_diversity_percent` | For alphabetic word tokens found in the SUBTLEX-US table, the mean, over occurrences, of the percentage of the 8,388 corpus films in which the word occurs. |
| 26 | `contextual_diversity_coverage` | The share of alphabetic word tokens found in the SUBTLEX-US contextual-diversity table. |
| 27 | `mattr_50` | The mean type-token ratio over every consecutive 50-token window. |

## Limits

This record makes no claim about which features matter or how well they work.
