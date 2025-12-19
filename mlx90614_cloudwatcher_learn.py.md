# MLX90614 CloudWatcher Script (Standalone) – Documentation

This page documents what the script does, how the **cloud status** is computed, and how the script **learns** (adapts) its coefficients over time.

---

## 1. Purpose

The script reads an **MLX90614 infrared temperature sensor** and outputs:

- **Ta**: ambient temperature (sensor ambient) in `GradC`
- **Ts**: object temperature (sky) in `GradC`
- **Delta**: `Ts - Ta` (simple difference)
- **Tsky**: corrected sky temperature using the CloudWatcher model
- **Prediction**: cloud status as an integer `0..3`

Additionally, the script can **learn** from your manual labels and automatically adjust thresholds and coefficients.

---

## 2. Inputs and Outputs

### 2.1 Sensor input (MLX90614)
The MLX90614 provides two key readings:

- Register `0x06` -> **Ambient / Ta**
- Register `0x07` -> **Object / Ts**

To reduce noise/outliers, the script reads each value twice (with a short delay) and uses the average.

### 2.2 User input (manual label)
After each measurement the script asks for the true sky condition:

- `0 = clear`
- `1 = light clouds`
- `2 = heavy clouds`
- `3 = overcast`

This label is treated as your **ground truth** and is used for learning.

### 2.3 Console output
The script prints:

- Current model parameters (K1..K7 + threshold values)
- Measured values (Ta, Ts, Delta, Tsky)
- Predicted class
- Your entered label
- Which learning phases ran and whether Freeze is active

---

## 3. Files and Data Storage

The script uses three local files:

### 3.1 `mlx90614_coeffs.json`
Stores all parameters, for example:

- CloudWatcher coefficients: `K1..K7`
- Classification thresholds: `thr_clear`, `thr_light`, `thr_heavy`
- Learning rates, bounds, minimum sample counts
- Freeze settings (`frozen`, criteria)

If the file does not exist, the script **creates it automatically** with safe default values.

### 3.2 `mlx90614_samples.csv`
A log of **every run** including:

- Timestamp
- Ta, Ts, Delta, Tsky
- `pred` (computed), `label` (your input)
- A snapshot of the parameters used (K1..K7 and thresholds)

This CSV is the main **training dataset**.

### 3.3 `mlx90614_coeffs_history.jsonl`
A JSON-per-line history log written after each run:

- Timestamp
- Total sample count
- Rolling accuracy (acc200)
- Current parameter values
- Frozen state

This file is used to decide when the model is stable enough to **Freeze**.

---

## 4. How Cloud Status Is Computed

The basic physics idea:

- A clear night sky appears **very cold** in infrared.
- Clouds emit infrared radiation and appear **warmer**.
- Warmer sky temperature in IR usually means **more cloud cover**.

The script computes a corrected sky temperature **Tsky** and then maps it to a class using thresholds.

---

## 5. CloudWatcher Model: Computing `Tsky`

### 5.1 Core formula

- `Ts` = MLX90614 object temperature (sky) in `GradC`
- `Ta` = MLX90614 ambient temperature in `GradC`

The CloudWatcher-style model computes:

**Tsky = Ts - Td**

Where `Td` is a temperature-dependent correction term derived from coefficients `K1..K7`.

### 5.2 Details: `Td` term

First compute:

- `T0 = K2 / 10`

Then:

- `term1 = (K1 / 100) * (Ta - T0)`
- `term2 = (K3 / 100) * (exp((K4 / 1000) * Ta) ** (K5 / 100))`

An additional cold-weather correction `T67` uses `K6` and `K7` and depends on `abs(T0 - Ta)`.

Finally:

**Td = term1 + term2 + T67**  
**Tsky = Ts - Td**

### 5.3 Special cases (useful intuition)

- If `K1 = 100` and `K2..K7 = 0`, then effectively `Td = Ta` and:
  - **Tsky = Ts - Ta** (simple difference)
- If all coefficients were zero, then the correction would disappear and Tsky would be close to Ts (the script defaults avoid this as a primary mode).

---

## 6. Classification: `Tsky` to Cloud Status

Cloud classes:

- `0 = clear`
- `1 = light clouds`
- `2 = heavy clouds`
- `3 = overcast`

The script uses three thresholds:

- `thr_clear`
- `thr_light`
- `thr_heavy`

Rules:

- if `Tsky <= thr_clear` -> class `0`
- else if `Tsky <= thr_light` -> class `1`
- else if `Tsky <= thr_heavy` -> class `2`
- else -> class `3`

Default starting thresholds:

- `thr_clear = -25`
- `thr_light = -18`
- `thr_heavy = -12`

These are only initial values. Learning adapts them to your sensor setup and location.

---

## 7. Learning: How Parameters Are Adapted

Learning is **online**: it happens at every script run:

1. Measure Ta/Ts and compute Prediction
2. You enter the true label
3. Script logs the sample
4. Script updates thresholds/coefficients (unless Frozen)

Learning is implemented in three phases.

---

### Phase 1: Threshold learning (fast calibration)

Goal: Move `thr_clear`, `thr_light`, `thr_heavy` so that predictions match your labels more often.

Basic behavior:

- If prediction is “too clear” (`pred < label`), thresholds are nudged upward.
- If prediction is “too cloudy” (`pred > label`), thresholds are nudged downward.

Parameter:

- `learn_rate_thr` controls how strongly thresholds are moved.

This phase gives the **quickest improvements** early on.

---

### Phase 2: Learning `K1` and `K2` (linear correction)

Goal: Adjust the model so that `Tsky` falls into typical ranges for each label.

The script uses heuristic target values:

- clear -> `target_tsky_clear` (default `-30`)
- light -> `target_tsky_light` (default `-21`)
- heavy -> `target_tsky_heavy` (default `-15`)
- overcast -> `target_tsky_overcast` (default `-6`)

It minimizes:

**Loss = mean( (Tsky - target(label))^2 )**

Implementation details:

- Only `K1` and `K2` are adjusted in Phase 2.
- Gradients are estimated numerically (finite differences).
- Updates are accepted only if the loss improves.
- `K1` and `K2` are constrained by hard bounds (clamps) to prevent drift.

Phase 2 starts only after at least:

- `min_samples_k` samples (default `80`)

---

### Phase 3: Learning `K3..K7` (nonlinear fine tuning)

Goal: Fine tune temperature-dependent terms and cold-weather behavior.

Because `K3..K7` can easily become unstable, Phase 3 is intentionally strict:

- Starts only after `min_samples_phase3` (default `1500`) samples
- Uses a very small learning rate (`learn_rate_phase3`, default `0.005`)
- Accepts updates only when loss improves
- Uses tight bounds for all coefficients

Phase 3 is recommended only when you have long-term data across different temperatures/seasons.

---

## 8. How to Judge Model Quality

The script tracks:

- **Rolling accuracy last200**: fraction of correct predictions over the last 200 labeled samples

A “good” model typically requires:

- Enough samples (more is better)
- A wide Ta temperature range (different nights/seasons)
- Labels across multiple cloud classes (not only clear)

---

## 9. Freeze: Locking the Model When Stable

Freeze prevents the model from drifting once it is stable.

Freeze criteria (configured in `mlx90614_coeffs.json`):

- Enough samples: `freeze_min_samples` (default `800`)
- High rolling accuracy: `freeze_min_acc200` (default `0.82`)
- Parameters change only very little over the last N history entries:
  - `freeze_history_window` (default `30`)
  - and per-parameter epsilon limits (`freeze_eps_*`)

When Freeze activates:

- `frozen = true`
- `freeze_timestamp_iso` is set
- The script stops updating thresholds and coefficients.

---

## 10. Continuing Learning After Freeze (Interactive Unfreeze)

If `frozen = true`, the script asks on each run:

**"Model is frozen. Continue learning now? [y/N]"**

- If you answer **y**:
  - the script sets `frozen = false`
  - clears `freeze_timestamp_iso`
  - learning continues
  - Freeze can activate again later when stability returns
- If you answer **n**:
  - the model stays frozen
  - only logging happens (no parameter updates)

This is useful for:

- seasonal changes
- hardware or mounting changes
- housing/window changes (IR transmission)
- changes in sky exposure / field of view

---

## 11. Typical Workflow

1. Run the script regularly (ideally at night)
2. Check the measurement output
3. Enter the real sky label
4. After ~50–200 samples: Phase 1 should be noticeably better
5. After ~200–800 samples: Phase 2 stabilizes K1/K2
6. After 1500+ samples: Phase 3 can fine tune if enabled
7. Eventually: Freeze triggers when stable and accurate

---

## 12. Practical Notes and Limitations

- Your labels are critical. Wrong labels train the model in the wrong direction.
- Best training happens when you include:
  - clear nights, thin clouds, heavy clouds, and overcast
  - a wide ambient temperature range
- If you only label “clear” most of the time, the model cannot learn other classes well.
- Phase 3 should be used only with large datasets; otherwise keep it disabled.

---

## 13. Quick Reference: Cloud Classes

- `0` clear
- `1` light clouds
- `2` heavy clouds
- `3` overcast
