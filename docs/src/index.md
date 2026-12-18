# GHE.jl

These docs follow the latest release on main.

*A composable Julia ecosystem for modelling vertical ground heat exchangers, from borehole
thermal resistance to ground response to full fluid-temperature simulation.*

GHE.jl is a family of small, focused Julia packages for the thermal analysis of
**ground-source heat pump** systems. Each package solves one physical layer of the problem and is
useful on its own; together they form an end-to-end simulation pipeline. The packages share
conventions and re-export one another, so you can reach for exactly the layer you need.

```@raw html
<table>
  <thead><tr><th>Package</th><th>What it does</th><th>Docs</th></tr></thead>
  <tbody>
  <tr>
    <td><b>BoreholeResistance.jl</b></td>
    <td>Fluid properties (water and antifreeze mixtures, via CoolProp) and the fluid-to-ground
        thermal resistance network inside the borehole (multipole method, fluid convection, pipe
        conduction, effective resistance).</td>
    <td><a href="https://GHE-jl.github.io/BoreholeResistance.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/BoreholeResistance.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundResponse.jl</b></td>
    <td>Analytical ground thermal response (<i>g</i>-functions): ILS, ICS, FLS and the moving
        (groundwater-advection) variants, plus borefield response arrays and layouts.</td>
    <td><a href="https://GHE-jl.github.io/GroundResponse.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundResponse.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundHeatExchangerANN.jl</b></td>
    <td>Short-term outlet g-function of a single U-tube borehole from trained artificial
        neural networks.</td>
    <td><a href="https://GHE-jl.github.io/GroundHeatExchangerANN.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundHeatExchangerANN.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundHeatExchangerTRCM.jl</b></td>
    <td>Quasi-3D thermal resistance and capacity models (TRCM): outlet g-function of single
        and double U-tube, coaxial and standing column well exchangers, from seconds to
        decades.</td>
    <td><a href="https://GHE-jl.github.io/GroundHeatExchangerTRCM.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundHeatExchangerTRCM.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundHeatExchanger.jl</b></td>
    <td>The assembly layer: spatial superposition (BC-I to BC-IV), temporal superposition (FFT
        convolution), mean / inlet / outlet fluid-temperature simulation and outlet
        g-function. Depends on and re-exports BoreholeResistance.jl, GroundResponse.jl and
        GroundHeatExchangerANN.jl; joins the TRCM through a package extension.</td>
    <td><a href="https://GHE-jl.github.io/GroundHeatExchanger.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundHeatExchanger.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundHeatExchangerSizing.jl</b></td>
    <td>Sizing layer: borehole length from ground thermal loads, via the alternative ASHRAE
        equation or borehole-outlet g-function sizing, at three load-resolution levels.</td>
    <td><a href="https://GHE-jl.github.io/GroundHeatExchangerSizing.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundHeatExchangerSizing.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>ThermalResponseTest.jl</b></td>
    <td>Interpretation layer: infers ground conductivity and effective borehole resistance from a
        measured thermal response test, via first-order approximation or full model inversion.</td>
    <td><a href="https://GHE-jl.github.io/ThermalResponseTest.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/ThermalResponseTest.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>ThermalResponseDeconvolution.jl</b></td>
    <td>Model-free interpretation layer: recovers an experimental borehole outlet g-function
        directly from paired fluid-temperature and heat-load data by constrained, regularized
        deconvolution, without assuming a ground model.</td>
    <td><a href="https://GHE-jl.github.io/ThermalResponseDeconvolution.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/ThermalResponseDeconvolution.jl">repo</a></td>
  </tr>
  <tr>
    <td><b>GroundSourceHeatPumpDesign.jl</b></td>
    <td>Heat pump layer: performance interpolation, building-to-ground load conversion and GSHP
        system simulation (staging, non-stationary flow, source-side mitigation). A sibling of the
        sizing and interpretation packages, not built on top of them.</td>
    <td><a href="https://GHE-jl.github.io/GroundSourceHeatPumpDesign.jl">docs</a> ·
        <a href="https://github.com/GHE-jl/GroundSourceHeatPumpDesign.jl">repo</a></td>
  </tr>
  </tbody>
</table>
```

See [Ecosystem](ecosystem.md) for `GroundSourceHeatPumpDesign.jl`'s current scope.

## How the pieces fit

A vertical ground heat exchanger simulation decomposes into three physically distinct layers, one
per package, with an optional short-term borehole layer:

```
        BoreholeResistance.jl                 GroundResponse.jl
   fluid → borehole-wall resistance        borehole-wall → ground response
          (steady-state R_b*)          (transient g-function, borefield arrays)
                    ↘                                  ↙
                          GroundHeatExchanger.jl
              load history  →  fluid / inlet / outlet temperatures
        (spatial superposition, temporal superposition by FFT convolution)
                                    ↑
       GroundHeatExchangerANN.jl · GroundHeatExchangerTRCM.jl
                   (short-term outlet g-function)
```

- **BoreholeResistance.jl** answers *how large is the temperature drop across the grout and pipes?*
- **GroundResponse.jl** answers *how does the surrounding ground warm up under a unit load?*
- **GroundHeatExchanger.jl** superimposes the borehole responses over the field, convolves a
  time-varying load with the resulting g-function and adds the resistance drop to produce the fluid
  temperatures an engineer actually designs against.
- **GroundHeatExchangerANN.jl** and **GroundHeatExchangerTRCM.jl** answer *how does the
  outlet temperature respond in the first hours and days, when the fluid transit and the thermal
  capacity of the borehole matter?*

Because `GroundHeatExchanger.jl` re-exports BoreholeResistance.jl, GroundResponse.jl and
GroundHeatExchangerANN.jl, a single `using GroundHeatExchanger` gives you the entire stack; the TRCM
joins it after `using GroundHeatExchangerTRCM`.

## A quick example

```julia
using GroundHeatExchanger          # pulls in BoreholeResistance, GroundResponse, GroundHeatExchangerANN

H, D, rb, s, ro, ri = 150.0, 2.0, 0.08, 0.05, 0.022, 0.017
ks, Cs, kg, kp = 3.0, 2.11e6, 1.6, 0.4
T0, V = 10.0, 30/6e4
t = collect(3600.0:3600:3600*24*365)              # 1 year, hourly

kf, cf, ρf, μf = fluid_property(T0, :water)
Cf = cf * ρf

Rb = resistance_ULoop_effective(V, H, s, rb, ro, ri, ks, kg, kp, kf, cf, ρf, μf)
model = FLSModel(H, D, ks, Cs)
Q = ground_load_profile(t ./ 3600)

Tf = fluid_temperature(t, Q ./ H, model, rb, T0, Rb)
Tout = outlet_temperature(Tf, Q, V, Cf)
Tin  = inlet_temperature(Tf, Q, V, Cf)
```

## Where to next

- **[Ecosystem](ecosystem.md)** — a closer look at each package and how they interoperate.
- **[Comparison to other tools](comparison.md)** — how GHE.jl relates to pygfunction, GHEtool,
  GHEDesigner, GSHPsDesigner, and other open-source alternatives.
- **[Getting started](@ref)** — installing the packages and running a first simulation.
- Jump straight into a package's own manual:
  [BoreholeResistance.jl](https://GHE-jl.github.io/BoreholeResistance.jl) ·
  [GroundResponse.jl](https://GHE-jl.github.io/GroundResponse.jl) ·
  [GroundHeatExchangerANN.jl](https://GHE-jl.github.io/GroundHeatExchangerANN.jl) ·
  [GroundHeatExchangerTRCM.jl](https://GHE-jl.github.io/GroundHeatExchangerTRCM.jl) ·
  [GroundHeatExchanger.jl](https://GHE-jl.github.io/GroundHeatExchanger.jl) ·
  [GroundHeatExchangerSizing.jl](https://GHE-jl.github.io/GroundHeatExchangerSizing.jl) ·
  [ThermalResponseTest.jl](https://GHE-jl.github.io/ThermalResponseTest.jl) ·
  [ThermalResponseDeconvolution.jl](https://GHE-jl.github.io/ThermalResponseDeconvolution.jl).

!!! note "Project status"
    These packages are under active development. All of them are registered in the Julia General
    registry (`Pkg.add("PackageName")` works for each), see [Getting started](@ref).
