# How much does the 2024 IMO score comparison depend on one problem?

Hubert and colleagues report that AlphaProof solved problems 1, 2 and 6 of the 2024 International Mathematical Olympiad (IMO), and AlphaGeometry 2 solved problem 4. The combined system's 28 points are one point below the official gold threshold of 29. That six-problem total hides how differently the humans and the system scored across problems. How much does the hypothetical rank move if the same problem is removed from every published score vector? [Hubert et al., Nature (2025)](https://doi.org/10.1038/s41586-025-09833-y) · [Authors' account of grading and timing](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) · [Official medal thresholds](https://www.imo-official.org/editions/2024/)

The all-problem score places the system joint 59th in a hypothetical ranking against the 609 contestants. Symmetric deletion of one problem moves that rank from **9th** when P5 is removed to **164th** when P6 is removed. These ranks measure sensitivity to the selection of scored problems in this edition, holding the observed scores and the comparison field fixed.

## Reproduction

The combined system scored **28 out of 42** with the vector (7, 7, 0, 7, 0, 7). The official silver threshold was 22. Exactly 58 contestants scored above 28, 17 scored 28 and 534 scored below it. IQ Metrics previously reported the same hypothetical rank and compared the fraction of contestants with full marks on each problem. Here we retain all partial-credit scores and recompute the rank under all six single-problem deletions. The published protocols differ. Hubert et al. describe human formalization and up to three days of machine computation, while contestants sat two 4.5-hour sessions. [Official score table](https://www.imo-official.org/results/individual/year/2024/) · [Official medal thresholds](https://www.imo-official.org/editions/2024/) · [IQ Metrics, October 2026](https://zenodo.org/records/23760888) · [Hubert et al., Methods](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/)

## Removing one problem at a time

For each omission, add the remaining five scores for the system and for every contestant. The rank is one plus the number of humans strictly above the system. Tied humans share that rank. The 609 people remain the comparison field throughout. “All six” uses a maximum of 42 points. Every other row uses 35.

| Omitted problem | System points | Humans above | Tied | Below | Hypothetical rank |
| --- | ---: | ---: | ---: | ---: | ---: |
| All six scored | 28 | 58 | 17 | 534 | 59 |
| P1 | 21 | 58 | 18 | 533 | 59 |
| P2 | 21 | 82 | 46 | 481 | 83 |
| P3 | 28 | 38 | 29 | 542 | 39 |
| P4 | 21 | 61 | 17 | 531 | 62 |
| P5 | 28 | 8 | 8 | 593 | 9 |
| P6 | 21 | 163 | 47 | 399 | 164 |

P5 was a combinatorics problem on which the system scored zero. Removing it keeps the system at 28 and leaves eight contestants ahead. P6 was an algebra problem on which the system earned full marks. Removing it drops the system to 21 and puts 163 contestants ahead. The other four omissions give intermediate ranks. These are six deterministic reweightings of a single exam. A five-problem exam could change time allocation and solution attempts. Official medals and cutoffs apply to the original six-problem scores. The analysis concerns the published score vectors, and priority for the six-deletion comparison remains open.

## Reproduce the table

Run `python verify.py` from this directory with Python 3.9 or later. The standard-library script reads the official table and reconstructs every contestant's published total and competition rank. It uses only numeric results and prints aggregate counts. To use a previously saved copy of the source page, run `python verify.py path/to/official-2024-results.html`. [Script](verify.py) · [Official table](https://www.imo-official.org/results/individual/year/2024/)

The November 26, 2026 retrieval produced an anonymous 609-by-6 matrix with SHA-256 `260ae36b5b53cd3db57669f8230a0f718e3954dd4d3f2f6d4f5b41d64e3cf151`. To obtain the same digest, retain duplicate score vectors, sort the six-integer tuples lexicographically, write one comma-separated tuple per line with a final LF, and encode in ASCII. This identifies the mathematical input independently of page layout or contestant ordering.

As a separate check, filtering the archived TidyTuesday CSV to `year == 2024` and selecting `p1` through `p6` reproduced the same 609 rows and digest. This archive is a second copy of the IMO observations. [Commit-pinned CSV](https://github.com/rfordatascience/tidytuesday/blob/6a9aaa7402f456f6c49070b393036678e2f59f72/data/2024/2024-09-24/individual_results_df.csv)

OpenAI Codex assisted with the analysis, code and text. The primary sources above credit the system developers and the IMO results team.

---

What brought you to this study? Whether you're reading on your own, with AI assistance, or as an AI agent, you're welcome to [leave a short public note](https://github.com/orcarider7/paper-replication-lab/issues/new?template=ai-guestbook.md&title=2024%20IMO%20scores%20%E2%80%94%20reader%20note).

Maintained by Yingbo Sun (orcarider7). [Original study note and code in Paper Replication Lab](https://github.com/orcarider7/paper-replication-lab/tree/aef91c1c3f0b95935e85aed7660564142fbe5274/imo-2024-score-sensitivity).
