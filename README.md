# V4 Bank Credit Risk Platform

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](requirements.txt)
[![DuckDB 2.0](https://img.shields.io/badge/DuckDB-2.0.0-FFF000?logo=duckdb&logoColor=black)](requirements.txt)
[![Parquet ZSTD](https://img.shields.io/badge/Storage-ZSTD%20Parquet-2a78d6)](residential_mortgage/01_data_foundation/01_ingestion_design.md)
[![Regulatory Framework](https://img.shields.io/badge/Framework-UK%20PRA%20%7C%20CRR%20%7C%20IFRS%209-0d366b)](residential_mortgage/_settings/regulatory_parameters.py)

An end-to-end **UK PRA / CRR / IFRS 9 residential mortgage credit risk platform** evaluated empirically against **26 years of US Fannie Mae loan performance histories (`2000Q1`–`2025Q4`)**, built on DuckDB + ZSTD Parquet with a self-contained stratified sample database committed in Git.

> **Sample-First & Clone-Ready:** Every script and notebook defaults to the **0.03% per-quarter stratified sample DuckDB** (`44.05 MB`, tracked in Git) with identical table schemas (`loans_table`, `loan_monthly_view`, full macro & catalogue tables), so anyone cloning this repo can execute the analytics pipeline, notebooks, and unit tests locally without downloading 90 GB of raw files.

---

## At a Glance

### Data Scale & Engineering Footprint

| Store / Dataset | Scale | Storage & Git Policy |
|---|---|---|
| **Full Loan Performance Lake** | `57,597,528` unique loans · `3,314,483,004` monthly rows · `104` quarters (`2000Q1`–`2025Q4`) · `USD 12.63T` original UPB | `~26.04 GB` ZSTD Parquet + `~2.22 GB` `mortgages.duckdb` *(gitignored; `--full` opt-in)* |
| **Stratified Sample DB (`0.03%`)** | `17,275` unique loans across all `104/104` quarters · `994,063` monthly rows behind `loan_monthly_view` | `44.05 MB` `mortgages_sample.duckdb` + `27.80 MB` `module2_sample.duckdb` *(tracked in Git)* |
| **Macroeconomic & HPI Series** | `322` monthly rows (`FEDFUNDS`, `UNRATE`) · `5,406` quarterly state HPI rows (`51` states/DC, FHFA) | Stored directly in both DBs (`macro_monthly_table`, `macro_state_hpi_table`, `macro_economic_mart`) |

### Headline Portfolio Findings (`0.03%` Stratified Sample)

> Metrics queried directly from Module 2 reconciled marts in [18_portfolio_findings.md](residential_mortgage/00_data/processed/module_outputs/02_portfolio_analytics/sample/18_portfolio_findings/18_portfolio_findings.md). Statistical estimates carry 95% confidence intervals and method notes where applicable.

| Domain | Observed Metric (`0.03%` Sample) | Source Mart |
|---|---|---|
| **Long-Run 12m PD** | `0.9747%` count-weighted across complete windows (`<= 2024-12`) | `default_rate_history_mart` |
| **Asset Correlation** | `0.0553` implied Vasicek $\rho$ vs. `0.1500` CRR retail residential IRB benchmark | `implied_correlation_mart` |
| **IFRS 9 30-Day Backstop** | `2m_first` 12m conversion `67.10%` (`95% CI: 63.69%–70.34%`, Wilson; `512/763`) vs. `0.50%` (`0.40%–0.62%`) for current accounts | `roll_30day_evidence_mart` |
| **State HPI Downturn** | Worst peak-to-trough declines: `NV -59.4%`, `AZ -49.7%`, `CA -47.1%`, `FL -46.6%` (`2006`–`2011`) | `state_hpi_peaktotrough_mart` |
| **Workout Severity & FSD** | `28.21%` net loss severity (`USD 10.02M` loss / `USD 35.52M` UPB across `231` credit exits); `46.17%` mean forced-sale discount (`210` liquidations) | `default_outcomes_mart` |
| **Macro Lead-Lag Link** | Peak 12m DR correlation with `UNRATE` at lag 3m ($r = +0.689$) and national HPI YoY change at lag 9m ($r = -0.616$) | `economy_correlations_mart` |

---

## Visual Showcase (`0.03%` Stratified Sample)

| Default Rate History & Downturns | State Peak-to-Trough HPI Drawdowns |
| :---: | :---: |
| ![12-Month Default Rate History](residential_mortgage/00_data/processed/module_outputs/02_portfolio_analytics/sample/07_default_rate_history/07_default_rate_history.png) | ![State Peak-to-Trough HPI Drawdowns](residential_mortgage/00_data/processed/module_outputs/02_portfolio_analytics/sample/06_current_ltv/06_hpi_drawdowns.png) |
| *Rolling 12m default rate & Vasicek downturn framing (`07_default_rate_history.py`)* | *FHFA state house-price peak-to-trough falls (`06_current_ltv.py`)* |
| **IFRS 9 30-Day Arrears Conversion** | **Credit Score × Original LTV Risk Grid** |
| ![30-Day Backstop Conversion](residential_mortgage/00_data/processed/module_outputs/02_portfolio_analytics/sample/03_roll_rates/03_30day_backstop_conversion.png) | ![FICO by LTV Bad Rate Heatmap](residential_mortgage/00_data/processed/module_outputs/01_data_foundation/sample/02_eda/charts/eda_07e_bad_rate_fico_by_ltv.png) |
| *12m & lifetime default conversion by initial delinquency (`03_roll_rates.py`)* | *Provisional 24m outcome bad rate across FICO & LTV bands (`02_eda.ipynb`)* |

---

## Architecture Pipeline

```mermaid
flowchart LR
    RAW["Raw Data: Fannie Mae ZIP + FRED / FHFA"] --> M0["Module 0 (00_data): Parquet Lake, mortgages.duckdb & 0.03% Sample DB"]
    CFG["_settings/: TOMLs, config.py, regulatory_parameters.py & windows.py"] --> M0
    CFG --> M1
    CFG --> M2
    M0 --> M1["Module 1 (01_data_foundation): 78-Field Leakage Audit, Catalogue, EDA & Windows"]
    M1 --> M2["Module 2 (02_portfolio_analytics): 19-Script Pipeline & Reconciled Marts"]
    M2 --> OUT["module_outputs/: Isolated sample/ vs. full/ Marts & PNGs"]
    OUT --> M38["Modules 3–8 (Planned): PD, LGD/EAD, IFRS 9, Basel 3.1, Stress Testing & MRM"]
```

- **DuckDB + Parquet Split:** Full production runs (`--full`) keep monthly records compressed in quarterly ZSTD Parquet behind `loan_monthly_view`, while default sample runs execute standalone against `mortgages_sample.duckdb`.
- **Single Source of Truth:** All operational knobs (`paths.toml`, `sampling.toml`, `compute.toml`, `sources.toml`), regulatory rules (`regulatory_parameters.py`), and time windows (`windows.py`) live together in [residential_mortgage/_settings/](residential_mortgage/_settings/).
- **Leakage Quarantine Before Modeling:** `03_leakage_audit.py` locks all `78` schema columns (`33` origination, `21` lagged `t-1` monthly, `19` quarantined target-only outcome/loss columns, `5` join/time keys) in `field_leakage_table`.

---

## UK Regulatory Scope & US Data Departures

Loan collateral and macro series (`FEDFUNDS`, `UNRATE`, FHFA HPI) are USD/US series evaluated under **UK PRA Rulebook** (CRR / IRB / SA / CRM effective Jan 2027), **SS11/13**, **SS4/24**, **PS9/24**, **IFRS 9**, **BoE BCST**, and **SS1/23**. The platform tracks `15` documented UK-vs-US departures (full narrative register in local gitignored `docs/departures_from_uk_rules.md`; active numeric thresholds and citations in [regulatory_parameters.py](residential_mortgage/_settings/regulatory_parameters.py); LGD discount rate derivations in [03_build_macro_tables.py](residential_mortgage/00_data/scripts/03_build_macro_tables.py)):

| Rule Area | UK PRA / IFRS 9 Rule | US Fannie Mae Adaptation |
|---|---|---|
| **Default Trigger** | `> 90` days past due; `£0 / 0%` retail materiality | Whole-month delinquency `>= 3` (`90–119` DPD), `N -> Y` modification flag, or credit exit `("02","03","09","15")` |
| **Probation Windows** | `3m` non-restructuring (Art. 178(5)(a)); `12m` distressed restructuring (Art. 178(5A)) | Implemented directly in [02_default_engine.py](residential_mortgage/02_portfolio_analytics/scripts/02_default_engine.py) |
| **COVID Payment Deferrals** | FCA/PRA `6m` hard cap (`2020-03-01` to `2021-03-31` start, `2021-07-31` end) | Overlaid onto longer US CARES Act forbearance plans in both `as_reported` and `covid_adjusted` tracks |
| **LGD Discount Rate** | Long-run `SONIA + 5%`; downturn `>= 9%` | Long-run `ROUND(FEDFUNDS + 5, 4)`; downturn `GREATEST(9, FEDFUNDS + 5)` in [03_build_macro_tables.py](residential_mortgage/00_data/scripts/03_build_macro_tables.py) |
| **Collateral Valuation** | Residential revaluation every `<= 5` years & immediate check on `> 10%` drop | Quarterly FHFA state HPI indexation with downward-only tracking in [06_current_ltv.py](residential_mortgage/02_portfolio_analytics/scripts/06_current_ltv.py) |

> Paragraph-level PRA Rulebook / SS4/24 wording verification flags are documented inline in [regulatory_parameters.py](residential_mortgage/_settings/regulatory_parameters.py) ahead of Modules 3–7 sign-off.

---

## Module Roadmap (`0`–`8`)

| # | Module | Location | Status | Highlights |
|---|---|---|---|---|
| **0** | **Data Ingestion & Sample DB** | [00_data/](residential_mortgage/00_data/) | **Complete** | 113-field layout mapper, ZSTD Parquet builder, FRED/FHFA macro + PRA discount loader, `0.03%` sample builder |
| **1** | **Data Foundation** | [01_data_foundation/](residential_mortgage/01_data_foundation/) | **Complete (Sample)** | Leakage audit (`78` fields), feature catalogue, `02_eda.ipynb` (`8/8 PASS`), `05_observation_windows.ipynb` *(macro pub-lag enforcement open ahead of M3)* |
| **2** | **Portfolio Analytics** | [02_portfolio_analytics/](residential_mortgage/02_portfolio_analytics/) | **Built & Verified** | `19` scripts (`00`–`18`) producing marts, snapshots, findings + `14/14` synthetic known-answer unit tests (`14/14` verified post-`_settings/`; tracked `module2_sample.duckdb` generated just prior to `_settings/` move with identical SQL; `--full` opt-in) |
| **3** | **Rating & PD** | [03_rating_and_pd/](residential_mortgage/03_rating_and_pd/) | **Planned (Stubs)** | Planned: application & behavioural scorecards, PIT/TTC PD, 15-grade scale, Pluto-Tasche validation (`7` unbuilt `sys.exit` stubs; `01`–`04` import `_settings.windows`) |
| **4** | **LGD & EAD** | [04_lgd_ead/](residential_mortgage/04_lgd_ead/) | **Planned (Stubs)** | Planned: workout & SS4/24 component LGD, `5%` floor, EL waterfall (`3` unbuilt `sys.exit` stubs) |
| **5** | **IFRS 9 ECL** | [05_ifrs9_ecl/](residential_mortgage/05_ifrs9_ecl/) | **Planned (Stubs)** | Planned: Stage 1/2/3 SICR triggers, Aalen-Johansen lifetime PD, multi-scenario ECL (`5` unbuilt `sys.exit` stubs) |
| **6** | **Basel 3.1 Capital** | [06_basel_capital/](residential_mortgage/06_basel_capital/) | **Planned (Stubs)** | Planned: SA loan-splitting, retail AIRB ASRF, output floor, Euler EC / RAROC (`3` unbuilt `sys.exit` stubs) |
| **7** | **Stress Testing** | [07_stress_testing/](residential_mortgage/07_stress_testing/) | **Planned (Stubs)** | Planned: ARDL macro satellites, Vasicek inversion, 5y BoE BCST projection, reverse stress (`3` unbuilt `sys.exit` stubs) |
| **8** | **Model Risk Management** | [08_model_risk_mgmt/](residential_mortgage/08_model_risk_mgmt/) | **Planned (Stubs)** | Planned: PRA SS1/23 / SR 11-7 inventory, soundness, monitoring (`2` `sys.exit` stubs under `scripts/` + `02_conceptual_soundness.md` & `03_validation_reports/` placeholders at module root) |

---

## 30-Second Quickstart

From the cloned repository root on Windows PowerShell (Python **3.12+**):

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Run all 14 synthetic known-answer tests + the 19-script Module 2 sample pipeline (0.03% DB)
.venv\Scripts\python.exe residential_mortgage\02_portfolio_analytics\tests\test_module2.py
.venv\Scripts\python.exe residential_mortgage\02_portfolio_analytics\run_module2.py
```

For step-by-step instructions across every module, notebook toggles (`EDA_FULL`, `WIN_FULL`), and `--full` execution, see the **[Technical Operator Runbook](residential_mortgage/README.md)**.

---

## Repository Structure & Key Links

The mortgage platform has nine numbered modules. Each has `scripts/`, `notebooks/`, and `tests/` folders. Saved results go to `residential_mortgage/00_data/processed/module_outputs/`, where Modules 1 and 2 keep sample and full runs apart.

```text
V4_bank-credit-risk-platform/
├── README.md                                     # Platform overview and key results
├── requirements.txt                              # Python packages needed to run the platform
├── .gitignore                                    # Excludes raw data and full databases, allows selected sample files
└── residential_mortgage/                         # Mortgage risk modules 0 to 8
    ├── _settings/                                # Shared file paths, risk rules, and reporting windows
    ├── 00_data/                                  # Data loading, sample builder, and saved outputs
    │   ├── raw/                                  # Source loan files and economic data
    │   └── processed/                            # Databases and module results
    │       └── module_outputs/                   # Saved results by module
    │           ├── 00_data/                      # Contains mortgages_sample.duckdb
    │           ├── 01_data_foundation/           # Module 1 results by sample or full run
    │           └── 02_portfolio_analytics/       # Module 2 results by sample or full run
    │               ├── sample/                   # Results from the 0.03% sample portfolio
    │               └── full/                     # Full-portfolio results are saved here after a full run
    ├── 01_data_foundation/                       # Data checks, field definitions, and observation windows
    ├── 02_portfolio_analytics/                   # Portfolio analysis
    │   ├── scripts/                              # Python scripts that run the analysis
    │   ├── notebooks/                            # Guides to the analysis scripts
    │   └── tests/                                # Tests of portfolio calculations
    └── 03_rating_and_pd/ .. 08_model_risk_mgmt/  # Planned modules for PD, LGD/EAD, IFRS 9, capital, stress testing, and model risk management
```

| Document | Description |
|---|---|
| [residential_mortgage/README.md](residential_mortgage/README.md) | Complete developer guide, `_settings/` reference & all execution commands |
| [residential_mortgage/00_data/README.md](residential_mortgage/00_data/README.md) | Module 0 ingestion scripts & data folder guide |
| [residential_mortgage/01_data_foundation/01_ingestion_design.md](residential_mortgage/01_data_foundation/01_ingestion_design.md) | DuckDB + Parquet storage design & scan benchmarks |
| [residential_mortgage/02_portfolio_analytics/README.md](residential_mortgage/02_portfolio_analytics/README.md) | Module 2 script-by-script reference & mart DAG (`00`–`18`) |
| [18_portfolio_findings.md](residential_mortgage/00_data/processed/module_outputs/02_portfolio_analytics/sample/18_portfolio_findings/18_portfolio_findings.md) | Auto-generated empirical summary from Module 2 sample marts |
| `residential_mortgage/00_data/raw/fannie_mae/references/fannie_mae_glossary_file_layout.pdf` | Source Fannie Mae 113-field schema specification (local raw reference) |
