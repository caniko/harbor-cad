# HIP scientific-filter compatibility investigation

Upstream source inspection on 2026-10-06 identified a candidate build path,
not build or runtime qualification.

## Exact compatible source set

- ParaView 6.0.1's annotated tag resolves to commit
  `bdd52330012d733d3d6d85702a0498243af46272`.
- That commit's VTK gitlink is
  `7c0494a68bff379d32d6b1fbaa3d10d27a73af54`.
- Its [Viskores subtree update script](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/ThirdParty/viskores/update.sh)
  identifies `521f3b72aabe0bf37e9972975700df27adbbae71`, just past
  Viskores 1.0.0. This revision is more specific than the earlier unrelated
  Viskores research snapshot.
- Existing Nix packaging uses ParaView 6.0.1's full source archive, hash
  `sha256-XlasevXpJbPP0/q4JHCTPLq8fo/ah+FK9k+ZXWBk6wY=`. Verify the relevant
  bundled files against the archive before changing compute packaging. The EGL
  renderer remains a separately selected executable.

## Actual build interfaces

The [bundled Viskores wrapper](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/ThirdParty/viskores/vtkviskores/CMakeLists.txt)
maps `VTK_USE_KOKKOS` to `Viskores_ENABLE_KOKKOS`. Its
[device adapter definition](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/ThirdParty/viskores/vtkviskores/viskores/CMake/ViskoresDeviceAdapters.cmake)
requires Kokkos ≥3.7, enables the CMake HIP language when `HIP` is in
`Kokkos_DEVICES`, and creates `viskores_kokkos_hip`.

[VTK accelerator core](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/Accelerators/Vtkm/Core/CMakeLists.txt)
marks device sources as `LANGUAGE HIP` and invokes `kokkos_compilation` when
`viskores::kokkos_hip` exists. Viskores is present despite the legacy `Vtkm`
directory/class names.

The same Viskores source's
[HIP CI container](https://github.com/Viskores/viskores/blob/521f3b72aabe0bf37e9972975700df27adbbae71/.gitlab/ci/docker/ubuntu2204_kokkos_hip.dockerfile)
builds Kokkos 3.7.01 and 4.3.01 with HIP and Serial enabled, without HIP
relocatable device code. It targets GFX908, not the observed GFX1100. Locked
Nixpkgs tests Kokkos 5.2.2 in a default CPU configuration, which does not
establish the older Viskores/HIP ABI.

## Numerical/precision acceptance constraints

- The bundled wrapper sets `Viskores_USE_DOUBLE_PRECISION OFF`. A Float64 field
  does not prove every coordinate and intermediate remains Float64. Require an
  explicit, reviewed precision policy and round-trip benchmark.
- [vtkmGradient](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/Accelerators/Vtkm/Filters/vtkmGradient.cxx)
  preserves the input topology by shallow copy, supports Float32/Float64 point
  or cell fields, and invokes `viskores::filter::vector_analysis::Gradient`.
  It rejects hidden points/cells and some unstructured cell types. The cell-field
  path includes an explicit point-averaging step; qualify associations separately.
- The filter falls back to VTK on a Viskores exception unless `ForceVTKm` is
  set. For required compute, force the accelerator and independently
  force/observe the HIP/Kokkos device. The class name proves neither.
- [vtkmThreshold](https://github.com/Kitware/VTK/blob/7c0494a68bff379d32d6b1fbaa3d10d27a73af54/Accelerators/Vtkm/Filters/vtkmThreshold.cxx)
  documents single-precision output points and unsupported magnitude,
  continuous-cell range and hidden-cell operations. It is not an unrestricted
  Float64/topology-preserving substitute.

Start with a separately packaged Float64 image-data point-gradient filter as
the allowlist candidate. Qualify linear/quadratic analytical fields, CPU/HIP
agreement, retained OpenLB fields, coordinates/IDs/association, actual kernels,
exact PCI/UUID, sandbox compatibility and RAM/VRAM measurements. Bind its source,
formulation, precision and supported topology in the capability record.

## Retained source evidence

Raw inspected files and SHA-256 values:
`/data/scratch/tmp/opencode/harbor-cad-filter-research-20261006/sources.json`.
Inspection changed no dependency pins or qualification status.

## Candidate package wiring

`nix/filters.nix` defines separate lazy `kokkos-hip` and `vtk-hip` packages.
The Kokkos 4.3.01 pin is `6ecdf605e0f7639adec599d25cf0e206d7b8f9f5`,
with fetched archive SHA-256 `sha256-X1ApGi78zM48aG3IkPft1FWK+2dJ3kKl9lrq+sWleWc=`.
The pinned Kokkos architecture table lists `AMD_GFX1100`, and the package
selects it while disabling HIP relocatable device code. Both packages use locked Nixpkgs'
ROCm 7.2.3 compiler/runtime and CMake HIP language support.

The VTK candidate uses the exact existing ParaView archive, verifies the bundled
wrapper/filter source file hashes, and enables accelerator filters plus XML I/O.
The separate numerical library build has no EGL, Qt, MPI or Python. Only this
compute package changes the wrapper to Float64. Builds don't discover devices.
Guarded evaluation passed; the first native build stopped because
Kokkos's default HIP configuration requires rocThrust. Its exact
[TPL finder](https://github.com/kokkos/kokkos/blob/6ecdf605e0f7639adec599d25cf0e206d7b8f9f5/cmake/Modules/FindTPLROCTHRUST.cmake)
also exports rocThrust to consumers, so the corrected package propagates the
locked ROCm dependency. Build logs:
`/data/scratch/tmp/opencode/harbor-cad-filter-research-20261006/`.
These outputs remain `unqualified`; the declaration claims no native filter
runtime or B2 result.

Kokkos builds after propagating rocThrust and its CMake-required rocPRIM.
VTK configure then exposed a scope mismatch: `find_package(Kokkos)` defines
the compiler helper in the third-party directory, but sibling accelerator
directories can't see its ordinary compiler variable. A CMake cache entry
exposes the same pinned ROCm compiler while retaining the existence check and
native HIP language.

In the pinned VTK source, `Accelerators/Vtkm/DataModel/vtkmlib/ImageDataConverter.cxx`
builds uniform coordinates from extents/origin/spacing without reading
`GetDirectionMatrix`. The initial native allowlist rejects non-identity image
direction matrices before HIP selection. The qualifier includes a rotated-image
rejection case; this does not numerically qualify transformed coordinates.

The separately packaged `filter-hip` adapter candidate supports one registered
Float64 image-data shard and a point-gradient of `physVelocity` or `physPressure`.
It verifies input hashes and point/allocation bounds, forces both
`vtkmGradient::ForceVTKm` and the Viskores Kokkos device, and explicitly initializes
Kokkos with the PCI/UUID-correlated HIP device. An explicit CPU-reference command
uses VTK for comparison; it cannot satisfy required HIP execution.

Kokkos 4.3.01's
[profiling interface](https://github.com/kokkos/kokkos/blob/6ecdf605e0f7639adec599d25cf0e206d7b8f9f5/core/src/impl/Kokkos_Profiling_Interface.hpp)
defines execution-space/device decoding, and its
[profiling callbacks](https://github.com/kokkos/kokkos/blob/6ecdf605e0f7639adec599d25cf0e206d7b8f9f5/core/src/impl/Kokkos_Profiling.hpp)
provide actual parallel dispatch and allocation events. The candidate rejects
missing dispatches or non-HIP/foreign-device callbacks and records dispatch
labels, process peak RSS and post-initialization Kokkos HIPSpace peak allocations.
The HIPSpace metric excludes driver and non-Kokkos allocations. Qualify whole-card
VRAM peaks and instruction-level kernel traces separately.

The guarded one-job/two-core build from
`06b018a8aaae754353acbd3d11a32bb3cf2e4877` succeeded, realizing runtime
`/nix/store/43gfq7a6rxpx168is3dm82vybbd1fhhr-harbor-cad-native-runtime.json`.
Native scalar-label and direction-guard updates require a fresh exact adapter
build; no numerical or hardware qualification is inherited from this build.

The first exact gate with scalar/direction fixes dispatched the native HIP
gradient, then exited with SIGABRT: main finalized Kokkos while the thread-local
Viskores `ErrorMessageViewInstance` still owned a device allocation. The adapter
now follows pinned `RuntimeDeviceConfigurationKokkos.h` process-exit
finalization, so thread-local objects close first. `Kokkos_HIP_Space.hpp` defines
`HIPSpace::name()` as `"HIP"`, not `"HIPSpace"`. Callbacks match the actual
API name, and the gate requires a positive tracked allocation peak. The failed run
remains retained at
`/data/scratch/tmp/opencode/harbor-cad-authority-20261005/filter-native-1/`;
it establishes no numerical qualification.

Before publishing, the adapter checks the Float64 result, unchanged source
array bytes and image topology/coordinates, then writes and reads back VTI to
recheck them. It states original physical and derivative units and rejects ghost
arrays pending separate qualification. At this stage the adapter was still a
candidate: qualification requires the guarded native build, analytical/CPU
comparison, sandbox and worker integration gates.
Preallocation permits bounded signed image extents, such as the retained
OpenLB B1 range `-1 16 -1 10 -1 8`.

## Scoped native and worker qualification

The process-lifetime/callback-name correction passes the exact native and
packaged worker gates at `358fd57f7c0a9933aafe64db63af69de7b7c91ce`. Linear
scalar/vector and quadratic interior analytical checks pass; boundary-inclusive
CPU/HIP disagreement is zero on synthetic fixtures. Retained OpenLB gradients
disagree by at most `3.885780586188048e-16` for velocity and
`1.4199496293978212e-29` for pressure, below the unchanged `1e-10` gate.
All 13 rejection cases emit no final output. CLI/MCP worker runs verify the
selected single-KFD policy, source/time/units, independent CPU outputs, effective
service limits/aggregate counters, worker restart/retry, forced death and
cancellation. Original source hashes remain unchanged and all owned roots and
reservations release. The [evidence manifest](evidence/numerical-filter-hip.json)
binds the exact packages, device, raw-report paths/hashes and qualification limits.
