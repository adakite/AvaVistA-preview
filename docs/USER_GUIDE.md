# AvaVistA Studio user guide

**Technology Preview II — `v0.4.0-beta.1-dev.5f.2`**

AvaVistA Studio reads simulation outputs for scientific exploration and analysis. It is not a numerical solver. This guide describes general workflows; the available fields and analyses depend on solver family and input profile. See [FEATURES.md](../FEATURES.md) for the capability matrix and [INSTALLATION.md](../INSTALLATION.md) for platform details.

## Open a simulation

Open a supported directory or archive and, when offered, select a case from the Simulation Catalogue. Inspect the selected model, spatial support, units, field name and saved time axis before interpreting a view. A valid archive is not necessarily a valid solver output. Mixed solver runs are not silently combined.

Use the timeline to inspect saved frames. Playback and seeking do not imply interpolation between native times. If timestamps are estimated, treat them as estimates; exported results preserve time-quality information and warn accordingly.

## Explore scenes

Use Scene Layers to select supported representations and, for compatible Landslide-HySEA outputs, inspect bed and free-water surfaces. Select perspective or orthographic projection as appropriate. Native probing reports values from the supported data representation, not a claim that the rendered pixel is a physical measurement.

Eight palettes are available in this baseline: Magma, Inferno, Ice, Plasma, Viridis, Cividis, Blue–White–Red and an IDL-style legacy palette. Compare values with clear units and color limits. Lighting, opacity, interpolation, terrain appearance, vertical exaggeration and glyph size are display controls; they do not modify native simulation values.

SHALTOP reconstructed particles are distributed display samples, not native material points or tracked trajectories. A reconstructed flow surface and a thickness-based display proxy are not interchangeable with native geometry or volume integration.

## Instruments and time series

Where supported, place virtual gauges on the scene and extract selected quantities. Sampling may use the nearest native grid centre, which can differ from the requested or rendered location. The application preserves the sampled position and native quantity semantics. Different native time axes are not silently synchronized. Export available series and their provenance for analysis.

## Diagnostics and physical interpretation

Diagnostics use solver-specific native supports and qualified metadata. Mass and volume require valid geometries and densities; kinetic energy and momentum require physical masses and velocities. A displayed scalar or field maximum does not automatically define a time series.

For a material system, the centre of mass is `G = sum(m r) / M`, material velocity is `P/M`, and kinetic energy is `sum(m |v|^2)/2`. The velocity of the centre-of-mass trajectory is `dG/dt`; it can differ from `P/M` when mass enters or leaves the analysed system. Likewise, `dP/dt` is a momentum derivative, not by itself a measured external force or basal reaction.

Derivatives use saved samples and account for irregular known time intervals. Raw and optionally fitted derivatives are separate. Insufficient samples, unavailable inputs and invalid time data are not replaced with zeros. Consult the per-model rows in [FEATURES.md](../FEATURES.md) before comparing diagnostics.

## SHALTOP Research

Research indicators are computed on the native SHALTOP grid. Available aggregates include maximum thickness and velocity, dynamic intensity, cumulative intensity, first observed arrival and exposure duration. Instantaneous products are formed before temporal aggregation; missing intervals are not silently bridged. Arrival is the first saved sample above the configured wet threshold, not an interpolated crossing. Exposure can be truncated by the saved simulation interval.

Research maps are plan views draped on terrain; intensity and arrival are not terrain elevations. They describe computed indicators and are not regulatory hazard or risk classifications. Missing cells remain distinct from zeros. Estimated timestamps are marked and exported with provenance.

## Scientific reports

The Report Builder composes a PDF from results already computed in AvaVistA Studio. Select available diagnostics, instruments, native-force series and Research maps. Depending on available results, the report can include numeric data, spatial maps, vector plots, references, source identity, generation time, software version, warnings and scene settings.

Report generation does not run analyses. Missing or stale results remain unavailable. A generated report is not a substitute for preserving the original simulation source and the inputs needed to reproduce diagnostics.

## Help, citations and reproducibility

The application includes offline scientific Help with physical definitions, calculation methods, assumptions and references. Cite the specific AvaVistA version used and identify the solver and output profile. Retain the original simulation source, record analysis settings and note whether time axes or physical inputs were estimated or qualified. See [CITATION.cff](../CITATION.cff).
