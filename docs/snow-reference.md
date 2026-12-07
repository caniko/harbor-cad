# Prescribed dry snow insulation reference

`case validate-snow-reference examples/snow-reference.json` and simulation/all
MCP `snow_reference_validate` prepare a bounded series-resistance boundary.
Both return `executed: false`. `case plan-snow-reference` and
`case_plan_snow_reference` return the same immutable thermal approval and
complete boundary preparation. Use `job submit` / `job_submit` with the
returned digest, an authoritative admission policy and a systemd execution profile.

## Model and original inputs

This synthetic reference prescribes uniform dry snow on **both complete x faces**
of the existing plane-wall thermal fixture. Transverse faces remain insulated.
The fixture explicitly has no openings. Supply snow thickness, effective
conductivity, density, specific heat and material-temperature domain in SI,
with provenance. Prescribe bare air-side convection explicitly: the model
infers neither convection from velocity nor coverage from precipitation.

For thickness `d`, effective snow conductivity `k_s` and bare coefficient `h`,
the resistance per area is `R = d/k_s + 1/h`, in m² K/W. The existing native
CalculiX `*FILM` plane-wall boundary uses `h_eff = 1/R`, in W/(m² K), to
preserve the same quasi-steady heat flux across snow and air resistances.
Initial outer snow temperature is
`T_air + (T_device - T_air) * (1/h)/R`. The report lists snow capacity and mass
separately; neither enters the device's stored energy.

The native temperature-history descriptor keeps the original snow prescription
and bare coefficient/provenance in the versioned
`harbor-cad-snow-boundary-v1:` provenance envelope. Rust reconstructs this
envelope during planning, submission and historical scientific verification;
it rejects changes to the effective coefficient without a matching prescription.
The complete envelope changes the science/approval digest. This reference uses
the supported version-6 plane-wall solve with its unchanged native
runtime/sandbox contract.

## Applicability screens

The approximation omits snow heat storage and requires:

- Snow/device total heat-capacity ratio must not exceed its explicitly approved
  limit; that limit must not exceed 0.02.
- Snow diffusion time `rho_s * cp_s * d² / k_s` divided by the shortest forcing
  knot or retained-observation interval must not exceed its explicitly approved
  limit; that limit must not exceed 0.02.
- A conservative complete-history upper temperature bound, including total
  positive heater energy, strictly below 273.15 K and within the prescribed snow
  material domain. The lower bound uses the minimum initial/ambient temperature.
- Positive finite properties and thickness no larger than the device wall length.

These are applicability screens, not numerical error estimates or physical
validation. The initial snow profile is quasi-steady between the prescribed
device and air temperatures. Partial coverage, missing properties, melting,
deposition, adhesion, variable coverage, radiation, contact resistance and
blocked-opening airflow require separate models and reject here.

The checked example has `R_snow = 0.04`, `R_air = 0.02` m² K/W,
`h_eff = 50/3` W/(m² K), snow/device capacity ratio `2/243`, diffusion time
16 s and diffusion/forcing ratio 0.008. It remains explicitly synthetic.

## Verification and qualification

The native thermal pipeline keeps original Float64 DAT, meshes, point
temperatures, physical times and portable exports. Historical numerical evidence
records snow prescription identity and omitted-storage screens alongside
independent plane-wall temperature and cumulative-energy gates (both 0.02).
Use the normal source-bound result operations for temperature sampling,
comparison, surface moisture inspection and conservative thermal projection.

Run the dedicated native campaign:

```sh
python3 scripts/verify_snow_cpu.py \
  --executable CLI --runtime THERMAL_REFERENCE_RUNTIME --output NEW_DIRECTORY
```

Use the normal Atlas runtime lease and a bounded service (2 GiB/no swap,
two CPUs, 128 tasks). The gate independently reconstructs temperature and
energy checks from native DAT, verifies closure-only sandbox canaries, requires
decreasing equal-time spatial errors and separate fixed-mesh temporal
convergence, compares snow with the bare reference, and keeps unsupported-input
rejections.
`--development-planner` marks source-built planner diagnostics as
package-unqualified. Exact packaged native and worker qualification remain
independent of source CPU tests. The current six-solve/eight-refusal native gate
and full CLI/MCP worker campaign passed in the guarded 2026-10-08 `c8-2`
attempt. [Checksummed evidence](evidence/repaired-workers-20261008.json) binds
their package, campaign, originals and separately reconstructed refinements.

`--worker-runtime THERMAL_WORKER_RUNTIME` selects an already realized
operation-only CPU thermal worker descriptor instead of `--runtime`. It must
retain the exact thermal adapter/closure and have no other active operations.
The gate records descriptor kind and closure checksum. It uses the same native
thermal executable, independent original-field checks and closure-only sandbox
without qualifying worker execution or a development planner. It still rejects
older standalone descriptors without their closure before creating output.

`scripts/verify_snow_worker.py` requires the full six-solve/eight-refusal
exact-package native report. Before creating state, it rechecks all original
DAT/mesh/field histories and separate spatial/temporal refinements. CLI and
real MCP then plan and submit the same original prescription, retain its
justified dry moisture inapplicability, and reconstruct native fields and
historical qualification. Through CLI and real MCP, the gate also exercises
changed-prescription approval refusal, restart/idempotency, registered field
mutations, offline exports, complete-tree death/cancellation and final
reservation/runtime-root release. It passed at those exact package identities.
Evidence keeps the earlier `c8-1` mutation-refusal failure separate.

A separate geometry operation ([prescribed planar opening geometry](snow-openings.md))
measures the union of explicit snow/aperture intersections. The covered fraction neither
changes the prescribed thermal coefficient nor qualifies blocked-opening airflow.
