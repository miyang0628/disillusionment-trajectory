# The Disillusionment Trajectory: Decoupling of AI Tool Usage and Trust across Adoption Maturity

Replication code for the paper *"The Disillusionment Trajectory: Decoupling of
AI Tool Usage and Trust across Adoption Maturity"* (under review, author(s)
anonymized for double-blind review).

> **Anonymity notice.** This repository is released for anonymous peer review.
> It intentionally contains no author names, affiliations, funding details, or
> other identifying information. Please do not add identifying metadata (commit
> author, issue handles) if contributing during the review period.

---

## Overview

The study tests whether developer trust in AI tools rises with usage (the
"learning-curve" assumption) or falls as adoption matures (a "disillusionment"
pattern). Using three years of a large public developer survey as a repeated
cross-section, it examines:

- **H1** — year-over-year decoupling of AI adoption from trust and sentiment.
- **H3a** — steeper trust decline in more experienced developer cohorts.
- **H3b** — lower baseline AI trust among more experienced cohorts within a year.
- **H4** *(auxiliary, single year)* — non-linearity between usage intensity and
  trust.

Main-line findings survive experience-aware reweighting and an ordinal
proportional-odds check.

---

## Data

This repository does **not** redistribute the survey data. The raw files are
publicly available from the survey publisher and must be downloaded separately.

- Obtain the public results CSV for each of the three survey years.
- Place them under `data/raw/` named `survey_2023.csv`, `survey_2024.csv`,
  `survey_2025.csv`.
- `notebooks/01_download.ipynb` will attempt an automated fetch; if the source
  returns a Git-LFS pointer or the download host is unreachable, download the
  "Full Data Set (CSV)" archive manually and unzip `survey_results_public.csv`
  into `data/raw/` under the names above.

The survey data are the property of their original publisher and are subject to
that publisher's license and terms; consult those terms before use.

---

## Environment

- Python 3.10+
- Dependencies:

```
pandas
numpy
statsmodels
matplotlib
seaborn
pyarrow        # optional; enables parquet output (CSV fallback otherwise)
```

Install:

```bash
pip install pandas numpy statsmodels matplotlib seaborn pyarrow
```

---

## Reproduction

Run the notebooks in order from the `notebooks/` folder. Each writes its
outputs to `data/processed/` or `figures/`.

| Step | Notebook | Purpose |
| --- | --- | --- |
| 1 | `01_download.ipynb` | Acquire raw CSVs; verify integrity; confirm required variable families exist. |
| 2 | `02_recode.ipynb` | Map year-specific columns to a common schema **by response values, not column names** (the trust Likert item moves across years); build analytic samples. |
| 3 | `03_analyze.ipynb` | H1 decoupling trend; H3 experience-band × year ordinal logit; H4 usage-intensity quadratic (single year). |
| 4 | `04_robustness.ipynb` | Missingness diagnostics; experience-aware post-stratification weights; weighted re-estimation of H1 and H3. |
| 5 | `05_invariance.ipynb` | Cross-year response-distribution comparability; proportional-odds check via cut-point logits; cut-point decomposition of the H3a effect. |

### Note on variable mapping

The trust Likert item is **not** stored under a stable column name across years,
and some candidate names host an unrelated multi-select item in certain years.
The recode step therefore detects the trust and sentiment columns by matching
their response options against known Likert level sets, so the mapping is robust
to label drift. Do not hard-code column names when extending this code.

---

## Repository structure

```
.
├── README.md
├── data/
│   ├── raw/               # place downloaded survey CSVs here (not tracked)
│   └── processed/         # analytic samples written by 02_recode
├── notebooks/
│   ├── 01_download.ipynb
│   ├── 02_recode.ipynb
│   ├── 03_analyze.ipynb
│   ├── 04_robustness.ipynb
│   └── 05_invariance.ipynb
└── figures/               # greyscale figures written by 03 and 05
```

---

## Notes and limitations

- The survey sample is self-selected; results are reweighted but interpreted as
  associational, not causal.
- The repeated cross-section identifies cohort-level (experience-band) change,
  not within-person change.
- The auxiliary usage-intensity analysis is limited to the single year in which
  an ordered-frequency item is available and cannot separate the direction of
  the usage–trust relationship.

---

## License

Code in this repository is released under the MIT License (see `LICENSE`).
The survey data are **not** covered by this license and remain subject to the
original publisher's terms.
