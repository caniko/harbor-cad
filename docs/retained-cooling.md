# Retained-distribution cooling: native formulation contract

This implements the retained-water recipe in
[the implementation specification](implementation-spec.md#5-engineering-recipes-and-boundaries)
after the independently qualified wetting, conservative extrusion and Stefan
reference slices. Cooling has its own acceptance gate.

## Supported synthetic model

The initial model is stationary fixed-volume, equal-density/equal-heat-capacity/
equal-conductivity conduction. Every original active wetting nodal control volume
retains its water amount `f = 1 - phi`, original position, source identity and
explicit extrusion. The background carries the same sensible thermal properties
and no latent heat; the water contribution carries explicitly supplied latent
heat. Native cell enthalpy is
`cp * (T - Tcold) + f * L * liquid_fraction` in J/kg of the complete control.
Water mass is `rho * volume * f`; it is conserved independently of total
background-plus-water thermal mass. These equal properties are synthetic inputs,
not water/air substitutions or physical qualification.

Require the complete recorded native source and exact retained observation.
Original water fractions must lie in `[0,1]` without clipping or thresholding;
this stationary-conduction initialization requires exactly zero original
velocity. Initialization rejects moving states and phase overshoots but retains
their evidence. Wetting supplies no temperature: the approved cooling inputs
independently specify initially liquid water at an explicit melting temperature,
cold-boundary temperature, material domain and provenance.
Supply explicit moisture-risk inputs.

The lower y wall is an explicit cold Dirichlet boundary, the upper wall insulated
and x periodic. Walls carry no transferred mass. The original active controls,
including all original x points, define the domain. Native geometry may neither
discard an endpoint nor silently substitute the earlier Stefan strip geometry.

## Native source and thin driver

Use the existing immutable OpenLB `145cd54810b468f4b6fd3ed86b10644264841578`,
Float64 CPU, D2Q5 total-enthalpy collision/streaming and native boundaries.
Its `dynamics::ParameterFromCell` supplies per-control latent heat `f * L` to
`TotalEnthalpyAdvectionDiffusionTRTdynamics` with explicit native `MAGIC = 0.25`;
a narrow parameter-routing coupling
invokes the original `TotalEnthalpyPhaseChangeCoupling` with the same per-cell
latent value. The original solver owns phase/temperature evolution. Retain
upstream source links from [the Stefan reference](freezing-reference.md).

Invoke the pinned `BouzidiAdeDirichletPostProcessor` and `BouzidiPostProcessor`
at the lower and upper half links, respectively. Those native calls perform both
boundary replacements; the driver records the actual population energy change
from each.
Require distinct boundary controls. Full-way ghost reflection stores
undeclared boundary energy on a nonuniform source and fails the independent
insulated-wall gate. Earlier BGK temporal refinements also overheat original
controls and remain refused without clipping. Neither diagnostic is promoted.

No flow evolution, expansion, pressure, deformation, fracture or lifetime is
inferred. Native phase/temperature, initial state, original source phase/velocity
and per-step population-boundary energy exchange must remain closed authoritative
artifacts with units and independent source/execution identities.

## Acceptance and delivery order

1. Validate explicit thermal inputs and independently reconstruct conservative
   source-to-initial-enthalpy mapping. Refuse overshoots, moving states, missing
   temperatures/provenance and weakened gates.
2. Verify a thin native driver against the uniform-phase Stefan reference and
   nonuniform original retained distributions. Independently reconstruct original
   phase/enthalpy relations, mass and native population-exchange energy at every
   retained time; conservation gates remain at most `1e-10`.
3. Assess equal-physical-time spatial and temporal refinement independently, at
   at-most-`0.02` normalized errors. Any subcell refinement must explicitly copy
   the complete parent phase into congruent subcontrols and conserve parent mass
   and initial enthalpy; it cannot re-evaluate or smooth the original wetting
   solution. A numerical replay cannot qualify native execution.
4. Route the independent immutable cooling approval through the common worker,
   transactionally retain distinct-inode originals before acknowledgment, and
   qualify exact packaged native execution, CLI/MCP parity, results, exports,
   restart/idempotency, cancellation/death and root/reservation release.

Use existing Rust/Serde/Schemars contracts, Rust integration tests, Pytest native
reconstruction tests and operation-only Nix packages. Verify each slice with
`cargo test --locked`, `cargo clippy --locked --all-targets -- -D warnings`,
`cargo build --locked`, focused `uv run --locked --project python pytest`, and the complete
`python3 -B scripts/check_cpu.py` gate before its local commit. Package/campaign
execution uses the existing guarded Canix lease and immutable source capture.
Exact-package isolated native qualification passed in `c8-30`, and the exact
v18 CLI/MCP/VTK lifecycle gate passed in `c8-34`; coarse refinement and physical
validation remain unqualified.

## Source-bound initialization preparation

`harbor-cad results prepare-retained-cooling examples/retained-cooling.json` and
results/all MCP `results_prepare_retained_cooling` share the Rust preparation
contract. Replace the example's source ID with a succeeded registered wetting
job ID and select an exact retained time.
Supply explicit original thermal quantities and provenance; the request accepts
no caller-supplied phase, velocity or source temperature. Preparation retains complete source/receipt/execution
identities and independently checks water mass conservation and the sum of
initial sensible and latent energy. It returns `executed` as false and supplies
inputs for a separately approved native cooling solve.

## Independent native reference packages

`retained-cooling-native-cpu`, `retained-cooling-reference-cpu` and
`runtime-retained-cooling-reference-cpu` use the same pinned OpenLB and isolated
Python 3.13. The operation-only sandbox mounts the original CSV read-only.
Its strict envelope binds original byte count/checksum, the explicit native
recipe and a conservation tolerance of at most `1e-10`. Before publishing
independent original-field checks, the adapter preserves the unmodified native
receipt, every original thermal control and every per-step boundary exchange.
The MCP interpreter imports no native libraries.

Parent subdivision factors `1/2/3/4` copy complete original phase into congruent
controls without smoothing or changing retained mass. Qualify complete retained
histories, including partially frozen states: a fully frozen final phase alone
does not establish convergence. The coarse original grid remains unqualified
at the observed `0.02316` intermediate enthalpy error. Fine uniform diagnostic
cases have maximum normalized Stefan temperature errors `0.00970` and `0.00818`.
Full original-history fine spatial and temporal qualification, exact packaged
execution and independent worker approvals are separate gates.

## Shared-worker execution contract

`results plan-retained-cooling REQUEST` and MCP `retained_cooling_plan` resolve
one succeeded registered native wetting job and independently approve a v18
CPU cooling/bundle DAG. A `CoolingExecutionRequest` contains `schema_version: 1`,
the complete existing `initialization` request, `spatial_refinement: 1|2|3|4`,
`integration_substeps: 1|2|4`, bounded `base_steps` and complete ordered
`observation_base_steps` including zero and the final step. Native steps are
base steps multiplied by `q² * integration_substeps`; original-spacing thermal
physical times remain identical across separately approved refinements. Every
approval includes complete wetting CSV history, original/verified receipts,
source request, execution binding and independent authorization identities.

Ordinary `job submit PLAN --approve DIGEST --idempotency-key KEY` executes
through the same authority/admission/systemd worker. Submission transactionally
copies distinct, checksummed original inodes before acknowledgment. The native
sandbox sees only its operation closure and read-only original/request files.
Before acceptance, Rust again reconstructs all original subcontrols and per-step
boundary energy. Originals remain available after failure. Recovery preserves
unverifiable unpublished staging artifacts.

`results sample-retained-cooling REQUEST` and MCP
`results_sample_retained_cooling` return exact original native subcontrols for
one `job_id`, destination `region`, approved `physical_time_s` and 1–64 distinct
`points: [[i,j], ...]`. The response retains original parent identities, SI
positions, water fractions, Float64 enthalpy/temperature/liquid fractions,
complete history summaries and source/approval provenance. Every exported
cooling CSV retains its physical time, units and original-control association.
Queries refuse interpolation, extrapolation, changed registered bytes and
unsupported regions. Execution/conservation evidence does not establish
convergence or physical applicability. The isolated native gate passed in
`c8-30`, and the exact v18 CLI/MCP/VTK worker lifecycle gate passed in `c8-34`
(coarse refinement and physical validation remain unqualified).

The worker also publishes lossless VTK XML `.vts` views of every closed native
CSV. StructuredGrid points preserve all original Float64 coordinates and fields,
child/parent IDs and x-fastest topology. PointData represents original nodal
controls; CellData is empty and carries no invented interpolation. FieldData
retains the approved physical time, explicit extrusion and subcontrol volume.
The z coordinate is the original source plane at the start of that extrusion.
Historical qualification reconstructs each published view from its authoritative
CSV and requires the entire declared view history. Earlier archived v18 jobs
without these views retain their original CSV evidence.
