# Cold-restart input inspection

`case validate-cold-restart SPEC.json` and MCP `cold_restart_validate` in
`simulation`/`all` inspect the same Rust-owned version-1 `ColdRestartSpec`.
The CLI runs offline; MCP uses the existing bounded worker protocol. Neither
opens CAD, creates jobs or launches a thermal solver.

The specification binds a geometry digest, named thermal region, explicit
material properties and a declared absolute-temperature domain. Density,
temperature-dependent conductivity and heat capacity, operating histories and
the convection coefficient each require an availability record:

- `known`: data, nonempty provenance and an explicit synthetic flag;
- `missing`: a nonempty reason, with no replacement value.

Known property curves use ordered piecewise-linear knots with explicit units
and must cover the full declared domain. Inspection rejects interpolation
outside the curves' range. A future native solve must stop if its state leaves
the domain. Absolute Celsius and Kelvin differ from temperature intervals.
Known zero convection explicitly insulates the convective boundary without
eliminating other heat paths. Velocity cannot serve as the coefficient.

Ambient and heater histories cover time zero through the exact approved
duration using explicit piecewise-linear interpolation. Duplicate or unordered
times, endpoint gaps, wrong dimensions and extrapolation fail. The trapezoidal
integral of the declared heater power gives prescribed input energy in joules,
not a temperature solution or a claim that all energy stays in the component.

The report keeps missing fields and labels synthetic properties/histories even
if the geometry isn't declared synthetic. It separates input validity from
execution, numerical verification, convergence and physical validation.
`inputs_complete` includes the moisture assessment. Every report gives one assessment:

- missing moisture inputs;
- justified inapplicability;
- supported dew-point screening;
- explicitly unsupported screening.

The existing Magnus-over-water air model covers only 0–50 °C and valid relative
humidity. Subzero surfaces return an unsupported ice/frost assessment: the
water dew point is not a freezing model. Supported screening gives the
surface/dew-point margin and limitations, not condensate mass or moisture transport.

Native region verification, transient thermal execution, interface/contact
models and prototype evidence need separate acceptance. Inspection first
identifies missing physical input and states numerical policy; it does not
infer electronics boot reliability or seal performance.
