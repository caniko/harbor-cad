# CAD inspection and registered regions

`harbor-cad cad inspect case.json` prepares the same immutable plan as
`case plan-cad-inspection` without opening a CAD document. In `case.json`,
declare unique named solid regions, the relative source path, original CAD
SHA-256, explicit units and chord tolerance. Save the plan and submit it through the worker with
`job submit plan.json --approve <approval-digest> --idempotency-key <key>`.
The patched FreeCAD importer sees a private, verified, read-only source copy
inside its existing sandbox.

After the job succeeds:

```text
harbor-cad --socket <worker.sock> cad regions <job-id>
harbor-cad cad export --state <state-directory> <job-id> <new-destination>
```

`cad regions` returns the schema-versioned `RegionReport`: checked region names,
finite positive solid volumes and bounds in SI, original FreeCAD placement
matrices with millimetre translations, original STL scale, triangles and the
approved geometry tolerance. It reads only checksummed registered JSON from a
bound native CAD stage in the succeeded state and rejects missing, changed, duplicate,
unrelated or unsupported metadata. A foreign receipt cannot turn a
solver/reference job into a CAD job. The report binds the original science,
execution, runner binding and metadata artifact hashes without opening a
document or launching a native process. Solid names establish neither ordinal
face identities nor assembly correspondence nor qualified FEM meshes.

For whole-region spectral materials and independently approved direct optical
transport, use `cad prepare-spectral-scene`, `cad plan-spectral-transport` and
`results cad-optical`. See [source-bound spectral scenes](cad-spectral-scenes.md)
for the original-facet geometry, source retention and seed-specific result contracts.

`cad export` verifies the region report before using the same atomic full-job
export/checksum procedure as `artifact export`. The portable bundle retains the
approved source copy and scientific/provenance records.

The MCP `cad` and `all` profiles expose `cad_plan_inspection`, `cad_submit`,
`cad_regions`, `job_status` and `job_logs`. `cad_submit` accepts the exact
`cad_inspect → bundle` DAG for both v1 CAD-inspection plans and v16
controlled-copy variant plans, returning the durable job ID. The results
profile also exposes the read-only `cad_regions` view. Physical validation
remains explicit and unqualified.

Local CLI/MCP view checks passed on a checksummed copy of the original
resolution-16 B1 job. The Rust schema validated identical CLI/MCP region
reports, CAD export kept all 41 registered records, the view rejected mutated
metadata, and all original artifact hashes stayed unchanged. This run provides
evidence for the historical read/export interfaces on that job using a
development runner, not a new solve or native-runtime promotion. Report:
`/data/scratch/tmp/opencode/harbor-cad-authority-20261005/cad-view-1/verification.json`.
