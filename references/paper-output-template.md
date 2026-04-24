# Paper Output Template

Use this template to turn a power-device degradation/RUL workflow into paper-ready method and experiment content.

## Problem Setup

State:

- Device type, package, and degradation mechanism of interest.
- Test protocol and stress conditions.
- Monitoring or characterization signals.
- Prediction task: trajectory forecasting, health-index estimation, RUL regression, survival probability, early warning, or cross-condition generalization.
- Deployment assumption: offline analysis, checkpoint prognosis, or online monitoring.

Example structure:

> This study addresses RUL prediction for [device type] subjected to [stress protocol]. The model uses [signals] measured at [sampling/checkpoint schedule] to predict [target] under [conditions]. The intended use case is [offline/online/early-warning/cross-condition].

## Dataset and Split Protocol

Report:

- Number of devices, failed devices, censored/runout devices, and stress conditions.
- Lifetime axis and measurement cadence.
- Feature extraction and preprocessing.
- Device-level split and, when relevant, condition-level split.
- Validation use for hyperparameter search, threshold tuning, early stopping, and calibration.
- Test set reserved for final reporting only.

Example structure:

> Complete device trajectories were grouped by physical device ID before splitting. No time points from the same device were shared across training, validation, and test sets. For cross-condition evaluation, all devices from [held-out condition] were excluded from training and used only for testing.

## EoL / Target Definition

Report:

- EoL threshold and source: reliability standard, datasheet criterion, domain rule, safety limit, or pre-registered empirical threshold.
- RUL calculation in cycles, hours, dose, or equivalent stress time.
- Handling of right-censored, runout, interrupted, or non-failed devices.
- Whether the target is direct RUL, threshold-crossing time, survival probability, or future trajectory.

Example structure:

> EoL was defined as [criterion]. For failed devices, RUL at checkpoint `t` was computed as the remaining [unit] until the first threshold crossing. Devices that did not reach EoL before test termination were treated as right-censored rather than assigned an exact failure time.

## Physics-Informed Design

Report:

- Physics or reliability motivation for each prior.
- Mathematical or algorithmic form of each constraint.
- Which variables are constrained and why.
- Whether constraints are soft penalties, parameterizations, hybrid components, or calibration steps.
- Loss weights and how they are selected using training/validation only.

Example structure:

> The model includes a latent damage state with nonnegative increments to represent accumulated irreversible degradation. A soft monotonicity penalty is applied to [health indicator] because [device/stress rationale]. Stress variables [list] modulate the damage-rate network to account for condition-dependent degradation.

## Model Architecture Choice

Report:

- Candidate model family and reason for selection.
- Inputs, outputs, sequence handling, and stress metadata handling.
- Latent state, empirical component, uncertainty module, or survival layer if used.
- Why simpler or more complex alternatives were not selected.

Example structure:

> A [model family] was selected because the data contain [sequence length/device count/irregular sampling/stress metadata]. The model predicts [target] from [inputs] and uses [physics-informed component] to constrain [behavior].

## Training Strategy

Report:

- Training objective and all loss terms.
- Censoring-aware objective when applicable.
- Optimization, early stopping, validation protocol, and calibration.
- Data augmentation only if it preserves temporal and physical validity.
- Preprocessing fit on training data only.

Example structure:

> Model selection was performed on the validation set. The test set was not used for threshold selection, feature normalization, loss-weight tuning, early stopping, or uncertainty calibration.

## Baselines

Report:

- Empirical degradation extrapolation baseline.
- Stress-life or reliability-law baseline when justified.
- Classical ML baseline.
- Non-physics neural baseline with the same inputs.
- Survival or censored-data baseline when non-failed devices exist.
- Naive persistence or last-trend baseline for trajectory prediction.

Example structure:

> The proposed method was compared with [baselines]. The non-physics neural baseline uses the same input features and architecture capacity but removes [physics priors] to isolate the contribution of the physics-informed design.

## Evaluation Metrics

Report:

- Trajectory metrics: MAE, RMSE, threshold-crossing error, horizon-specific error.
- RUL metrics: MAE, RMSE, relative error, prognostic horizon, alpha-lambda, C-index, or likelihood.
- Early prediction protocol using fixed prefixes.
- Cross-condition metrics by held-out condition.
- Uncertainty metrics: coverage, interval width, calibration, negative log likelihood, Brier score, or pinball loss.

Example structure:

> RUL accuracy was evaluated at multiple prediction prefixes using [metrics]. For probabilistic predictions, calibration was assessed by [metrics] on held-out devices.

## Key Findings

Report:

- Whether PIML improves over empirical and non-physics baselines.
- Which physics priors matter according to ablations.
- Which signals are most informative.
- Whether performance holds under early prediction and cross-condition testing.
- Whether uncertainty is calibrated and useful for decision-making.

Example structure:

> The ablation study shows that [prior/signal/module] contributes most under [condition], while [component] has limited effect. Performance gains are strongest for [setting] and weaker for [setting], indicating [interpretation].

## Limitations

Report:

- Small number of devices or failed devices.
- Ambiguous EoL threshold.
- Censoring or runout imbalance.
- Condition, batch, or fixture confounding.
- Limited stress range and extrapolation risk.
- Offline features not available for online deployment.
- Measurement noise, temperature compensation, or calibration uncertainty.
- Unverified physics priors or constraints.

Example structure:

> The conclusions are limited by [limitation]. The model should therefore be interpreted as supporting [interpolation/offline analysis/early warning] rather than validated deployment under unseen [conditions].
