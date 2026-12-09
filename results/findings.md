# Findings (1500 HotpotQA dev questions, rerankers trained on 8000 questions / 14765 labelled search steps, one seed)

- R8 = **R8d_answer**, chosen before any dev evaluation as the best of 6 label variants on 300 held-out validation questions (see selection.json and validation_results.csv).
- R9 = **R9d_R3+R4v2_w50** (score fusion), chosen the same way among 6 fusion candidates on the same validation questions (see fusion_selection.json).
- Best system by F1: **R7_hybrid_state** with F1 0.377 (95% CI [0.355, 0.398]); BM25 alone (R0) has F1 0.351.
- Significance uses a paired bootstrap (10,000 resamples) with Holm–Bonferroni correction across all comparisons below.

- overall: selected system (R8d) vs no reranker: R8d_answer vs R0_bm25: +0.018 F1 (95% CI [-0.001, +0.037]), not significant after correction (uncorrected p < 0.05); wins/ties/losses 281/982/237.
- selected system (R8d) vs off-the-shelf cross-encoder: R8d_answer vs R1_msmarco_ce: +0.004 F1 (95% CI [-0.012, +0.020]), not significant; wins/ties/losses 211/1094/195.
- selected system (R8d) vs relevance labels (state input): R8d_answer vs R3_rel_state: -0.007 F1 (95% CI [-0.020, +0.006]), not significant; wins/ties/losses 153/1172/175.
- RQ1 labels, v2 (state input): R6v2_mg_state vs R3_rel_state: -0.027 F1 (95% CI [-0.042, -0.012]), not significant; wins/ties/losses 179/1074/247.
- RQ1 labels, v2 (query input): R5v2_mg_query vs R2_rel_query: -0.001 F1 (95% CI [-0.016, +0.013]), not significant; wins/ties/losses 184/1126/190.
- RQ2 state (v2 utility labels): R6v2_mg_state vs R5v2_mg_query: -0.013 F1 (95% CI [-0.028, +0.003]), not significant; wins/ties/losses 213/1051/236.
- RQ2 state (relevance labels): R3_rel_state vs R2_rel_query: +0.013 F1 (95% CI [-0.002, +0.029]), not significant after correction (uncorrected p < 0.05); wins/ties/losses 216/1113/171.
- RQ3 marginal vs standalone, v2: R6v2_mg_state vs R4v2_sa_state: -0.021 F1 (95% CI [-0.036, -0.007]), not significant; wins/ties/losses 166/1119/215.
- hybrid vs relevance (state input): R7_hybrid_state vs R3_rel_state: +0.001 F1 (95% CI [-0.013, +0.015]), not significant; wins/ties/losses 174/1153/173.
- hybrid vs marginal utility v2 (state input): R7_hybrid_state vs R6v2_mg_state: +0.028 F1 (95% CI [+0.013, +0.043]), significant after correction; wins/ties/losses 223/1107/170.
- hybrid vs no reranker: R7_hybrid_state vs R0_bm25: +0.026 F1 (95% CI [+0.007, +0.045]), significant after correction; wins/ties/losses 287/980/233.
- relevance (state input) vs no reranker: R3_rel_state vs R0_bm25: +0.025 F1 (95% CI [+0.007, +0.044]), significant after correction; wins/ties/losses 292/986/222.
- fusion (R9d) vs relevance (state input): R9d_R3+R4v2_w50 vs R3_rel_state: -0.016 F1 (95% CI [-0.034, +0.002]), not significant; wins/ties/losses 241/975/284.
- fusion (R9d) vs no reranker: R9d_R3+R4v2_w50 vs R0_bm25: +0.009 F1 (95% CI [-0.012, +0.030]), not significant; wins/ties/losses 321/874/305.
- state x label (v2): (R6v2-R5v2)-(R3-R2): R6v2_mg_state-R5v2_mg_query vs R3_rel_state-R2_rel_query: -0.026 F1 (95% CI [-0.047, -0.005]), not significant.

Searches per question (lower is better):
- R8d_answer vs R0_bm25: -0.137 searches (95% CI [-0.191, -0.083]), one-sided p = 0.000.
- R8d_answer vs R1_msmarco_ce: -0.043 searches (95% CI [-0.091, +0.003]), one-sided p = 0.035.
- R3_rel_state vs R0_bm25: -0.119 searches (95% CI [-0.171, -0.068]), one-sided p = 0.000.
- R7_hybrid_state vs R0_bm25: -0.117 searches (95% CI [-0.171, -0.061]), one-sided p = 0.000.

Label check against real agent runs (200 steps): AUC for predicting a real F1 gain is 0.534 for U_mg (v2), 0.530 for U_mg (v1), 0.561 for U_sa and 0.533 for gold relevance (0.5 = chance).

## Full Wikipedia setting (5,233,329 paragraphs)

- BM25 gold recall@20 with the question as query drops to 0.657 (dev gold titles present in the corpus: 100.0%).
- R0_bm25: F1 0.313 on full Wikipedia vs 0.346 on the small corpus (same 500 questions).
- R1_msmarco_ce: F1 0.370 on full Wikipedia vs 0.368 on the small corpus (same 500 questions).
- R3_rel_state: F1 0.349 on full Wikipedia vs 0.384 on the small corpus (same 500 questions).
- R6v2_mg_state: F1 0.314 on full Wikipedia vs 0.355 on the small corpus (same 500 questions).
- R8d_answer: F1 0.330 on full Wikipedia vs 0.364 on the small corpus (same 500 questions).
- overall: selected system (R8d) vs no reranker: R8d_answer vs R0_bm25: +0.017 F1 (95% CI [-0.016, +0.050]), not significant after correction.
- selected system (R8d) vs off-the-shelf cross-encoder: R8d_answer vs R1_msmarco_ce: -0.040 F1 (95% CI [-0.074, -0.006]), not significant after correction.
- selected system (R8d) vs relevance labels (state input): R8d_answer vs R3_rel_state: -0.020 F1 (95% CI [-0.048, +0.008]), not significant after correction.
- RQ1 labels, v2 (state input): R6v2_mg_state vs R3_rel_state: -0.035 F1 (95% CI [-0.065, -0.006]), not significant after correction.
- relevance (state input) vs no reranker: R3_rel_state vs R0_bm25: +0.036 F1 (95% CI [+0.003, +0.069]), not significant after correction.
