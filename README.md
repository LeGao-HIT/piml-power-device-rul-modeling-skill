# PIML Power Device RUL Modeling Skill

This repository provides an instruction-only Agent Skill for designing, reviewing, and improving physics-informed machine learning (PIML) workflows for remaining useful life (RUL) prediction of power semiconductor devices.

It is not a training-code repository and it is not a fixed model implementation. Its purpose is to help an AI agent reason about power-device degradation datasets, EoL definitions, censoring, train/test leakage, physics priors, baselines, ablations, and evaluation protocols in a structured way.

## What This Skill Is For

Use this skill for questions such as:

- Is a SiC MOSFET, IGBT, power MOSFET, or power module degradation dataset suitable for PIML/RUL modeling?
- How should EoL, failure thresholds, RUL labels, right-censoring, and non-failed samples be defined?
- Does a train/validation/test split leak device-level, condition-level, or future trajectory information?
- How should physics-informed losses be designed for monotonic degradation, damage accumulation, stress dependence, threshold consistency, or uncertainty?
- Should the workflow use LSTM, Transformer, state-space models, Gaussian processes, survival models, or uncertainty-aware PIML?
- What baselines, ablations, metrics, and paper-ready experiment sections are needed?

Do not use this skill for:

- Generic power electronics theory.
- Converter topology design.
- Gate-driver, PCB, EMI, or hardware debugging.
- Generic Python or machine-learning debugging unrelated to degradation/RUL modeling.
- Broad machine-learning tasks unrelated to power-device degradation.
- Literature-only summaries that do not involve workflow design.
- Hardware troubleshooting without a PIML/RUL modeling context.

## Repository Structure

```text
piml-power-device-rul-modeling/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- dataset-audit-checklist.md
    |-- evaluation-protocol.md
    |-- paper-output-template.md
    `-- physics-prior-menu.md
```

File roles:

- `SKILL.md`: Main skill definition, trigger guidance, workflow, default output format, and validation checklist.
- `references/dataset-audit-checklist.md`: Dataset suitability, leakage, censoring, split strategy, and normalization checks.
- `references/physics-prior-menu.md`: Physics-prior options for power-device degradation and RUL modeling.
- `references/evaluation-protocol.md`: Split methods, RUL metrics, early prediction, uncertainty calibration, baselines, ablations, and common mistakes.
- `references/paper-output-template.md`: Template for turning a modeling workflow into paper-ready method and experiment sections.
- `agents/openai.yaml`: Minimal agent metadata.

## Installation

If your agent supports the Agent Skills / `SKILL.md` pattern, copy the full folder into your local skills directory.

Typical location:

```text
~/.codex/skills/piml-power-device-rul-modeling/
```

Windows example:

```text
C:\Users\<your-user>\.codex\skills\piml-power-device-rul-modeling\
```

The installed folder should contain at least:

```text
SKILL.md
references/
agents/openai.yaml
```

After installation, restart or refresh the agent so it can rescan the skills directory.

## How To Invoke It

Explicit invocation:

```text
Use $piml-power-device-rul-modeling to check whether my SiC MOSFET power cycling dataset is suitable for PIML-RUL modeling.
```

Implicit invocation may also work if your agent supports skill auto-triggering. The skill is intended to trigger when the user asks about power-device degradation, PIML, RUL, EoL, censoring, physics losses, baselines, ablations, or evaluation protocols.

## Recommended User Inputs

For best results, provide as many of the following as possible:

- Device type: SiC MOSFET, IGBT, power MOSFET, power module, diode, etc.
- Test type: power cycling, thermal cycling, HTGB, NBTI, PBTI, HTGS, irradiation/TID, converter monitoring, switching tests, etc.
- Lifetime unit: cycles, hours, stress time, dose, switching events, or mission-profile equivalent time.
- Device IDs, trajectory lengths, failure status, and censoring/runout status.
- Signals or features: `R_DS(on)`, `V_TH`, `V_CE(on)`, gate leakage, thermal resistance, waveform features, switching-window features, temperature indicators, etc.
- Stress metadata: temperature, current, voltage, gate bias, thermal swing, dose rate, duty cycle, switching frequency, cooling condition, etc.
- Proposed EoL threshold or failure criterion.
- Current train/validation/test split strategy.
- Candidate model family: LSTM, Transformer, state-space model, survival model, Gaussian process, hybrid empirical-neural model, etc.

If the information is incomplete, the skill should still provide a best-effort workflow and clearly list assumptions.

## Example Prompts

Dataset audit:

```text
Use $piml-power-device-rul-modeling to check whether this SiC MOSFET power cycling dataset can support PIML-RUL modeling. The columns are device ID, cycle index, on-state voltage, case temperature, and failure flag.
```

EoL and censoring:

```text
My devices do not all fail. Some stop before the on-state voltage reaches the failure threshold. How should I define RUL labels and handle censoring?
```

Leakage check:

```text
I randomly split all time points from five power cycling trajectories into train and test. Is this valid for RUL prediction?
```

Physics-informed loss design:

```text
I want to build a physics-informed Transformer for SiC MOSFET RUL prediction using on-state voltage. How should I design the physics loss and ablations?
```

Paper-ready method section:

```text
Help me turn my power-device degradation model into a paper-ready method and experiment section, including split protocol, EoL definition, baselines, metrics, and limitations.
```

## Default Response Structure

The skill instructs the agent to use this structure unless the user asks for a narrower answer:

1. Task framing
2. Assumptions
3. Dataset audit
4. EoL / target definition
5. Recommended PIML design
6. Evaluation plan
7. Risks and failure modes
8. Paper-ready summary

## What The Skill Checks

### Dataset Suitability

The skill checks whether the dataset has:

- Multiple physical devices, not only multiple time points.
- Device IDs, condition IDs, and ideally batch/lot/module metadata.
- Ordered degradation trajectories.
- Clear failure, right-censoring, runout, or interruption status.
- A valid lifetime axis such as cycles, hours, dose, or stress time.
- Signals that are available at prediction time.

### EoL And Target Definition

The skill does not assume EoL is obvious. It asks for:

- The source of the EoL threshold.
- Whether the threshold comes from a datasheet, reliability standard, experimental rule, safety criterion, or pre-registered empirical rule.
- Whether some devices do not fail.
- Whether right-censoring or threshold sensitivity analysis is needed.

### Leakage Risk

The skill explicitly warns against:

- Random time-point splitting when samples from the same device trajectory can appear in both train and test.
- Using the same stress condition to claim leave-condition-out generalization.
- Fitting normalization, smoothing, feature selection, EoL thresholds, or hyperparameters using test-set information.
- Constructing features from future windows, final lifetime values, full-trajectory maxima, or post-failure measurements.

### Physics Prior Validity

The skill distinguishes justified physics priors from fake physics regularization.

Potentially useful priors include:

- Monotonic degradation.
- Nonnegative damage accumulation.
- Stress-dependent degradation rate.
- Empirical-model residual consistency.
- Threshold-crossing consistency.
- Uncertainty calibration.

If stress metadata such as temperature, current, voltage, dose, or gate bias are unavailable, the skill should not recommend a strong stress-dependence loss.

## PIML-RUL Modeling Guidance

For small power-device degradation datasets, the skill usually recommends starting with simple models and strong baselines before claiming that a complex PIML model is necessary.

Typical baselines:

- Linear, exponential, or power-law degradation extrapolation.
- Last-window slope extrapolation.
- Gaussian process regression.
- Survival model or censored regression.
- GRU, LSTM, or TCN.
- Non-physics Transformer.
- Physics-informed Transformer.

To support a physics-informed claim, include ablations such as:

- No physics loss.
- Monotonicity only.
- Damage accumulation only.
- RUL consistency only.
- Stress-dependence only, if stress metadata exist.
- Full physics-informed model.

## Evaluation Protocol Guidance

Do not use random time-point splitting for RUL claims. Prefer:

- Device-level split for unseen-device generalization.
- Leave-one-device-out when the number of devices is very small.
- Condition-level split for cross-stress-condition claims.
- Early-prefix prediction using only the first 10%, 20%, 30%, or 50% of a held-out device trajectory.
- External campaign testing when claiming robustness across labs, fixtures, converters, or measurement protocols.

Useful metrics include:

- RUL MAE / RMSE.
- Relative RUL error.
- Prognostic horizon.
- Threshold-crossing time error.
- Trajectory prediction MAE / RMSE.
- C-index or survival metrics.
- Prediction interval coverage and calibration metrics.

## Important Notes

- This skill does not replace careful experimental design.
- If the dataset contains only a few lifetime trajectories, position the work as exploratory or proof-of-concept.
- If all samples come from one stress condition, do not claim cross-condition generalization.
- If no devices fail, do not fabricate exact RUL labels; use censored survival, trajectory forecasting, or threshold scenario analysis.
- If the EoL threshold is selected after inspecting the test set, the evaluation is not valid.

## License

MIT
