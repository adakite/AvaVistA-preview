# AvaVistA Studio — Technology Preview II

**Version:** `v0.4.0-beta.1-dev.5f.2`<br>
**Scientific baseline:** `67deb78bf9cbce2c70c8d1f03f15632c0f27cdc1`<br>
**Packaging build:** `2aeb8dd98f50dbe50442fa5b3b2a36f765f19eb2`<br>
**Packaging workflow:** GitHub Actions run `48072330388`

This preview marks a transition from a SHALTOP-oriented 3D viewer to a multimodel scientific visualization and analysis environment. It reads qualified outputs from SHALTOP, MATTER, r.avaflow, AvaFrame and Landslide-HySEA; it does not execute numerical solvers.

The baseline provides GPU-rendered scene exploration, native probing, virtual instruments, solver-qualified diagnostics, SHALTOP Research aggregates, and PDF reports generated from results already computed. Native values and their spatial/time support remain distinct from reconstructed geometry and display transformations. See the [solver capability matrix](FEATURES.md) and [user guide](docs/USER_GUIDE.md) for qualifications and assumptions.

## Candidate assets

The draft is intended to contain the four platform packages, `SHA256SUMS.txt`, a release manifest, `LICENSE`, and platform-specific third-party notices. Asset names, sizes and checksums must match the attached files. Successful CI packaging does not establish GUI/GPU qualification.

| Target | Candidate package | Build result |
|---|---|---|
| macOS ARM64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-arm64-gpu.dmg` | Locally built; local integrity/signature and graphical checks completed |
| macOS x86_64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-intel-gpu.dmg` | GitHub Actions packaging succeeded |
| Windows x86_64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-windows-x64-gpu.exe` | GitHub Actions packaging succeeded |
| Linux x86_64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-linux-x64-gpu.AppImage` | GitHub Actions packaging succeeded; redistribution review remains open |

The macOS DMGs are ad hoc signed, not Developer ID signed or notarized. The Windows executable is not represented as Authenticode-signed. The Linux AppImage must not be publicly distributed until its runtime redistribution terms are reviewed. SpaceMouse support is not claimed for the ARM64 binary without build-provenance evidence.

The local ARM64 executable currently contains an absolute local build path. Do not publish that binary until the path is removed through an approved rebuild and the resulting package is revalidated.

The [release manifest](releases/v0.4.0-beta.1-dev.5f.2/RELEASE_MANIFEST.json) records per-file sizes, checksums, architectures and build dates. The [consolidated checksum list](releases/v0.4.0-beta.1-dev.5f.2/SHA256SUMS.txt) covers the four binaries.

## Validation and limitations

The frozen scientific baseline passed 36 scientific fixture test groups, three CoM overlay unit tests and nine distribution tests. The local ARM64 release audit passed; the DMG integrity and ad hoc signature checks passed, and local graphical validation was completed. Cross-platform interactive GUI/GPU validation is not claimed.

The derived centre-of-mass velocity `dG/dt` is distinct from mass-weighted material velocity `P/M`. A momentum derivative is not automatically an external or basal force. Solver-dependent diagnostics are available only when supported by qualified native data. Missing quantities remain unavailable; estimated time axes are identified.

## Redistribution and publication checks

Before public publication, verify the completed release asset set and hashes; review Linux AppImage redistribution and third-party license obligations; inspect all notices; confirm screenshot privacy; and confirm any platform-specific signing state. No institutional or legal redistribution clearance is asserted. This draft is not a stable release.
