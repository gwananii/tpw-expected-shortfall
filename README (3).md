# Threshold-Averaged Expected Shortfall Under Weak Identification — replication package (v1.0.0)

Isaac Gwanani, Lawrence Dhliwayo, Saralees Nadarajah and Shepard Makurumidze

Code and stored results that reproduce every table and figure of the paper
*Threshold-Averaged Expected Shortfall Under Weak Identification*, submitted to *Risks* (MDPI),
manuscript risks-4730816, including the supplementary Tables S51–S61 added in the revision.

Contact: Isaac Gwanani (corresponding author), Faculty of Mathematics and Computational Science,
University of Zimbabwe, Harare, Zimbabwe (gwananii@gmail.com).

---

## What the paper does

Peaks-over-threshold (POT) estimates of value-at-risk (VaR) and Expected Shortfall (ES) depend on the
threshold, and averaging over thresholds is a common remedy. The paper:

- shows that in short samples near-singular shape estimates (a fitted shape close to one) occur across
  the threshold grid, that the ES is then weakly identified (Proposition 3), and that a threshold average
  whose weights do not respond to a near-singular threshold inherits its explosion (Proposition 4);
- compares six protections against near-singular estimates (the median across thresholds, screened equal
  weights, a capped shape, penalized likelihood, a bias-reduced Hill estimator and target-specific
  precision weights, TPW) with Bayesian threshold averaging, ForwardStop and EQD threshold selection,
  on the same 5,700 simulated samples;
- evaluates checks for weak identification, mainly the shape bound (the 90th percentile of the bootstrap
  shape at q = 0.91 is one or more) and a likelihood-ratio test of a shape of one;
- applies everything to five loss data sets (Danish, Norwegian and French fire losses; BMW and Siemens
  returns) and six daily market series, in full samples and in one-year windows.

## Contents of the release

| File | What it is |
|---|---|
| `TPW_replication.py` | All the code, in one stand-alone file: Steps 1–16. Runs as a script or, cell by cell, as a notebook. |
| `TPW_replication.ipynb` | The same code as a Jupyter / Google Colab notebook. |
| `requirements.txt` | Python packages, pinned to the versions of the reported run. |
| `r_results_and_versions.zip` | The R part of the reported run, including the ForwardStop p-values of the revision (contents below). |
| `tables_full.zip` | Every result table of the paper's run (Steps 1–14): 85 CSV files. |
| `revision_tables.zip` | The result tables of the revision analyses (Step 15), the sources of Tables S51–S61. |
| `CITATION.cff` | How to cite the paper and this package. |
| `LICENSE` | MIT licence for the code; CC BY 4.0 for the result tables and stored results. |
| `RELEASE_NOTES_v1.0.0.md` | What changed since v0.1.0. |

`r_results_and_versions.zip` contains:

| Path in the zip | What it is |
|---|---|
| `data/published_rules/` | Stored results of the R computations of the paper's run (seven CSV files; see *R computations*). |
| `outputs/cache/full/revision/screen_out/` | Anderson–Darling p-values (R package eva) for the ForwardStop comparison of Table S56, with the R logs. |
| `R/r_benchmarks.R`, `R/eqd.R`, `R/rev_fstop.R` | The R scripts: Bayesian threshold averaging (threshr) and ForwardStop (eva); EQD (mev); the p-values of Table S56 (eva). |
| `outputs/cache/full/.../part0.csv`, `R_log_part0.txt` | Raw output and log of each R job of the paper's run. |
| `software_versions.txt` | Python, R and package versions of the reported run (with R `sessionInfo()`), and of the R job of the revision. |
| `outputs/manifest_full.json` | Settings, seed, software versions, warnings and SHA-256 checksums of every data file of the reported run. |

The figures are not stored: the code draws them and saves them in `outputs/figures/full/` as PDF, SVG,
EPS and 600-dpi PNG.

## Requirements

- **Python 3** (the reported run used Python 3.13.16) with the packages in `requirements.txt`. The code
  installs missing packages itself.
- **R is optional.** The stored R results of the paper's run are embedded in `TPW_replication.py`, so the
  paper's Bayesian, ForwardStop and EQD numbers are reproduced without R. Only Table S56 needs either
  the stored p-values in `r_results_and_versions.zip` or R with the package eva. The reported run used
  R 4.6.1, threshr 1.0.8, eva 0.2.7, mev 2.2, revdbayes 1.5.7 and rust 1.4.4.
- An internet connection on the first run, to download the data.

```bash
pip install -r requirements.txt
Rscript -e 'install.packages(c("threshr", "eva", "mev"))'     # optional
```

## How to run

1. **Set up the project folder.** Download the release files into one folder and unpack the stored R
   results there:

   ```bash
   unzip r_results_and_versions.zip      # creates data/, R/, outputs/ and software_versions.txt
   ```

   In Google Colab, put the files in `MyDrive/TPW_replication` on Google Drive (the default project folder
   in Colab), so that the stored results are found and the saved work survives a disconnect.

2. **Choose the settings** in the first cell (the only cell you normally edit):

   | Setting | Meaning |
   |---|---|
   | `USER_RUN_MODE` | `"full"`: the full study (several hours). `"quick"`: a smoke test in minutes; its numbers are not the paper's. |
   | `USER_N_JOBS` | Number of parallel processes (`-1` = all cores). |
   | `USER_RUN_R` | `False` (default): use the stored R results, reproducing the paper exactly. `True`: rerun R; the Bayesian and EQD numbers then vary between runs. |
   | `USER_SAVE_SAMPLES` | Save every simulated sample to `data/simulated/` (about 50 MB in full mode). |
   | `USER_PROJECT_DIR` | Folder for `data/` and `outputs/`; `None` = the current folder, or `MyDrive/TPW_replication` in Colab. |

3. **Run everything.** Either `python TPW_replication.py`, or open `TPW_replication.ipynb` in Jupyter or
   Colab and run all cells in order.

- **Interruptions:** every block of work is saved as it finishes under `outputs/cache/<mode>/`; run the
  file again and it continues where it stopped. The R job of Step 15 is also resumable sample by sample.
- **Verification:** Step 16 compares every table and figure of the run with the paper's run (embedded in
  the code) and writes `outputs/verification_full.txt`, with a cell-by-cell listing next to it.

## Steps

| Step | Content | Main outputs |
|---|---|---|
| 1 | Data: download or load, archive and summarize every data set | `data_summary` |
| 2 | Precision of the per-threshold estimates (theory and simulation) | Tables 1–3, Figure 1 |
| 3 | Threshold-weighting schemes in simulation | weighting accuracy tables |
| 4 | Robustness of the weighting results | robustness tables |
| 5 | Protections against near-singular estimates | protection accuracy and capital-cost tables |
| 6 | External benchmarks in R (Bayesian averaging, ForwardStop) | `r_benchmarks_stress` |
| 7 | Market data, full samples | `market_levels` (Table 9) |
| 8 | Rolling GARCH-EVT backtests | `backtest_summary` |
| 9 | Danish fire losses, weighting schemes | Danish weighting tables |
| 10 | Norwegian fire claims (nominal), weighting schemes | Norwegian nominal tables |
| 11 | Insurance losses with every protection | Tables 6–7, Figures 3–5 |
| 12 | Near-singular fits by number of exceedances; run times | decay slopes, `run_times` |
| 13 | Reliability checks, additional designs and data, identification | Tables 4, 5 and 8, Figures 2 and 6 |
| 14 | All assets by sample regime: one-year market windows, raw and GARCH-filtered | Tables 9–11 |
| 15 | Analyses for the revision, parts A–K | Tables S51–S61 (`revision_tables.zip`) |
| 16 | Verification against the paper's run | `outputs/verification_full.txt` |

Step 15: A, TMV against TPW on the same samples; B, covariance of the threshold estimates; C, bootstrap
size; D, bias and variance; E, size and power of the likelihood-ratio test of a shape of one; F, screening
followed by ForwardStop (Troop et al., 2021) against screening followed by averaging; G, penalty
constants, shape cap and screening fallback; H, stationary bootstrap by design and block length;
I, stability of TMV against TPW; J, nested thresholds in exact GPD samples; K, paired bootstrap of the
comparison in F.

## Where each table and figure comes from

Tables of the paper are in `tables_full.zip`, and Tables S51–S61 in `revision_tables.zip` (after a run,
both are in `outputs/tables/full/`). Figures are written to `outputs/figures/full/`.

| Paper | File(s) |
|---|---|
| Table 1 | `asymptotic_dispersion.csv` |
| Table 2 | `near_singular_probability.csv` |
| Table 3 | `finite_sample_dispersion.csv` |
| Table 4 | `by_design_es99_all.csv`, `by_design_es99_boundary.csv` |
| Table 5 | `checks_es99.csv`, `checks_by_n.csv` |
| Table 6 | `danish_protections.csv` |
| Table 7 | `norwegian_real_protections.csv` |
| Table 8 | `data_stability.csv`, `out_of_sample_inference.csv` |
| Table 9 | `market_levels.csv`, `market_windows_stability_es99.csv` |
| Table 10 | `market_windows_by_flag_es99.csv`, `market_filtered_by_flag_es99.csv` |
| Table 11 | `regime_summary.csv` |
| Figure 1 | `precision_profile` |
| Figure 2 | `es_profile_likelihood` |
| Figure 3 | `danish_protections_es99` |
| Figure 4 | `norwegian_protections_es99` |
| Figure 5 | `fitted_shapes` |
| Figure 6 | `decision_flowchart` |
| Table S51 | `revision_tmv_vs_tpw.csv` |
| Table S52 | `revision_covariance.csv` |
| Table S53 | `revision_bootstrap_size.csv` |
| Table S54 | `revision_bias_variance.csv`, `revision_bias_variance_by_design.csv` |
| Table S55 | `revision_lr_size.csv` |
| Table S56, Panel A | `revision_screen_select.csv` (also `revision_screen_select_threshold.csv`, `revision_screen_select_pvalues.csv`) |
| Table S56, Panel B | `revision_screen_select_bootstrap.csv` |
| Table S57 | `revision_nested_thresholds.csv` |
| Table S58 | `revision_penalty_constants.csv` |
| Table S59 | `revision_cap_tradeoff.csv` (Panel A), `revision_screen_fallback.csv` (Panel B) |
| Table S60 | `revision_block_bootstrap.csv` |
| Table S61 | `revision_tmv_tails.csv` (Panel A), `revision_tmv_stability.csv` (Panel B) |

The remaining CSV files in `tables_full.zip` are the other supplementary results (Tables S1–S50).

## Data

The code downloads every data set on first use and archives it, with SHA-256 checksums, under `data/`.

| Data | Source | Used for |
|---|---|---|
| Danish fire losses, 1980–1990 | dataset `danish`, R package evir (CRAN) | Steps 9, 11, 13 |
| Norwegian fire claims, nominal | dataset `norwegianfire`, R package ReIns (CRAN) | Step 10 |
| Norwegian fire claims at 2012 prices | dataset `norfire`, R package CASdatasets 1.2-1 | Steps 11, 13 |
| French commercial fire losses, 1982–1996 | dataset `frecomfire`, CASdatasets 1.2-1 | Step 13 |
| BMW and Siemens daily returns, 1973–1996 | datasets `bmw` and `siemens`, evir | Step 13 |
| Six daily market series, 2005–2023 | Yahoo Finance via yfinance: S&P 500 (`^GSPC`), EUR/USD (`EURUSD=X`), gold (`GC=F`), WTI crude oil (`CL=F`), 10-year Treasury note futures (`ZN=F`), Bitcoin (`BTC-USD`) | Steps 7, 8, 14 |

The data are not redistributed. Yahoo Finance can revise past prices, so Step 16 compares the checksums of
your market snapshots with those of the paper's run; if they differ, the market results can differ
slightly from the paper. The insurance results are unaffected.

## R computations

The Bayesian threshold averaging (threshr) and EQD (mev) results are Monte Carlo based and vary between R
runs (Section 4.5 of the paper). The paper reports one complete run, whose R results are stored in
`data/published_rules/`:

| File | Job |
|---|---|
| `stress_results.csv` | Bayesian averaging and ForwardStop, simulation designs |
| `danish_results.csv` | Bayesian averaging, Danish fire losses |
| `norwegian_results.csv` | Bayesian averaging, Norwegian fire claims (nominal) |
| `norfire_real_results.csv` | Bayesian averaging, Norwegian fire claims at 2012 prices |
| `eqd_data_results.csv` | EQD, loss data sets |
| `eqd_stress_results.csv` | EQD, simulation designs |
| `bayes_new_data_results.csv` | Bayesian averaging, French fire, BMW and Siemens |

With `USER_RUN_R = False`, or when `Rscript` is not found, the code uses these results and reproduces the
reported numbers exactly. The p-values of Table S56 (`outputs/cache/full/revision/screen_out/`) are read
when present; otherwise Step 15 computes them with R and eva (one seed per sample, so the result does not
depend on how the samples are split between processes).

## Reproducibility

- **Random numbers:** all randomness comes from a master seed (`SEED = 20240601`). Every sample and every
  bootstrap draws from its own stream keyed by fixed labels, so results do not depend on run order or on
  the number of processes.
- **Numerically sensitive results:** the TMV weights are computed from nearly singular covariance
  matrices, and the GARCH-filtered market results depend on numerical optimization; both can differ in
  the last digits across platforms. Step 16 lists such differences separately. All other Python results
  agree to the printed precision.
- **Run record:** `outputs/manifest_full.json` records the settings, software versions, data checksums
  and every warning of the run.

## Licence

The code is released under the MIT licence. The result tables and stored results are released under
CC BY 4.0. See `LICENSE`.

## Citation

Gwanani, I.; Dhliwayo, L.; Nadarajah, S.; Makurumidze, S. Threshold-Averaged Expected Shortfall Under
Weak Identification. *Risks* (submitted). Replication package v1.0.0,
https://github.com/gwananii/tpw-expected-shortfall.
