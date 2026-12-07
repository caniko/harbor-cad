# Conservative one-way transfer foundation

`harbor-cad case validate-transfer MAP.json` checks a version-1
`ConservativeTransfer` for units, both mesh hashes, regions, point/cell
association, explicit orientation, overlap coverage and the approved
conservation-error bound. It returns the digest and bounded descriptor without
running a coupled solver or verifying imported geometry. Version-1 simulation
plans still reject unqualified coupled transfers.

The mesh adapter must produce and geometrically verify the overlap map against
the exact source and destination meshes. The library never matches nearest
neighbours, selects by face number, implicitly averages points or renormalizes
weights. It rejects missing coverage, duplicate pairs, negative weights,
invalid dimensions and conservation loss. Loss acceptance is explicit and
immutable. Artifacts hold arrays; receipts hold identities and integrals.

## Supported scalar quantities

| Quantity                 | Field SI unit | Overlap measure                   | Conserved integral                  |
| ------------------------ | ------------- | --------------------------------- | ----------------------------------- |
| Temperature              | K             | constant thermal capacitance, J/K | capacitance-weighted temperature, J |
| Signed surface heat flux | W/m²          | area, m²                          | signed heat power, W                |
| Incident irradiance      | W/m²          | area, m²                          | incident radiant power, W           |
| Retained mass density    | kg/m³         | volume, m³                        | retained mass, kg                   |

Temperature transfer uses **constant** thermal capacitances, not general
enthalpy transfer for temperature-dependent heat capacities or phase change.
Declare lumped physical measures for points; node counts do not supply thermal
masses. Full coverage of both meshes' declared capacitances keeps uniform
temperatures uniform. Nonuniform transfers preserve the weighted integral
within the approved bound. The library retains original absolute °C values and
converts them to K, distinguishing intervals in `delta_degC` or K from absolute
temperatures.

Only signed heat flux permits opposing outward normals; with opposing outward
normals, the transfer reverses the flux sign and preserves the oriented power
balance. Irradiance stays nonnegative and requires explicit optical data to
become absorbed heat. Mass transfer preserves kg without inferring phase
fraction, expansion pressure or damage. The allowlist excludes velocity; the
transfer cannot derive a convection coefficient from velocity.

The Rust `apply` API returns values to store in artifacts and a
`TransferReceipt`. It checks the post-transfer integral, accounting for signed
flux cancellation, finite numeric range and the approved tolerance. Physical
validation remains `unqualified`: library conservation tests do not qualify
native solvers, mesh correspondence or environmental claims.

## SI conversions

The quantity contract covers thermal properties, heat capacity, area,
volume, power/energy, time, pressure, surface tension, irradiance, spectral
irradiance and radiant exposure. Spectral density `W/(m2*nm)` converts to
`W/(m2*m)` by multiplying by 10⁹; wavelength converts from nm to m independently,
preserving integrated irradiance. `Wh/m2` converts to `J/m2` by 3600.
Validation rejects overflow and dimensional mismatches and keeps the original
input quantities for provenance.
