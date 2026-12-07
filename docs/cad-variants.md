# Controlled CAD-copy variants

`cad variant REQUEST.json` and CAD/all MCP `cad_plan_variant` prepare a distinct
version-16 approval for one registered, originally authorized CAD document.
Ordinary `job submit` executes the approved variant through the patched,
closure-only FreeCAD importer sandbox. Preparation opens no CAD document.

The first allowlist accepts documents with exactly one top-level native
`Part::Box`, identified by registered object name, and no expressions, linked
objects or assembly context. Supply explicit length/width/height quantities,
geometry tolerance and provenance. Native execution preserves the original
axis-aligned placement.
It checks original dimensions, world bounds and volume against registered
source evidence, changes allowlisted dimensions, recomputes, rechecks all
named geometry and exports a new FCStd, BREP and controlled STL. It never
uses face numbering or healing as identity.

The new approval binds original document bytes and the original
science/execution/binding/authorization identities. Under independent shared
staging admission, the worker retains verified distinct-inode source copies
and provenance before acknowledging submission. The native adapter opens only
the copy; the source is mounted read-only and native execution rechecks its
checksum after saving the new document.
The worker removes interrupted, unpublished staged copies only if it can still
verify the registered source; otherwise it preserves the staged copies.

Rust reconstructs expected volume, world bounds and unchanged placement from
the original source and explicit dimensions. It checks the native original and
recomputed region receipts before publication and rechecks registered bytes
for historical qualification. Native geometry execution establishes neither a
physics solve, mesh convergence nor physical validation. Assemblies, rotations,
arbitrary object properties, spreadsheet formulas and multi-solid variants are
outside this initial allowlist.

`examples/cad-variant.json` is an explicit request template. Replace its all-zero
source UUID with an authorized single-box inspection job; dimensions never
change automatically to fit a resource limit. Source CPU contract/allowlist and
staging tests are independent of native package and lifecycle qualification.

The native allowlist follows the pinned FreeCAD
[`Part::Box` implementation](https://github.com/FreeCAD/FreeCAD/blob/4fd3bf320d9566a27e60069fc8387448aaa3a094/src/Mod/Part/App/FeaturePartBox.cpp):
`Length`, `Width` and `Height` are native properties, recomputation builds an
OpenCASCADE box from their values, preserving primitive placement. The importer
uses the qualified original import's pinned document/placement APIs. It
rechecks world-space region and BREP semantics after editing instead of relying
on property names alone.

`scripts/verify_cad_variant_worker.py` is the opt-in exact-package gate. It
generates pinned native origin/translated boxes, inspects their originals,
checks CLI/MCP planning parity and runs controlled copies after independent
approval. The gate verifies that submission rejects pre-submit substitution;
acknowledged original copies survive subsequent source mutation and a worker
crash under the same service invocation. A second independent patched import
reopens each saved document to check its geometry/placement,
followed by owned cancellation/forced-death and reservation/runtime-root release.
The gate rejects development packages before creating campaign output and
requires successful execution to pass.

The shared campaign API regression includes this entrypoint. A real stdio MCP
client/worker test checks its CAD profile and expected refusal path; source gate
21 passes all 189 Python cases. These tests repaired a missing shared call and
the original inspection's plan-only MCP response shape before native execution.

## Version 2: spreadsheet-alias variants

A request with `schema_version: 2` goes through the same `cad variant` /
`cad_plan_variant` entrypoint and becomes a version-16 plan carrying
`cad_sheet_variant` instead of `cad_variant` (exactly one of the two):

```json
{
  "schema_version": 2,
  "source_job": "<uuid>",
  "sheet_name": "Params",
  "parameters": {
    "wall": { "value": 4.0, "unit": "mm" },
    "fin_count": { "value": 10, "unit": "1" }
  },
  "regions": ["housing", "lid"],
  "geometry_tolerance": { "value": 1e-5, "unit": "m" },
  "provenance": "..."
}
```

Planning opens no document. When a document contains a `Spreadsheet::Sheet`,
the importer writes `sheets.json` alias evidence. The source job must register
that evidence; it must list exactly one sheet in total, with the requested name. Set at
most 32 existing aliases per request, preserving their registered dimensions.
Values are lengths (`m`, `mm`, `nm`, 1e-5 to 10 m) or dimensionless (`1`, 0 to 1e6).
The adapter generates cell text from validated numbers only; caller text never
reaches FreeCAD. Request only source-registered regions. An empty `parameters`
map re-exports the baseline with metrics. Source identity, approval binding,
distinct-inode staging, orphan recovery and historical byte rechecks reuse the
version-1 path.

V2 uses expressions, replacing "no expressions" with "only Spreadsheet cells
change". Before editing, the adapter checks that every object is valid, is not
marked touched and is error-free, and that requested regions match registered bounds,
volume and placement. It snapshots each non-sheet object's type, expression
bindings and unbound, non-output input properties, plus each sheet cell's
contents and alias. After setting only approved alias cells, it checks the
snapshot before recomputing: other objects and cells must be unchanged.
After `recompute()`, it rejects invalid, touched or errored objects, changes to
non-computed state or inexact alias values. It then saves `variant.FCStd` and
re-exports named regions through inspection (BREP, STL, `regions.json`,
`brep-manifest.json`).

`cad-variant-recompute.json` (schema 2) records the cell changes and the
original (`before`) and recomputed (`after`) bounds, volume and transform per
region. `after` also carries `surface_area_m2` and `min_wall_m`. The wall
estimate deterministically fires one inward face-normal ray per face from the
centroid of its largest tessellation triangle and reports the shortest material
chord from those probes. The estimate covers at most 2048 faces and can miss thin
spots between probes: use it for screening, not as a guaranteed minimum.
Before publication, Rust checks for every requested region, finite positive
volumes no larger than their bounding boxes, ordered bounds matching
`regions.json`, area satisfying the isoperimetric bound, and positive `min_wall_m`
no larger than the smallest extent.

### Enclosure seed fixture

`harbor-cad cad enclosure-fixture` plans the fixed `enclosure_fixture` bridge
operation; submit it with `job submit`. It builds a deterministic ~200×150×80 mm
outdoor enclosure from native Part primitives and booleans only, with no Python
feature proxies. Every dimension is an expression on the single `Params` sheet:
length, width, height, wall, fin_count, fin_height, fin_pitch, fin_thickness,
groove_width, groove_depth, lid_overlap, window_width, window_height,
drain_diameter, boss_count and pcb_power_area_side. The named solids are
`housing` (shell, back fins, PCB bosses, rim groove, drain hole), `lid`
(overlapping skirt, window aperture), `gasket` (ring filling the groove),
`window` (pane), `pcb` (heat-source block) and `mount` (L wall bracket). Fins
and bosses use fixed slots (16 and 4); higher counts clamp. The fixture is
synthetic geometry, not a validated product design.

The rim groove is centred in the wall, so each rim lip beside it is
(wall − groove_width)/2. Planning a v2 variant of an `enclosure_fixture`
source refuses an effective wall below groove_width + 1.5 mm (two 0.75 mm
lips) with the `geometry_precondition` error code; the effective value is the
requested edit, else the source sheet's registered value. Thinner lips are
sub-millimetre slivers: in the first pilot, 2.5–3.0 mm walls left 0.25–0.5 mm
lips that failed the 0.05 mesh quality gate (minimum 0.013–0.0495 at 6 mm) and
the process minimum wall. A design loop records the refusal as a blocked child
(`chained planning refused: geometry precondition: …`), so the candidate stays
unknown and never reaches the mesher.

The same planner refuses a window pane that does not sit inside the cavity
opening with 10 mm clearance per side: window_width + 2 × (wall + 10 mm) must
not exceed length, and window_height + 2 × (wall + 10 mm) must not exceed
width (effective values as above; unknown values refuse). A wider pane would
rest on the housing rim and gasket, or cut through the lid skirt, which the
fixture does not model as a window.
`examples/enclosure-variant.json` is a v2 request template for it.
