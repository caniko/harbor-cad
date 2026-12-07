# Enclosure thermal on imported general solids

For steady, conjugate-free enclosure conduction, Gmsh meshes registered closed
solids conformally, CalculiX solves steady heat transfer, and Rust recomputes
the receipt from the native field. This removes two outdoor design-loop
blockers: the box-only mesh/FEM allowlist and the imported FEM receipt's
missing temperature.

## Plans

Both plans carry one exclusive field, `cad_solids` (`src/enclosure_thermal.rs`);
the box path (`cad_source`, `imported_fem`) is unchanged.

| Request                       | Operation (CLI / chain)                        | Plan                                      |
| ----------------------------- | ---------------------------------------------- | ----------------------------------------- |
| `{source_job, regions, mesh}` | `cad solid-mesh` / `plan_cad_solid_mesh`       | v7, stage `mesh` (`cad_mesh`)             |
| `{mesh_job, spec}`            | `enclosure-thermal` / `plan_enclosure_thermal` | v8, stage `fem-imported` (`fem_imported`) |

`regions` is a sorted list of 1–8 registered region names of an authorized CAD
job (original or v2 sheet variant). `mesh` is explicit:
`characteristic_length_max_m` (Gmsh `Mesh.CharacteristicLengthMax`),
`element_order` 1 (C3D4) or 2 (C3D10), `max_elements` (≤ 1,000,000, and at least
the regular-tetrahedron count for the volume), `volume_relative_tolerance`
(≤ 0.1), `min_quality` and `geometry_tolerance_m`. Planning resolves every BREP
from registered evidence and refuses unmapped regions; submission retains
distinct-inode copies under `retained-solids/` like the box source.

The thermal plan binds a succeeded mesh job's plan digest, registered
`mesh.json` digest and unchanged re-resolved CAD source. The stage re-meshes
with the same pinned single-thread Gmsh and requires bytes matching that digest.

## Mesh (`adapters/solid_mesh.py`)

The mesher imports each region BREP with the unhealed uniform OCC scaling in
[CAD mesh correspondence](cad-mesh.md). Each region BREP must contain exactly
one closed solid whose OCC volume and bounds match the CAD evidence.
`occ.fragment` makes touching regions share conformal interfaces while remaining
distinct; overlaps are refused. HXT
(`Mesh.Algorithm3D=10`) with Gmsh and Netgen optimization produces the tetrahedra.
The receipt (`cad-mesh-receipt.json`) reports per-region CAD and mesh volume,
element counts, min/mean shape ratio `6√2·V/l_rms³`, Gmsh min/mean SICN,
interface areas and ambient/cavity areas. Rust re-derives orientation,
quality, per-region volume, the exact set of unshared faces and interface
areas from `mesh.json`, and checks the element budget.

Boundary faces belonging to the same CAD surface get one label, even if partly
shaded: `ambient` if at least 4 of 64 deterministic hemisphere rays from its
largest triangle escape every meshed solid, `cavity` otherwise. Audit the labels using the
receipt's areas.

## Model (`adapters/enclosure_thermal.py`)

- Conductivity per region, constant and isotropic, or orthotropic for a
  declared plate (below). A `library` material takes a
  W1 `Library::builtin()` id, a design `route` `MATERIAL__PROCESS` or a triple
  `MATERIAL__PROCESS__FINISH` (the finish named once, here or in `finish`), and
  uses the conservative range ends: conductivity low, emissivity low, solar
  absorptance high. `declared` materials are `PhysicalInput`s.
- Orthotropic plate (optional, e.g. the PCB): a `declared` material with
  `in_plane_conductivity` uses `conductivity` along the region's thinnest world
  axis and the in-plane value along the other two. Planning refuses unless the
  CAD volume fills the world bounding box within 1e-9 (axis-aligned box) and
  the thickness is at most half of each other extent. The deck writes
  `*CONDUCTIVITY,TYPE=ORTHO` (data line `k11,k22,k33`) and an explicit identity
  `*ORIENTATION,NAME=OR_<REGION>` (`1.,0.,0.,0.,1.,0.`: point a on local x,
  point b in local xy) referenced by `*SOLID SECTION,...,ORIENTATION=` (CalculiX
  manual, `*CONDUCTIVITY`, `*ORIENTATION`, `*SOLID SECTION`). The reference
  solver uses the same diagonal tensor in its tetra stiffness. The pilot uses
  the cited low ends, 8.1 in-plane and 0.26 W/(m·K) through-plane. Both are
  lower bounds, the in-plane one only for boards with continuous copper planes
  (a board requirement; see [design conditions](design-conditions.md)).
- Heat source: `heat_source_power` (W) in `heat_source_region` as `*DFLUX BF`,
  power divided by the meshed corner-node volume.
- Exterior: `*FILM` at `film_coefficient` and `ambient_temperature` on ambient
  faces of `exposed_regions`. Other ambient faces are adiabatic.
- Solar (optional): `*DFLUX S` = absorptance × irradiance × max(0, n·s) on the
  same faces. A missing absorptance for any exposed region refuses planning.
- Transparent glazing (`pc`, `pc-uv`, `pmma`) has transmittance semantics and no
  sourced absorptance. A solar plan using that glazing requires a cavity and
  `solar.transparent_solar: "deposit_incident_in_cavity"`. This conservative
  modelling bound deposits all incident solar power, G × max(0, n·s) × A, into
  the internal air node. A is the meshed area of sun-facing exterior pane faces,
  so the deposit follows pane size (the pilot varies `window_width` and
  `window_height`). With no reflection, pane absorption or outward re-emission,
  this bounds interior solar gain from above, not pane temperature. The receipt's
  `applicability.transparent_solar` and the export's `conservative_bounds` carry
  the `conservative_bound` label. No sourced solar direct
  transmittance/absorptance split (EN 410) was found for the library glazing:
  reviewed datasheets give only light transmission, shading coefficient or total g. No physically split option exists.
- Radiation (optional): `true` writes `*RADIATE` to ambient with each exposed
  region's emissivity; missing emissivity refuses.
- Linearized radiation (`radiation: "linearized_lower_bound"`, conservative
  bound): each exposed region's `*FILM` coefficient becomes h + h_r with
  h_r = 4εσTa³ (low-end ε; a region without a sourced ε gets no credit, never
  a default). For T ≥ Ta, T⁴ − Ta⁴ = (T − Ta)(T³ + T²Ta + TTa² + Ta³) ≥
  4Ta³(T − Ta), and by convexity of T⁴ it holds for any T. Surroundings colder
  than the ambient air (sky) only add cooling, so the ambient sink understates
  cooling too. The model stays linear. The receipt reports `exterior_min_k`
  (coldest node on exposed exterior faces); the adapter and Rust refuse the
  claim if it is below ambient. `applicability.radiation` and the design
  export's `conservative_bounds` carry the `conservative_bound` label.
- Power sweep (optional `power_sweep: true`): the design loop superposes solves
  at two heat-source powers, exact only in a linear model. Constant films,
  constant solar and air-node coupling make nodal temperatures affine in power.
  Planning refuses `power_sweep` with `radiation: true` but allows the linearized
  exterior and cavity bounds. Omitting radiation or crediting only its
  linearized lower bound is conservative.
- Cavity radiation (optional `cavity_radiation: "linearized_lower_bound"`,
  conservative bound): credits board-to-wall radiation inside the cavity as a
  provable lower bound, or credits nothing.
  - Geometry: planning requires `heat_source_region` (the board) to be a
    convex axis-aligned box (CAD volume fills its bounding box within 1e-9).
    The adapter requires every board boundary face to be a cavity face.
    All other cavity faces are walls, assuming one cavity as for the air
    node. A convex, fully enclosed board has view factor 1 to the walls.
  - Coefficient: the two-surface grey diffuse enclosure gives
    ε_eff = 1/(1/ε_b + (A_b/A_w)(1/ε_w − 1)). It uses low-end _interior_
    emissivities. ε_w is the minimum over the wall regions, and a finished
    library material takes the lower of finish and bare material, because
    interiors may be uncoated (aluminium + white powder coat: 0.03). Without a
    sourced ε for the board or any wall region there is no credit, never a
    default. The credited coefficient is h_cr = 4·ε_eff·σ·Ta³.
  - Proof: the two-surface model weights face pairs by area. Net board → wall heat is
    Σ_ij ε_eff·σ·a_i·b_j/A_w·(T_i⁴ − T_j⁴). For T_i ≥ T_j, the tangent of the
    convex T⁴ at T_j gives T_i⁴ − T_j⁴ ≥ 4T_j³(T_i − T_j). If also T_j ≥ Ta,
    this is ≥ 4Ta³(T_i − T_j). Summing gives a lower bound of
    h_cr·A_b·(T̄_b − T̄_w) using area-mean temperatures. The adapter implements
    this exact term with one radiation node: board faces couple at 2·h_cr
    and walls at 2·h_cr·A_b/A_w. Equal total conductances put the node at
    (T̄_b + T̄_w)/2, yielding h_cr·A_b·(T̄_b − T̄_w). The term is linear,
    so superposition stays exact.
  - Postcondition: T_i ≥ T_j ≥ Ta must hold for _every_ pair. FE surfaces are
    not isothermal, so the receipt checks all face nodes (corners, and for C3D10
    also midside nodes) to verify minimum board-surface node ≥ maximum wall node
    and minimum wall node ≥ Ta. Face quadrature uses edge midpoints for both
    element types—C3D4 averages adjacent corners, while C3D10 reads the midside
    nodes directly—so this nodal check bounds every pair of quadrature samples,
    not the continuous quadratic face. Area means would bound
    only idealised isothermal surfaces, not the FE field. If the credit fails
    this check, the adapter and Rust refuse it: no receipt, and the design
    metric stays unknown. Nodal temperatures are affine in sweep power, so
    (min board − max wall) and (min wall − Ta) are concave. Passing both ends
    covers the whole interval.
  - CalculiX: a later `*FILM` on the same face replaces the earlier one (ccx
    2.23 manual, §7.59 `*FILM`). Each credited cavity face therefore gets one
    combined film: h_a + h_r to the sink (h_a·T_air + h_r·T_rad)/(h_a + h_r),
    which is exactly h_a(T − T_air) + h_r(T − T_rad). As with the air node,
    the radiation node is solved outside CalculiX, by a Broyden search over
    (T_air, T_rad); the start Jacobian is diagonal, and in 1D this is the
    secant search. Forced-convection fluid nodes (`FxFC`) were not used: they
    need network elements, and no native run can verify them yet.
  - The credit rarely qualifies here. The board shares contact nodes with the
    bosses (wall regions), and the contact gradient puts its coldest surface
    node below the hottest boss node. At low power, the sun-heated lid and walls
    also exceed the coldest board node. Even if valid, the credit is small:
    ε_b 0.15 and interior ε_w 0.03 give ε_eff ≈ 0.11 and h_cr ≈ 0.77 W/(m²·K)
    at the hot point, below the 1.2 W/(m²·K) cavity film. The radiation credit
    is about 5.8 mW/K on the analogue's 7.5e-3 m² board.
- Internal air (modelling assumption): every cavity face exchanges heat with
  one well-mixed air node through `internal_film_coefficient`. The adapter
  runs a secant search on the node temperature (a Broyden search together
  with the radiation node when cavity radiation is credited) until each net
  heat flow is below a tenth of the energy gate. With the fixture's bosses, the PCB also
  conducts through conformal contact. There is no CFD and no contact resistance.

Planning requires every physical value to be `known` with provenance and
rejects a `missing` value with its reason. There are no defaults. The approved
plan includes the resolved model, per-input provenance and a synthetic flag.

## Outputs

`fem-imported-receipt.json` (with `mesh.json`, `reference.inp`, `reference.dat`)
reports per-region `max_k`, `min_k` and volume-weighted `mean_k`; global maximum
node, position and regions; internal air temperature and secant history; and
energy balance. It balances heat source + absorbed solar + cavity-deposited
glazing solar (`solar_cavity_w`) against film + radiation, integrating with
three edge-midpoint points per face. Relative error, the air-node normalized
residual (`abs(residual_w) / heat_in_w`), and (when cavity radiation is
credited) the radiation-node normalized residual (`abs(residual_w) / heat_in_w`)
must each be ≤ `energy_balance_tolerance` (≤ 1e-3) — the gate compares those
normalized fractions, not raw residuals in watts. Rust recomputes all statistics and energy terms from the native
field and mesh before publication. `applicability` states steady state, no
internal convection, effective internal coefficient, perfect interfaces and
no condensation, moisture or mounting conduction. With `cavity_radiation`,
the receipt also carries a block with board and wall areas, emissivities, ε_eff, h_cr,
radiation node and postcondition extremes. Rust recomputes all from mesh and field.
`applicability.cavity_radiation` and the design export's `conservative_bounds`
carry the `conservative_bound` label.

## Verification

`scripts/verify_enclosure_thermal_cpu.py` checks the boundary model, secant
search, energy balance and statistics against four analytic references at two
refinements each: 1D slab with uniform heat and film on both faces, lumped cube
(Bi = 1e-4), two-region series conductance and lumped internal-air chain. CI uses
an independent pure-Python linear-tetrahedron solver. The opt-in native gate
`--ccx PATH --ccx-version V` solves the stage's CalculiX deck. Fixed transverse
resolution gives O(h) structured-mesh error convergence. Gates: 1e-2 (slab),
2e-2 (series), 2e-3 (lumped cases).

## Design loop

`examples/design-enclosure.json` chains variant → `plan_cad_solid_mesh` →
two `plan_enclosure_thermal` solves at 1 W and 15 W PCB power in
`power_sweep` mode with the linearized radiation bound and the orthotropic
board. Their receipts (`/regions/pcb/max_k`,
`/internal_air_k`, `/regions/housing/max_k`) feed `max_supported_pcb_power_w`
by linear superposition (see [design loop](design-loop.md)). On the refine
tier, a third solve at that power must match the superposed temperatures
within 0.5 K. `temperature_margin_k` compares the 1 W housing peak and the
cold point with the route material's conservative service limits.
Ambient, irradiance and exterior film come from the cited ETSI EN 300 019-1-4
class 4.1 hot design point, and the minimum service check uses its cold point
(see [design conditions](design-conditions.md)). The internal film is the
cited conservative low end of `enclosed-cavity-natural` (1.2 W/(m²·K)). The
component limit (85 °C) and the board conductivities (8.1 in-plane,
0.26 W/(m·K) through-plane) are cited conservative defaults, not product data.
The export's `requirements` carries the continuous-copper-plane board
requirement and the +85 °C component rating with the winner.
The single categorical `route` lists only compatible `MATERIAL__PROCESS__FINISH`
triples; the finish's sourced optics override the material's. The pc-uv window
uses the `transparent_solar` conservative bound.
`python/tests/test_enclosure_feasibility.py` checks the superposition against
the pure-Python reference solver on a structured analogue of the fixture.
With the radiation off or linearized, the chords hold within 0.1 K, and with
T⁴ radiation they do not. Supported power of the aluminium/white-powder-coat
candidate (verified by a third solve within 0.5 K; the PCB peak binds):

| Credit                              | With window               | Opaque lid |
| ----------------------------------- | ------------------------- | ---------- |
| none (isotropic 0.26, no radiation) | none (air 373.6 K at 1 W) | 2.04 W     |
| linearized radiation                | 10.11 W                   | 10.77 W    |
| orthotropic board                   | none                      | 2.08 W     |
| both (pilot)                        | 10.42 W                   | 11.10 W    |

The window cavity deposit and 1.2 W/(m²·K) cavity film stay. With a uniform
board source and coarse board mesh, the analogue gains little from in-plane
spreading, so the orthotropic gain is small.

The pilot leaves `cavity_radiation` off. With both credits on, the analogue's
reference solution does not satisfy the strict radiation-credit postcondition
(minimum board-surface node versus maximum wall node):

| Case            | Board surface min | Wall max |
| --------------- | ----------------- | -------- |
| window, 1 W     | 325.28 K          | 325.81 K |
| window, 15 W    | 345.97 K          | 351.34 K |
| opaque lid, 1 W | 323.27 K          | 323.96 K |

The gate refuses every credited solve, so enabling the credit turns
10.42 W / 11.10 W into unknown. At 15 W the hottest wall node is a boss in
contact with the board; at 1 W solar-heated walls exceed the board's coldest
node. `test_cavity_radiation_postcondition_fails_on_the_analogue` pins these values.
`examples/design-enclosure-demo.json` uses `synthetic: true` values and a
declared window. `design status`/`export` then list `synthetic_inputs`, and
the export statement starts with `SYNTHETIC`.

## Limits

This recipe is not qualified; the exact-package Gmsh/CalculiX worker gate has
not run. On 2026-11-05, the direct `verify_enclosure_thermal_cpu.py --ccx`
gate passed all four analytical cases at two refinements with installed
CalculiX 2.23 and source `3e4451d`. The sibling Intercom repository records
exact adapter/solver hashes and the retained report at
`hardware/mechanical/manufacturing/cnc_hillclimb/native-reference.json`.
That check does not qualify CAD import, Gmsh, worker containment or a product.
The recipe does not cover
transients, internal convection, view-factor radiation (the cavity bound uses
the two-surface enclosure model), sky temperature
(the linearized bound only ignores sky cooling, which is conservative),
condensation, temperature-dependent properties, contact resistance or
mounting conduction. Process success is not physical validation.

Development smoke (not qualification): the local Gmsh 4.15.2 store path meshed
the five-region enclosure fixture BREP (FreeCAD 1.1.3, outside the sandbox) at
8, 6 and 4 mm. These runs gave 22,783, 36,826 and 71,950 C3D4 elements, with a
min shape ratio of 0.056, 0.097 and 0.19, deterministic bytes and a housing
volume error of 2e-4. With synthetic inputs, the Python reference solver (no
CalculiX) closed the energy balance to 8e-6.
