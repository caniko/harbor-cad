# harbor-cad

<!-- simit:badges:start -->

[![CI](https://img.shields.io/badge/CI-managed-2088ff)](.github/workflows/ci.yaml)

<!-- simit:badges:end -->

Local-first Rust CLI/worker and narrow Python MCP for scientific CAD jobs.
See [implementation-spec.md](docs/implementation-spec.md) for authoritative scope
and [verification references](docs/references.md) for sources. The CPU
analytical-reference workflow runs today. The [acceptance ledger](docs/acceptance-ledger.md)
records native CPU/HIP and presentation qualification by exact package,
formulation and host scope. Discovery does not qualify a changed runtime.
Process success does not imply physical validation.

See the [completion plan](tasks/plan.md) and the 2026-10-24
[continuation handoff](docs/handoff.md) snapshot.

The reusable [decision-first CAD robustness skill](.opencode/skills/cad-robustness-loop/SKILL.md)
covers requirement interviews, source-safe derivatives, bounded searches and
qualification. OpenCode discovers it here. Other projects can link
`.agents/skills/cad-robustness-loop` to the skill directory (keep this checkout
available) or point an absolute `skills` source at this checkout's
`.opencode/skills`. Relative sources resolve from the active working directory,
not the config file; see [OpenCode V2 skills](https://opencode.ai/v2/docs/skills).
Keep product decisions in the consuming repository.

## Run the implemented reference workflow

```sh
cargo build --locked --jobs 2
uv sync --locked --project python
harbor-cad worker --state /absolute/private/state --profile profiles/ci.json
harbor-cad case init > case.json
harbor-cad case plan case.json > planned.json
```

`case plan` returns `{approval_digest, plan}`. Save `plan` as `plan.json`, then:

```sh
harbor-cad --socket /absolute/private/state/worker.sock job submit plan.json \
  --approve <approval_digest> --idempotency-key reference-001
harbor-cad --socket /absolute/private/state/worker.sock job status <job-id>
harbor-cad --socket /absolute/private/state/worker.sock results describe <job-id>
harbor-cad artifact export --state /absolute/private/state <job-id> ./portable
```

The CI profile allows only analytical references and bundle indexing, with
explicitly weaker foreground execution. Native stages require systemd job
services and exact Nix-packaged sandbox/runtime paths. Operators own host
drivers and GPU permissions; nothing installs drivers or uploads artifacts.

MCP uses the same worker, bounded structured responses and durable job IDs:

```sh
HARBOR_CAD_SOCKET=/absolute/private/state/worker.sock \
  uv run --locked --project python harbor-cad-mcp --profile all
```

Profiles: `cad`, `simulation`, `results`, `all`. No tool offers arbitrary shell,
Python evaluation, package installation or scientific-array responses.
`backend_list` and `job_logs` publish output schemas and return bounded arrays
as structured `{"result": [...]}` objects alongside SDK text blocks.

`job preflight PLAN.json` (MCP `execution_preflight`, all profiles) checks the
plan against the **effective worker** using submission's pre-staging source,
package, device, policy and declared-resource checks, with the same typed refusals. It reports exact
executable, runtime/closure and plan/profile identities, declared peak RAM and
reserved disk requirements. It does not import native applications, change the
plan, approve execution, reserve resources, create jobs or check input
acquisition/retention or available storage. It is not a live capacity lease,
sandbox test or numerical/physical qualification. Submission and launch recheck
independently.

`doctor` (CLI and every MCP profile) reports versioned `build_provenance`:
compiled `flake.lock`/`Cargo.lock`/`uv.lock` hashes, direct locked source revisions
and NAR hashes (including Nixpkgs, Harbor-Rs and Harbor-Py), the Fleetix contract
digest and linked SQLite version. It never reads the caller's checkout or runs
Nix. These identify the reporting Rust executable's dependency locks,
not the MCP process's environment, realized native packages or qualified execution.
Use `execution_preflight` for a specific effective worker/plan and `qualify`
for a registered job's independent evidence.

The [executable framework matrix](python/tests/framework_mcp_matrix.json) maps
all 71 tools and their exact profiles to 28 framework/runtime entries. With native
programs absent from `PATH`, its real-client check validates discovery/schemas,
rejects denied tools and exercises 14 distinct typed refusal probes. This covers the
interface, not native qualification. PaStiX4CalculiX/PaRSEC expose only
[pinned candidate/build blockers](docs/fem-factorization-readiness.md), with no
execution or resource estimate; Catalyst/Conduit/VTKHDF remain optional and deferred.

## Verification

```sh
cargo test --locked --jobs 2
cargo clippy --locked --all-targets --jobs 2 -- -D warnings
HARBOR_CAD_TEST_BINARY="$PWD/target/debug/harbor-cad" uv run --locked --project python pytest -q python/tests
nix develop -c treefmt --ci
```

`python-test-environment` provides the Nix Python check's locked Python/pytest/Ruff
environment. Realize it on the build authority with
`canix cache binary build .#python-test-environment`. Development hosts can use
the exact prebuilt closure without installing an interpreter or compiling.
Test the checkout, not the packaged MCP copy:

```sh
PYTHONPATH="$PWD/python" HARBOR_CAD_TEST_BINARY=/nix/store/CLI/bin/harbor-cad \
  /nix/store/TEST-ENV/bin/python -B -m pytest -q python/tests
```

Use the reported environment path and a CLI built from matching Rust source.
This environment checks source; it does not authorize native solver jobs.
For packaged stdio conformance, also set
`HARBOR_CAD_MCP_TEST_BINARY=/nix/store/MCP/bin/harbor-cad-mcp` and select
`test_fem_protocol.py`, `test_framework_mcp_matrix.py` and `test_protocol.py`.
Their stdio clients clear checkout `PYTHONPATH` before launch. The default suite
tests the checkout server.

CAD's tagged JSON inputs decode numbers as declared, even if another workspace
member enables `serde_json/arbitrary_precision`. Native regressions cover this
feature union, borrowed generic inputs, worker defaults, round trips and
rejection of duplicate, unknown and inactive-variant fields. Serialization and
generated public JSON schemas keep the existing contract.

`doctor` is read-only inventory, not a GPU benchmark. `qualify` reports gate
status without promoting untested combinations. Native package outputs and
execution receipts must be qualified before A0/B1 can be declared complete.

## Native plans and qualification

`case plan-openlb-reference case.json --policy research` prepares the explicit
FreeCAD → CPU OpenLB → bundle path. The case must declare the synthetic
`periodic_forced_channel` formulation and satisfy its fixed low-Mach limit.
`case plan-b1 case.json --devices devices.json --policy research` prepares
FreeCAD → required HIP or CUDA OpenLB → independent EGL → VAAPI → bundle.
`devices.json` follows the generated `B1Selections` schema; compute requires
an explicit PCI identity and backend UUID. HIP/ROCm is the primary AMD path;
CUDA is best-effort. See the [backend research decision](docs/gpu-backends.md).
Planning does not require or establish runtime qualification. Submission rechecks devices and the
configured backend.

MCP `case_plan_openlb_reference` and `case_plan_b1` use the same worker and its
host policy. Both require a systemd/native-capable profile. The packaged
synthetic CPU workflow and the production CAD importer's scoped isolation checks
(below) passed. GPU and other native-stage policies need separate execution evidence.

`openlb-hip` builds pinned OpenLB HIP for explicit `gfx1100` with Float64.
`runtime-hip` describes CAD/solver/render/media packages without enabling
unqualified KFD worker isolation. The HIP driver's `--gpu-inventory` correlates
PCI/UUID, not kernel execution. `scripts/verify_openlb_hip.py` checks the
procedural channel, retained CPU/HIP field agreement and identity/fallback
refusals. These probes do not qualify the full CLI/MCP B1 workflow.

See measured CPU and systemd results, limitations, exact source/patch identities
and Canix package validation in
[qualification.md](docs/qualification.md) and
[dependency-manifest.json](docs/dependency-manifest.json).

The CPU native runtime excludes renderer/media closures. The worker records the
exact manifest and SI-normalized native plan as exportable artifacts. For
imported CAD inspection, it copies CAD from one bounded descriptor, checks its
approved digest and exposes it read-only, so later edits to the original cannot
change the importer's input. Each native stage requires a
fresh matching adapter/backend receipt for actual execution without software fallback.

`study prepare REQUEST.json --policy POLICY`, `study submit REQUEST.json
--idempotency-key KEY` and `study status ID` expose bounded explicit collections
of independently approved CPU cases through the same durable worker. Simulation/all
MCP profiles use the same study operations. See [bounded studies](docs/studies.md)
for partial-submission recovery, resource admission and qualification boundaries.

`design plan|submit|propose|status|export` run an approved design loop of at
most 32 evaluations. Candidates use ordinary worker jobs from strict plan
templates. `design init` prints the CI-runnable analytical example. See
[design loop](docs/design-loop.md) for approval, metrics and limits.

`case validate-snow-openings examples/snow-openings.json` and simulation/all MCP
measure named planar-opening coverage by explicit prescribed snow geometry.
See [snow openings](docs/snow-openings.md) for union-area and applicability semantics.

`cad variant examples/cad-variant.json` and CAD/all MCP `cad_plan_variant`
prepare a controlled native box-copy edit from registered CAD with independent
approval. See [CAD variants](docs/cad-variants.md) for its narrow parameter
allowlist, original preservation and package-qualification boundaries.

`cad prepare-spectral-scene` binds registered CAD triangles to explicit spectral
materials. `cad plan-spectral-transport` prepares an independent direct-only
optical job; `results cad-optical` reads verified original-region power and
dose at an explicit retained seed. See [source-bound spectral scenes](docs/cad-spectral-scenes.md)
for geometry, precision, approval and missing-input scope.

`filter REQUEST.json` plans an independently approved HIP point-gradient job
from registered retained science. See [numerical filters](docs/numerical-filters.md)
for its version-4 compute-only DAG, native package and qualification boundaries.
See [HIP filter compatibility](docs/filter-compatibility.md) for compatibility
details.

`case plan-thermal-reference REQUEST.json --policy research` plans synthetic
prescribed CPU transient heat transfer. See [thermal histories](docs/thermal-history.md)
for independent version-6 histories, temperature/energy gates, closure-only sandbox
and CLI/MCP qualification. The simulation MCP profile exposes
`case_plan_thermal_reference` and ordinary approved job submission.

The results profile reads registered native fields: `results sample` /
`compare` for static FEM, `results sample-thermal` / `compare-thermal` at exact
retained transient times. `results moisture` derives a complete named thermal
surface minimum and runs moisture screening with explicit air inputs, reporting
missing data or inapplicability when needed.
See [native result queries](docs/results.md) for units, identities, limits and
independent packaged qualification status, and [cold-restart input inspection](docs/cold-restart-inputs.md)
for moisture-screening inputs.

`case plan-wetting-reference REQUEST.json` prepares the independent synthetic
wall-centered planar OpenLB reference. Its original Float64 phase/velocity
fields, SI conversion and separate mass, angle, settling and refinement gates
are described in [wetting references](docs/wetting-reference.md).

`results prepare-retained-cooling examples/retained-cooling.json` prepares
conserved original wetting enthalpy from explicit thermal inputs. Native cooling
is separately approved with `results plan-retained-cooling REQUEST.json`, then
submitted through ordinary `job submit`. The simulation/results MCP profiles
expose `retained_cooling_plan`; results/all expose original-control
`results_sample_retained_cooling`. Exact retained-time queries preserve the full
source history and Float64 CSV/VTK provenance. See [retained cooling](docs/retained-cooling.md)
for stationary-source bounds, physical-input requirements and independent
conservation/analytic/refinement gates.

`case plan-freezing-reference` exposes the independent synthetic uniform Stefan
[freezing reference](docs/freezing-reference.md). CPU spectral exposure uses
`case plan-spectral-reference` and [directional spectral inputs](docs/spectral-reference.md).
`case plan-atmospheric-reference` and `results plan-atmospheric-transport` retain
original direct/diffuse angular packets through independently approved
[atmospheric transport](docs/atmosphere-reference.md). Every native plan retains
its own exact-package execution, numerical, convergence and physical evidence.

`case plan-contact-reference REQUEST.json` plans the independent synthetic
two-block planar preload/contact reference. `case plan-thermal-contact
examples/thermal-contact.json` plans two native thermal histories, conservative
capacitance projection, derived static contact and an original-field bundle.
The simulation/all MCP profiles expose matching planners and ordinary explicitly
approved `job_submit`. Version-11 coupling uses `runtime-thermal-contact-worker`;
historical `qualify --job` rechecks registered thermal sources and the projection.
See [contact and coupling](docs/contact-reference.md) for the supported one-way
approximation and recorded exact-package qualifications. For transfer-map
validation, see [conservative one-way transfers](docs/conservative-transfers.md).

Patched CAD inspection exports checksummed named BREP solids with original
units and placement. Independent [imported CAD mesh](docs/cad-mesh.md) and
[origin-aware FEM references](docs/fem-imported.md) preserve world coordinates
through Gmsh/CalculiX. The ledger tracks their exact native and durable-worker
gates separately. `cad solid-mesh` and `enclosure-thermal` add conformal
multi-region meshes of general closed solids and steady enclosure conduction
with an energy-balance gate. The recipe remains unqualified; see
[enclosure thermal](docs/enclosure-thermal.md).

Standalone `render REQUEST.json` plans presentation from a completed registered
field snapshot. Its approved version-2 plan uses only render, optional video and
bundle stages; source science and original authorization remain immutable.
MCP `render_plan` and `presentation_submit` expose this through `results`/`all`.
See [standalone presentation](docs/standalone-presentation.md) for the request,
source-retention contract and opt-in packaged qualifier.

Systemd jobs require the live unit's invocation, main PID and exact cgroup
membership, not just an inherited environment value. They archive the verified
identity as `service-owner.json`.

Before acknowledgement, jobs bind exact packaged runner and native runtime
identities. Queued jobs keep that runner across worker upgrades; idempotent retries
reuse the binding. Active systemd jobs keep their closures through durable,
job-scoped Nix GC roots. Cleanup waits for verified complete-tree termination.
See [execution lifecycle and compatibility](docs/execution-lifecycle.md).

The patched importer mounts only its declared package closure, read-only, and
checks effective isolation before opening a document. The production worker
qualifier checks immutable inputs, live synthetic credential/session and
host-loopback canaries, absent GPU nodes, resource controls and detached
descendant cleanup on success and region rejection:

```sh
python scripts/verify_importer_policy.py \
  --executable /nix/store/CLI/bin/harbor-cad \
  --runtime /nix/store/RUNTIME-harbor-cad-native-runtime.json \
  --source /absolute/controlled-fixture/source.FCStd \
  --output /absolute/new/importer-qualification-directory
```

The fixture must contain the named `fluid` solid. Exact-pin advisory review is
recorded in [FreeCAD security evidence](docs/evidence/freecad-security.json).
Encoded videos now bind a checksummed frame sequence to the approved physical
times and completed render receipt; see [the frame contract](docs/frame-sequence.md).

`case plan-cad-inspection case.json --max-artifact-bytes 67108864` prepares a
CAD-only `cad_inspect → bundle` plan. Set `geometry.source` to a path relative to
the worker's allowed input root and `geometry.sha256` to its lowercase SHA-256.
The CLI returns `{approval_digest, plan}` for ordinary approved submission. MCP
`cad_plan_inspection` uses the same Rust planner in the `cad` and `all` profiles.
Planning opens no document; inspection launches no solver. See
[CAD inspection and registered regions](docs/cad-commands.md).

`checks.x86_64-linux.openlb-cpu-reference` runs the procedural-STL numerical
reference with the packaged solver. Opt-in FreeCAD integration requires an
existing systemd user manager and separately built CLI, MCP and `runtime-cpu`:

```sh
uv run --locked --project python python scripts/verify_native_cpu.py \
  --executable /nix/store/CLI/bin/harbor-cad \
  --mcp /nix/store/MCP/bin/harbor-cad-mcp \
  --runtime /nix/store/RUNTIME-harbor-cad-native-runtime.json \
  --output /absolute/new/qualification-directory
```

The verifier submits resolutions 8 and 16 via CLI and official MCP client,
checks retained fields and all export checksums, and leaves physical validation
explicitly unqualified. The packaged run passed: velocity errors were 1.1124%
and 0.2781%, respectively, with 28 verified records per bundle.

`scripts/verify_vaapi.py --runtime /nix/store/RUNTIME.json --media
/nix/store/MEDIA/bin/harbor-cad-video --pci 0000:03:00.0 --output /absolute/new/path`
performs an opt-in three-frame 128×128 synthetic encoding/decode probe. The
selected Radeon RX 7900 XTX passed with H.264 VAAPI and actual CPU decoding.
Only selected read-only DRM/PCI metadata accompanies the render node; other
cards, PCI config/resources and session paths stay hidden. This probe does not
establish EGL, physical-time-label correctness or the HIP-first B1 workflow.

`scripts/verify_native_recovery.py --executable /nix/store/CLI/bin/harbor-cad
--runtime /nix/store/RUNTIME.json --output /absolute/new/path` checks actual
OpenLB partial-field recovery after owned-service SIGKILL plus worker restart
and cancellation. Both packaged runs preserved the exact initial Float64 VTI
in 23-record checksummed bundles, with failed/cancelled execution status.

Retained resolution-16 CPU OpenLB fields also passed selected-device EGL surface
rendering and VAAPI encoding/CPU decode on the RX 7900 XTX. The three 640×480
decoded frames preserve units, a fixed velocity scale and 0/10/20 s labels.
Native fields remain unchanged. The packaged durable HIP B1 chain subsequently
passed through CLI and official MCP at resolutions 8/16, producing 42-record
checksummed bundles with immutable field/frame/video bindings. Resolution-64
HIP forced-death and cancellation also preserved partial fields and released
the owned reservation/runtime roots. See
[the exact B1 evidence](docs/evidence/native-hip-b1.json).
`scripts/verify_egl_fields.py` and `examples/native_stage_probe.rs` reproduce this
opt-in adapter probe with production DRM containment and shared card reservations.
See [the rendering recipe and measured evidence](docs/qualification.md#retained-field-egl-surfaces-and-vaapi-video).

Artifact listing returns `{items, total, next_after}`; each page holds at most
100 descriptors and 24 KiB of descriptor data. Pass `next_after` to
`artifact list JOB --after PATH --limit 20` or MCP `artifact_list` until null.
`results describe` embeds the first page. Wait for a terminal state for stable
traversal: active jobs can still register files. Export includes the full
registry regardless of page size.

You can export terminal failed/cancelled jobs. Every export includes the
terminal state, original approved plan and host profile in `execution.json`,
checksummed in `manifest.json`. Exporting failed attempts preserves diagnostics
without implying scientific qualification. Historical inputs stay unchanged; `current_plan_check`
records whether the current applicability gate would accept their execution.
On native failure the worker snapshots regular closed outputs (including
opaque partial files) under `failed-native/` and registers `native-failure.json`.
It reports unsafe or over-budget omissions and leaves them in the private raw
tree. After confirming owned-service termination, restart reconciliation and
cancellation register bounded closed raw records before the terminal state.
On recovery errors, the worker retains the raw tree and reports errors in the
terminal diagnostic.

Use `worker --authority /absolute/authority.json` to opt into versioned
[host authority and shared admission](docs/host-authority.md). It binds exact
route/device authorization and uses one durable same-user RAM/filesystem/card
reservation journal before launch. Historical approvals keep their identities.

The legacy worker defaults to one admitted plan per state root. It reserves
declared peak RAM and full output allowance, plus space for a verified staging
copy for native jobs. Retained artifact bytes count against the root's disk
budget. If existing reservations or retained artifacts leave too little
capacity, the job stays queued; the worker rejects plans beyond the host's total
allowance. Scientific parameters stay as approved.

Each submission atomically binds an immutable host profile to its plan.
The service reads a sealed copy and exports `host-profile.json`; changing the
configuration file cannot change a queued or running job. Reusing an
idempotency key with a different plan or profile is a conflict. Systemd's
effective `MemoryMax` is the plan's peak estimate, within the host ceiling.
Legacy jobs without a recorded profile remain readable and exportable, but
cannot be relaunched automatically under a guessed profile.

GPU jobs share exclusive physical-card anchors under
`/run/user/UID/harbor-cad/cards` across state roots. Compute, render and media
selections on one PCI card share one reservation. A job holds its files across
stages independently of the worker, and waits before executing if another job
holds a card. Host RAM and artifact budgets are scoped to each state root;
cross-root aggregate RAM/VRAM admission remains a separate qualification gate.

The Simit-generated hosted CPU workflow runs locked Rust/Python checks and the real MCP client
on public GitHub-hosted runners, with commit-pinned actions and read-only
repository permission. Native Nix builds and opt-in systemd/GPU qualification
are recorded separately in [qualification.md](docs/qualification.md).

`python3 scripts/check_cpu.py` runs the same bounded CPU gate locally.
`simit.toml` owns the workflow; generation uses Simit revision
`afb7939d925d3e8e9b8507387ada7efad6460df8` because the installed 0.19.0
binary predates `[ci].check_command`. Regenerate and check with that source's
`simit init ci --platform github --runtime cargo [--check --diff]`.
