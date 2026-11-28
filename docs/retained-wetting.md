# Source-bound retained wetting distribution

`results retain-wetting REQUEST.json` and results/all MCP
`results_retain_wetting` prepare the same bounded, read-only one-way extrusion
of an exact retained native wetting observation. The source must be an
execution-bound version-9 native job in the succeeded state whose complete
registered originals still pass independent phase-mass and contact-angle gates. The response returns
identities and reductions; full phase/velocity arrays stay in the original
CSV artifacts and normal offline export bundle.

## Request and conservative map

```json
{
  "schema_version": 1,
  "source_job": "00000000-0000-0000-0000-000000000001",
  "physical_time_s": 0.0,
  "extrusion": { "value": 1.0, "unit": "mm" },
  "extrusion_provenance": "explicit synthetic depth, not measured droplet volume",
  "destination_region": "retained_phase",
  "destination_origin_m": [0.0, 0.0, 0.0],
  "maximum_relative_conservation_error": 1e-10
}
```

Use an actual source job ID and any **exact registered time**, including zero
if retained. The two-dimensional solver supplies no extrusion depth. Specify a
positive, finite depth of at most 1 m and give its provenance.
The destination is a named translated congruent control grid with unchanged
orientation `[0,0,1]`. Rotations, resampling, unretained times and temperature
injection are not supported by this operation.

Every native material-1 point maps to one extruded nodal control volume
`dx² * depth`. Material-2 wall nodes carry no retained phase mass. Coordinates,
phase and velocity keep their original point identities; the descriptor records
destination cell association and translation. The map does not use
nearest-neighbour matching, phase thresholding, clipping, node averaging or
uniform-reservoir redistribution.

The pinned formulation uses signed liquid-phase amount `1-phi`. Its density is
`rho_liquid * (1-phi)` in kg/m³ and its full extruded integral is
`rho_liquid * depth * sum((1-phi)*dx²)` in kg. Rust uses compensated accumulation
to compare the independent full source area reduction with the per-cell extruded
mass reduction. The approved relative conservation limit is at most `1e-10`,
separate from the native wetting evolution's approved `1e-3` phase-mass gate.

The native control-volume convention includes all x points and interior y
points, as does the authoritative native phase-area calculation. For native
shape `[nx,ny]`, the recorded source control bounds are
`[-dx/2,(nx-1/2)*dx] × [dx/2,(ny-3/2)*dx] × [0,depth]`, before translation.
The map does not clip them to another nominal box and rejects translations
that cannot preserve resolved Float64 control geometry.
Native lattice velocity converts to `[u,v,0] * dx/dt` in m/s using the exact
source descriptor; the original lattice components remain authoritative.

## Cooling prerequisites and scope

This is a **synthetic equal-density/equal-viscosity diffuse phase distribution**,
not qualified real water-air retention, resolved ingress or a waterproofness
conclusion. The transfer preserves signed native phase overshoots and reports
their range, nonphysical cell count and integrated negative/excess phase
amounts. Overshoots rule out interpreting this unmodified field as a bounded
physical liquid initialization; the transfer does not correct them.

The wetting source lacks temperature and enthalpy fields. Reports retain
`temperature_state: missing_from_native_wetting_source`, explicit cooling
prerequisites, `executed: false` and `physical_validation: unqualified`. Cooling
requires a declared thermal initial state, heat capacity/conductivity, latent
heat, material temperature domain, boundary histories and a supported
phase-change formulation. The Stefan reference accepts a different uniform-liquid
conduction geometry; this descriptor alone does not authorize arbitrary wetting
distributions there.

The initialization identity binds the request, original registered field/receipt,
scientific/execution/binding identities, complete mass result and exact extruded
geometry. Query failures do not change source jobs or artifacts.

## Verification

Rust tests cover complete synthetic cap fields, SI extrusion scaling,
translation/control bounds, original Float64 center values, signed overshoots,
truncated/duplicate nodes, unavailable times, invalid quantities, changed gates
and unexecuted fixture rejection. Real protocol tests cover generated schemas,
profile exposure and typed errors on the same worker.

Run the dedicated original-field CLI/MCP gate:

```sh
python3 scripts/verify_wetting_retention.py \
  --binary CLI --mcp MCP --source QUALIFIED_WETTING_WORKER_DIRECTORY \
  --output NEW_DIRECTORY
```

Run under the normal host runtime lease and a bounded service. The gate copies
only closed source state for read-only queries, independently integrates each
retained native CSV at two explicit depths, compares CLI/MCP reports and checks
corruption/unsupported-input rejection. It confirms the original source tree
and database record counts stay unchanged. `--development` marks a source-built
CLI/Python-module diagnostic as package-unqualified. Exact packaged result
qualification and downstream native cooling integration have separate gates.
