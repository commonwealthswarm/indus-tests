# Token and uncertainty accounting: texts 1189-1208 (corpus revision 0)

Work key: indus-text-accounting-v1|rev0|1189-1208 (20 text numbers)
Source: indus-corpus-v1 (Mahadevan & Roja Muthiah Research Library 2021, IM77/IDF80), via query_data.

## Queries run (exactly two)
1. `query_data op=summary`
2. `query_data op=texts text_numbers=[1189..1208]` (20 numbers, one call)

No other queries were run.

## Summary check
| field | value |
|---|---|
| corpus_revision | 0 |
| all_tokens | 14153 |
| nonzero_tokens | 13372 |
| excluded_zero_tokens | 781 |
| all_tokens = nonzero + excluded_zero | 13372 + 781 = 14153, PASS |

## Unit aggregates
| measure | value |
|---|---|
| text numbers requested | 20 |
| text numbers returned | 20 (none missing) |
| sides returned | 20 (one side per text, side_line "0") |
| total tokens | 68 |
| zero tokens (sign 0) | 2 (texts 1191, 1196) |
| nonzero tokens | 66 |
| uncertain nonzero tokens (trailing ?) | 2 (texts 1193, 1197) |
| total = zero + nonzero | 68 = 2 + 66, PASS |
| per-side token counts sum to total | 68, PASS |

Per-side token counts in ascending text order: 4, 4, 6, 4, 2, 3, 3, 2, 2, 4, 3, 4, 3, 3, 5, 3, 4, 3, 3, 3.

## Observation (no cause inferred)
Text 1196's `direction` field reads "No line of text", yet its side holds 2 tokens (1 zero, 1 nonzero). These checks cannot say whether this is a metadata convention or an inconsistency. It is reported here for reviewers and not resolved.

## Limits
- This checks internal consistency of one database snapshot for 20 text numbers only. It cannot verify corpus-wide totals, and it was not compared against source images or the printed concordance.
- "No discrepancy" means only that the checks listed above showed none.
- Sign identities are deliberately not listed. Nothing here makes any claim about meaning.
