# Physics Prior Menu

Use physics priors only when they are tied to a plausible degradation mechanism, stress protocol, measurement process, or empirical reliability model. Prefer simple, testable constraints over decorative physics terms.

## Monotonic Degradation

Use when:

- The selected health indicator should move consistently with accumulated damage, such as increasing `R_DS(on)`, increasing `V_CE(on)`, increasing thermal resistance, increasing leakage, or drifting `V_TH` in a known direction under a specific stress.
- Measurement noise is smaller than the long-term degradation trend or can be modeled separately.

Possible implementation:

- Penalize negative increments for an increasing degradation indicator.
- Constrain a latent damage state to be monotonic.
- Use monotonic neural networks or monotonic calibration layers for selected inputs.

Cautions:

- Do not force monotonicity on raw measurements with strong recovery, annealing, temperature artifacts, trapping/de-trapping, or measurement noise.
- For `V_TH`, confirm the expected direction under the specific bias, temperature, irradiation, and recovery protocol.
- Prefer soft penalties when reversible effects or measurement noise are present.

## Nonnegative Damage Accumulation

Use when:

- A latent damage variable represents accumulated bond-wire fatigue, solder degradation, oxide trap accumulation, interface state growth, metallization degradation, or thermomechanical fatigue.
- The model predicts damage increments per cycle, stress interval, dose increment, or time step.

Possible implementation:

- Predict `delta_damage >= 0` using softplus or nonnegative parameterization.
- Accumulate damage as a state update.
- Penalize negative increments in a learned damage state.

Cautions:

- Do not equate every measured signal with damage; use a latent state when indicators are noisy or stress-dependent.
- Include condition metadata if damage rate depends on stress.
- Allow plateau behavior when degradation is below measurement resolution.

## Stress Sensitivity

Use when:

- Degradation rate changes with temperature, current, voltage, gate bias, thermal swing, dwell time, dose, dose rate, humidity, or switching stress.
- The task includes interpolation or extrapolation across stress conditions.

Possible implementation:

- Condition the degradation-rate model on stress variables.
- Enforce positive sensitivity for known accelerating stresses when justified.
- Use Arrhenius-like, Coffin-Manson-like, inverse-power, Eyring-like, dose-response, or empirical stress-life terms as a baseline or hybrid component.

Cautions:

- Do not impose a universal stress law across mechanisms without evidence.
- Avoid extrapolating beyond the tested stress range without uncertainty and explicit limitation.
- Check whether stress condition is confounded with batch, device type, or measurement setup.

## Empirical-Model Residual Consistency

Use when:

- A known empirical degradation or lifetime model explains part of the trend but leaves structured residuals.
- The paper needs a clear hybrid PIML story: empirical law plus learned residual correction.

Possible implementation:

- Fit a physics or reliability-inspired component and train a neural model on residuals.
- Penalize residuals that violate known sign, smoothness, or stress-dependence expectations.
- Use empirical model predictions as features, priors, or mean functions.

Cautions:

- Do not call an arbitrary curve fit physics-informed unless its variables and form are justified.
- Fit empirical components using training data only.
- Report whether the learned residual dominates the physics component.

## Temperature and Measurement Compensation

Use when:

- Electrical indicators are temperature-sensitive, such as `R_DS(on)`, `V_CE(on)`, leakage, threshold voltage, and switching features.
- Online monitoring occurs under varying converter operating conditions.

Possible implementation:

- Include measured junction/case/ambient temperature or estimated thermal state.
- Separate reversible temperature dependence from irreversible degradation.
- Normalize to a reference temperature using training-only calibration.

Cautions:

- Do not treat temperature-correlated variation as damage without compensation.
- Avoid using future thermal history that would not be available at prediction time.
- Report uncertainty in temperature estimation if it affects health indicators.

## Smoothness and Temporal Continuity

Use when:

- Degradation evolves gradually relative to the sampling interval.
- Offline characterization checkpoints are sparse but ordered.

Possible implementation:

- Penalize large second differences in health-index or latent-damage trajectories.
- Use state-space dynamics or Gaussian process priors.
- Apply temporal consistency losses across adjacent observed checkpoints.

Cautions:

- Do not smooth away abrupt failure precursors, latch-up events, bond-wire lift-off transitions, or measurement changes.
- Fit smoothing parameters without test-set information.

## Failure-Threshold Consistency

Use when:

- EoL is defined by a threshold on a health indicator or latent damage state.
- The model predicts both trajectory and RUL.

Possible implementation:

- Enforce consistency between predicted future trajectory crossing time and predicted RUL.
- Penalize predicted RUL that contradicts predicted health-index evolution.

Cautions:

- Do not tune the threshold on test devices.
- Treat ambiguous thresholds as scenario analyses or sensitivity analyses.

## Uncertainty-Aware Constraints

Use when:

- Data are sparse, devices are censored, deployment risk matters, or cross-condition extrapolation is claimed.
- The output supports maintenance, derating, warning, or reliability decisions.

Possible implementation:

- Use Bayesian neural networks, deep ensembles, Monte Carlo dropout, quantile regression, conformal prediction, Gaussian processes, survival models, or probabilistic state-space models.
- Calibrate prediction intervals on validation data.
- Penalize overconfident predictions on out-of-condition or heavily censored regions.

Cautions:

- Do not report intervals without calibration checks.
- Distinguish aleatoric measurement/process noise from epistemic model uncertainty.
- Report wider uncertainty for extrapolation beyond tested stress conditions.

## Cautions Against Fake Physics

Reject or weaken physics terms when:

- The term is only a generic regularizer renamed as physics.
- The sign or monotonic direction is not stable for the device, stress, and measurement protocol.
- The prior uses test labels, test thresholds, or full trajectories.
- The constraint makes the model perform well only because it encodes the answer, such as using final failure time in features.
- The added prior cannot be ablated or interpreted.
- The prior conflicts with known recovery, annealing, trapping, temperature dependence, or measurement artifacts.
