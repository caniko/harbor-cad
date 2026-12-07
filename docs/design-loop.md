# Bounded design loop

One human approval authorizes up to 32 candidate evaluations, each with up to
five ordinary immutable child jobs. The loop proposes parameter candidates,
materializes each candidate's plans from the templates, waits for its jobs,
extracts declared scalar metrics and ranks candidates. It never
schedules or executes jobs itself: children use the worker's normal `submit`
path for binding, staging, authority and shared admission, and keep normal
logs, cancellation, qualification and export.

```sh
harbor-cad design init > envelope.json          # CI-runnable example, known optimum
harbor-cad design validate envelope.json        # strict substitution; no worker
harbor-cad design plan envelope.json            # {approval_digest, plan, prepared}
harbor-cad design submit envelope.json --approve DIGEST --idempotency-key KEY
harbor-cad design propose DESIGN_ID candidate.json
harbor-cad design status DESIGN_ID
harbor-cad design export DESIGN_ID
harbor-cad design screen FILE                    # supplied-number maximin; no worker
harbor-cad design screen FILE --markdown         # same computed report, rendered
harbor-cad cad audit FILE                        # archive/XML inventory only
```

MCP profiles `simulation` and `all` expose `design_plan`, `design_submit`,
`design_propose`, `design_status` and `design_export` over the same operations.
The screen and audit commands are CLI-only.

## Read-only references

### Supplied-metric screening

`harbor-cad design screen FILE [--markdown]` scores supplied numbers only. It
does not gate execution, validate envelopes, contact workers, approve plans or
change product data. `qualified`, `envelope_validated` and `worker_executed`
are always false, scope is `supplied-metric-reference-only` and physical
validation is `unqualified`. `examples/design-screen.json` contains four
synthetic candidates, not product data.

Schema 1 takes `provenance`, maximin `terms`, declared `constraints`, boolean
`gate_names` (empty if unused), named `candidates` and a `ledger`. Each term
specifies a distinct declared constraint metric and finite positive weight; the
shared maximin scorer evaluates those terms. The objective is the negative smallest weighted
normalized signed margin; constraints outside `terms` still decide feasibility.
A failed constraint, missing or non-finite selected metric, or false or
unknown gate leaves that candidate without a score. Infeasible and unknown rows have no selectable
objective.

`nominal_winners` compares displayed values at 12 decimal places. Ties affect
display only: raw scores and hard-feasibility comparisons keep full precision
and rank. `--markdown` renders the computed report without recalculating.
`input_digest` is the SHA-256 of the canonical typed request, not the raw
file bytes or an approval.

The ledger counts `2^axes` distinct corners, the baseline if not a corner,
distinct search points, fidelity reruns and repeats. Search points cannot
duplicate corners, baseline or each other; put deliberate reruns in `repeats`.
`total` must fit the proposed `max_evaluations`. `budget_spare` is room
within that cap; `hard_cap_headroom` is room above it to the engine's cap of 32. `estimated_artifact_bytes` is the per-evaluation estimate multiplied by the
full `max_evaluations`; that byte product is compared with `max_artifact_bytes`.
A null estimate reports unknown and makes no plan demand. This report has no
body-size cap and cannot bound a printable body.

### Archive/XML inventory

`harbor-cad cad audit FILE` reads an FCStd archive as a zip and its
`Document.xml` as XML only. It uses bounded `unzip -p` extraction and
`roxmltree`; it opens no native document, runs no macro, loads no geometry
kernel and proves neither geometry nor parametric history
(`native_opened`, `geometry_qualified` and `parametric_qualified` are false).
The inventory lists typed `Objects/Object` declarations and the XML digest.

Bounds are 512 MiB for the archive, 64 MiB for `Document.xml` and 10 s for the
extractor. A Git LFS pointer short-circuits to `status: lfs_pointer` without
XML parsing. DTDs are refused; the root must be `Document` with exactly one
`Objects` declaration and at least one typed object. Any other archive, XML or
extractor failure is an error, never a partial inventory.

The before/after source hash detects changes during the read but cannot defeat
a swap-and-restore (ABA) race. The point-in-time inventory requires an
externally stable source; it is not an adversarial atomic snapshot.

## Approval model

As with plan approval, the digest is the SHA-256 of canonical JSON (here, the
envelope). The worker also binds its effective policy and host profile. It
writes no durable SQLite intent (`designs`) until every template set's
lowest-corner plan passes ordinary submission checks; that intent binds the
envelope and profile digests. It writes each `design_candidates` row before submitting
its children. Child keys derive from design UUID, envelope digest, candidate
index and template role to prevent duplicates on crash or restart. Reusing a
key with a changed envelope or profile is an idempotency conflict.

## Envelope (schema 1)

- `space.continuous`: at most 8 `{name, low, high, step, unit}` on an integral
  step grid. `step` is the manufacturing grid and the search step floor.
- `space.categorical`: at most 2 `{name, choices}` with 1–6 token choices.
- `objective`: `minimize` a weighted sum of declared metrics (finite nonzero
  weights; a negative weight maximizes its metric), or `maximize_min_margin`
  over declared constraints. Each maximin term `{metric, weight}` must select
  exactly one declared constraint metric with a finite positive weight. Its
  reported objective is the negative of the smallest weight-scaled normalized
  signed margin, so the existing ascending minimize ranking prefers the
  largest weakest margin. Hard constraints left out of `terms` still decide
  feasibility but never enter that score; a missing or non-finite selected
  metric keeps the objective and standing unknown.
- `constraints`: `{metric, op: le|ge, limit, unit, safety_factor?}`; units
  must equal the metric's declared unit and safety factors (≥ 1) tighten.
- `budget`: `max_evaluations` ≤ 32, `max_wall_seconds`, and
  `max_artifact_bytes`, which must cover every evaluation's unchanged child
  output allowance.
- `fidelity`: the `screen` template set, plus an optional `refine` set with
  `refine_top_k` ≤ 3 re-evaluations of the best screened candidates.
- `templates`: named sets of 1–5 `{role, plan}` or chained
  `{role, plan_request, after?, max_artifact_bytes}` children.
- `metric_sources`: at most 48 `{metric, unit, source}`.
- `pareto_metric` (optional): a declared metric that replaces the minimum
  constraint margin as the second (maximized) Pareto axis.

## Templates

A template is a complete existing plan JSON. Substitution replaces
`{"$param": NAME}` or `{"$param": NAME, "unit": UNIT}` with
`{"value": v, "unit": param.unit}` Quantities for continuous parameters or the
chosen string for categorical ones. It rejects unknown placeholders, extra
placeholder keys and unit mismatches. Every parameter must appear in a template
or metric source. Resolved plans must pass unchanged `ExecutionPlan` validation
under the effective policy; the plan's own unit conversion rejects wrong dimensions.

`{"$param": NAME, "si": DIMENSION}` emits the bare SI number instead, for plan
fields without a unit (`convection_w_m2_k`, `temperatures_k`); a wrong dimension
rejects. `{"$input": METRIC[, "si": DIMENSION]}` takes a `declared` metric
source's value. A missing declared input refuses the plan that needs it; it is
never defaulted.

## Chained templates

A chained child is a planning request instead of a plan:

```json
{
  "role": "mesh",
  "after": "variant",
  "max_artifact_bytes": 67108864,
  "plan_request": {
    "operation": "plan_cad_mesh",
    "request": {
      "source_job": { "$job": "variant" },
      "region_name": "housing",
      "resolution": 8,
      "geometry_tolerance_m": 1e-5
    }
  }
}
```

`plan_request` is a worker request with an `operation` from
`design::CHAIN_OPERATIONS`: `plan`, `plan_thermal_reference`,
`plan_cad_variant`, `plan_cad_mesh`, `plan_fem_imported`, `plan_cad_solid_mesh`
and `plan_enclosure_thermal`. Envelope validation substitutes dummy upstreams
and checks the request schema, allowlist and placeholders. `after` names an
earlier role in the same set; omit it to plan at candidate creation.
`{"$job": ROLE}` resolves to an upstream job ID (`after` or its ancestors);
`{"$job": ROLE, "artifact": A, "pointer": P[, "unit": U]}` reads a finite
number from that job's registered, checksum-verified JSON artifact.
`{"$metric": METRIC[, "si": DIMENSION]}` resolves a metric in its declared unit,
using screen semantics: upstream job metrics plus parameter, declared, sourced
and provider metrics. If the metric value is unknown, the worker refuses the
request. Binding only after-chain jobs makes derivation reproducible.

Once `after` succeeds, the worker resolves the request through the same
`dispatch` as CLI and MCP planning, with the same authority requirements. The
derived plan must pass unchanged `ExecutionPlan::validate()` under the effective
policy and stay within the template's approved `max_artifact_bytes`. That
allowance must cover the planner's conservative output estimate
(`estimates::minimum`): a five-region sheet variant needs 464 MiB plus its
copied document and regions, so the enclosure examples approve 512 MiB.
The envelope digest approves the request. Before ordinary `Submit` (unchanged
`submission_binding`, staging and admission), the worker binds the concrete
plan by an idempotency key over design, envelope digest, candidate index, role
and upstream job id, and records the plan digest and upstream job in the
candidate row. After restart, re-derivation by the same key must match the recorded digest.

The worker never submits dependents after upstream failure, cancellation,
interruption or request refusal (e.g. missing declared input, geometry outside
the allowlist or oversized allowance). It records the child as `blocked` with
the reason and leaves metrics unknown. A host-capability refusal (`unqualified`,
e.g. no authority for native planning) fails the design. The CI-runnable chain
in `tests/design.rs` uses two analytical `plan` stages; the second reads the
first job's `validation.json`.

## Metrics

- `job {role, artifact, pointer}`: a finite number at a JSON pointer inside a
  registered, checksum-verified JSON artifact of a succeeded child. The role
  must exist in at least one fidelity; where it does not, the metric is
  unknown (e.g. a refine-only verification solve).
- `parameter {param}`: the candidate's own continuous value.
- `provider {name, params}`: a local `MetricProvider` (see
  `design::PROVIDERS`) that receives only the declared parameters and the
  extracted job, parameter and declared metrics.
- `declared {input}`: an explicit `PhysicalInput` (`known` with provenance, or
  `missing` with a reason). A missing input is unknown.
- `correlation {role, request}`: the pooled RMSE (`correlation::objective`, K)
  of `results correlate` against the role's succeeded thermal job. `request`
  is a correlation request without `job_id`, and its CSV resolves under the
  bound profile's input root.

### Manufacturing providers

`src/design_providers.rs` registers estimate-only providers backed by
`manufacturing.rs` (evidence `estimated`): `unit_cost_low_usd`,
`unit_cost_high_usd` (USD), `mass_kg` (high end of the density range),
`manufacturability_violations` (count of `violation` and `marginal`
findings; any `unknown` check makes the count unknown, never 0),
`temperature_margin_k` (conservative service limit minus `max_temperature_k`,
and the tighter of that and the minimum-temperature margin when
`min_temperature_k` is known) and `stress_margin` (from `max_von_mises_pa` and
a declared `stress_safety_factor`). Material and process come from a
categorical `route` choice `MATERIAL__PROCESS`, or from separate `material`
and `process` choices. A triple `MATERIAL__PROCESS__FINISH` is parsed once; its
finish only affects the thermal template. Geometry comes from the metrics `volume_m3`,
`xmin_m`…`zmax_m` (the variant receipt's `after.<region>.bounds_m`) and
optionally `min_wall_m`. Quantity comes from a `quantity` metric (a parameter
or a declared input). Any missing input, missing sourced data or incompatible
route gives an unknown value.

`window_area_m2` (m², `prescribed`) is (`window_xmax_m` − `window_xmin_m`) ×
(`window_ymax_m` − `window_ymin_m`), read from the variant receipt's
`after.window.bounds_m`: the plan-view area of an axis-aligned rectangular
pane as the CAD recompute built it, not a simulation result. Missing bounds or
a non-positive extent give an unknown value.

`max_supported_pcb_power_w` (W, `estimated`) is the swept PCB dissipation a
candidate supports at the hot point. With radiation off or linearized (a
constant-film lower bound) and constant films and solar, the steady model is
linear and nodal temperatures are affine in power. Solves at `pcb_power_low_w`
and `pcb_power_high_w` give separate chords: the PCB peak and internal air against
`component_max_temperature_k` (components sit between them), and the housing
peak against the route material's conservative service maximum less
`housing_margin_required_k`. Each criterion is (near-)affine; their maximum
switches branch. A nodal maximum is convex, so its chord conservatively
bounds it from above within the sweep. Take the lowest power at which any
chord reaches its limit, capped at the high power. The result is unknown if
low power already exceeds a limit or a temperature fails to rise with power.
Metrics have no prefix for low, `hi_` for high and `check_` for verification.
On the refine tier, a third solve at that power (planned through `$metric`)
must match the chords within 0.5 K (`AFFINITY_TOLERANCE_K`) or the metric is
unknown. Providers get candidate fidelity through `MetricProvider::evaluate_at`.

A missing metric (failed, cancelled or interrupted child, absent artifact,
provider error) is unknown. Unknown constraints never pass.

## Proposer

The proposer is deterministic and seeded, without a surrogate. It screens
`2d+1` grid-snapped Latin-hypercube points per categorical combination, fewer
if over budget. Then it starts pattern searches from screened points in
feasibility-first order, excluding unknown points. Up to three starts divide
the remaining screen budget in cumulative equal quotas, limited to however
many can afford a convergence check: one compass poll per level through the
step floor plus floor diagonals, `2d(levels + d − 1)` polls. Early convergence
passes unused budget on; further ranked points start once the first starts
converge. Each search polls the compass opportunistically. Steps start at
one eighth of the range (about half a screening cell), stay after improvement
and halve after an unsuccessful poll. At the floor, poll compass, edge-following, then
pairwise diagonals. The edge step follows an active constraint. For an
infeasible unit poll `c ± e_i`, it takes an axis `j` whose unit poll raised the
minimum margin and walks the line `c ± e_i + t·e_j` by a secant on the known
margins (regula falsi once a feasible point brackets it). It proposes the first
grid point predicted feasible. Remaining budget then refines the top-k screened
candidates.

Proposals are a pure function of the envelope and stored candidates. The
worker replays searches over evaluated points, charging each point to its
first visitor. Restart regenerates the sequence without proposing a point twice
(`proposals_regenerate_from_persisted_history_after_restart`). A design whose
searches do not all converge ends `budget_exhausted` rather than `completed`.

Ranking is feasibility-first: feasible candidates by objective, infeasible by
total normalized violation, unknown last. A `maximize_min_margin` objective is
stored negated, so the ascending objective still puts the largest weakest
margin first. The incumbent is the best feasible refined candidate, else the
best feasible screened one.

Measured on the CI example (optimum on a curved `mean_velocity ≥ 0.1`
boundary), seeds 0–39, 32 evaluations, gap of the incumbent to the
brute-force grid optimum
(`constrained_example_seed_sweep_beats_the_single_start_baseline`):

| proposer                               | worst gap | median gap | exact optimum |
| -------------------------------------- | --------- | ---------- | ------------- |
| single-start compass (trunk `c8a66b5`) | 27.7 %    | 5.3 %      | 6/40          |
| multi-start + edge-following           | 11.7 %    | 0 %        | 34/40         |

The edge step and the finer first level account for most of the gain. Only one
start fits a convergence check in this 2-D example; later starts wait for it
to converge. Forcing three equal splits cuts the worst gap (9.6 %) but worsens
the median (2.1 %) and exact count (5/40). The bowl no longer converges because
each start stops before the step floor. All six misses exhaust the budget
while still following the boundary.
The unconstrained bowl still converges exactly for all 24 seeds. Swap for a
surrogate if the budget binds.

External candidates (`design propose`) must assign every parameter on its grid
within bounds and carry provenance. They consume the same budget and are
evaluated identically; resubmitting an already screened point returns it.

## Loop driver and limits

After each reconcile, the worker advances running designs only: it resubmits
missing children by key, extracts metrics once all children are terminal and
proposes only when nothing is pending. A design ends as
`completed`, `budget_exhausted`, `wall_time_exhausted`,
`artifact_budget_exhausted` or `failed` (non-transient error, recorded).
`design status` reports iterations, metrics, feasibility, incumbent, feasible
set, two-objective Pareto set and budget use. The Pareto axes are objective and
minimum constraint margin, or objective and the maximized `pareto_metric`.
With the latter, candidates must meet all constraints on other metrics; a
constraint on the Pareto metric itself does not remove a point, so the set still
shows trade-offs even when none meets the Pareto metric's limit. `feasible`
says whether each point meets all constraints. `design export`
includes `{index, fidelity, objective, value, feasible}` points and all
evaluated `candidates` (parameters, metrics, standing). It reports the winner
and its child job IDs and labels constraints `simulated`, `calibrated`/`estimated`
(provider), `prescribed` (parameter, declared input or `window_area_m2` provider),
`measured` (correlation) or `unknown`. Its `requirements` list contains the
product requirements declared in the `requirement` fields of data entries for
the winner's resolved `sourced` inputs (e.g. board construction; see
[design conditions](design-conditions.md)). The winner's results hold only for
products meeting them. When the objective minimizes a correlation metric, the
winner carries `calibration` entries labelled `calibrated` with the approved
measurement path and test provenance.

## Enclosure and calibration examples

`examples/design-enclosure.json` models the outdoor enclosure pilot. Its
continuous parameters — wall, fin count, fin height, length, height and lid
window aperture — vary on manufacturing grids (`window_width` along length, `window_height` along
width, 5 mm steps). The 3.5 mm wall floor follows the fixture's
groove_width + 1.5 mm rim precondition (see [CAD variants](cad-variants.md)), avoiding
planner refusals. Replace the placeholder aperture floor (40 × 25 mm) with
the actual product minimum. The ceiling (145 × 115 mm) follows the window
precondition at the worst corner (180 mm length, 150 mm width, 6 mm wall),
keeping every grid window admissible. The screen keeps the full geometric
range: larger panes improve the objective but increase cavity solar deposit
in proportion to area, trading against supported power. The only categorical
parameter, `route`, lists compatible
`MATERIAL__PROCESS__FINISH` triples (process and finish `compatible_materials`
in `data/processes.json` and `data/finishes.json`; `tests/design.rs` checks
each): white and RAL 7035 powder coat on CNC 6061-T6 and on laser/brake
5052-H32, and black-pigment MJF PA12. This avoids refused route × finish
pairs. The screen chain is `variant` (`plan_cad_variant` of the
enclosure fixture's `Params` sheet, with all five thermal regions) → `mesh`
(`plan_cad_solid_mesh`, a conformal tetrahedral mesh of `gasket`, `housing`,
`lid`, `pcb` and `window`, 4 mm) → `thermal_lo` and `thermal_hi`
(`plan_enclosure_thermal` at 1 W and 15 W in linear `power_sweep` mode with
`radiation: "linearized_lower_bound"`; see
[enclosure thermal](enclosure-thermal.md)). The refine tier
(`refine_top_k` 1) re-runs the chain as `thermal_lo` → `thermal_hi` →
`thermal_check`, and runs the check at the superposed supported power. Both
tiers mesh at 4 mm: at 6 mm, isolated slivers on otherwise sound candidates
fell below the 0.05 quality gate and passed at 4 mm. The 4 mm pilot meshes had
64,000–81,000 elements, within the 200,000 `max_elements` budget the output
allowances are sized from. The
objective maximizes `window_area_m2` (weight −1): the plan-view area of the
pane read back from the recomputed variant's `window` bounds, labelled
`prescribed`. The constraints are `temperature_margin_k ≥ 10 K` (housing at
1 W and the class 4.1 cold point), `manufacturability_violations ≤ 0` and
`max_supported_pcb_power_w ≥ 3 W`. `unit_cost_high_usd` (quantity 50) is
still computed and exported for every candidate but is not optimized.
`pareto_metric` reports window area vs supported power: the largest pane at
each supported power among candidates that hold every other constraint, even
when none reaches 3 W. PCB power is no longer an operator input. The swept range (1–15 W) and
the 10 K housing margin are declared requirements. The component limit
(`electronics:component-limit-industrial.low`, 85 °C) and the orthotropic
board conductivity (`electronics:pcb-fr4-copper-in-plane.low`, 8.1 W/(m·K),
and `electronics:pcb-fr4-copper-through-plane.low`, 0.26 W/(m·K)) are cited
conservative defaults, not product data (see
[design conditions](design-conditions.md)). The in-plane value and the
component limit hold only for a product that meets their data entries'
`requirement` (continuous copper planes; every part rated to +85 °C), so
`design export` lists both under `requirements` and adds a `REQUIREMENTS`
sentence to the statement. The minimum wall is checked
against the conservative end of the process's minimum-wall range.

Ambient, solar irradiance and the exterior film are `sourced` metrics. They
come from the ETSI EN 300 019-1-4 class 4.1 hot design point (see
[design conditions](design-conditions.md)). A metric with
`{"kind": "sourced", "key": "condition:<class>.<hot|cold>.<field>"}`,
`"finish:<id>.<field>"`, `"film:<id>.<low|high>"` or
`"electronics:<id>.<low|high>"` carries a cited value in its SI unit.
Templates read it through `$input`, like a declared input. The internal cavity
film is the sourced `film:enclosed-cavity-natural.low` (1.2 W/(m²·K)). The
pc-uv window has no sourced absorptance, so its solar load uses the explicit
conservative bound `transparent_solar: "deposit_incident_in_cavity"` (all
incident irradiance enters the internal air node); `design export` lists it, and the
linearized radiation bound, under `conservative_bounds` and prefixes the
statement with `CONSERVATIVE BOUND`.

`python/tests/test_enclosure_feasibility.py` solves the
`al-6061-t6__cnc-3axis-al__powder-coat-white` candidate on a structured
analogue of the fixture with the pure-Python reference solver (not CalculiX),
using only cited values. With radiation off or linearized, the midpoint
solve matches the chords within 0.1 K, and the air node matches exactly. With
T⁴ radiation the air deviates by 0.16 K, which is why `power_sweep` refuses
it. Findings:

- With the window and both lower-bound credits (pilot), the candidate supports
  10.42 W (opaque lid 11.10 W), bound by the PCB peak; the verification solve
  matches the chords within 0.04 K. The ablation is in
  [enclosure thermal](enclosure-thermal.md).
- On one shared finer analogue grid, square panes of 48, 36 and 24 mm and an
  opaque lid support 2.41, 2.54, 2.63 and 2.70 W: the cavity deposit equals
  G × n·s × pane area, and the supported power rises as the pane shrinks. The coarse analogue's board peak is
  mesh-dependent, so only the trend is asserted.
- Without the credits (no radiation, isotropic 0.26 W/(m·K) board), the
  window case supports no swept power: 373.6 K internal air and a 358.8 K PCB
  peak at 1 W, above the 358.15 K limit; the opaque lid supports 2.04 W.
- Native FreeCAD/Gmsh/CalculiX runtime qualification waits on the security
  hold.
- PA12 stays a candidate but can never pass. Its sourced minimum service
  temperature is -40 °C, and the class 4.1 cold point is -33 °C, so the cold
  margin is 7 K, below the 10 K requirement, whatever the thermal result.

`examples/design-enclosure-demo.json` runs the earlier single-solve chain
(fixed PCB power, radiation on) with explicitly
`synthetic: true` inputs and a declared window. `design status` and
`design export` list those inputs in `synthetic_inputs`, and the export
statement starts with `SYNTHETIC`. Both enclosure envelopes need one worker
whose native runtime carries the FreeCAD importer, the Gmsh solid mesher and
the CalculiX stage: the `runtime-enclosure-design-worker` package.

Calibration needs no extra command. `examples/design-calibrate.json`
parameterizes the uncertain film coefficient and conductivity of the synthetic
plane-wall reference via `plan_thermal_reference` and `si` placeholders. Its
objective is a `correlation` metric against a measured CSV. Use the real test
article's spec, probe map, CSV and test provenance. Calibrated values hold
only for that rig, test and sensor placement.

Process success is not physical validation. Simulated constraints inherit
only their child jobs' numerical scope. The `design init` envelope is a
synthetic analytical channel, not an enclosure model.
