# Explicit molecular UV atmospheric reference

The shared Rust CLI/MCP contract validates a synthetic sea-level atmospheric UV
reference. The package includes the public CPU DISORT solver. Native execution,
convergence and physical validation require separate evidence. Exact-package
native atmosphere and CLI/MCP worker qualification passed in `c8-23`, and the
registered-source v15 Mitsuba transport chain passed in `c8-26`; GPU transport
and physical validation remain unqualified.

## Immutable upstream contract

The official [libRadtran 2.0.6 distribution](https://www.libradtran.org/download/libRadtran-2.0.6.tar.gz)
has 154,147,176 bytes and SHA-256
`64930cc40b6e4a37aa220520974d330fc1563796f466a649b2238131f2d69840`.
The distribution is GPL-2.0-or-later. The locked Nixpkgs C/Fortran/NetCDF
toolchain builds public `uvspec` and CPU C DISORT. The isolated adapter uses
Python 3.13 without a solver Python extension. Source/data identities and
inspected lines are in [the source evidence](evidence/atmosphere-source-20261007.json).

The distribution's `README` still says 0.99-alpha. Preparation follows the
content-pinned 2.0.6 archive, actual parser, current option docs and build files.

- `src_py/spectral_options.py:206–291`: a caller-provided two-column extraterrestrial
  spectrum, explicit `per_nm` and prescribed wavelength grid preserve source
  units. `src/uvspec_lex.c:13906–13913` documents 1 AU with no day-of-year correction
  when omitted; the reference uses this explicit convention.
- `src_py/geometry_options.py:886–948`: `phi0=0` means sun in the South,
  `90` means West. The retained propagation vector in East/North/Up coordinates
  is `(sin(sza)sin(phi0), sin(sza)cos(phi0), -cos(sza))`.
  Native `umu` is negative for downwelling radiance and positive for upwelling;
  zero is forbidden. Output `phi` describes sensor position around the vertical:
  North `0`, East `90`, South `180`, West `270`.
- `src_py/output_options.py:637–658` and `src/uvspec_lex.c:20124–20208`:
  `output_user lambda edir edn eup uu` retains direct horizontal irradiance,
  downward/upward diffuse irradiance and `umu`-major, `phi`-minor radiances.
  Wavelength text is `%.3f`, flux `%.6e`, radiance `%.9e`.
- `src/uvspec.h:1398,1935–1945`: retained spectral wavelength, flux and radiance
  arrays are native Float32. Python Float64 parsing/reduction does not upgrade
  that native precision. Original text is retained without patching serialization.
- `src_py/molecular_options.py:667–669`: `mol_abs_param crs` disables spectral
  parameterizations and uses molecular cross sections. The reference accepts
  280–400 nm on the native 0.001 nm decimal grid. It requires 2–64 strictly ordered
  knots, complete explicit nonnegative source values and provenance.

## Inputs and numerical gates

`AtmosphericReferenceSpec` is strict. Mode `clear_sky_molecular_crs` uses pinned
AFGL midlatitude summer (`afglms`) or winter (`afglmw`), default molecular cross
sections, explicit Lambertian ground albedo, no aerosols/clouds, sea level and
a caller-prescribed top-of-atmosphere spectrum. Solar zenith is 0–80 degrees;
select streams and midpoint angular bins explicitly from 8/16/32/64.
Preparation returns `executed=false`, not an invented analytical solution.
`transparent_reference` disables absorption/scattering, requires a black
boundary and supplies a separate cosine-law direct reference.

The angular grid spans the original propagation sphere with midpoint cells of
`dOmega=2*pi/(mu_bins*phi_bins)`. For each wavelength and hemisphere, independent
`fsum(L_lambda*abs(umu)*dOmega)` must reproduce original native diffuse flux
within the explicit gate (at most 0.02). Direct irradiation must not exceed its
prescribed input; zero-source rows stay zero. Original upward diffuse flux
must equal `albedo*(edir+edn)`. Transparent direct flux must match the analytic
cosine reference, with zero original diffuse flux/radiance. Net surface power
`edir+edn-eup` must not exceed prescribed TOA horizontal irradiance. This separate
gate rejects energy creation even in internally consistent diffuse fields, but
allows downward enhancement from multiple reflection.

Angular integration verifies numerical consistency, not stream, angular-shape
or wavelength convergence. Complete original radiances remain anisotropic;
conversion to an isotropic sky is unsupported.

## Operation isolation and qualification

`nix/atmosphere.nix` provides `atmosphere-native-cpu`, `atmosphere-reference-cpu`,
`runtime-atmosphere-reference-cpu` and `runtime-atmosphere-worker`. The native
transparent package smoke test is separate from the full atmospheric campaign. The
adapter requires its own `harbor-cad-atmosphere-cpu-v1` Bubblewrap closure,
read-only descriptor and eight measured CPU isolation checks, including a changed
network namespace and no GPU/home/session/worker access. It generates a closed
whitelisted deck, retains original native text/logs and rejects unresolved or
altered fields. The AFGL profile must match its official original SHA-256 before
launch. The receipt records the exact packaged native executable path/hash,
bounded flux summaries and original field shape/order/unit metadata; full angular
arrays stay in the authoritative native text artifact.

CLI `case validate-atmospheric-reference FILE` and simulation MCP
`atmospheric_reference_validate` validate without execution or job creation.
`case plan-atmospheric-reference FILE` and `atmospheric_reference_plan` return
the same independent version-14 `atmosphere → bundle` approval. Native
submission requires shared same-user authority and a tracked systemd service.
Admission follows reservation of the complete angular sphere and bounded
decimal/native parser copies. Older approvals reject injected atmospheric
fields, including null. Atmosphere-only sandbox policy cannot reuse spectral
or generic CPU policy.

`src/atmosphere_fields.rs` independently verifies original text row coverage,
units/shape, cosine-law/direct/ground/source energy, both hemisphere integrals,
explicit gates, source/profile identities and complete isolation evidence before
ingestion. Originals have registered units and wavelength/solid-angle associations,
without invented physical time. Historical numerical verification rechecks
registered original bytes; manufactured fixtures do not establish runtime
execution. At execution, the worker rechecks the actual immutable native
executable hash. Runtime, convergence and physical validation stay separate.

In `c8-23`, exact-package native atmosphere and CLI/MCP worker qualification
passed; in `c8-26`, the registered-source v15 Mitsuba transport chain also
passed. Site-specific weather, solar history, aerosol/cloud profiles, measured
optics, physical ageing/damage, GPU transport and physical validation remain
unqualified.

`scripts/verify_atmosphere_cpu.py` requires exact packaged planner/runtime paths.
It independently reconstructs original hemisphere flux, checks three transparent
solar geometries and explicit 0.6-albedo conservation, and assesses three separate
refinements: DISORT streams 16/32/64, angular midpoint grids 16/32/64 and nested
4/2/1 nm spectral sampling over a prescribed 300–360 nm sub-band. Coarse angular
shape is compared against corresponding fine native cells with solid-angle
averaging, without isotropic replacement. Relative-L2 errors against the finest
retain the at-most-0.02 gate and must decrease, except for an explicitly recorded
native-serialization plateau of at most 1e-7. Eight invalid inputs must fail
before fields appear. The campaign retains original native data, commands, exit
codes, failed attempts, reconstructed receipts, resources and separate refinement
assessments; exact-package native qualification passed in `c8-23`.

`scripts/verify_atmosphere_worker.py` requires a complete matching exact-package
standalone report and unchanged originals, including all three independent refinements.
It tests CLI and real MCP approval/submission, full angular original
reconstruction/parity, registered mutation refusal, offline checksum export,
tracked resource limits, worker restart, native-tree forced death and cancellation,
reservation/runtime-root release and four plan/envelope/approval refusals.
The shared lifecycle API/signature regression covers this entrypoint; exact-package
CLI/MCP worker qualification passed in `c8-23`.

## Original anisotropic source handoff

`results transfer-atmosphere REQUEST.json` and the results-profile MCP tool
`results_transfer_atmosphere` prepare the same source-bound one-way descriptor.
In `examples/atmosphere-transfer.json`, replace the placeholder `source_job`
with the ID of a succeeded, execution-bound native atmospheric job; the worker
requires its succeeded native atmospheric exit, immutable execution binding,
reported numerical verification and unchanged registered originals, rejecting
manufactured or unexecuted sources.

The receiver's directional source binds the original prescribed **TOA** spectrum
and solar direction.
Ground illumination uses only original `edir` and `uu`: direct normal irradiance
is `edir/cos(sza)`; each diffuse midpoint contributes `uu*dOmega` normal irradiance along
`(sqrt(1-umu²)*sin(phi), sqrt(1-umu²)*cos(phi), umu)` in East/North/Up coordinates.
This follows native sensor-position azimuth. The transfer keeps both hemispheres
and every original wavelength without isotropic or RGB substitution, clipping,
flux rescaling or angular interpolation. Every proposed emitter amount is
back-reconstructed into original units under the explicit transfer gate (at most `1e-10`).
Native angular integration and future transport/sampling have separate accuracy gates.

The bounded report records original field/receipt identities and an unobstructed
planar midpoint-quadrature reference at the explicit receiver normal. Exact
original-knot integration separately computes incident, absorption-weighted and
ageing-weighted irradiance, area-dependent power and prescribed-history dose.
Radiance arrays stay in the authoritative artifact. This only prepares the
transfer (`executed=false`, `native_transport=not_executed`); native Mitsuba
transport and physical qualification remain separate.

## Native original-midpoint transport reference

`adapters/atmospheric_spectral.py` maps every original angular cell into a
Mitsuba 3.9.1 directional emitter, using the isolated Dr.Jit 1.5.0/Python 3.13
ABI. Direct and diffuse illumination use separate native scenes. The manifest
retains original zero cells; sampling skips only completely zero emitters.
Neither angular interpolation nor isotropic replacement is used.

The pinned upstream [`directional.cpp`](https://github.com/mitsuba-renderer/mitsuba3/blob/478e193a183c21723f4a8251afc3ad29a8da4c5e/src/emitters/directional.cpp)
defines irradiance normal to propagation and returns the opposite, source-facing
sample direction. [`scene.cpp`](https://github.com/mitsuba-renderer/mitsuba3/blob/478e193a183c21723f4a8251afc3ad29a8da4c5e/src/render/scene.cpp)
selects emitters with source-only importance weights, multiplies their direction
PDF by the emitter PMF and divides the returned spectral weight by that PMF.
Its empty-emitter branch returns a zero direction record and spectrum.
[`distr_1d.h`](https://github.com/mitsuba-renderer/mitsuba3/blob/478e193a183c21723f4a8251afc3ad29a8da4c5e/include/mitsuba/core/distr_1d.h)
accumulates scalar-distribution weights in double precision before storing the
Float32 normalization. These APIs permit multiple directional sources without
turning them into an environment map.

Native observations retain four-wavelength packets with source-facing direction,
surface position, cosine, emitter identity, PDF and original Float32 weights.
Every original knot is evaluated, including repeated padding in the final packet.
Compensated Float64 reduction and exact original-knot optical-product quadrature
keep incident, absorption-weighted and ageing-weighted irradiance separate from
area-dependent power and prescribed-history exposure/energy. Native shape area
must preserve the explicit SI dimensions within the `5e-6` Float32 allowance;
the original-to-emitter conservation limit remains `1e-10`.

`nix/spectral.nix` exports `atmospheric-spectral-reference-cpu` and
`runtime-atmospheric-spectral-reference-cpu`. The executable requires
the `harbor-cad-atmospheric-spectral-cpu-v1` policy and its operation-only
immutable closure, a read-only request, checksum-bound read-only originals at
`/inputs/atmosphere-original.txt`, and nine measured sandbox canaries.
The receipt authorizes neither atmospheric source execution nor a worker job.

`scripts/verify_atmospheric_spectral_cpu.py --runtime RUNTIME --output NEW`
implements nine manufactured-source native cases: diffuse opposing normals,
azimuth sectors, reflected upwelling, positive direct incidence, inclined
receivers, mixed direct/diffuse illumination, empty diffuse scenes and a varying
six-knot spectrum with separate optical curves and zero knots. Each seed must
have exactly one canonical direct and diffuse original packet artifact.
The verifier independently checks both receiver-local rectangle coordinates,
source-derived PMFs, packet coverage, original directions and spectral weights,
then combines reconstructed component values. An empty originals list, duplicated
component, renamed artifact or compensated PDF/weight substitution rejects.

`--development-site SITE` explicitly selects an extracted-wheel native API
diagnostic. Neither manufactured source fields nor such a diagnostic qualify
libRadtran execution, exact production packaging, registered-source worker
transport, convergence, GPU transport or physical validation. Exact packaged
execution and registered-source worker qualification remain separate gates.

`spectral-native-diagnostic-5/atmospheric-spectral` passes all nine manufactured
native transport cases and 27 seed observations, including positive direct
incidence, an empty diffuse scene and varying six-knot packets. Maximum combined
channel error is `0.009664103949220681` against the unchanged `0.02` gate. The
complete originals, reconstruction and ABI identities are retained in
[continuation evidence](evidence/cpu-native-diagnostics-20261007.json). The enclosing
diagnostic attempt exited 1 because its separate broader spectral campaign
failed; the successful atmospheric subreport does not supersede that failure or
qualify libRadtran execution, registered sources or immutable worker transport.

## Registered-source transport worker

Two package-local native patches accompany immutable libRadtran source.
Explicit `no_scattering` sets single-scattering albedo to exactly zero. An
exact black non-emitting Lambertian lower boundary sets outgoing quadrature
intensity to zero before flux/mean-intensity reduction. These are native model
identities, not post-processing tolerances: readers still reject negative
originals and nonzero transparent diffuse observations. Installed
`share/harbor-cad-libradtran` retains both patches and original
transparent/16–64-stream black-boundary packaging checks, which do not qualify
runtime or refinement.

`results plan-atmospheric-transport REQUEST.json` and results-profile MCP
`atmospheric_transport_plan` resolve the same request against a succeeded,
originally authorized atmospheric job, returning strict independent version-15
`atmospheric-transport → bundle` approval. Immutable inputs: source science,
execution, binding and authorization digests; original atmospheric receipt;
original field checksum/size. The receiver keeps the original TOA prescription
and native knots.
Planning rejects caller-provided ground radiance and older-envelope injection
(including null).

Submit the plan via `job submit` or MCP `job_submit` with its exact
`approved_digest` and an idempotency key. Use `runtime-atmospheric-spectral-worker`
for the operation-only worker and `runtime-atmospheric-spectral-reference-cpu`
for the standalone reference. Authoritative same-user systemd admission
reserves native packets, parsing/reduction copies and the full emitter manifest.
Admission separately reserves capacity for source staging before acknowledgment.
Submission atomically retains distinct checksummed source field/receipt inodes and original source
execution provenance. Failed submission recovery keeps the sole retained copy
if it cannot verify the original source.

The worker mounts only the spectral operation closure, read-only request
and checksum-bound retained atmospheric original. Native execution uses
`reference`. After complete native process exit, Rust independently reconstructs
each original direct/diffuse packet at each approved seed: empty components,
source-derived PMFs, receiver-local rectangular bounds, shared four-lane draw
identities and repeated multiknot padding. It separately reconstructs emitter
mapping, optical channels, area-dependent power and prescribed-history dose.
It requires all nine sandbox canaries and retains the `1e-10` transfer and
at-most-`0.02` transport gates. Scientific CSV artifacts specify units and packet
association; seeds are not physical time. Historical qualification rechecks
registered original bytes and original source authorization without upgrading convergence
or physical validation.

Source-bound regressions cover the CPU contract, schema/CLI/MCP refusals,
independent receipt mutation and immutable-source/orphan-storage. Independent
Rust packet replay at `b56592918d19a2769912a9a33439cdf7b606a51d` passed all 54
native component files from the nine-case manufactured campaign. Report SHA-256:
`6eebeeba008c5154204e9941f80455f96e23e1cdea94c08ba01dd6ba3d4aeb15`.
The replay is numerical diagnostic evidence. In `c8-26`, the exact-package
registered-source v15 Mitsuba transport chain passed worker execution and
lifecycle qualification; GPU transport and physical validation remain
unqualified.

`scripts/verify_atmospheric_transport_worker.py` requires matching exact-package
atmospheric and nine-case renderer prerequisites. Development/source-overlay
prerequisites reject. It independently reconstructs all source refinements and renderer packets
before creating worker state, then runs a fresh registered v14 atmospheric job.
Using each operation's immutable runtime descriptor, it exercises CLI/MCP v15
planning/submission, original source staging, restart/idempotency, independent
packet checks, original/registered-copy mutation refusals, resource controls,
offline exports, complete-tree forced death and cancellation. The exact-package
registered-source v15 campaign passed in `c8-26`; GPU transport and physical
validation remain unqualified.
