# Installing AvaVistA Studio

**Technology Preview II — v0.4.0-beta.1-dev.5f.2**

AvaVistA Studio is a standalone, GPU-accelerated scientific visualization and analysis application. No Python environment, Rust compiler or numerical solver installation is required.

## Downloads

Download the package corresponding to your operating system from the [GitHub Releases page](https://github.com/adakite/AvaVistA-preview/releases).

| Platform | Architecture | Package |
|---|---|---|
| macOS | Apple Silicon (M1 and later) | DMG |
| macOS | Intel (64-bit) | DMG |
| Windows | x86_64 | Portable executable |
| Linux | x86_64 | AppImage |

## macOS

1. Download the DMG corresponding to your Mac's processor.
2. Open the downloaded DMG.
3. Drag AvaVistA Studio into your Applications folder.
4. Launch AvaVistA Studio from Applications.

The preview builds are ad hoc signed but are not notarized by Apple. On first launch, macOS may display a security warning. If you have verified the downloaded package and trust its origin, you can authorize the application under **System Settings → Privacy & Security → Open Anyway**.

## Windows

1. Download the Windows executable.
2. Save it in a folder of your choice.
3. Double-click the executable to launch AvaVistA Studio.

AvaVistA Studio is portable and does not require an installer or administrator privileges for normal use.

Windows SmartScreen may display a warning for the unsigned preview executable.

## Linux

1. Download the Linux AppImage.
2. Make it executable.
3. Launch it.

From a terminal:

```bash
chmod +x AvaVistA-Studio-*-linux-x64-gpu.AppImage
./AvaVistA-Studio-*-linux-x64-gpu.AppImage
```

If FUSE is unavailable on your system, try:

```bash
./AvaVistA-Studio-*-linux-x64-gpu.AppImage --appimage-extract-and-run
```

## Graphics requirements

AvaVistA Studio uses native GPU-accelerated rendering through wgpu.

| Platform | Graphics backend |
|---|---|
| macOS | Metal |
| Windows | Direct3D 12 or Vulkan |
| Linux | Vulkan |

An up-to-date graphics driver is recommended, particularly for large simulations and complex 3D scenes.

## Getting started

Once AvaVistA Studio is running:

1. Drag and drop a supported simulation directory or archive into the main viewport.
2. Select a physical field in the scientific workspace.
3. Navigate through the simulation using the timeline.
4. Explore the scene using the interactive 3D camera.
5. Add virtual instruments, compute physical diagnostics or explore Research maps where supported.
6. Generate a scientific report from your completed analyses.

AvaVistA Studio supports simulation outputs from:

- SHALTOP
- MATTER
- r.avaflow
- AvaFrame
- Landslide-HySEA

Available visualization and analysis features depend on the simulation engine and its output data.

The integrated **Help** menu provides scientific definitions, calculation methods, visualization conventions and solver references.

## About this preview

Technology Preview II is a development version intended for scientific exploration and user feedback.

Please report technical issues through [GitHub Issues](https://github.com/adakite/AvaVistA-preview/issues), including your operating system, GPU, AvaVistA version and simulation engine.

Package checksums, third-party notices and release information are available alongside the downloads.

---

**AvaVistA Studio**

Developed by Antoine Lucas — IPGP · CNRS

[geophysx.edu.eu.org](https://geophysx.edu.eu.org)
