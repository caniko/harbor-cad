# Source-bound numerical compute filtering

`harbor-cad filter REQUEST.json` and MCP `filter_plan` in `simulation`/`all`
produce an independent version-4 approval. Submit it through the ordinary
approved `job submit`/`job_submit` path. Planning returns descriptors without
transporting scientific arrays or launching a solver.

The initial request is bounded:

```json
{
  "source_job": "COMPLETED_REGISTERED_SOLVER_JOB_UUID",
  "filter": { "time_s": 20, "field": "velocity" },
  "compute": {
    "role": "compute",
    "backend": "hip",
    "pci": "0000:03:00.0",
    "backend_uuid": "EXACT_CURRENT_HIP_UUID"
  }
}
```

Choose `velocity` or `pressure` from one retained time and one registered
axis-aligned Float64 image-data shard. Explicit direction matrices must be
identity matrices: the pinned converter ignores other image directions, so
inputs with non-identity direction matrices are rejected before HIP selection.
Use a completed authorized OpenLB job with immutable scientific fields and units. The filter job binds
the source plan, execution, authorization, snapshot and bytes. Before
acknowledgment, it gets distinct verified retained-source inodes under the
same filesystem accounting and orphan recovery as presentation. Its separate
compute execution binding uses `harbor-cad-filter-hip-single-kfd-v1`.

The DAG `numerical_filter → bundle` has no CAD, solver, EGL or media stage.
Explicit required HIP execution uses the shared canonical RAM/filesystem and
physical-card admission authority. The worker resolves the selected single-KFD
identity, applies operation-specific mounts for the selected node and exposes copied
fields read-only. Cancellation and restart follow existing owned-service-tree
and durable reservation rules.

`runtime-filter-hip` identifies the separate native `filter-hip` package, with
no renderer, encoder or OpenLB executable. Package declarations and CPU
contract tests do not establish native/hardware qualification. Check the exact
runtime's compatibility record and actual qualification report.

## Outputs and checks

The first adapter bounds input XML to 64 MiB, one million image points and
256 MiB of output. Worker-approved conservative stage minima are 1 GiB RAM and
1 GiB VRAM, with independent driver/card headroom controlled by authority.
Post-execution checks compare measured RSS and tracked Kokkos allocations with
these estimates. Library allocation callbacks track allocations; whole-card VRAM
peak measurement is not inferred from them.

The worker commits stage-local output under `stages/filter/`: Float64 `gradient.vti`,
the native receipt, log and a trusted `field-description.json`. That descriptor
binds original science and physical time to the new numerical execution/output
hash, preserves original field units, and adds `gradient` in `1/s` for velocity
or `Pa/m` for pressure. The worker neither rewrites parent fields nor labels
them as a new physical solve.

The worker checks native HIP PCI/UUID, architecture, compiler/runtime/driver
identity, exact VTK/Viskores/Kokkos source revisions, actual HIP dispatch and
completion evidence, original science/source checksums, output bytes and
Float64/topology round-trip evidence. CPU fallback cannot satisfy this approval.
The opt-in qualifier has an explicit native CPU-reference command. That command
is not a required-GPU job backend.

Numerical round-trip verification alone does not prove gradient accuracy,
convergence or physical validity. While the opt-in gates below record scoped
exact-package passes for analytical linear/quadratic comparisons, CPU/HIP parity,
and filter sandbox/lifecycle checks, instruction-level traces, measured
whole-card VRAM, convergence, and physical validation remain unqualified B2
acceptance work. Ghost arrays, broad topology, cell-field averaging and general
filter graphs remain outside this allowlist.

## Opt-in qualification gates

`scripts/verify_filter_hip.py` runs within an independently bounded 2 GiB,
no-swap/two-CPU user service and uses the established physical-card anchor.
It checks scalar/vector linear gradients at every point and quadratic gradients
at interior points on an anisotropic image with signed extents. CPU/HIP
comparisons include boundaries and retained OpenLB velocity/pressure. Precision,
association, ghost arrays, unsupported topology, device/source mismatch,
architecture spoofing and CPU-as-HIP rejection have explicit negative cases.
The unchanged maximum absolute comparison/analytical gate is `1e-10`.

New owned-service jobs check effective cgroup RAM/swap/CPU/task controls before
native launch. On orderly completion, even if native execution fails, they
record aggregate process-tree RAM peaks and CPU usage in
`service-resources.json`, bound to job/execution/unit/invocation/control-group
identity.
An abrupt process-tree kill may leave only the pre-launch controls in
`service-owner.json`; recovery does not synthesize a post-execution peak. Cgroup counters do not
measure VRAM.

`scripts/verify_filter_worker.py` consumes that exact native-reference runtime
and a fork of a closed authorized solver fixture. It exercises packaged CLI/MCP
filter approvals, distinct copied inodes, original science/units/time, native
reference parity, source mutations, restart/idempotency, complete-tree
cancellation, runtime retention/admission release and checksummed export.
Neither script establishes physical validation, instruction-level traces,
whole-card VRAM measurement, or unsupported-filter qualification. Both
qualifiers passed for the exact packages and single AMD KFD device recorded in
[the filter evidence](evidence/numerical-filter-hip.json).
