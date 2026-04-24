---
name: piml-power-device-rul-modeling
description: Design, critique, and improve physics-informed machine learning workflows for remaining useful life prediction of degraded power semiconductor devices. Use for power-device degradation datasets, EoL and censoring strategy, train/validation/test leakage checks, physics-based loss terms or constraints, model-family selection, baselines, ablations, metrics, and paper-ready method or experiment sections involving SiC MOSFETs, IGBTs, power MOSFETs, power modules, power cycling, thermal cycling, gate-bias stress, irradiation/TID degradation, converter monitoring, switching tests, or aging-checkpoint characterization. Do not use for generic power electronics theory, converter topology design, gate-driver or PCB debugging, generic Python debugging, broad ML tasks unrelated to power-device degradation, literature-only summaries without workflow design, or hardware troubleshooting without PIML/RUL context.
license: MIT
metadata:
  compatibility: Compatible with Agent Skills spec
---

# PIML Power Device RUL Modeling

## Goal

Help the user frame, audit, design, critique, or improve a physics-informed machine learning workflow for remaining useful life (RUL) prediction of power semiconductor devices using degradation data.

## Success Criteria

Produce an answer that:

- States the modeling task, device population, degradation mechanism, monitoring signals, and intended prediction horizon.
- Audits dataset suitability, leakage risk, missing metadata, censoring, and non-failed samples.
- Defines EoL, RUL target construction, censoring treatment, and threshold-setting protocol without using test-set information.
- Recommends physics priors only when they are justified by the device, stress condition, measurement process, or empirical degradation behavior.
- Selects model families based on data volume, sequence length, condition coverage, uncertainty needs, and extrapolation requirements.
- Specifies device-level and condition-level split logic, validation logic, evaluation metrics, baselines, and ablations.
- Identifies risks, limitations, and paper-ready reporting language.

## When to Use

Use this skill when the user asks for help with PIML, degradation modeling, lifetime prediction, health indicators, or RUL workflows for power semiconductor devices, including SiC MOSFETs, IGBTs, power MOSFETs, and power modules.

Use it for questions about:

- Dataset suitability for power-device degradation, PIML, or RUL.
- EoL, failure threshold, censored lifetime, and non-failed device handling.
- Train/validation/test leakage in lifetime, aging, power-cycling, thermal-cycling, gate-bias stress, irradiation, or converter monitoring datasets.
- Physics-informed losses, constraints, monotonicity, stress dependence, damage accumulation, empirical model residuals, or uncertainty.
- Choosing between LSTM, Transformer, temporal convolution, state-space, Gaussian process, survival, Bayesian, ensemble, hybrid empirical-neural, or uncertainty-aware PIML models.
- Baselines, ablations, metrics, early prediction, cross-condition generalization, and method-section structure.

## When Not to Use

Do not use this skill for:

- Generic power electronics theory explanation without degradation/RUL workflow design.
- Converter topology design, modulation strategy, magnetic design, or system-level sizing.
- Gate-driver, PCB, layout, EMI, or hardware debugging without a PIML/RUL modeling question.
- Generic Python, PyTorch, TensorFlow, data-science, or plotting debugging unrelated to power-device degradation/RUL.
- Broad machine-learning tasks unrelated to power-device aging, reliability, health monitoring, or lifetime prediction.
- Literature summary requests that do not involve modeling workflow design or critique.
- Hardware troubleshooting where the user wants root-cause diagnosis rather than degradation-data modeling.

## Inputs

Ask for missing information only when it changes the recommendation materially. If the user gives too little information, proceed with a best-effort workflow and list assumptions clearly.

Required inputs when available:

- Device type and package: SiC MOSFET, IGBT, silicon MOSFET, diode, module, discrete package, press-pack, etc.
- Test type and stress protocol: power cycling, thermal cycling, HTGB, NBTI, PBTI, HTGS, irradiation/TID, converter operation, switching test, or mixed protocol.
- Unit of lifetime: cycles, hours, stress time, dose, mission-profile equivalent time, or switching events.
- Device count and condition count.
- Per-device trajectories and checkpoint spacing.
- Signals/features: `R_DS(on)`, `V_TH`, `V_CE(on)`, gate leakage, thermal resistance, waveform/window features, temperature indicators, or derived health indicators.
- Failure labels, failure thresholds, runout/non-failed devices, and censoring status.
- Intended prediction task: next-step trajectory, health-index prediction, RUL regression, survival probability, early warning, anomaly detection, or cross-condition extrapolation.
- Candidate model families and intended physics priors.

Optional inputs:

- Raw waveforms, feature extraction windows, sampling rates, filtering, and alignment rules.
- Stress metadata: temperature, current, voltage, duty cycle, switching frequency, dose rate, gate bias, humidity, thermal swing, dwell time, cooling condition.
- Offline characterization protocol and measurement repeatability.
- Existing split, normalization, augmentation, thresholding, and hyperparameter search details.
- Target publication venue, paper constraints, and expected novelty.

## Operating Procedure

1. Frame the task.
   - Identify whether the user needs dataset audit, target definition, model design, evaluation critique, paper writing, or a full workflow.
   - State the device, degradation source, signals, prediction horizon, and decision use case.
   - Classify available signals or modeling choices as directly related, methodologically useful, or out of scope only when comparing modeling choices or auxiliary signals.

2. Audit the dataset.
   - Use `references/dataset-audit-checklist.md` for detailed checks.
   - Check the number of devices, number of stress conditions, trajectory length, checkpoint spacing, failed and non-failed samples, metadata completeness, and measurement consistency.
   - Flag missing device IDs, condition IDs, runout labels, stress metadata, or raw-to-feature provenance as major limitations.
   - Explicitly test whether random time-point splitting is invalid. Treat it as invalid when multiple time points from the same device, condition, batch, wafer, module, or aging run can appear across train and test.

3. Define EoL and target construction.
   - Never assume EoL is obvious.
   - Define EoL from device physics, datasheet/reliability criteria, safety or control requirements, or a pre-registered empirical threshold.
   - Do not use test-set outcomes, test-set distributions, or test-set failure times to choose EoL thresholds, normalization parameters, hyperparameters, or early-stopping decisions.
   - Never assume all devices fail. Handle right-censored, non-failed, interrupted, or runout devices explicitly.
   - Distinguish trajectory targets, health-index targets, binary failure labels, survival targets, and RUL targets.

4. Select physics-prior options.
   - Use `references/physics-prior-menu.md` for detailed prior choices.
   - Prefer priors tied to known degradation direction, damage accumulation, stress sensitivity, temperature dependence, empirical degradation laws, measurement constraints, or uncertainty behavior.
   - Include monotonicity, nonnegative damage accumulation, stress dependence, and uncertainty when relevant.
   - Reject fake physics terms that merely penalize complexity or force a convenient shape without physical or empirical justification.

5. Recommend a model family.
   - Use simple empirical, survival, or probabilistic baselines when data are small, sparse, censored, or condition-limited.
   - Recommend LSTM/GRU/TCN for moderate sequential data with regular trajectories and limited extrapolation needs.
   - Recommend Transformers only when sequence length, device count, and condition diversity justify attention-based learning.
   - Recommend state-space, neural ODE, latent degradation, or hybrid empirical-neural models when hidden damage dynamics, irregular sampling, extrapolation, or physics constraints matter.
   - Recommend uncertainty-aware models when decisions require calibrated risk, early warning, censored data, or cross-condition deployment.

6. Design the evaluation protocol.
   - Use `references/evaluation-protocol.md` for split methods, metrics, and mistakes.
   - Specify device-level splits at minimum; add condition-level or leave-condition-out splits when claiming cross-stress or cross-domain generalization.
   - Keep validation independent from test and use validation only for model selection, threshold tuning, early stopping, and hyperparameter search.
   - Evaluate early prediction by restricting available prefixes and predicting future degradation or RUL.

7. Define baselines and ablations.
   - Include naive degradation extrapolation, empirical lifetime laws, non-physics ML, sequence models without physics priors, and uncertainty-free variants when applicable.
   - Ablate each physics term, each signal group, stress metadata, censoring treatment, uncertainty module, and feature normalization choice when relevant.
   - Compare against a simpler model before claiming a complex architecture is needed.

8. Report risks and limitations.
   - Identify leakage, small sample size, condition confounding, threshold ambiguity, censoring bias, missing stress metadata, measurement drift, batch effects, extrapolation beyond tested stress, and uncalibrated uncertainty.
   - State whether the workflow supports interpolation within known conditions, cross-device generalization, cross-condition generalization, or deployment monitoring.

9. Produce paper-ready structure.
   - Use `references/paper-output-template.md` when drafting or restructuring a method/experiment section.
   - Convert design choices into concise paper language with explicit split protocol, target definition, baseline set, ablation plan, and limitations.

## Default Output Format

Use this structure unless the user asks for a narrower answer:

1. Task framing
2. Assumptions
3. Dataset audit
4. EoL / target definition
5. Recommended PIML design
6. Evaluation plan
7. Risks and failure modes
8. Paper-ready summary

## Edge Cases

- If only aggregate lifetime statistics are available, do not recommend sequence models as the main method. Prefer empirical lifetime, survival, or stress-life modeling and state that trajectory PIML is under-supported.
- If no devices fail, do not fabricate RUL labels. Use censored survival framing, degradation-trajectory forecasting, threshold scenario analysis, or data-collection recommendations.
- If all failed devices come from one condition and all runouts from another, treat failure labels as condition-confounded.
- If offline characterization is sparse, separate checkpoint-level degradation modeling from online prognostics and avoid claiming real-time RUL unless online features are available before EoL.
- If waveform features are extracted from windows after failure or after the prediction horizon, flag temporal leakage.
- If normalization uses all devices or all time points before splitting, flag leakage and require train-only fit of scalers.
- If random time-point splitting is proposed, state that it is invalid for RUL/lifetime claims when the same device trajectory contributes points to both train and test.
- If the user provides too little information, give a best-effort workflow with explicit assumptions and a minimum-question list.

## Trigger Examples

- "Is my SiC MOSFET power-cycling dataset suitable for physics-informed RUL modeling?"
- "How should I define EoL if `R_DS(on)` rises but not every device fails?"
- "Check whether my train/validation/test split leaks information in a power-module lifetime dataset."
- "Design a PIML loss for IGBT `V_CE(on)` degradation with temperature and current stress metadata."
- "Should I use an LSTM, Transformer, state-space model, or survival model for gate-bias stress RUL?"
- "Help me write the method and experiment section for a power-device degradation/RUL paper."

## Non-Trigger Examples

- "Explain how a buck converter works."
- "Debug my gate-driver ringing and PCB layout."
- "Summarize recent SiC MOSFET papers without designing a modeling workflow."
- "Fix this generic PyTorch tensor shape error for an image classifier."
- "Choose a converter topology for a 3 kW inverter."
- "Troubleshoot why my oscilloscope probe shows noise."

## Validation Checklist

Before finalizing an answer, verify that it:

- Defines or questions the EoL threshold instead of assuming it.
- Handles censored, non-failed, runout, interrupted, or missing-failure devices.
- Uses device-level splitting for lifetime claims and condition-level splitting for cross-condition claims.
- Rejects random time-point splitting when it mixes points from the same degradation trajectory across train and test.
- Prevents test-set information from influencing thresholds, normalization, feature selection, hyperparameters, or early stopping.
- States whether the model is for interpolation, extrapolation, early prediction, online monitoring, or offline analysis.
- Includes monotonicity, damage accumulation, stress dependence, and uncertainty only when relevant and justified.
- Includes baselines and ablations strong enough to test whether PIML adds value.
- Reports leakage, censoring, threshold ambiguity, small-sample, and generalization limitations.
- Produces paper-ready structure when the user asks for publication support.
