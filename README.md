# Adaptive Extreme Conformal Prediction

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24946088.svg)](https://doi.org/10.5281/zenodo.24946088)

Code for the MPhil (Data Science) thesis *Adaptive Extreme Conformal Prediction: Reliable Prediction Intervals for Rare Events in Non-Stationary Time Series*, University of Ghana, 2026. Author: Emmanuel Kaledzi. Supervisor: Dr Alvin Prince Ansah.

The repository contains the notebooks that produce every result in the thesis. The proposed method, **TailACI-CD**, gives finite upper prediction bounds for daily river flow at the 99%, 99.9% and 99.99% levels. It combines three parts:

- adaptive conformal inference (ACI) to track a threshold at level α₀;
- a generalised Pareto (GPD) tail fitted above that threshold and extrapolated to the target level, with parametric-bootstrap prediction calibration;
- a CUSUM change detector that shortens the tail-fitting window after a change in the tail.

All notebooks were written for and run in Google Colab with Python 3.

## Repository layout

| Notebook | Purpose | Thesis section(s) |
|---|---|---|
| `01_CAMELS_prepare.ipynb` | Builds the data set: CAMELS-US daily streamflow 1980–2014 extended with USGS daily discharge to mid-2025; gauge screening (671 → 617 → 529 → 498 rivers) | 3.1–3.2 |
| `02_CAMELS_extremes_EDA.ipynb` | Exploratory analysis: annual-maximum trends, GPD shape by period | 3.2.3, 4.2 |
| `03_TailACI_method_v4_ECP.ipynb` | Base AR(3) forecast and scores; baselines SplitCP, StaticEVT, Rolling, ACI, ECP-static, ECP-weighted; TailACI and TailACI-C. Writes `method_out_v4` (baseline results read by notebook 09) | 3.3, 3.6.2, 4.3, 4.5 |
| `04_TailACI_method_v5_CD.ipynb` | TailACI-CD (CUSUM change detection) | 3.4, 4.4.4, 4.5 |
| `05_ECP_crosscheck_R.ipynb` | Checks the Python ECP implementation against the authors' R package `ExtremeConformal` (5 rivers, 30 cases) | Appendix C |
| `06_Simulation_study.ipynb` | Simulation scenarios S1–S6 with known true tail | 3.6.4, 4.4 |
| `07_Sensitivity_analysis.ipynb` | One-at-a-time sensitivity of TailACI-CD (α₀, window, γ, h, post-alarm window) on 60 random rivers and S1/S4 | 3.6.5, 4.6 |
| `08_RQ4_dependence.ipynb` | Extremal index, exceedance clustering, TailACI-CD-dep; simulations D0–D3 | 3.4.6, 4.8 |
| `09_Heldout_alpha0_150.ipynb` | First held-out confirmation of α₀ = 2% (150 rivers, pre-registered rule) | 4.7, Table B.2 |
| `10_Heldout_validation_438.ipynb` | Held-out validation of α₀ = 2% vs 5% on all 438 held-out rivers | 4.4, 4.7 |
| `11_Main_benchmark_a0_02.ipynb` | Headline benchmark on all 498 rivers at α₀ = 2% | 4.3.3, 4.5 |

Earlier development versions of the method (`TailACI_method_v1.ipynb` to `TailACI_method_v3.ipynb`) are kept in the main folder for completeness. They are not needed to reproduce the thesis results.

## Run order

1. `01` prepares the data. Run it once.
2. `03` and `04` compute the baselines and the TailACI variants.
3. `11` produces the headline tables. It reads the baseline results from `method_out_v4` (written by `03`) and reruns the TailACI variants at α₀ = 2%.
4. `05`–`10` are independent analyses. Each needs only the prepared data from `01`.

Each notebook mounts Google Drive and reads and writes in a project folder. Set the folder path in the first code cell before running.

## Data

The raw data are not included here. They are public:

- **CAMELS-US**: Newman, A. J., et al. (2014). *A large-sample watershed-scale hydrometeorological dataset for the contiguous USA*. UCAR/NCAR. https://doi.org/10.5065/D6MW2F4D. See also Addor, N., Newman, A. J., Mizukami, N., & Clark, M. P. (2017). The CAMELS data set: catchment attributes and meteorology for large-sample studies. *Hydrology and Earth System Sciences, 21*, 5293–5313. https://doi.org/10.5194/hess-21-5293-2017
- **USGS daily discharge** (extension to 2025): U.S. Geological Survey National Water Information System. https://doi.org/10.5066/F7P55KJN

Data after 30 June 2025 are dropped because they are provisional.

## Main settings

| Setting | Value |
|---|---|
| Base forecast | AR(3) on log-flow, refitted yearly; score = log-flow − forecast |
| Calibration / evaluation | 1980–1989 / 1990 – mid-2025 |
| Target levels α | 10⁻², 10⁻³, 10⁻⁴ |
| ACI threshold level α₀ | 0.02 (default); 0.05 as sensitivity |
| ACI step size γ | 0.005 |
| GPD fit | Probability-weighted moments, last W = 3,650 days, refit every 30 days, at least 10 excesses |
| Calibration | Parametric bootstrap, B = 300 |
| CUSUM | Two-sided, h = 5, ratio 1.5; window reset to 730 days on alarm, then regrows |
| Dependence extension | n_eff = θ̂·n (intervals estimator), runs declustering r = 3 |

Random seeds are fixed: seed 0 for the bootstrap calibration of every river; seed 2026 for the simulation study, combined with the replication number and the scenario; seed 0 for drawing the 60-river sensitivity sample; and seed 1 for drawing the 150 rivers of the first held-out run.

## Installation

On Google Colab most packages are already installed. To run locally:

```
pip install -r requirements.txt
```

Notebook `05` also needs R with the `ExtremeConformal` package.

## Citation

If you use this code, please cite the thesis and this archive:

Kaledzi, E. (2026). *Adaptive extreme conformal prediction: Code for the MPhil thesis* (Version 1.0.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24946088

See also `CITATION.cff`.

## Licence

MIT. See `LICENSE`.
