[README.md](https://github.com/user-attachments/files/36014687/README.md)
# ERCOT joint vs independent load forecasting

MIS 382N Advanced Machine Learning (Prof. Joydeep Ghosh), The University of Texas at Austin, Fall 2026
Team: Cole Pylant, Jennifer Xu, Anthony Truong, Nagasubramanian Thiyagarajan, Tzevon Lovejoy-Hall

**Blog:** [`index.html`](index.html), published with GitHub Pages at this repository's Pages site (Settings → Pages).

**Question.** Does forecasting ERCOT's eight weather zones jointly (one model sees all eight zones' recent load) produce better next-day hourly forecasts than forecasting each zone independently?

**Answer.** For the pretrained foundation models, yes, modestly: on the locked 2025 holdout, joint input lowered MAE by 2.61% (Timestral-28M) and 4.84% (TimesFM 3), with 95% block-bootstrap intervals above zero. The gain survives placebo, zone-order, history-length and bootstrap-block checks. For LightGBM we trained ourselves, no: joint input hurt on raw load and made no difference after MSTL decomposition (2024, exploratory).

## Repository layout

| Path | Contents |
|---|---|
| `index.html` | The blog (self-contained; open in any browser) |
| `notebooks/` | All Colab notebooks, numbered in run order (below) |
| `data/raw/` | ERCOT `Native_Load_YYYY.zip` archives, 2019–2025 |
| `data/processed/` | Canonical hourly table and forecast-origin manifests (output of Notebook 02) |
| `data/audit_reports/` | DST and May 2021 zone-sum mismatch checks |
| `results/` | Metrics tables, bootstrap tables and a `protocol.json` per stage |

Full prediction files larger than 25 MB are not in this repository; every notebook regenerates its own outputs.

## Setup

1. Open a notebook in Google Colab (File → Upload notebook, or open it from GitHub). CPU is enough; the foundation-model notebooks are slow on CPU.
2. The notebooks read and write under `/content/drive/MyDrive/AML_ERCOT_Project`. Copy this repository's `data/` folder (and `results/`, for the analysis notebooks) into a folder with that name in your Google Drive, or change the `PROJECT` path in the first code cell.
3. Each notebook installs what it needs in its first cells (pandas, NumPy, LightGBM 4.x, statsmodels, and the Timestral and TimesFM packages).
4. Run the notebooks in the order below. Raw data source: ERCOT hourly load archives, https://www.ercot.com/gridinfo/load/load_hist

## Run order

| Notebook | What it does |
|---|---|
| `ERCOT_01B_Anomaly_Investigation_Colab` | Audits the seven archives: hour-ending labels, 23-hour DST days, the 48-row May 17–18 2021 zone-sum mismatch |
| `ERCOT_02_Preprocessing_Colab` | Builds the canonical 61,368-hour table and forecast-origin manifests (1,748 training evenings 2019–2023, 362 in 2024, 361 in 2025) |
| `ERCOT_03_Baseline_Models_Colab` | Seasonal naive and LightGBM (one model per zone, fit on 2019–2023); training-period peak thresholds |
| `ERCOT_04_Timestral_Pilot_Colab`, `ERCOT_05_TimesFM3_Pilot_Colab`, `ERCOT_06_Matched_Pilot_Comparison_Colab` | 12-day pilots checking APIs, shapes, quantiles and target matching |
| `ERCOT_07_Expanded_Validation_2024_Colab`, `ERCOT_07B_Validation_Diagnostics_Colab` | Full 2024 validation for the foundation models and diagnostics; robustness extensions (672-hour history, placebo, zone order, 50/80/90% intervals) |
| `ERCOT_08_Freeze_Check_Colab` | Checks the configuration before the holdout is opened |
| `ERCOT_09_Holdout_Cleaned` | One-time 2025 holdout run |
| `ERCOT_10_Final_Analysis_Colab` | Paired 7-day block bootstrap, zone, peak and interval results; block-length, equal-weight zone and runtime checks |
| `ERCOT_11_Report_Figures_Colab`, `ERCOT_11B_Eight_Model_Comparison_Error_Bars_FIXED` | Report figures and error bars |
| `ERCOT_11_MSTL_Residual_LightGBM_Pilot` | Exploratory MSTL + residual LightGBM pilot (60 dates, 672-hour context) |
| `ERCOT_12_Regional_Demand_and_Model_Diagnostics_Colab` | Zone load growth, variability and correlation diagnostics |
| `ERCOT_13_MSTL_LightGBM_Joint_Full2024` | MSTL + LightGBM 2 × 2 on 2024: raw vs remainder, independent vs joint |

Exploratory 2024 follow-ups (robustness extensions, rolling LightGBM retraining, MSTL experiments) were run after the 2025 holdout was opened. They are reported as exploratory, not as new holdout results.

## Fixed protocol (main experiment)

- Task: at each daily forecast origin, predict the next 24 hourly loads for all eight zones from the previous 336 hours.
- Split: 2019–2023 fit, 2024 validation and all design decisions, 2025 holdout scored once after the configuration was frozen.
- Models: seasonal naive (same hour, previous week); LightGBM (250 trees, learning rate 0.05, 31 leaves, min 40 samples per leaf, L2 1.0, seed 42); `mistralai/Timestral-28M` and `google/timesfm-3.0-pytorch`, zero-shot, each independent and joint.
- Metrics: MAE, RMSE, WAPE, peak-hour MAE (training-period 95th-percentile thresholds), prediction-interval coverage and width.
- Uncertainty: paired daily MAE differences, 7-day moving-block bootstrap, 3,000 resamples.

## Known open items

- The monthly rolling-LightGBM retraining notebook (blog Figure 7) is not yet in `notebooks/`.

## Attribution

Pretrained models: Mistral AI Timestral-28M; Google Research TimesFM 3. Libraries: LightGBM, statsmodels (MSTL), pandas, NumPy, Matplotlib, joblib. Data: ERCOT. See the Canvas submission document for reused components and the statement on AI-assisted code.
