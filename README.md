<div align="center">

<img src="assets/branding/icon.png" width="92" alt="AvaVistA Studio icon">

<h1>AvaVistA Studio</h1>

<p><strong>Scientific visualization and analysis of avalanche flows</strong></p>

<p><strong>Technology Preview II — v0.4.0-beta.1-dev.5f.2</strong></p>

<p>
  <img src="https://img.shields.io/badge/Rust-native-orange" alt="Rust">
  <img src="https://img.shields.io/badge/Rendering-GPU-blue" alt="GPU rendering">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
  <img src="https://img.shields.io/badge/Status-Technology_Preview-purple" alt="Technology Preview">
</p>

<a href="assets/media/avavista-preview.mp4"><img src="assets/media/preview.gif" width="100%" alt="Animated AvaVistA demonstration; click to open the full video"></a>

<p><a href="assets/media/avavista-preview.mp4">Watch the full preview video</a></p>

</div>

*Legacy demonstration from v0.3.0-alpha.9c; its source-path field is redacted. The clip shows an earlier AvaVistA RS interface, not the current Studio baseline.*

AvaVistA Studio is a scientific post-processing environment for exploring simulation results of gravitational and hydro-gravitational flows. Developed by Antoine Lucas at IPGP/CNRS within the PHYGRAV platform, it reads simulation outputs; it is **not a numerical solver**.

> **Preview distribution:** The prerelease is being prepared and is not yet available for public download. Do not use private Actions artifacts as public download links. Once approved and published, packages will appear on the [GitHub Releases page](https://github.com/adakite/AvaVistA-preview/releases).

## What it is for

Scientific interpretation depends on knowing which quantities a solver actually produced, what support and time axis they use, and which values are derived. AvaVistA keeps those distinctions visible while providing interactive 3D views, temporal navigation, native data probing, instruments and solver-qualified diagnostics.

The project is guided by four principles:

- **Multimodel interoperability:** read qualified native outputs from five simulation families.
- **Scientific fidelity and provenance:** preserve native values and identify derived or reconstructed representations.
- **High-performance visualization:** use GPU rendering for interactive scientific views.
- **Quantitative diagnostics:** compute quantities only where the inputs and assumptions support them.

## Downloads

Packages are built for the following targets. **Downloads are not yet public**; this repository intentionally does not store executables. Candidate file sizes below are measured; release asset links remain unavailable until the draft is approved and published.

| Platform | Architecture | Candidate asset | Size | Download |
|---|---|---|---:|---|
| macOS | Apple Silicon (ARM64) | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-arm64-gpu.dmg` | 8.15 MiB | [Draft asset](https://github.com/adakite/AvaVistA-preview/releases/download/v0.4.0-beta.1-dev.5f.2/AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-arm64-gpu.dmg) |
| macOS | Intel (x86_64) | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-intel-gpu.dmg` | 8.85 MiB | [Draft asset](https://github.com/adakite/AvaVistA-preview/releases/download/v0.4.0-beta.1-dev.5f.2/AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-macos-intel-gpu.dmg) |
| Windows | x86_64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-windows-x64-gpu.exe` | 20.54 MiB | [Draft asset](https://github.com/adakite/AvaVistA-preview/releases/download/v0.4.0-beta.1-dev.5f.2/AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-windows-x64-gpu.exe) |
| Linux | x86_64 | `AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-linux-x64-gpu.AppImage` | 9.53 MiB | [Draft asset — redistribution review pending](https://github.com/adakite/AvaVistA-preview/releases/download/v0.4.0-beta.1-dev.5f.2/AvaVistA-Studio-0.4.0-beta.1-dev.5f.2-linux-x64-gpu.AppImage) |

Sizes are measured from the candidate files. These links point to assets attached to the prerelease draft; GitHub does not make draft assets publicly downloadable. They will resolve only if the release is published. The Linux asset must remain unavailable until its redistribution review is complete. SHA-256 values and build provenance are recorded in the [release manifest](releases/v0.4.0-beta.1-dev.5f.2/RELEASE_MANIFEST.json) and [checksum list](releases/v0.4.0-beta.1-dev.5f.2/SHA256SUMS.txt).

See [installation and platform notes](INSTALLATION.md) before installing. The macOS packages use ad hoc signing, not Developer ID signing or notarization. Windows package signing and Linux AppImage redistribution status must be checked in the release notes before use.

## Simulation formats and scope

| Simulation family | Supported outputs and representations |
|---|---|
| SHALTOP | Native grids; terrain, flow surfaces and reconstructed particles |
| MATTER | Native MPM particles and declared static geometry |
| r.avaflow | Qualified native raster fields and flow-surface views |
| AvaFrame | Native raster fields and exported native particles, on separate supports |
| Landslide-HySEA | Spatial grids, bathymetry, free-water surfaces and gauge time series |

Support is conditional on the particular output profile, metadata and data quality. The [solver capability matrix](FEATURES.md) documents representation and diagnostic limits; no diagnostic is implied to be available for every model.

## Visualization and analysis

- GPU-rendered scenes with temporal navigation, perspective and orthographic cameras, native data probing, scene layers and scientific colormaps.
- Eight built-in palettes in this baseline: Magma, Inferno, Ice, Plasma, Viridis, Cividis, Blue–White–Red and an IDL-style legacy palette.
- Virtual instruments and comparative time-series plots where the selected model provides compatible samples.
- Solver-specific mass, volume, centre of mass, momentum, kinetic energy, velocity, acceleration and force-related quantities only when qualified inputs exist.
- SHALTOP Research computes native-grid temporal aggregates including maximum thickness and velocity, dynamic intensity, cumulative intensity, first observed arrival and exposure duration. These maps retain their own units and are not hazard or risk classifications.
- A PDF Report Builder composes reports from results already computed in the application, including available plots, maps, numeric data, provenance, references, timestamps, software version and scene settings. Report generation does not run diagnostics.
- Offline scientific Help describes calculation methods, physical definitions, assumptions and solver references.

The centre-of-mass velocity `dG/dt` is not generally the mass-weighted material velocity `P/M`, especially for open systems. A momentum derivative is not automatically an external or basal force. Missing values remain unavailable rather than being represented as zero. Estimated time axes are labelled and warned about.

Graphical transformations—including terrain appearance, vertical display scaling, interpolation, glyph size and camera changes—do not modify the scientific data. Reconstructed particles and surfaces are identified as visual representations rather than native material trajectories.

## Gallery

![AvaVistA Studio viewport and scene controls](assets/screenshots/studio-viewport.jpg)

*Studio viewport from an earlier development build (`beta1-dev.5a.4`); source path redacted. Display settings do not alter simulation values.*

![Comparative SHALTOP virtual gauges and native-grid time series](assets/screenshots/studio-gauges.jpg)

*Comparative gauges from an earlier development build (`beta1-dev.5a.4`); source path redacted.*

![MATTER particles and declared static objects](assets/screenshots/matter-objects.png)

*MATTER particle and geometry example from an earlier development UI; not a screenshot of the current baseline.*

![Landslide-HySEA bed and free-water scene layers](assets/screenshots/hysea-layers.png)

*HySEA scene-layer example from an earlier development UI and reference fixture; not a screenshot of the current baseline.*

These are genuine application screenshots; source paths are redacted or absent, and image metadata has been stripped. Current-baseline screenshots for Research maps, offline Help and generated reports are not yet cleared and are not included. No raw scientific datasets are distributed in this repository.

## Documentation

- [Installation](INSTALLATION.md)
- [User guide](docs/USER_GUIDE.md)
- [Solver capability matrix](FEATURES.md)
- [Public changelog](CHANGELOG.md)
- [Release notes](RELEASE_NOTES.md)
- [License and third-party notices](LICENSE)
- [Acknowledgments](ACKNOWLEDGMENTS.md)
- [Citation](CITATION.cff)
- [Release manifest](releases/v0.4.0-beta.1-dev.5f.2/RELEASE_MANIFEST.json) · [SHA-256 list](releases/v0.4.0-beta.1-dev.5f.2/SHA256SUMS.txt)

## Scientific validation and preview status

For the frozen scientific baseline, the local release audit reported 36 scientific fixture test groups, three CoM overlay unit tests and nine distribution tests passing. The local Apple Silicon package passed its integrity and ad hoc signature checks, and local graphical validation was completed. These are not cross-platform GUI qualification results: the three remote packages were built successfully, but their interactive GPU behavior has not been represented here as tested.

This is a technology preview. Solver-specific limitations, assumptions and unverified metadata are described in the user guide and capability matrix. For reproducible work, retain the original simulation output and record the software version and analysis settings.

## Roadmap

**Planned, not included in this preview:** Comparison Deck, multisession workflows, differential and ensemble analysis, high-resolution scientific production tools, and AvaVistA XR. Further Studio interface and symbology refinements are also planned. No delivery dates are promised.

## Citation, authorship and contact

Please cite the software version actually used and describe the relevant solver, output profile, analysis settings and data provenance. No software DOI is assigned.

**Antoine Lucas** — Institut de physique du globe de Paris (IPGP), CNRS

[lucas@ipgp.fr](mailto:lucas@ipgp.fr) · [geophysx.edu.eu.org](https://geophysx.edu.eu.org)

Report reproducible bugs or request features through [GitHub Issues](https://github.com/adakite/AvaVistA-preview/issues). Do not attach confidential or unpublished simulation data.

## License and acknowledgments

AvaVistA is available under the MIT License. This release is distributed as precompiled binaries. Source code is not publicly available at this stage.

Original software components are licensed under MIT; bundled dependencies retain their own licenses and notices. Institutional names and logos are not covered by the software license. No institutional or legal redistribution clearance is implied. See [Acknowledgments](ACKNOWLEDGMENTS.md) and the release-specific third-party notices.
