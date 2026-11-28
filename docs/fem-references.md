# Independent Gmsh/CalculiX CPU references

The `fem-cpu` candidate is a fixed native bridge for two explicit synthetic
references. Native Gmsh 4.15.2 builds a structured linear C3D8 box mesh; CalculiX 2.23
runs the requested CPU solve with `SOLVER=SPOOLES`. The bridge uses a separate
Python 3.13 interpreter and matching Gmsh module. Discovery and MCP import
neither native library. A CPU result is not evidence of GPU execution.

## Immutable API and source evidence

- Locked Nixpkgs `73e728ddb6b7a12d18808f510813a13ee1fe4cce`,
  `pkgs/by-name/gm/gmsh/package.nix`: Gmsh 4.15.2 archive hash
  `sha256-vj9m8iXSe6n6AU8H6DFpKF2ooFGw6KtxA9iAZrOb3T4=`.
  The official [API documentation](https://gmsh.info/doc/texinfo/gmsh.html)
  identified the same `gmsh_4_15_2` source when inspected. Inspected interfaces:
  OpenCASCADE box/boundary/area queries, transfinite constraints, physical
  names, `getNodes`, `getElements`, `getIntegrationPoints`, and `getJacobians`.
- The same Nixpkgs pin's `pkgs/by-name/ca/calculix-ccx/package.nix`:
  CalculiX 2.23, source archive SHA-256
  `9c88385c10fb04f5dc6c4e98027a51bebdd8aee3920e05190d6c1dd08357d6e7`.
  Its existing CPU recipe uses LP64 BLAS/LAPACK/ARPACK and SPOOLES.
- Official [CalculiX sources and manual](https://www.dhondt.de/): downloaded
  `ccx_2.23.src.tar.bz2` and verified that source hash. The matching manual
  archive `ccx_2.23.doc.tar.bz2` has observed SHA-256
  `0fcaf2de8cec51853c4a68b32f7b5a9f277e48c0fece7b8ed4b45320908679b6`.
  Inspected `ccx.tex` sections `*HEAT TRANSFER`, `*NODE PRINT`, `*EL PRINT`
  and `*EXPANSION`, and exact `printout.f` field headings.

Source/manual research:
`/data/scratch/tmp/opencode/harbor-cad-fem-research-20261006/`.
Standalone revision `60defb0f7f239b1d0abb5d9f9615edb12b7579d1` passes the
exact-package bounded native gate: both formulations at resolutions 2/4/8 and
seven pre-output rejection cases. Raw report:
`/data/scratch/tmp/opencode/harbor-cad-authority-20261005/fem-native-2/verification.json`;
runtime `/nix/store/35nn40275w6ng653dnsqxib7pss6kp1j-harbor-cad-fem-reference-runtime.json`.
Worker integration has a separate gate.

## Scientific and geometric contract

Version-1 requests require `synthetic: true`, `backend: "cpu"`,
`size_m` (three positive lengths), `resolution` (2..32 cells per axis),
`geometry_tolerance_m`, two `temperatures_k`, and `numerical_tolerance` for
maximum normalized error (unchanged at no more than `1e-6`).

- `mode: "thermal_boundary"` adds constant `conductivity_w_m_k`. The x faces
  have fixed temperatures; other faces are adiabatic. Independent references:
  linear temperature distribution and Fourier heat flux.
- `mode: "free_expansion"` adds `young_modulus_pa`, `poisson_ratio`, and
  constant `expansion_per_k`. Initial/uniform final temperatures and symmetry
  face constraints give `u = alpha * delta_T * x` and zero stress. The
  small-strain input range is `|alpha * delta_T| <= 0.01`.

The bridge selects complete planar xmin/xmax/ymin/ymax/zmin/zmax faces by
geometric bounds and area; face numbers carry no semantic identity. The bridge
checks for one six-face box, complete boundary node sets, positive Gauss-point
Jacobians, integrated volume and exact node/element result coverage. Mesh
coordinates stay in metres; fields keep Kelvin, W/m², metres and Pa. The bridge
retains static CalculiX step values as solver parameters without assigning
physical times. The bridge keeps native `.msh`, `.inp`, `.dat`,
`.frd`, JSON mesh/fields and execution/numerical receipts separately.

The opt-in packaged gate `scripts/verify_fem_cpu.py` runs both formulations at
resolutions 2/4/8 in fresh CPU-only namespaces under an independently bounded
no-swap/two-CPU/2-GiB user service. It rejects unsupported backends, modes and
material/temperature inputs, excessive refinement and weakened error gates.
It records effective kernel limits before/after execution and artifact hashes.
The matching version-5 candidate passes both this gate and the separate
packaged CLI/MCP worker gate; see [exact FEM evidence](evidence/fem-cpu.json).
Changed packages inherit no qualification.
The solver computes in Float64; CCX writes `.dat` in documented
7-8-significant-digit text formats. Original text and mesh files stay available.
Numerical comparison must pass at that output precision.

These references cover constant properties and synthetic procedural geometry.
Transient heater/convection histories, imported-CAD mesh correspondence,
contact, conservative one-way field exchange and hybrid PaStiX/PaRSEC require
separate execution and evidence. The references establish neither physical
validation nor component boot reliability.

## Independent version-5 worker plans

`case plan-fem-reference SPEC.json --policy research` returns an immutable
version-5 plan and approval digest. `FemReferenceSpec` uses explicit SI field
names, labels synthetic geometry/material values and has its own science
identity. It contains no fluid `CaseSpec`, camera or invented physical-time
observations. Plans v1–v4 keep their original serialization/digests and reject
FEM injection. In the simulation MCP profile, `case_plan_fem_reference` returns
the same plan; `job_submit` returns a durable job ID from the same worker.

The worker runs Gmsh/CalculiX in `harbor-cad-fem-cpu-v1`: immutable
operation closure only, no GPU/sysfs/session/home/network access, a read-only
request and a stage-local writable directory. The native receipt checks these
boundaries, binds exact request/source identities, preserves positive mesh
Jacobians/volume and complete node/integration-point fields, and enforces all
approved numerical tolerances. `runtime-fem-worker` exposes the exact
operation manifest, separate from `runtime-fem-cpu` for native gates.
Submission requires installed same-user authority, reserves 2 GiB CPU RAM and
bounded mesh/field/output copies, and retains active runtime closures. The
reservation is an admission estimate; systemd enforces RAM/no-swap/CPU/tasks.

`scripts/verify_fem_worker.py` qualifies exact-package CLI/MCP field integrity,
analytical rechecks, isolation, service peaks, worker restart/idempotency,
forced death, cancellation and admission/root release. The exact gate passes
with 24 records exported per success, complete node/integration-point coverage,
unchanged `1e-6` analytical tolerances and zero final reservations/retentions.
Evidence retains the first packaged attempt's root-registration failure
separately: CLI passed, MCP created no job, and exact root reproduction and
the second full gate passed. The suppressed helper diagnostic prevents a
root-cause claim. Historical `qualify --job` separates checks for these two
static formulations from current-runtime qualification, convergence and
physical validation. Imported CAD, contact, transient thermal history and
hybrid GPU factorization remain separate work.
