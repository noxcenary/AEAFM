# AEAFM --- Adjusted Earthquake Aftershock Forecasting Model

**A research-oriented pipeline for probabilistic aftershock forecasting,
combining statistical seismology with machine learning.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](pipeline/requirements.txt)
[![Data](https://img.shields.io/badge/Data-USGS%20ComCat-orange)](https://earthquake.usgs.gov/data/comcat/)
[![Status](https://img.shields.io/badge/Project-research%20prototype-informational)]()

AEAFM studies whether machine-learning models can improve aftershock
count forecasts when supplied with forecasts from established
statistical seismology models. It builds an end-to-end workflow covering
catalogue acquisition, sequence identification, model fitting, held-out
evaluation, plots, and interactive spatial maps.



------------------------------------------------------------------------

## At a glance

  ----------------------------------- -----------------------------------
  Study region                        California

  Catalogue                           USGS ComCat, 2000--2024

  Download threshold                  Magnitude ≥ 2.0

  Modelling completeness              (M_c = 2.50) in the reported run

  Catalogue events                    103,545 downloaded; 102,595 after
                                      NaN cleaning

  Independent sequences               160

  Forecast horizons                   Days 1--2, 1--3, and 1--7 after the
                                      mainshock

  Spatial resolution                  0.1° × 0.1° grid

  Main hybrid                         Stacked Poisson XGBoost using
                                      physics-model forecasts as features
  ----------------------------------- -----------------------------------

The figures above describe the validation run dated **4 December 2026**.
See the [full validation report](pipeline/VALIDATION_REPORT.md) for the
split audit, metrics, consistency tests, and limitations.

## Why this project?

Aftershock sequences are clustered in time and space. A useful model
must estimate more than whether an event occurs: it should estimate
event counts, spatial concentration, and magnitude distributions while
being evaluated on genuinely unseen sequences.

AEAFM compares classical statistical baselines with tree-based machine
learning and a hybrid model. The central experiment is whether forecasts
from physical/statistical models provide useful information to a
machine-learning model beyond engineered sequence features alone.

## Modelling approach

### 1. Catalogue processing

-   Retrieve earthquake events from the USGS ComCat catalogue for the
    California study region.
-   Estimate magnitude of completeness using a Maximum Curvature
    estimate with a +0.2 correction and an MLE/GOF cross-check.
-   Apply a minimum completeness threshold of (M_c >=2.5) for
    the reported modelling run.
-   Identify independent sequences using Gardner--Knopoff space-time
    windows.
-   Construct causal features from the first day after the mainshock;
    score target windows after that first day.

### 2. Baseline models

The pipeline includes:

-   **Poisson:** reference count-rate baseline.
-   **Omori--Utsu:** temporal decay of aftershock activity.
-   **Reasenberg--Jones:** magnitude-dependent aftershock count model.
-   **ETAS:** self-exciting temporal point-process baseline.
-   **Random Forest and XGBoost:** machine-learning baselines using
    engineered sequence features.
-   **Gutenberg--Richter:** magnitude-frequency relationship used in
    magnitude modelling.

### 3. Hybrid Physics + ML model

The primary hybrid is a **stacked Poisson XGBoost model**. It receives
engineered sequence features alongside rate forecasts from the Omori/RJ,
ETAS, and Poisson models. Its objective is Poisson count loss.

To reduce leakage in the training features, physics-model predictions
for the hybrid's training rows are generated using grouped five-fold
out-of-fold predictions. The final test sequences are kept out of model
fitting and validation-based selection.



## Evaluation design

AEAFM uses a chronological, sequence-level split rather than randomly
splitting individual earthquakes:

  Split          Sequences Mainshock period
  ------------ ----------- ------------------
  Training             112 2000--2016
  Validation            24 2016--2020
  Test                  24 2021--2024

A minimum seven-day embargo is enforced between split boundaries. The
reported audit found a 13.7-day train-to-validation gap and a 181.4-day
validation-to-test gap.

Evaluation covers:

-   **Count forecasts:** MAE, RMSE, Poisson log-likelihood, and
    negative-binomial log-likelihood.
-   **Occurrence forecasts:** precision-recall AUC and Brier skill.
-   **Relative skill:** information gain per event against ETAS, with
    sequence-level cluster-bootstrap confidence intervals.
-   **Forecast consistency:** custom CSEP-style N-, L-, and CL-tests.
-   **Spatial forecasts:** grid-based spatial likelihood,
    precision-recall, hit rates, Molchan area, and an S-test.
-   **Magnitude forecasts:** magnitude-bin evaluation and an M-test.

The repository describes these as **CSEP-style tests**; this project
should not be represented as officially CSEP-certified.



## Spatial forecasting and visual outputs

The pipeline generates spatial forecasts on a 0.1° × 0.1° grid, along
with static plots and interactive Folium maps.

-   [Generated plots](pipeline/outputs/plots/)
-   [Interactive maps](pipeline/outputs/maps/)
-   [Validation report](pipeline/VALIDATION_REPORT.md)

Open the HTML map files in a browser to explore the spatial outputs.
These are model visualisations, not deterministic predictions of where
the next earthquake will occur.

## Repository structure

``` text
AEAFM/
├── README.md
├── figures/
└── pipeline/
    ├── 01_download_usgs.py
    ├── 02_identify_sequences.py
    ├── 03_baselines_and_hybrid.py
    ├── 04_evaluate_csep.py
    ├── 05_plot_results.py
    ├── 06_folium_maps.py
    ├── 07_validation_report.py
    ├── colab_pipeline.ipynb
    ├── requirements.txt
    ├── VALIDATION_REPORT.md
    ├── data/
    └── outputs/
        ├── plots/
        └── maps/
```

## Running the project

The repository includes a Google Colab notebook for running the
pipeline:

1.  Open
    [`pipeline/colab_pipeline.ipynb`](pipeline/colab_pipeline.ipynb) in
    Google Colab.
2.  Follow the notebook cells in order.
3.  Review the generated evaluation outputs and validation report.

For a local Python environment, install the listed dependencies:

``` bash
git clone https://github.com/noxcenary/AEAFM.git
cd AEAFM
python -m venv .venv
```

Activate the environment, then run:

``` bash
pip install -r pipeline/requirements.txt
```

Run the numbered scripts in order, beginning with `01_download_usgs.py`
and ending with `07_validation_report.py`. The scripts share
intermediate data under `pipeline/data/` and write visual outputs under
`pipeline/outputs/`. Check each script's command-line options before
running it; the notebook is the recommended guided entry point.

## Technology

-   **Language:** Python
-   **Data and numerical computing:** NumPy, pandas, SciPy
-   **Machine learning:** scikit-learn, XGBoost
-   **Visualisation:** Matplotlib, Folium, Branca
-   **Data source:** USGS ComCat

## Next steps

-   The reported results are from one held-out chronological test period
    and a finite set of 24 test sequences.
-   The seven-day hybrid-versus-ETAS information-gain confidence
    interval crosses zero; stronger comparative evidence is still
    needed.
-   Some consistency tests are not passed at every forecast horizon.
-   The current study is regional; results should not be assumed to
    transfer to other seismic regions without new validation.
-   The pipeline is a research prototype, not an operational forecasting
    service.

Further work should focus on rerunning the full pipeline to refresh the
report, strengthening sequence-level uncertainty analysis, checking
calibration across different productivity regimes, and validating the
methodology on additional regions and time periods.

## Data and references

-   [USGS ComCat earthquake
    catalogue](https://earthquake.usgs.gov/data/comcat/)
-   [USGS Operational Aftershock Forecasting ---
    background](https://earthquake.usgs.gov/data/oaf/background.php)
-   [USGS Operational Aftershock Forecasting ---
    overview](https://earthquake.usgs.gov/data/oaf/overview.php)

