# Capstone Project Proposal: Predictive Quality & Stability Optimization for Smart Cockpit Platforms

- **EDA & Baseline Notebook:** [notebooks/Assignment20_1_EDA_Baseline.ipynb](notebooks/Assignment20_1_EDA_Baseline.ipynb)

## 1. Research Question
How can telematics and CAN-bus / OBD-II operational data from connected vehicle and smart cockpit platforms be leveraged to predict and mitigate software instability, thermal throttling, and high-stress operating states prior to customer impact?

## 2. Dataset & Methodology Updates Since Module 16
- **Methodology Continuity:** Retains the Module 16 methodology—exploratory data analysis (EDA), rolling/interaction feature engineering, an interpretable `LogisticRegression` baseline for Module 24 ensemble comparison (`RandomForestClassifier`, `XGBoost`), and imbalanced-aware evaluation metrics (`Precision`, `Recall`, `F1-Score`, `ROC-AUC`).
- **Dataset Substitution & Proxy Rationale:** Because proprietary OEM smart cockpit cloud telemetry, Diagnostic Trouble Codes (DTCs), and OTA update logs are restricted by confidentiality constraints, this phase adopts the public **OBD-II & CAN-Based Driving Behavior Dataset** (`OBD-II Driving Data - Classified.csv`, aggregating 555,000 raw rows and 35 columns across 3 drivers/vehicles in `Data_Driver1.csv`–`Data_Driver3.csv`) as an open, reproducible vehicle sensor and bus proxy dataset. Using this proxy enables rigorous validation of the data cleaning, time-series rolling feature engineering, and baseline classification pipeline prior to enterprise log deployment.

## 3. Data Cleaning, Outlier Analysis & Feature Engineering
- **Cleaning & Deduplication:** Loaded the dataset using `latin1` encoding, standardized Spanish-language ECU/OBD-II column names, verified zero missing values, and removed **67,667 exact duplicate rows (12.19%)**, yielding **487,333** clean records (`Label == 1` represents **78.50%** of observations).
- **Outlier Analysis & Feature Engineering:** Evaluated IQR bounds across key thermal and powertrain variables (e.g., engine coolant temperature `86.42 ± 3.43 °C`, 11.92% outside IQR; catalyst temperature `657.00 ± 73.53 °C`, 0.66% outside IQR; calculated engine load `37.75 ± 32.70%`), and engineered domain-informed interaction features (`temp_delta_ambient`, `catalyst_delta_ambient`, `thermal_load_idx`, `rpm_per_speed`) alongside 5-step rolling mean and standard deviation features grouped by `Conductor_ID` to prevent cross-driver leakage.

## 4. Exploratory Data Analysis (EDA) & Baseline Results
- **Key EDA Findings:**
  - Thermal indicators (`Coolant_Temp_C`, `Catalyst_C`, `Temp_Delta_Amb`) and engine load/speed signals exhibit distinct distributions and strong correlations across operating states.
  - Short-window rolling statistics capture localized signal dynamics and variability that single-timestamp snapshots alone smooth over.
- **Metric Rationale:** `ROC-AUC` and `F1-Score` (complemented by `Precision` and `Recall`) are selected as primary metrics because operational stress/anomaly classification involves class imbalance (`78.50%` vs. `21.50%`) and asymmetric costs between missed high-risk events (false negatives) and false alerts (false positives).
- **Baseline Model (`LogisticRegression`) Test Results:**
  - **Accuracy:** `0.9996`
  - **Precision:** `0.9999`
  - **Recall:** `0.9997`
  - **F1-Score:** `0.9998`
  - **ROC-AUC:** `1.0000`

## 5. Business Intelligence & Stakeholder Impact
In Software-Defined Vehicles (SDVs), smart cockpit and vehicle electronic stability directly shapes customer trust, warranty claims, and dealership service load. Translating OBD-II/CAN telemetry patterns into early risk indicators provides product managers, quality executives, and reliability teams with an empirical basis for setting engineering thermal/load guardrails, refining diagnostic rules, and scheduling safer OTA rollouts before issues impact drivers.

## 6. Next Steps (Module 24)
- Benchmark tree-based and gradient boosting ensembles (`RandomForestClassifier`, `XGBoost`) against the `LogisticRegression` baseline, incorporating `GroupKFold` cross-validation by `Conductor_ID` to assess cross-driver generalization.
- Conduct error analysis, tune decision thresholds to balance `Recall` and `Precision`, and compile the final executive brief for technical and non-technical stakeholders.
