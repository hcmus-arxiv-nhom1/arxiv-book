<!-- Drafted with the help of an AI assistant (Claude, Anthropic), cited per the course rules. -->
# Data of the M3 chapter

Read by `m3/02-labels-and-data.ipynb`. The book reads only these files, never the labels or the corpus. All files were copied unchanged from the team Drive folder `arxiv-nhom1/m3/` on 2026-12-04.

| File | Written by | What it is |
| --- | --- | --- |
| `auto_label_summary.json` | `python -m src.m3.auto_label run` (2026-11-24, seed 20261117) | the 2,000 automatically labelled papers: share of the non-manual papers, papers per range, entries, and the rule that labelled each entry |
| `auto_eval_report.json`, `auto_eval_errors.csv` | `python -m src.m3.auto_label evaluate` | the same rules run on the 20 manually labelled papers (964 entries), compared with the hand labels, and every entry where they disagree |
| `partitions_summary.json` | `python -m src.m3.split_partitions create` (seed 20261116) | the frozen split: papers and entries per partition and label source, the Valid and Test papers, and the SHA-256 of `partitions.csv` |
| `train_signal_summary.csv`, `train_paper_summary.csv`, `train_summary.txt` | `python -m src.m3.analysis --partitions partitions.csv` (Drive folder `analysis_train/`) | Train papers only: count, mean and quartiles of each signal for match and non-match cells, one row per Train paper, and the printed summary |

The per-cell file `analysis_train/pairs.csv` (155 MB) stays on Drive; the notebook only needs its summaries. Code: [CodeRepo](https://github.com/hcmus-arxiv-nhom1/CodeRepo), `src/m3/`.
