# Job execution identity and retention

## Strict request envelopes

The worker validates the bounded protocol envelope before decoding the typed
operation. A nested schema rejection returns `invalid_input` with the valid
request ID and reason for CLI/MCP correlation. Raw operation JSON preserves
duplicate-field detection. Empty `doctor`/`backend_list` operations also reject
extra fields. Ambiguous or malformed outer envelopes and invalid IDs never dispatch.

## Version compatibility

The `CaseSpec`, `ExecutionPlan`, and `HostExecutionProfile` version-1 schemas,
serialization, recorded JSON and approval digests stay unchanged.
`ExecutionBinding` is a separate version-1 record in `job_executions`,
committed with the job and profile. It binds:

- The original plan and effective host-profile digests.
- The canonical runner path, byte size and SHA-256.
- The canonical native runtime manifest and selected adapter/Bubblewrap files.
- Worker protocol version 1 and the explicit native sandbox-policy revision.

Systemd execution requires a packaged runner in `/nix/store`. The weaker CI
foreground path can bind a development executable but refuses execution if it
changes. The process verifies its identity before running stages. Queue launch
uses the original runner even after a worker upgrade. Duplicate submissions
with the same plan/profile reuse the first job's binding.

Unbound historical jobs stay readable and cannot be relaunched automatically.
If terminal, they remain exportable with `execution_binding: null`; the worker
never fills in its own identity. Unknown execution-binding or sandbox-policy
versions get an explicit compatibility rejection. Approval-schema changes need
an explicit version decoder/migration that preserves original records. Adding
required or defaulted fields to existing types is not compatible.

The checksummed job artifact `execution-binding.json` records the binding. `execution.json`
also carries it for early-failure diagnosis.

## Durable closure retention

Systemd submission registers indirect Nix GC roots for the bound runner, runtime
manifest, Bubblewrap and selected adapter store objects. Nix's reference graph
retains their transitive closures. Acknowledge or launch only after registering
every root, checking its target and syncing `ready.json`.
Root management accepts already-realized non-derivation paths, without builds
or substitution. Realize packages through ordinary Canix operations. Foreground
CI jobs explicitly record an empty root set and retain weaker guarantees.

The order is **durable filesystem intent → registered roots → durable ready
record → SQLite job/profile/binding commit → acknowledgement**. A SQLite writer
transaction covers registration and commit. After a lost acknowledgement, retries
reuse the job without registering more roots. Cleanup holds the same writer lock
so it cannot mistake a submission still registering for an orphan.

On restart, the worker removes uncommitted orphan intents and roots. Queued and
active jobs keep their roots. Queued cancellation is recoverable. Terminal status
alone does not release a systemd runtime: the unit must be absent or inactive/failed
with matching invocation, and any live or recorded cgroup must be absent or show
`populated 0` (including descendants). Ambiguous ownership retains roots. Cleanup
unlinks only the job's verified root links and metadata, syncs deletion and keeps
the intent until the links are gone. It never deletes store objects or touches
another job's links. The durable database binding stays exportable.
Local full-plan admission holds the terminal job's reservation until runtime
retention ends, covering the exit-record/service-teardown gap. The next job
stays queued until verified retention cleanup completes.

Unit tests replace only GC registration. They cover partial registration, lost
registration acknowledgement, orphan recovery, committed submission, duplicate
reuse, restart, queued cancellation and delayed tree termination. Packaged
qualifiers verify the real Nix/systemd path separately.

## Operation-specific importer policy

New bindings use native policy `harbor-cad-native-v2`. Under importer policy
`harbor-cad-importer-v1`, Nix `closureInfo` declares the exact FreeCAD
adapter closure, and the worker mounts those individual store objects read-only.
The importer has no broad `/nix/store` bind. Its immutable closure descriptor is
execution-bound and GC-rooted. CAD operations reject older native runtime
manifests without that descriptor on compatibility grounds. Historical bindings
remain decodable/exportable, but the current worker explicitly rejects relaunch
under superseded native-policy revisions.

Before opening a document, the fixed adapter verifies its actual mounts,
read-only plan/input descriptors, zero effective capabilities, no-new-privileges,
separate network namespace, isolated loopback, absent GPU nodes/session runtime,
and bounded file-size limit. The worker requires a fresh FreeCAD success receipt
with the matching policy. Checksummed `import-isolation.json` records observed
enforcement. The source snapshot stays outside writable outputs.

`scripts/verify_importer_policy.py` launches this path under a **production**
profile with live synthetic credential, Unix-session and host-loopback canaries.
Its two inspection jobs verify valid import and missing-region rejection,
effective service resource properties, immutable input bytes, closure retention,
and complete detached-descendant termination. Only the operator's environment
enables the fixed diagnostic probes. Neither documents nor MCP can select Python
code, commands or probe operations. The probes read no real credentials.

Qualify solver, GPU/JIT and visualization separately. See
`evidence/freecad-security.json` for the source advisory review: runtime
isolation does not replace patched importer sources.
