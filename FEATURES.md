# Solver capability matrix

This matrix describes the qualified baseline, not a guarantee for every file produced by a named solver. Availability depends on the output profile, required metadata, valid units, spatial registration and time quality. An absent quantity is unavailable, not zero.

| Solver family | Native input and representations | Quantities and diagnostics | Important limits |
|---|---|---|---|
| **SHALTOP** | Native binary grids and saved time axes; terrain, native scalar fields, reconstructed flow surface and reconstructed display particles. | Qualified thickness/velocity fields; volume and mass under the documented geometry and density assumptions; centre of mass, momentum, kinetic energy and derived kinematics; Research intensity, cumulative intensity, arrival and exposure indicators; virtual gauges and time series. | Reconstructed particles are not tracked material points. Normal and vertical thickness differ. Some time axes are estimated. Force-like momentum derivatives are proxies and do not by themselves establish external or basal forces. |
| **MATTER** | Native MPM material points; declared static objects/meshes where metadata is present. | Physical mass-weighted centre of mass when point masses are qualified; available velocity, momentum and kinetic-energy diagnostics; current volume only when deformation data support it; declared native force series. | Glyph size is visual only. Geometric centroid and mass-weighted centre of mass are distinct. Object/force associations require declarations; no force association is inferred from proximity. |
| **r.avaflow** | Qualified native ASCII raster fields and run summaries, including supported multiphase profiles; raster field/surface views. | Phase-specific volume and mass, and horizontal centre of mass where the vertical-height convention, phase density and spatial support are qualified. | Phase and total fields are not interchangeable. No synthetic particles, evolving bed, vertical centre of mass or momentum are inferred from incomplete fields. Static, final and maximum products are not instantaneous time series. |
| **AvaFrame** | Qualified raster products and exported numeric NPZ particle data; raster and particle representations retain independent axes. | Particle mass, centre of mass, momentum and kinetic energy from exported physical quantities; qualified raster-field inspection. | Native pickle data are not executed. Particle integration uses exported masses and positions/velocities, not glyph size or inferred volume. Raster and particle times are not silently synchronized. |
| **Landslide-HySEA** | Qualified NetCDF spatial grids, bathymetry, free-water elevation and gauge time series; native fields and compatible bed/water scene layers. | Native field probing and supplied time-series display; hydrodynamic quantities only where the reference level, signs, datum and units are qualified. | Surface elevation does not establish slide mass or volume. No slide velocity or mass diagnostic is inferred from ambiguous fields. Layer registration and time compatibility are required. |

## Common interpretation rules

- **Centre-of-mass velocity** is the derivative of the centre-of-mass trajectory, `dG/dt`. **Mass-weighted material velocity** is `P/M`. They need not be equal for systems with mass flux.
- The derivative `dP/dt` is a change in momentum, not automatically a measured external force or basal reaction.
- Raw finite-time derivatives and optional locally fitted derivatives are separate results. Irregular saved time intervals are accounted for; invalid or estimated time data are identified.
- Volume and mass depend on solver-specific geometry, density, phase and metadata. No universal cross-solver normalization is assumed.
- Display interpolation, camera projection, vertical exaggeration, lighting and glyph sizing affect presentation only. Native input data are not rewritten.
- Research aggregates currently target qualified SHALTOP native grids. They do not constitute regulatory hazard or risk products.

For calculation definitions, equations, assumptions and solver references, see the [user guide](docs/USER_GUIDE.md) and the offline Help included with the application.
