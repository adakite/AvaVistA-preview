<div align="center">

<img src="assets/branding/icon.png" width="140" alt="AvaVistA">

# AvaVistA

### Scientific visualization and analysis of avalanche mass flows

**Technology Preview — v0.3.0-alpha.9c**

![Rust](https://img.shields.io/badge/Rust-native-orange)
![GPU](https://img.shields.io/badge/Rendering-GPU-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Technology_Preview-purple)

<img src="assets/media/preview.gif" width="100%" alt="AvaVistA animated demonstration">

[Watch the full demonstration](assets/media/avavista-preview.mp4) · [Downloads](#downloads) · [Feedback](https://github.com/adakite/AvaVistA-preview/issues)

</div>

---

## Overview

AvaVistA is a GPU-accelerated scientific visualization and analysis
environment designed to explore numerical simulations of avalanches,
landslides and other gravitational mass flows.

Developed in Rust within the PHYGRAV Platform, AvaVistA bridges
numerical modelling, physical interpretation and scientific
communication through interactive three-dimensional visualization
and quantitative analysis.

## Key features

- Native GPU-accelerated 3D terrain and flow rendering.
- Interactive temporal exploration of numerical simulations.
- Visualization of flow thickness, velocity and physical fields.
- Dynamic streamlines and advanced flow textures.
- Interactive spatial probing.
- Centre-of-mass trajectories and quantitative flow analytics.
- Dedicated Science and Studio visualization modes.
- Planetary terrain visualization presets.
- Native support for SHALTOP / PHYGRAV simulation outputs.

## Downloads

**Technology Preview — v0.3.0-alpha.9c**

| Platform | Architecture | Download | Size |
|:---|:---|:---|---:|
| macOS | Apple Silicon | [Download DMG](https://github.com/adakite/AvaVistA-preview/releases/download/v0.3.0-alpha.9c/AvaVista-RS-0.3.0-alpha.9c-macos-arm64-gpu.dmg) | 5.39 MB |
| Linux | x86_64 | [Download AppImage](https://github.com/adakite/AvaVistA-preview/releases/download/v0.3.0-alpha.9c/AvaVista-RS-0.3.0-alpha.9c-linux-x64-gpu.AppImage) | 6.82 MB |
| Windows | x86_64 | [Download EXE](https://github.com/adakite/AvaVistA-preview/releases/download/v0.3.0-alpha.9c/AvaVista-RS-0.3.0-alpha.9c-windows-x64-gpu.exe) | 12.15 MB |

Free to use under the MIT License.

[Release notes, checksums and licenses](https://github.com/adakite/AvaVistA-preview/releases/tag/v0.3.0-alpha.9c)

### Installation

- **macOS:** Open the DMG and copy the application to Applications.
  The preview is not notarized.
- **Linux:** Make the AppImage executable with `chmod +x`
  and launch it. System graphics libraries may be required.
- **Windows:** Download and launch the portable executable.

This is an experimental technology preview.
Platform-specific runtime compatibility is still being evaluated.

## Science & Studio

**Science mode** focuses on quantitative interpretation,
native simulation fields and physically meaningful visualization.

**Studio mode** provides enhanced terrain and flow rendering
for scientific communication and visual exploration.

## Gallery

<table>
<tr>
<td><img src="assets/screenshots/frame-2s.png" width="100%"></td>
<td><img src="assets/screenshots/frame-10s.png" width="100%"></td>
</tr>
<tr>
<td><img src="assets/screenshots/frame-14s.png" width="100%"></td>
<td><img src="assets/screenshots/frame-22s.png" width="100%"></td>
</tr>
</table>

## Technology Preview

This release represents the culmination of the AvaVistA v0.3
GPU architecture.

The next development cycle, v0.4, will introduce a modular
multimodel architecture, additional simulation formats,
particle-based visualization and model intercomparison.

This repository currently distributes application binaries,
documentation and demonstration media only.
The application source code is not yet publicly available.

## Scientific scope

AvaVistA is a visualization and analysis environment,
not a numerical solver.

Scientific interpretation remains dependent on the physical
assumptions, numerical resolution and validity of the input
simulations.

## Author

**Antoine Lucas**

Institut de physique du globe de Paris (IPGP), CNRS

PHYGRAV Platform

Contact: lucas@ipgp.fr

## Acknowledgments

Development supported by IPGP, CNRS, CNES and ANR.

<div align="center">
<table>
<tr>
<td bgcolor="#17212b"><img src="assets/branding/supporters.png" width="420" alt="IPGP, CNES and CNRS"></td>
</tr>
</table>
</div>

## License

AvaVistA is distributed under the MIT License.

Third-party components retain their respective licenses.

## Feedback

Scientific feedback, bug reports and suggestions are welcome
through [GitHub Issues](https://github.com/adakite/AvaVistA-preview/issues).

---

<div align="center">

**AvaVistA · PHYGRAV Platform · 2026**

From numerical simulations to scientific insight.

</div>
