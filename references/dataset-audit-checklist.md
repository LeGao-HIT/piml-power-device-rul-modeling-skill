# Dataset Audit Checklist

Use this checklist to judge whether a power-device degradation dataset can support PIML or RUL modeling.

## Dataset Suitability Checklist

Record the following before recommending a model:

- Device identity: unique ID for every device, die, module, leg, channel, batch, lot, wafer, package, or test socket.
- Device type: SiC MOSFET, IGBT, silicon MOSFET, diode, discrete package, module, or other component.
- Test protocol: power cycling, thermal cycling, HTGB, NBTI, PBTI, HTGS, irradiation/TID, converter monitoring, switching test, or offline characterization.
- Lifetime axis: cycles, hours, accumulated stress time, dose, equivalent mission time, or switching events.
- Stress metadata: temperature, current, voltage, gate bias, duty cycle, switching frequency, thermal swing, dwell time, dose rate, humidity, cooling condition.
- Measurement cadence: online continuous, periodic checkpoint, irregular checkpoint, post-test only, or mixed.
- Signals: `R_DS(on)`, `V_TH`, `V_CE(on)`, gate leakage, thermal resistance, transient waveform features, switching window features, temperature indicators, or derived health indicators.
- Failure status: failed, right-censored, runout, interrupted, removed for inspection, or unknown.
- EoL evidence: threshold source, failure event, destructive inspection, datasheet limit, safety requirement, or pre-registered empirical criterion.
- Data volume: number of devices, number of conditions, number of failed devices, number of censored devices, trajectory length per device, and observations per condition.
- Raw-to-feature provenance: raw waveform availability, feature extraction window, filtering, alignment, temperature compensation, and calibration.

Treat the dataset as weak for sequence-based RUL if it has few devices, few time points per device, no device IDs, only aggregate failure counts, or no reliable ordering along the aging axis.

Treat the dataset as weak for cross-condition generalization if it has only one stress condition, conditions are confounded with device batch, or failed and censored samples are condition-segregated.

## Leakage Checklist

Check for leakage before discussing model performance:

- Device leakage: observations from the same physical device appear in train and test.
- Trajectory leakage: early time points from a device appear in train while later time points from the same device appear in test.
- Condition leakage: the same stress condition is present across splits when the claimed task is leave-condition-out generalization.
- Batch leakage: wafers, lots, modules, fixtures, or test campaigns are shared across train and test when batch effects are strong.
- Feature leakage: features use future windows, post-EoL measurements, full-life normalization, final failure time, or information unavailable at prediction time.
- Label leakage: RUL labels or health indices are smoothed, normalized, or fitted using full trajectories including test segments.
- Threshold leakage: EoL threshold is chosen by inspecting test failures, test distributions, or full-dataset percentiles.
- Normalization leakage: scalers, PCA, feature selection, imputation, or denoising parameters are fit using validation or test data.
- Hyperparameter leakage: test results guide architecture, loss weights, thresholds, early stopping, or feature selection.

Random time-point splitting is invalid for lifetime/RUL claims when multiple samples from the same device trajectory can enter different splits. It lets the model identify device-specific degradation level, stress condition, or trajectory shape from neighboring time points rather than generalize to unseen devices or conditions.

## Censoring and Non-Failure Handling

Never assume all devices fail.

Classify each device as:

- Failed: an EoL event or threshold crossing is observed.
- Right-censored: the test ends before EoL.
- Runout: the device reaches a planned end of test without failure.
- Interrupted: the test stops for administrative, equipment, or destructive-inspection reasons.
- Unknown: failure status cannot be recovered.

Use one of these strategies:

- Survival modeling when failure and censoring times are available.
- Trajectory forecasting when EoL labels are unavailable but degradation indicators are measured.
- Threshold scenario analysis when EoL is uncertain but plausible thresholds exist.
- Censored loss functions when RUL regression must include right-censored samples.
- Exclusion only when censoring is unrelated to degradation and the exclusion rule is pre-defined; report the exclusion as a limitation.

Do not assign censored devices an observed RUL equal to the test duration. That converts lower bounds into exact labels and biases lifetime downward.

## Split Strategy Guidance

Use split strategies matched to the claim:

- Device-level split: use for basic generalization to unseen devices under represented conditions.
- Grouped split by device plus batch/lot/module: use when manufacturing or package effects are likely.
- Condition-level split: use when claiming generalization to unseen stress conditions.
- Leave-one-condition-out split: use for cross-temperature, cross-current, cross-voltage, cross-dose, or cross-bias claims.
- Time-prefix evaluation within held-out devices: use for early prediction, where only the first 10%, 20%, 30%, or fixed pre-EoL windows are available.
- External test campaign: use when data come from a separate lab, fixture, converter, mission profile, or measurement protocol.

Keep validation separate from test:

- Fit preprocessing only on training data.
- Tune EoL threshold, model architecture, loss weights, and hyperparameters using training/validation only.
- Use test once for final reporting.

## Normalization and Feature Consistency Cautions

Apply normalization in ways that preserve deployability:

- Fit scalers on training devices only.
- Prefer per-device baseline normalization only if the baseline measurement would be available in deployment.
- Do not normalize each device by its final value, maximum degradation, or failure-time value for RUL prediction.
- Do not use full-trajectory smoothing if future samples influence current features.
- Keep feature extraction windows fixed relative to the prediction time.
- Verify that online and offline features are not mixed as if both are available at deployment.
- Document temperature compensation and calibration drift for `R_DS(on)`, `V_TH`, `V_CE(on)`, leakage, and thermal indicators.

## Minimum Questions for Underspecified Datasets

Ask or state assumptions for:

- What device type and package are being modeled?
- How many physical devices are included?
- How many failed, censored, and runout devices are present?
- What stress conditions were applied?
- What is the lifetime axis?
- Which signals are measured online versus offline?
- What is the proposed EoL threshold and where did it come from?
- Are device IDs and condition IDs available for grouped splitting?
- Are raw waveforms available, or only extracted features?
- What prediction time is intended: early-life, mid-life, online update, or near-failure warning?
