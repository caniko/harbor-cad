# Synthetic transient cold/heater/convection reference

`thermal-cpu` is an independent fixed native Gmsh 4.15.2/CalculiX 2.23 CPU
reference. It uses the FEM bridge's isolated Python 3.13 ABI and structured
C3D8 box mesh. `runtime-thermal-cpu` declares its immutable executable and
the bubblewrap launcher. `runtime-thermal-worker` adds a closure-only worker
manifest. Native and worker qualification apply to exact packages and are
tracked separately.

## Model and applicability

Start with a spatially uniform temperature. Prescribe density, specific heat
and conductivity as positive SI constants within an approved temperature
domain. Use the same constant convection coefficient on both x-normal faces;
transverse faces are adiabatic. Supply complete piecewise-linear physical-time
histories and explicit provenance for ambient temperature and uniformly
distributed heater power. A zero coefficient selects an adiabatic case; the
model does not infer a coefficient from flow velocity.

The three-dimensional native model has a one-dimensional independent reference:

```text
rho*c*dT/dt = k*d2T/dx2 + P(t)/V
-k*normal_gradient(T) = h*(T - T_ambient(t)) on x=0,Lx
```

For half-length `a=Lx/2`, Robin modes satisfy `mu*tan(mu)=Bi=h*a/k`.
The uniform-function expansion coefficient is
`4*sin(mu)/(2*mu+sin(2*mu))`. The analytical reference evaluates 256 modes
and exact exponential convolution of each piecewise-linear heater and ambient
segment. Positive retained times require a resolved Fourier number; bounded
Biot numbers and scalar inputs reject unsupported regimes. With `h=0`, the
independent reference is exactly `T=T_initial+integral(P dt)/(rho*c*V)`.
Tests check independently tabulated first eigenvalues, boundary identities,
stable convolution at small time intervals and exact heater-energy integrals.

The planner rejects a conservative maximum-principle temperature bound outside
the declared constant-property material domain before meshing. The adapter
checks native temperatures again after the solve. Requests must explain missing
moisture inputs or justify
why they do not apply. This recipe gives no condensate-mass, electronic boot,
sealing or contact conclusion and cannot replace a whole-device coupled model.

## Native API evidence

The same CalculiX 2.23 manual used for the static FEM reference defines this deck:

- `*HEAT TRANSFER` without `STEADY STATE` performs transient heat transfer;
  density and specific heat are supplied. `SOLVER=SPOOLES` is explicit.
- `*DFLUX` label `BF` is power per volume. Its named amplitude is prescribed
  heater power; the reference multiplier is `1/V`.
- `*FILM,AMPLITUDE=AMBIENT` scales the sink temperature independently of the
  fixed coefficient. Semantic planar faces are mapped to the documented C3D8
  local-node face table after meshing, with complete face-count/area checks.
- `*AMPLITUDE,TIME=TOTAL TIME` preserves piecewise-linear physical histories.
- `*TIME POINTS,TIME=TOTAL TIME` and `*NODE PRINT,TIME POINTS=OUTPUT` select
  independent physical output times. The incompatible `DIRECT` procedure
  option is not combined with time-point output.

Primary source: <https://www.dhondt.de/ccx_2.23.doc.tar.bz2>, inspected
`ccx.tex` sections `heattransfer`, `dflux`, `film`, `amplitude`, `timepoints`
and `nodeprint`. Exact source/manual hashes and interpreter/solver ABI are
recorded in [FEM references](fem-references.md). The analytical PDE calculation
is a numerical verification reference, not a new physics execution backend.

## Evidence and resources

Historical `qualify --job` rechecks the registered mesh, authoritative DAT,
retained temperature JSON, receipt byte identities, full native output schedule
and exact retained DAT/JSON values for independent and coupled thermal stages.
An unchanged receipt cannot preserve a numerical pass if original data changes
or disappears. The recheck preserves historical recipe inputs without promoting
the installed runtime.

The native bridge retains its Gmsh mesh, native deck, `.dat` node temperatures,
`.frd` temperature/heat-flux output, closed SI retained-field descriptors,
physical-time metrics and request/mesh/field hashes. `.frd` heat-flux association
and serialization are separate from `.dat` point-temperature coverage.
The bridge labels prescribed initial conditions instead of reporting them as
solved snapshots. Energy accounting integrates actual linear element nodal
temperatures over mesh volumes and the Robin flux over verified face areas.
The bridge identifies trapezoidal time integration of outward flux, which the
refinement checks test. Prescribed heater energy is not retained heat.
Solver increments and energy-output intervals are independent. Explicit
`integration_substeps` (1–64) divides the prescribed `max_step_s` interval for
native integration without changing energy-output times or physical histories.
The native receipt records both schedules. This fixes the insufficient
first-order time integration exposed by the first attempt without changing
temperature or energy acceptance gates; that failed run remains retained.
The next native attempt reproduced a fixed-width CalculiX input-card rejection:
in `heattransfers.f`, a full Float64 `.17g` value in exponent notation can
exceed the 20-character `(f20.0)` field. Time cards use bounded 14-significant-digit scientific text within
those 20 columns and retain exact input descriptors. The following attempt
passed the temperature gate but showed that stock seven-digit nodal output
could not resolve early heater-energy differences.
The thermal package now carries an owned two-line `printoutnode.f` patch:
only NT/TS scalar `.dat` formatting changes from `E13.6` to `E23.15`, retaining
16 significant digits of native `real*8` temperature. Its receipt records the
patch SHA-256, separately from the unchanged upstream source hash. Static FEM
and other output fields continue using their independent original packages.

`scripts/verify_thermal_cpu.py` exercises adiabatic heating and cold/heater/
Robin histories at three refinements, plus separate fixed-mesh temporal and
fixed-time spatial sweeps. It requires unchanged `0.02` transient temperature
and energy gates on every solve, decreasing spatial continuum-reference errors,
decreasing fixed-mesh temporal solution differences, complete times/IDs,
aligned native physical times for each temporal comparison,
and nine pre-output rejection cases. These transient gates are independently
specified; the static FEM `1e-6` gates remain separate.

The precision-patched fourth native run passed all eight temperature/energy
gates, but failed the original temporal check against the continuum reference.
Its fixed-mesh successive temperature differences were `0.001858940129864095`
and `0.0009295318611748371 K` (ratio `1.9998670379244203`): first-order time
convergence with partial cancellation of the remaining spatial-error floor.
The temporal gate checks successive fixed-mesh solutions and separately records
observed order. Every solve still requires and records continuum errors, exact
physical inputs and both unchanged acceptance gates. Time self-convergence
establishes neither absolute accuracy nor continuum convergence on that fixed
mesh; the separate analytical/spatial gates do that.

The package's first worker run failed the exact-closure check before solving.
An isolated import reproduced CPython creating
`/nix/store/__pycache__/...fem_reference.cpython-313.pyc` in the namespace's
temporary store root; `python -B` removed the unexpected entry with all 53
declared closure entries still present. Dynamic native adapters now disable
bytecode generation before helper imports, preserving the exact closure check.
Regression tests reproduce immutable top-level helper loading and check that
invalid requests fail before output without adding sibling caches. The failed
run and precise diagnosis remain on record; mount scope is unchanged.

`thermal-native-5` passed eight solves, nine pre-output rejections and both
separate refinement assessments at its exact recorded adapter. Its maximum
temperature/energy errors were `0.007558324480261552` and
`0.015384615389630334` under the unchanged independent `0.02` gates. The
aggregate service memory peak was `314224640 bytes` with a 2-GiB/no-swap limit.
Exact revisions, report/runtime hashes and failed-attempt provenance are in
[thermal evidence](evidence/thermal-cpu.json). The bytecode-repaired worker
package is a distinct runtime and requires its own native/lifecycle gate.

`thermal-native-6` passed the full fresh standalone gate for the bytecode-repaired
adapter at `c1a58dc`, with the same recorded numerical errors and time-convergence
order. Aggregate memory peaked at `226689024 bytes`. Retained raw observations
passed the stronger aligned-native-time recheck at `76fdcd4`, bound to a separate
hash. The corresponding CLI/MCP worker lifecycle/export gate records its exact
package combination and interface-source parity separately.

The second worker attempt passed the CLI adiabatic solve, restart, independent
field/energy rechecks and portable export, then failed its MCP cold-history
solve at the unchanged 180-second adapter timeout. Its one-CPU job quota
recorded 145.35 CPU seconds, 35.97 seconds throttled and a final native physical
time of 101.922 seconds out of the required 120 seconds. The exact native
two-CPU case completed in 168.72 wall seconds. The worker qualifier now requests
and verifies that same explicit two-CPU envelope. All request bytes, native
timeouts, mesh/step refinements, temperature and energy limits remain bound.
The one-CPU failed attempt is retained independently.

`thermal-worker-3` passed both CLI/MCP n8 solves, independent raw-field/energy
checks, history-mutation approval rejection, all eight closure-only isolation
checks and two 25-record checksummed portable bundles. Worker kill/restart kept
the original live invocation; idempotency, forced complete-tree death and
cancellation passed. Each service closure released its reservation and roots;
the final canonical reservation count was zero and no retention intents/roots
remained. Job memory peaks were `132182016` and `135524352 bytes` under the
explicit 2-GiB/no-swap/two-CPU controls. The source-built package remains at
`c1a58dc`, and the resource-aligned qualifier is independently bound to
`4fe2444`; detailed hashes and job IDs are in the thermal evidence record.

Bounded native time/output counts and explicit mesh refinement are checked
before execution. The opt-in qualifier runs under the guarded Canix runtime
lease in a bounded 2-GiB/no-swap/two-CPU service. Worker integration and its
operation-specific sandbox qualify separately. Neither standalone execution
nor process exit establishes physical validation or solver resume.

## Immutable worker planning

`harbor-cad case plan-thermal-reference REQUEST.json --policy research` returns
`{approval_digest, plan}`. The generated `ThermalReferenceSpec` schema describes
the strict SI request; there are no inferred physical inputs. An independent
version-6 plan binds the full histories, provenance, material domain, explicit
moisture assessment, spatial resolution, solver substeps, physical observations
and independently approved temperature/energy tolerances. Versions 1–5 retain
their serialized identities and reject injected thermal capabilities.

The DAG is `thermal_reference → bundle`, with CPU-only stages. Admission requires
same-user authority, systemd ownership, an exact approved immutable native
runtime and a conservative 2-GiB RAM reservation; output has an independent
conservative budget. The `harbor-cad-thermal-cpu-v1` sandbox mounts only the
operation's Nix closure plus a read-only exact request descriptor and private
stage output. It verifies all eight CPU isolation boundaries before meshing.

MCP `case_plan_thermal_reference` is available in `simulation`/`all` and uses the
same Rust planner. Ordinary `job_submit` returns a durable job ID after explicit
digest approval. `qualification_report` and CLI `qualify --job JOB` inspect
checksummed historical evidence, retaining physical validation as unqualified.
No thermal history becomes a boot, moisture or contact result.

`scripts/verify_thermal_worker.py` requires matching immutable CLI/MCP/runtime
and a standalone report for the exact adapter. It exercises both interfaces,
changed-history and wrong-digest rejection, independent raw-field/energy
rechecks, full checksummed exports, closure isolation, same-invocation worker
restart/idempotency, forced complete-tree death, cancellation and final
reservation/root release. This new package combination requires its own native
and lifecycle runs; earlier static-FEM qualification is not inherited.
