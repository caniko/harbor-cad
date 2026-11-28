# Host authority and shared admission

`HostAuthority` explicitly authorizes execution under a version-1 contract
separate from the version-1 case, plan and host-profile records. It declares:

- The exact Fleetix source revision and contract digest.
- Aggregate same-user RAM capacity and reserved headroom.
- One canonical scoped root, application byte budget and free-space headroom
  per filesystem; roots on the same filesystem share that budget.
- Exact allowed role/backend/PCI/UUID identities, authoritative routes and
  individually recorded overrides. An absent route stays disabled.
- One VRAM budget and headroom allowance per physical card, shared across roles.
- Allowed input roots and immutable native-runtime manifests.

The operator supplies all values; imported documents and plan device selections
cannot set policy. To prepare the configuration, export the generated
`HostAuthority` JSON Schema with `harbor-cad schema`. Take routes from the
resolved Fleetix host configuration. Record alternatives as explicit overrides
with reasons.

```sh
harbor-cad authority install /absolute/authority.json
harbor-cad worker --state /absolute/private/state \
  --profile /absolute/profile.json --authority /absolute/authority.json
```

Authority-enabled workers must execute jobs through systemd. The same-user admission journal lives
under the **OS account's canonical home** at
`.local/state/harbor-cad/admission/admission.sqlite3`. `HOME` and XDG variables
cannot select another pool. The owned, private database and sidecars reject
symlinks and hardlinked/foreign inodes. The journal persists independently of
workers and the user runtime directory, and rejects conflicting worker authorities.

Promote a new configuration by explicit installation only after verified closure
releases every reservation. Registered roots must stay within its filesystem
scopes and retained bytes must fit its budgets. Installation never rewrites or
upgrades bound jobs. Workers and queued jobs using superseded authority fail
compatibility checks; submit a new job under the deliberately selected policy.

## Immutable execution authorization

Authorized submissions atomically commit an `ExecutionAuthorization` with the
job/profile/execution binding. It records the full authority and binds the exact
plan, profile and execution-binding digests. Idempotent retries keep the first
authorization. Launch and the runner verify it independently. Successful runs
archive `execution-authorization.json`; terminal exports include the
authorization in `execution.json` even if artifact creation never happened.
Historical jobs export `execution_authorization: null` and keep their approved
JSON/digests. Authority-enabled workers cannot silently upgrade a historical
job's execution policy.

## Admission and lifecycle

One SQLite immediate transaction checks and records aggregate reservations before
service launch. A durable reservation includes the canonical state root, job ID,
authorization digest, RAM, filesystem staging allowance and shared card identities.
An occupied pool leaves the job queued without using its service runtime deadline.
The runner needs the pre-launch reservation to transition to running.

Filesystem accounting counts each registered state's retained artifacts,
quarantined/incomplete bytes, database files and full native-copy staging
allowance. Admission conservatively rejects nested mounts, missing registered
roots, arithmetic overflow and ambiguous identities. It rechecks live
`MemAvailable` and filesystem bytes available to the worker with explicit
headroom. It counts active bytes plus full reservations without discounts for unverified progress.
Live free space reflects external usage; this is not a universal filesystem quota.

Heavy GPU admission is exclusive by physical PCI card. It checks existing card
anchors before recording ownership; production probe helpers also honor durable
reservations. Authorized runners acquire their anchors without a runtime wait.
AMD `mem_info_vram_total`/`mem_info_vram_used` supply a conservative pre-launch
headroom check; unavailable or inconsistent telemetry does not qualify a backend.
Reservations are application admission, not hard VRAM quotas or measured peaks.

Worker death leaves independent surviving services' reservations intact.
Terminal status alone cannot release a reservation: cleanup checks the recorded
unit/invocation and complete cgroup tree. Missing/ambiguous ownership retains
capacity. A queued cancellation can release capacity after proving no owned
service survives. Services receive
`MemorySwapMax=0` explicitly, alongside RAM/CPU/task limits.

### Pruning deleted state roots

A missing registered state root blocks all admission and policy installation:
its retained bytes and ownership cannot be accounted for. Deletion doesn't
unregister the root; the operator must prune it:

```sh
harbor-cad admission prune --dry-run   # report only, read-only snapshot
harbor-cad admission prune
```

Pruning takes the same SQLite immediate transaction (writer lease) as all
admission mutations, so it waits for concurrent reservations rather than
interleaving. It keeps existing roots and refuses missing ones with a durable
reservation or a live same-user process holding an open file (such as an unlinked
`worker.lock`) or working directory beneath them. If a lock holder's descriptors
cannot be inspected, pruning refuses every missing root. Release reservations
through verified closure first. The JSON report lists `pruned`, `kept` and
`refused` roots with reasons. Admission fails closed until missing roots are
pruned. There is deliberately no MCP tool.

Legacy workers without `--authority` keep per-root CPU-reference behavior. They
do not qualify aggregate capacity or GPU execution. HIP submissions require
authority and independent correlation of the exact PCI/UUID. The single-KFD-GPU
worker policy rejects another exposed compute GPU. Durable GPU qualification and
multi-GPU exclusion still need separate evidence.

### KFD multi-GPU exclusion (`harbor-cad-native-hip-kfd-exclusion-v1`)

Once a second GPU is bound to amdgpu it appears as a second live KFD node and
the single-KFD-GPU policy refuses all HIP compute. An optional
`kfd_exclusion` receipt on `HostAuthority` lifts that refusal for one host only,
travelling the same `authority install` trust path as every other device fact
(no ad-hoc file beside a job). `HipIdentity::from_topology` admits the selected
card beside a foreign one **only** when the installed receipt matches the exact
running kernel release and `/proc/version` digest, the selected compute PCI, and
the foreign-PCI set exactly; any drift — a different kernel, a changed PCI set,
an extra third GPU, or a missing receipt — restores the `Unqualified` refusal.
`HIP_VISIBLE_DEVICES` stays non-enforcing and there is no env-var bypass. The
admitted identity records `applied_policy =
harbor-cad-native-hip-kfd-exclusion-v1`; a single-GPU host records the
single-KFD policy.

The receipt's evidence is produced by `scripts/verify_kfd_exclusion.py`, which
inside the exact HIP sandbox attempts `ACQUIRE_VM`, `ALLOC_MEMORY_OF_GPU` and
`CREATE_QUEUE` against the foreign `gpu_id` (expecting `EINVAL` each time) with
the selected card as positive control, bound to the matched running-kernel
amdkfd source. It is on security hold until the opt-in amdgpu boot entry lands.

## Qualification

```sh
python3 scripts/verify_shared_admission.py \
  --executable /nix/store/CLI/bin/harbor-cad \
  --output /absolute/new/qualification-directory
```

The opt-in verifier installs a deliberately scoped application authority,
starts two packaged workers and runs labelled synthetic CPU jobs on them. It verifies queued
cross-root RAM/disk contention before service creation, reservation survival after
worker death, cross-root progress after complete service closure, checksummed
authorization exports, and the existing restart/forced-death/cancellation
qualifier with the same authority. It signals only its recorded job units.
Numerical GPU, KFD, multi-GPU, per-process VRAM peaks and logout/reboot behavior
require independent qualification.
