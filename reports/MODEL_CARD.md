# Model Card: Basketball Movement Efficiency (Elastic Net)

## 1. Model Overview
* **Model Name & Type:** Elastic Net Regressor (selected optimal model), benchmarked against baseline Linear Regression, Support Vector, and Random Forest.
* **Configuration & Preprocessing:** `l1_ratio = 1.0` (Lasso regularization) and `alpha = 0.0536` selected via `ElasticNetCV`, with numeric features scaled via `StandardScaler` and `movement_type` one-hot encoded inside a modular preprocessing script using `GroupShuffleSplit` on `player_id` (70% train / 15% validation / 15% test).

## 2. Use Context
* **Purpose & Use Case:** Predicts a player's `movement_efficiency_score` from wearable biomechanical sensor data across basketball moves (such as defensive shuffle, chest pass, or shooting movements) to give amateur players accessible, coachable feedback.
* **Intended Users:** Amateur basketball players and coaches looking for skill improvement outside high-budget professional setups.
* **Inputs & Predictions:** 23 retained input features and target variable `movement_efficiency_score`. 22 columns were excluded to prevent data leakage and irrelevant variables.
* **Out-of-Scope & Unsuitable Uses:** Not suitable as a sole coaching, training, or medical decision-maker; not validated for clinical rehab, high-stakes selection, or players poorly represented in the training data.

## 3. Data & Evidence
* **Dataset Source:** Biomechanical Basketball Shooting Dataset (uploaded on Kaggle by Zayn1999, 2026, CC0 Public Domain license).
* **Evaluation Metrics (Test Set):**
  * **Elastic Net (selected):** MAE ≈ 3.24057, RMSE ≈ 4.00687, R² ≈ 0.67467 (using only 5 non-zero features).
  * **Baseline Linear Regression:** MAE ≈ 3.23809, RMSE ≈ 4.00636, R² ≈ 0.67475.
  * **Support Vector (`kernel='linear'`, `c=0.1`):** MAE ≈ 3.23761, RMSE ≈ 4.00416, R² ≈ 0.67511.
  * **Random Forest (tuned):** MAE ≈ 3.42685, RMSE ≈ 4.25535, R² ≈ 0.63307.
* **Subgroup & Slice Checks:** Grouped splitting by `player_id` prevented player leakage across train, validation, and test splits. Performance stayed consistent between validation and test splits for linear models. Demographic subgroups (age, sex, height, skill) are not present in the dataset.
* **Representative Failures (Error / Residual Analysis):** Most test residuals fall within roughly ±5 score points (nearly all within ±8), with occasional larger misses around ±10 to ±13. Elastic Net, Linear Regression, and Support Vector show symmetric zero-centered residuals and roughly constant variance while Random Forest shows wider residual spread and a slight drift toward the upper right. ElasticNet retained `movement_stability_score` (2.9612), `balance_score` (2.9409), `vertical_jump_height_cm` (2.1585), `center_of_mass_velocity_m_s` (2.1372), and `movement_symmetry_pct` (1.9585).

## 4. Limitations & Ethical Considerations
* **Known Failure Modes & Degradation:** Assumes linear feature relationships, so complex non-linear biomechanical interactions or unconventional techniques can cause larger errors.
* **Bias & Fairness Risks:** The dataset lacks demographic attributes (height, weight, sex, age) and injury history, creating fairness and generalization risks for women, youth, older players, or players outside average basketball physique.
* **Privacy & Data Protection:** Uses public/anonymized biomechanical records without uncontrolled personal or confidential data, and scores reflect statistical correlation rather than proven causation.
* **Societal & Environmental Impact:** Over-reliance on a single numeric movement efficiency score could push players toward rigid mechanics or training strain if used without coaching or medical judgement. Pruning 23 features to 5 reduces computational time and data storage needs.

## 5. Next Steps & Plan
* **Update & Retraining Strategy:** Test retraining linear models strictly on the 5 surviving features.
* **Incident-Response Plan:** Treat predictions strictly as advisory guidance alongside qualified coaches or medical staff, and fall back to manual coaching review if input sensors are noisy or predictions appear unreliable.
