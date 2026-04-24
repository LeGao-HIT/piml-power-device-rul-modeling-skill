# Evaluation Protocol

Use this protocol to evaluate power-device degradation, PIML, and RUL models without leakage.

## Recommended Split Methods

Choose the split according to the generalization claim:

- Device-level split: hold out complete device trajectories. Use for generalization to unseen devices under known stress conditions.
- Device plus batch split: hold out devices grouped by wafer, lot, package batch, module, fixture, or campaign when batch effects are plausible.
- Condition-level split: hold out complete stress conditions. Use for cross-temperature, cross-current, cross-voltage, cross-dose, cross-bias, or mission-profile generalization claims.
- Leave-one-condition-out: repeat condition-level evaluation across each condition when enough conditions exist.
- Time-prefix evaluation on held-out devices: expose only an early prefix of each held-out trajectory and predict future degradation or RUL.
- External validation: test on a separate campaign, converter, lab, or measurement setup when deployment robustness is claimed.

Do not use random time-point splitting for RUL/lifetime claims when samples from the same device trajectory can cross splits.

## Metrics for Trajectory Prediction

Use trajectory metrics when predicting degradation signals, health indices, or future trajectories:

- MAE or RMSE over future health-indicator values.
- Normalized RMSE when signal scales differ across devices or conditions.
- Dynamic time or horizon-specific error for multi-step forecasts.
- Threshold-crossing time error when a predicted trajectory implies EoL.
- Monotonicity violation rate when monotonic degradation is claimed.
- Stress-stratified error by temperature, current, voltage, dose, gate bias, or condition.

Report whether errors are computed at all time points, selected horizons, early prefixes, or near-EoL regions.

## Metrics for RUL Prediction

Use RUL metrics when predicting remaining cycles, hours, stress time, or dose to EoL:

- MAE and RMSE in the native lifetime unit.
- Relative error or percentage error with caution near zero RUL.
- Prognostic horizon: earliest time at which predictions remain within an acceptable error band.
- Alpha-lambda or horizon-based accuracy when the field expects prognostics metrics.
- C-index or time-dependent concordance for survival-style ranking.
- Negative log likelihood for probabilistic RUL models.
- Pinball loss for quantile RUL predictions.
- Coverage and interval width for prediction intervals.

Do not score censored samples as if their true RUL is exactly known unless the metric supports censoring.

## Early Prediction Evaluation

Evaluate early prediction by restricting available history:

- Fixed fraction prefixes: first 10%, 20%, 30%, 50% of observed life.
- Fixed time/cycle prefixes: first N cycles, hours, or dose units.
- Fixed distance from EoL: only if this is available in hindsight and clearly reported as retrospective analysis.
- Online rolling prediction: update prediction at each checkpoint using only past data.

For each prefix, report:

- Number of devices that have enough prefix data.
- Failed versus censored composition.
- Error versus prediction horizon.
- Calibration or interval coverage if uncertainty is reported.

## Cross-Condition Generalization

When claiming cross-condition generalization:

- Hold out entire stress conditions, not just devices within each condition.
- Report condition metadata for train and test.
- Avoid choosing held-out conditions after inspecting test performance.
- Compare interpolation within stress range against extrapolation outside the tested range.
- Report whether condition variables are directly used by the model.
- Include uncertainty or explicit limitation for extrapolation.

## Uncertainty Calibration Metrics

Use uncertainty metrics when the model reports distributions, quantiles, intervals, or survival probabilities:

- Prediction interval coverage probability.
- Mean prediction interval width.
- Calibration curves for interval coverage.
- Expected calibration error for event probabilities when applicable.
- Brier score or integrated Brier score for survival probabilities.
- Negative log likelihood for probabilistic targets.
- Pinball loss for quantiles.
- Conformal coverage on validation-calibrated intervals.

Calibrate using validation data only. Do not tune uncertainty intervals on the test set.

## Baseline Checklist

Include baselines appropriate to the available data:

- Last-value or persistence baseline for trajectory forecasting.
- Linear, exponential, power-law, log-linear, or empirical degradation extrapolation.
- Stress-life model such as Arrhenius-like, Coffin-Manson-like, inverse-power, or Eyring-like when justified.
- Classical regressors: ridge, random forest, gradient boosting, Gaussian process.
- Survival models: Kaplan-Meier, Cox model, accelerated failure time, random survival forest, or discrete-time survival.
- Non-physics neural sequence model with the same inputs as the PIML model.
- Simple uncertainty baseline such as ensembles or quantile regression when uncertainty is claimed.

## Ablation Checklist

Ablate:

- Each physics loss or constraint.
- Each stress metadata group.
- Each signal group: electrical indicators, thermal indicators, waveform features, switching-window features, offline characterization.
- Latent damage state versus direct RUL regression.
- Censoring-aware loss versus failed-only training.
- Device-level split versus weaker split only as a diagnostic, not as the main claim.
- Train-only normalization versus any proposed normalization alternative.
- Uncertainty module or calibration step.

## Common Evaluation Mistakes

Avoid these mistakes:

- Randomly splitting time points from the same degradation trajectory.
- Choosing EoL thresholds after looking at test data.
- Normalizing by final device value, full-life maximum, or observed failure time.
- Reporting high accuracy on mixed train/test points from the same device.
- Excluding censored devices without explaining the bias.
- Comparing a PIML model only against weak baselines.
- Reporting cross-condition performance without holding out complete conditions.
- Tuning hyperparameters, loss weights, or early stopping on the test set.
- Evaluating online RUL using offline measurements unavailable during operation.
- Reporting uncertainty without calibration, coverage, or interval width.
