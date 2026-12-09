# Supervised Learning to Improve Retrieval Methods

CS 646 (UMass Amherst, Fall 2026) final project by Neha Kotturu, Shriya Gautam, Yash Sant and Aviral Gupta.

A frozen search agent (Qwen2.5-3B-Instruct) answers HotpotQA questions with BM25 search. At every search step, a small cross-encoder reranker picks the 3 documents (out of 20 BM25 candidates) that the agent reads. We keep the agent fixed and train only the reranker, comparing different training labels (relevance, standalone utility, marginal utility) and inputs (search query only vs. the agent's state). See the report for details and results.

## Repository contents

| Path | Description |
|---|---|
| `cs646_utility_reranker.ipynb` | The complete pipeline: data, agent, labels, reranker training, evaluation, statistics, figures and full-Wikipedia runs |
| `report/` | Final report (PDF and LaTeX source) |
| `results/` | Result tables and figures from our run (`results_n8000_dev1500`) |

## Requirements

- Google Colab with a GPU. We used an NVIDIA L4 (24 GB); an A100 also works. A T4 works, but it is slower.
- Google Drive, which is used to save every intermediate output.
- No Hugging Face token or API keys are needed. The dataset and models are downloaded from the Hugging Face Hub.

## How to run

1. Open `cs646_utility_reranker.ipynb` in Google Colab and select a GPU runtime.
2. Run the first code cell. It installs `vllm`, `bm25s`, `PyStemmer` and `datasets`.
3. Restart the session (**Runtime → Restart session**).
4. Run the remaining cells in order. When asked, allow Colab to mount your Google Drive.

All outputs go to `MyDrive/cs646_project/full/`. Each stage checks whether its outputs already exist and skips the work if they do. If Colab disconnects, reconnect and run the cells again from the top; the run continues where it stopped.

**Quick test.** Set `SMOKE = True` in the configuration cell. This runs a very small version (60 training questions, 40 test questions, no full-Wikipedia stage) to check that everything works. Its outputs go to `cs646_project/smoke/`.

**Reproducing our exact corpus.** We first built the corpus with 2,000 training questions and later added more training questions from the extra pool. To get exactly our corpus and validation set:

1. Run the configuration cell and stage 1 with `N_TRAIN_Q=2000`.
2. Set `N_TRAIN_Q=8000` and run the whole notebook.

If you start directly with 8,000, the training questions are the same, but the extra distractor pool, and therefore the corpus and the validation questions, are slightly different.

## Main settings (`CFG` in the configuration cell)

| Key | Value | Meaning |
|---|---|---|
| `N_TRAIN_Q` | 8000 | Training questions (HotpotQA train, shuffled with seed 13) |
| `N_VAL_Q` | 300 | Validation questions, used to choose R8 and R9 |
| `N_DEV_Q`, `N_DEV_EXTRA` | 500, 1000 | Test questions from HotpotQA dev (1,500 in total) |
| `N_CORPUS_EXTRA_Q` | 20000 | Extra training questions whose paragraphs are added to the corpus |
| `MAX_TURNS`, `K_CAND`, `TOP_M` | 4, 20, 3 | Maximum number of searches, BM25 candidates, documents shown to the agent |
| `LABEL_K`, `MAX_CTX_DOCS`, `UTIL_POS_TAU` | 10, 6, 0.05 | Labelled candidates per step, cap on the read set, threshold for "useful" |
| `RERANKER_BASE` | `cross-encoder/ms-marco-MiniLM-L-6-v2` | Starting checkpoint for all trained rerankers |
| `MAX_LEN`, `EPOCHS`, `LR`, `GROUPS_PER_BATCH` | 384, 2, 2e-5, 8 | Reranker training settings |
| `TEMP`, `TEMP2`, `HYBRID_LAMBDA` | 0.1, 0.5, 0.5 | Target temperature for v1 and v2 utility labels, and the hybrid weight |
| `RUN_FUSION` | True | Run the R9 score-fusion stage |
| `RUN_FULLWIKI` | True | Run the full-Wikipedia stage (5.2M paragraphs) |
| `GPU_MEM_UTIL` | None | vLLM memory share; `None` picks 0.55 on GPUs with 35 GB or more, otherwise 0.70 |

## Pipeline stages

Approximate times on one L4 GPU:

| Stage | What it does | Approx. time |
|---|---|---|
| 1 | Load HotpotQA, build the corpus (173,716 paragraphs) and the BM25 index | a few minutes |
| 2, 2b | Run the BM25 agent on the training questions and log every search step | ~18 min per 4,000 questions |
| 3 | Compute relevance, standalone and marginal utility labels (v1 and v2) | ~70 min per 4,000 questions |
| 4 | Label analysis | under 1 min |
| 5 | Train rerankers R2–R7 and the R8 candidates | 5–9 min each |
| 5b, 5c | Pick R8 (label variants) and R9 (score fusion) on the validation questions | ~2–3 min per candidate |
| 6 | End-to-end evaluation on 1,500 test questions | ~10 min per system |
| 7 | Label check against real agent runs (200 steps) | short |
| 8, 9 | Extra metrics, figures and statistical tests | a few minutes |
| 10 | Full-Wikipedia evaluation (BEIR HotpotQA corpus) on 500 questions | ~8.5 min for the index, ~10 min per system |

A full run from scratch takes several hours of GPU time. It can be split over several Colab sessions.

## Outputs

These are written under `MyDrive/cs646_project/full/`:

```
data/                        corpus and question splits
traj/                        agent trajectories (training, validation, test)
labels/                      labelled search steps
rerankers/<name>_n8000/      trained rerankers
results_n8000_dev1500/
  main_results.csv           EM, F1, gold recall, full support, searches, nDCG@3, Recall@3, NewGold@3
  f1_confidence_intervals.csv
  statistics_full.csv        paired bootstrap, Holm correction, McNemar tests
  f1_by_question_type.csv, statistics_by_type.csv
  extra_metrics.csv          redundant reads, precision of shown documents, more ranking metrics
  label_analysis_*.csv, label_v2_yesno_stats.csv, rollout_summary.csv
  validation_results.csv, selection.json, fusion_validation_results.csv, fusion_selection.json
  fullwiki_results.csv, fullwiki_significance.csv
  findings.md                short text summary of the results
  figures/                   figures used in the report (PDF and PNG)
```

## Results from our run

F1 on the 1,500 test questions (one seed):

| ID | Reranker | F1 | Searches per question |
|---|---|---|---|
| R0 | BM25 only | 0.351 | 1.95 |
| R1 | MS MARCO cross-encoder (off the shelf) | 0.364 | 1.85 |
| R3 | trained on relevance, state input | 0.376 | 1.83 |
| R4v2 | trained on standalone utility, state input | 0.370 | 1.86 |
| R6v2 | trained on marginal utility, state input | 0.349 | 1.89 |
| R7 | trained on relevance + marginal utility, state input | 0.377 | 1.83 |

See the report for all systems, confidence intervals and significance tests.

## External tools and data

- HotpotQA: https://hotpotqa.github.io (Hugging Face: `hotpotqa/hotpot_qa`, distractor setting), CC BY-SA 4.0
- BEIR HotpotQA corpus (Hugging Face: `BeIR/hotpotqa`), used for the full-Wikipedia stage
- Qwen2.5-3B-Instruct: https://huggingface.co/Qwen/Qwen2.5-3B-Instruct
- Cross-encoder: https://huggingface.co/cross-encoder/ms-marco-MiniLM-L-6-v2
- vLLM: https://github.com/vllm-project/vllm
- bm25s: https://github.com/xhluca/bm25s
- PyTorch, Hugging Face Transformers and Datasets, NumPy, pandas, SciPy, Matplotlib
