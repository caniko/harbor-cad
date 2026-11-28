# Materials, processes and cost estimates

`data/materials.json` and `data/processes.json` hold typical published ranges
for an outdoor wall/pole-mounted electronics enclosure at pilot volume
(10–100 units). `src/manufacturing.rs` embeds them in `Library::builtin()`
and exposes three design-loop screens:

- `unit_cost` — low/high USD per unit, broken down by material, process,
  setup and tooling, with an explicit `missing` list.
- `manufacturability` — material/process compatibility, envelope fit (any
  90° orientation) and minimum wall, as `violation`, `marginal` (inside the
  sourced spread) or `unknown` (data missing; never a pass).
- `service_margins` — temperature against the conservative end of the
  service limits, and von Mises stress against yield low / safety factor.

CLI: `harbor-cad materials list`, `harbor-cad materials show <id>`,
`harbor-cad cost estimate REQUEST.json` (a `CostRequest`; see
`harbor-cad schema`). These run locally without a worker. The worker and
MCP `simulation` and `all` profiles expose the same `materials_list` and
`cost_estimate` operations.

## Estimates, not quotes

These screening estimates use datasheets and published cost guides. They are
neither supplier quotes nor qualified material properties. They exclude finishing,
inserts, gaskets, assembly, inspection, shipping and tax. Each estimate lists
its `assumptions` and the `price_years` of its cost ranges. Get supplier quotes
before committing to a process.

Model:

- **Material**: stock volume × density × USD/kg × `MATERIAL_SCRAP_FACTOR`
  (1.1, an unsourced assumption). Subtractive processes
  (`time_basis: removed_volume`) use the bounding box as purchased stock.
  The material term is 0 when `rate_includes_material` is true.
- **Process**: `per_part` uses the rate alone. `per_cm3` multiplies it by part
  volume. `per_hour` multiplies it by processed volume ÷ sourced `throughput`.
  Processed volume is either removed volume (bounding box minus part) or part
  volume. The heuristic ignores feature count, finishing passes, nesting and
  orientation; use CAM or slicer output for real machine times.
- **Setup**: `setup_cost` ÷ quantity.
- **Tooling**: ⌈quantity ÷ tool life⌉ tools × tool cost ÷ quantity. Pair low
  tool cost with long life for the low estimate, high cost with short life
  for the high estimate.

Sum each computed term's low value for the low total and its high value for the
high total. If any required input is absent, `low` and `high` are `null`, the breakdown keeps known
terms, and `missing` names absent fields (`<id>.<field>`). No defaults fill gaps.

## Provenance policy

- Every value is a `PhysicalInput`. A `known` value carries a `provenance`
  string, `"<url> | <title> | accessed <date> | <note>"` (join multiple sources
  with ` ;; `), and `synthetic: false`.
- Without a source, use `{"availability": "missing",
  "reason": ...}`. Inapplicable fields (such as compression set for a metal)
  are `missing` with reason `not applicable`. A process with no
  part-specific tooling uses `null` for `tooling_cost` and `tool_life_parts`.
- Ranges span datasheets, grades and vendors. Store a single value as low == high.
- Costs are in USD with a price `year`. The note records any currency
  conversion or derivation (for example, sheet price ÷ sheet mass).
- `Library::load` rejects duplicate ids, unknown material references, empty
  provenance, low > high, wrong units for a field's dimension, negative
  physical values, non-USD money and wrong money bases.
  `builtin_library_loads_and_every_known_value_is_cited` also checks that every
  built-in known value is non-synthetic and has a URL and access date.

## Updating the data

1. Change only sourced values in the JSON. Update provenance and access date.
2. Run `cargo test --test manufacturing`.
3. Keep the units in the field table in `Material::quantities()`. Temperatures
   use `degC` or `K`, moduli and strengths `MPa`, fractions `"1"` (compression
   set 25 % → 0.25), throughput `cm3/h`, and lead time `d`.
4. A new process with a `per_hour` rate needs a sourced `throughput` and a
   `time_basis`. Other rate bases must set both to `null`.
