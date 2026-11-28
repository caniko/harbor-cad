# Measured-data correlation

`harbor-cad results correlate REQUEST.json` and results/all-profile MCP
`results_correlate` score a physical test log (thermocouple or climate-chamber
data) against one succeeded, numerically verified registered thermal history.
Both use the same read-only Rust worker. Pass the report to
`correlation::objective` to obtain the pooled SI RMSE that a later calibration
of uncertain contact conductance, film coefficient or emissivity can minimize.

## Measurement CSV

UTF-8, at most 64 MiB, 1e6 data rows and 64 distinct probes:

```text
time,probe,value,unit
0,tc1,21.4,degC
5,tc1,21.6,degC
0,tc2,294.7,K
```

`time` is in test-clock seconds. `probe` is a nonempty token of at most 128 bytes
using `[A-Za-z0-9_-]`. The worker converts `value`/`unit` using the shared SI table for
the declared dimension (`degC`, `K` for temperature). Rows may interleave
probes, but time must strictly increase per probe. The worker rejects non-finite
numbers, unknown units, extra or missing fields and blank lines.

Use a CSV path relative to the worker profile's `allowed_input_root`; the worker
rejects absolute paths, traversal and symlinks. The report retains the CSV SHA-256.

## Request

```json
{
  "schema_version": 1,
  "job_id": "<uuid>",
  "measurement_csv": "chamber/run7.csv",
  "dimension": "temperature",
  "thermal_stage": 0,
  "probe_map": { "tc1": { "association": "node", "node_id": 12 } },
  "time_offset_s": -30.0,
  "time_window": [60.0, 3600.0],
  "tolerance": { "abs": { "value": 1.0, "unit": "delta_degC" }, "rel": 0.0 },
  "provenance": {
    "test_id": "CC-007",
    "rig": "chamber A",
    "sensor_type": "type T thermocouple",
    "sensor_accuracy": { "value": 0.5, "unit": "K" },
    "date": "2026-10-01"
  }
}
```

`thermal_stage` follows the `sample-thermal` rule: required for a coupled
thermal/contact source, omitted for standalone. Map every CSV probe, supply
measurements for every mapped probe, and use nodes in the native result.
The Kelvin thermal history supports only `temperature`. Supply provenance strings.

## Alignment and metrics

For each mapped node, the simulated series contains the approved initial
condition (t = 0) and every approved retained snapshot, each checked against
the native DAT. When `t + time_offset_s` lies in the inclusive `time_window`,
the measurement at test time `t` is compared with the simulated value at
`t + time_offset_s`. The window must lie inside the simulated history: the worker
interpolates linearly between snapshots, never extrapolates, and refuses the
request if any mapped probe has no measurement in the window.

Error is simulated minus measured, in SI. Per probe and pooled overall: `n`,
`bias` (mean error), `mae`, `rmse`, `max_abs_error` with its test-clock time,
`failures` and `pass`, where a point passes if
`|error| <= abs + rel * |measured_si|` (relative to Kelvin for temperature).

The report lists `sensor_accuracy_si` as uncertainty without subtracting it
from errors or adding it to tolerance. Decide whether an RMSE comparable to
sensor accuracy is meaningful.

## What it does not claim

A pass shows agreement only for this rig, test, sensor placement and history.
It neither validates untested geometry, materials, environments or operating
histories nor upgrades the source job's qualification. The report cannot
separate linear interpolation error between sparse snapshots from model error.
Retain enough snapshots to capture the transients you score.
