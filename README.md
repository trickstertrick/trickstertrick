# Yusuf Ercan

**Statistics Undergrad · Fraud Operations, Shopper Risk & Quantitative Analytics**

B.S. Statistics (3rd Year) at **Yıldız Technical University (YTÜ)**, Istanbul. I build deterministic, leakage-free risk analytics pipelines combining statistical modeling, SQL rule evaluation, entity-linkage graphs, and cost-sensitive decision frameworks for **BNPL Fraud Operations**, **Shopper Risk**, and **Credit & Experimentation Analytics**.

---

## BNPL Fraud & Shopper Risk Operations Suite

An end-to-end 3-repository portfolio modeling Pay-in-4 BNPL checkout triage, behavioral Account Takeover (ATO) and fraud-ring network detection, and SQL fraud-rule governance under realistic unit economics, false-positive traps, and analyst SLA constraints.

| Repository | Methodology | Key Verified OOT Metrics (`SEED=42`) | Core Stack |
| :--- | :--- | :--- | :--- |
| **[`bnpl-fraud-triage-engine`](https://github.com/trickstertrick/bnpl-fraud-triage-engine)** | Chronological point-in-time velocity/entity features (`30,000` tx, `90` days), post-hoc Platt/Isotonic calibration, joint 3-zone cost-sensitive threshold optimization (`<= 4.0%` review cap), and discrete-event analyst queue SLA simulation (`15m` SLA, `2.5x` promo surge). | `hgb_platt` OOT ROC-AUC **`0.9165`** (PR-AUC `0.5882`, Brier `0.013696`). 3-zone triage (`2.99%` review rate) cuts OOT loss to **`$12,530.97`** — **`66.00%`** (`$24,327.09`) below Approve-All, **`53.96%`** below Naive `0.50`, and **`17.52%`** (`$2,662.15`) below Optimal Single while reducing false declines `0.74% -> 0.26%` (`70.71%` fraud GMV prevented). Under `2.5x` surge, Risk-Priority lifts high-risk fraud reviewed `<=15m` from **`9.09%` -> `96.36%`** and cuts SLA breaches **`88.00%` -> `48.00%`**. | Python, scikit-learn, SciPy, Matplotlib, pytest |
| **[`bnpl-ato-graph-detector`](https://github.com/trickstertrick/bnpl-ato-graph-detector)** | Dual-layer detection (`27,900` tx, `4,509` shoppers): strictly past-only behavioral ATO scoring with 24h entity trust maturation, specificity-weighted heterogeneous entity-linkage graph (`shopper ↔ device/card/address/IP`), and automated analyst case-review memo generation. | **ATO (Eval):** **`96.77%`** precision, **`100.00%`** recall (`0.9871` PR-AUC, `0.9998` ROC-AUC, `0.000511` FPR; `32/32` accounts, `100.00%` / `$42,707.36` dollar recall). **Fraud Rings (Eval):** **`100.00%`** precision, **`96.39%`** shopper recall (`80/83`), **`92.86%`** ring recall (`13/14`, `98.62%` / `$119,429.49` dollar recall). **`100.00%`** rejection on all FP traps (`0/260` gift shipments, `0/80` new devices, `0/6` shared NAT clusters / `0/117` shoppers, `0/12` benign families). Generates `10` prioritized analyst memos (`$68,284.64` exposure). | Python, NetworkX, NumPy, Pandas, Matplotlib, pytest |
| **[`shopper-risk-rule-backtester`](https://github.com/trickstertrick/shopper-risk-rule-backtester)** | Versioned past-only SQLite SQL fraud rules (`R01`–`R06` via CTEs, `RANGE` windows & self-joins) backtested out-of-time (`12,811` OOT orders / `$2,117,297.62` GMV), Leave-One-Out marginal dollar lift, shadow-mode threshold sweeps, `KEEP`/`TUNE`/`RETIRE` governance, and automated 5-sheet Excel audit workbook. | Active stack (`$84,209.40` net value, `35.51%` precision, `4.49%` FD rate) -> Post-governance stack (retire `R06` at **`-$16,331.27`** marginal value + tune `R03` `$750 -> $1,100`) lifts OOT net value to **`$103,770.41`** (**`+$19,561.01`** lift), boosts precision **`35.51%` -> `83.70%`**, and cuts false-decline rate **`4.49%` -> `0.48%`** (`495` false declines eliminated) at `63.12%` fraud recall (`64.71%` FPD recall). | SQLite SQL, Python, openpyxl (Excel), Matplotlib, pytest |

---

## Credit Risk, SQL/BI & Statistical Experimentation

| Repository | Scope & Methodology | Core Deliverables & Stack |
| :--- | :--- | :--- |
| **[`credit-risk-scorecard-psi`](https://github.com/trickstertrick/credit-risk-scorecard-psi)** | End-to-end retail credit risk scorecard featuring monotonic Weight of Evidence (WoE) & Information Value (IV) binning, Points-to-Double-Odds (PDO) scaling, out-of-time validation (Gini, KS, ECE, Hosmer-Lemeshow), Expected Loss (`PD × LGD × EAD`), and PSI/CSI population drift monitoring. | Python, scikit-learn, Statsmodels, Streamlit, pytest |
| **[`sql-bi-churn-cohort-pipeline`](https://github.com/trickstertrick/sql-bi-churn-cohort-pipeline)** | SQL + Python retention analytics pipeline built with CTEs, window functions, and automated data-quality audits, paired with funnel/RFM segmentation, Holm-Bonferroni hypothesis testing, calibrated churn probabilities, and executive BI views. | SQL, Python, scikit-learn, SciPy, Streamlit |
| **[`ab-experimentation-lab`](https://github.com/trickstertrick/ab-experimentation-lab)** | Interactive statistical experimentation workbench covering power & MDE analysis, naive peeking inflation vs. O'Brien-Fleming group sequential boundaries, CUPED variance reduction, and Bayesian A/B testing with Expected Loss decision rules. | Python, SciPy, Statsmodels, NumPy, Streamlit |

---

## Engineering & Statistical Standards

- **Leakage-Free Chronological Validation:** Strictly past-only feature and SQL window construction (`t < event_ts`), dedicated calibration/tuning splits, and locked out-of-time evaluation windows.
- **Deterministic Reproducibility:** Fixed seeds (`SEED=42`), versioned SQL rule files and configuration schemas, and reproducible `reports/metrics.json` exports that serve as a single source of truth for all reported numbers.
- **Calibrated Probabilities & Cost-Sensitive Decisions:** Explicit Brier Score and Expected Calibration Error (ECE) diagnostics paired with dollar-denominated loss functions (`chargeback + dispute fee` vs. `false-decline margin + shopper LTV`) and operational capacity constraints.
- **Operations-Ready Deliverables:** Stakeholder-ready outputs designed for Fraud Operations and Risk teams—including formatted multi-sheet `openpyxl` Excel governance workbooks, analyst-ready investigation case memos, and interactive Streamlit dashboards.
- **Automated Verification:** Modular Python packages backed by automated `pytest` suites testing temporal leakage guards, metric invariance, SQL rule behavior, and end-to-end artifact generation.

---

## Technical Stack

- **Languages & Querying:** Python, SQL (SQLite, PostgreSQL)
- **Analytics, ML & Graph:** scikit-learn, SciPy, Statsmodels, NetworkX, NumPy, Pandas
- **Reporting & Ops Tooling:** Excel Automation (`openpyxl`), Matplotlib, Streamlit
- **Engineering & Testing:** Git, GitHub CLI, `pytest`, structured JSON/Markdown reporting
