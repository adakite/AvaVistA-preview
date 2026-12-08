# Installation

Technology Preview II packages are not yet publicly available. When approved, download only from the [AvaVistA-preview GitHub Releases](https://github.com/adakite/AvaVistA-preview/releases) page. Confirm the release version, platform, SHA-256 checksum and release-specific third-party notices before opening a package.

The four package files are distributed through GitHub Releases, not committed to this repository. Their public download URLs and final sizes will be shown on the release page after publication. Do not use private Actions artifact URLs.

## macOS (Apple Silicon and Intel)

Choose the DMG matching the Mac's processor architecture: ARM64 for Apple Silicon or x86_64 for Intel. Verify its SHA-256 against the release checksum. The packages use **ad hoc code signing**; no Developer ID signature or notarization is asserted. macOS may warn that the developer cannot be verified. Do not disable Gatekeeper globally or override a warning unless you have independently verified the package and accept the risk.

## Windows (x86_64)

Download the x86_64 portable executable. Verify the SHA-256 checksum before running it. The package is not represented as Authenticode-signed; Windows SmartScreen may show a warning. A successful build does not certify GUI or GPU compatibility on a particular system.

## Linux (x86_64)

The candidate package is an AppImage. Its public redistribution remains subject to review; it is not available for installation until that review is complete and the release is approved. When released, check the notes for supported runtime requirements and verify the checksum. GPU driver, desktop and system-library compatibility vary.

## Platform qualification

The Apple Silicon DMG passed local integrity and ad hoc signature checks and received local graphical validation. The Intel macOS, Windows and Linux builds completed in GitHub Actions, but successful compilation/packaging is not the same as interactive GUI, GPU, or hardware qualification.

## Data safety

AvaVistA reads simulation outputs; it does not run the numerical solvers. Keep an unmodified copy of the input data and record its origin, solver/version, units and time-axis quality. Do not distribute confidential or unpublished simulation data with bug reports.
