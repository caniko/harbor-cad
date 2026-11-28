# Standalone retained-field presentation

`render REQUEST.json` prepares a source-bound presentation plan on the same
worker. The response's `data` contains `approval_digest` and `plan`. Use
`job submit` to submit the approved plan and get a durable job ID.

```json
{
  "source_job": "UUID-of-a-completed-authorized-solver-job",
  "times_s": [0, 20],
  "presentation": {
    "camera": [0.04, 0.025, 0.035],
    "width": 640,
    "height": 480,
    "field": "velocity",
    "range": [0, 0.0015]
  },
  "render": {
    "role": "render",
    "backend": "egl",
    "pci": "0000:03:00.0",
    "backend_uuid": null
  },
  "media": null
}
```

Use a job registered in this worker's state root with an immutable field
snapshot, execution binding and source authorization. Request only retained
times. The first supported source is the completed OpenLB channel graph.
Presenting interrupted or unbound historical results requires separate qualification.

Set `media` to an independently selected `media`/`vaapi` device for
render → video → bundle, or null for render → bundle. Camera changes leave
source science intact; neither plan contains a CAD or solver stage.

## Approval and execution identities

Standalone presentation uses execution-plan version 2 and policy
`harbor-cad-presentation-v1`. The approved plan binds the source job, source plan,
execution-binding and authorization digests, registered snapshot digest,
scientific artifact identity and copied byte count. The new job gets its own
execution binding and current host/device authorization.

Before acknowledgment, the worker copies verified source records into distinct
inodes under shared filesystem accounting. RAM/card admission controls launch.
The worker commits the copies to the new artifact registry and mounts them
read-only. A durable staging intent supports interrupted-submission cleanup:
the worker removes unpublished copies only if it can still verify the original
authorized bytes; otherwise it keeps recovery data.

`source-execution.json` preserves original approvals and runtime identities.
Render/frame/video receipts retain `execution_id` for the source science and
`presentation_execution_id` for the new approved execution. Physical timestamps
and video playback timestamps remain independent.

Version-1 plans keep their serialization and approval identities. The explicit
decoder rejects source properties on version 1, missing/null sources on version 2,
and unknown or duplicate fields. Generated schemas enforce the same boundary,
even for plans nested in worker requests. The decoder uses Serde's
[documented remote derive](https://serde.rs/remote-derive.html#invoking-the-remote-impl-directly)
to preserve strict typed field decoding.

## MCP

The `results` and `all` profiles expose `render_plan(request_spec)` and
`presentation_submit(plan, approved_digest, idempotency_key)`. The latter
accepts only source-bound presentation plans: version 2 for rendering, version 3
for independent video. Simulation submissions stay in `simulation`/`all`.
Status, logs and artifacts remain bounded.

## Independent video

`video REQUEST.json` plans a separate hardware encoding job from a completed
registered render job:

```json
{
  "source_job": "UUID-of-a-completed-render-job",
  "media": {
    "role": "media",
    "backend": "vaapi",
    "pci": "0000:03:00.0",
    "backend_uuid": null
  }
}
```

The frame-bound version-3 plan contains video → bundle. It preserves source
science identity and separately approves the original rendering execution,
authorization, frame-sequence checksum and copied frame bytes. Before
acknowledgment, the worker copies frames and original render receipts into
distinct verified inodes under `retained-frames/`. The encoder sees read-only
copies. The worker rechecks the closed graph, hashes, physical times, PNG
dimensions and original receipt before and after encoding. The worker keeps
original rendering provenance in `source-rendering.json`; the new video receipt records `source_render_execution_id`
alongside its own `presentation_execution_id` and source-science `execution_id`.

MCP `video_plan` and `presentation_submit` expose this in `results`/`all`.
Version-1/2 serialization remains unchanged; frame properties require version 3.
Use `--independent-video` in the packaged qualifier to test this separate
CLI/MCP capability. Rust's PNG-header contract fixtures do not establish
native execution.

## Qualification

`scripts/verify_presentation.py` forks a completed controlled source fixture into
a private state root with original records and authorization intact. It tests
packaged CLI/MCP image/video presentation, changed cameras, retained-time subsets,
worker restart/idempotency, complete-tree cancellation and source hash
preservation. This opt-in hardware qualification requires an explicit compatible
authority and packaged runtime.
