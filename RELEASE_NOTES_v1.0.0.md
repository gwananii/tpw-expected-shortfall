# v1.0.0 — Replication package for the revised paper

Code and stored results for *Threshold-Averaged Expected Shortfall Under Weak Identification* by Isaac
Gwanani, Lawrence Dhliwayo, Saralees Nadarajah and Shepard Makurumidze, submitted to *Risks* (MDPI),
manuscript risks-4730816. This release accompanies the revised manuscript and supersedes v0.1.0.

## What is new since v0.1.0

- **One stand-alone file.** `TPW_replication.py` (and the notebook `TPW_replication.ipynb`) replaces
  `tpw.py`. It runs as a script or as a notebook, installs missing Python packages, and embeds the stored
  R results of the paper's run, so R is not needed to reproduce the paper.
- **Step 15: analyses for the revision**, producing supplementary Tables S51–S61: TMV and TPW on the same
  samples; covariance of the threshold estimates; bootstrap size; bias and variance; size and power of
  the likelihood-ratio test of a shape of one; screening followed by ForwardStop (Troop et al., 2021)
  against screening followed by averaging, with paired bootstrap intervals; penalty constants, shape cap
  and screening fallback; stationary bootstrap by design and block length; stability of TMV; nested
  thresholds in exact GPD samples.
- **Step 16: verification.** Every table and figure of a run is compared with the paper's run, and the
  result is written to `outputs/verification_full.txt`. Numerically sensitive results (TMV weights and
  GARCH-filtered market series) are listed separately.
- **Resumable runs.** Every block of work is saved as it finishes; the R job of Step 15 resumes sample by
  sample.
- **New files:** `revision_tables.zip` (sources of Tables S51–S61), `LICENSE` (MIT for the code, CC BY 4.0
  for the results), and an updated `r_results_and_versions.zip` that adds the ForwardStop p-values of
  Table S56 and the script `R/rev_fstop.R`.

## Unchanged

- The results of the paper's run (Steps 1–14): `tables_full.zip` and the stored R results in
  `data/published_rules/` are those of v0.1.0. Rerunning the code reproduces them; Step 16 checks this.
- The data sources and the master seed (`SEED = 20240601`).

The stored R results reproduce the reported Bayesian and EQD numbers exactly; rerunning R gives slightly
different values because these methods are Monte Carlo based (Section 4.5 of the paper). Market price
snapshots from Yahoo Finance are not redistributed; the code downloads them and checks them against the
SHA-256 checksums of the reported run.
