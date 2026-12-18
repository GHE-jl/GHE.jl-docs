# Ecosystem

GHE.jl is built as a set of single-responsibility packages that compose. This page explains
what each one contains, how they depend on one another, and the shared conventions that let them
interoperate cleanly.

## The dependency graph

```
GroundHeatExchangerANN.jl    GroundResponse.jl    BoreholeResistance.jl
            │                        │             │              │
            │                        │             │              ↓
            │                        │             │        GroundHeatExchangerTRCM.jl
            │                        │             │                     ┊
            └────────────────────────┼─────────────┘                     ┊ package extension
                                     ↓                                   ┊
                          GroundHeatExchanger.jl ←┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┘
                                     |
        ────────────────────────────────────────────────────────────────
        |                           |                                   |
ThermalResponseTest.jl    GroundHeatExchangerSizing.jl    GroundSourceHeatPumpDesign.jl
        ↓
ThermalResponseDeconvolution.jl
```

`GroundResponse.jl`, `BoreholeResistance.jl` and `GroundHeatExchangerANN.jl` are independent
leaves, none depends on another. `GroundHeatExchangerTRCM.jl` depends on
`BoreholeResistance.jl` only. `GroundHeatExchanger.jl` depends on the three leaves and
**re-exports their full public API**, so downstream code only needs to import the assembly package.
It joins the TRCM through a package extension, loaded after
`using GroundHeatExchangerTRCM`.

## The packages

### BoreholeResistance.jl

The *inside-the-borehole* layer. It computes the steady-state thermal resistances along the path
from the circulating fluid to the borehole wall:

- temperature-dependent **fluid properties** (`fluid_property`, for water and antifreeze mixtures
  via CoolProp);
- the **fluid convective resistance** via the Gnielinski correlation
  (`Reynolds`, `Prandtl`, `Nusselt`, friction factors, `resistance_fluid`);
- the **pipe wall conductive resistance** (`resistance_pipe`);
- the **borehole / grout resistance** and **internal resistance** via the zeroth- and first-order
  **multipole method** (`resistance_borehole_multipole`, `resistance_total_internal_multipole`);
- the **effective borehole resistance** ``R_b^*`` that corrects for axial thermal short-circuiting
  (`resistance_ULoop_effective`).

Single and double U-tube configurations are supported. → [Documentation](https://GHE-jl.github.io/BoreholeResistance.jl)

### GroundResponse.jl

The *outside-the-borehole* layer. It evaluates analytical ground thermal response functions
(*g*-functions) and the response arrays of borehole fields:

- five models — infinite line source (`ils`/`ILSModel`), infinite cylindrical source
  (`ics`/`ICSModel`), finite line source (`fls`/`FLSModel`), and the moving variants for
  groundwater advection (`mils`/`MILSModel`, `mfls`/`MFLSModel`);
- the pairwise **response arrays** of a borehole field (`gmatrix`), per borehole or per borehole
  segment;
- a family of **borefield layout** generators (`borefield`, `borefield_rectangle`, …).

It is designed as a computational backbone: it returns uninterpolated responses at arbitrary times
and radii, leaving the spatial superposition, sampling and system modelling to
`GroundHeatExchanger.jl`.
→ [Documentation](https://GHE-jl.github.io/GroundResponse.jl)

### GroundHeatExchangerANN.jl

The *short-term* layer for single U-tube boreholes. It evaluates trained artificial neural networks
that emulate the short-term response of the thermal resistance and capacity model, and yield the
dimensionless g-function of the borehole outlet fluid temperature up to the network horizon:

- two networks, `PublishedANN` (Pasquier, Zarrella & Labib, 2018; 7 days) and `DeepANN` (Pasquier
  & Marcotte, 2020; 21 days, wider validity ranges);
- `ann_nodes`, the network on its native time nodes, and `ann`, interpolated onto any requested
  time by PCHIP.

It depends only on [PCHIPInterpolation.jl](https://github.com/gerlero/PCHIPInterpolation.jl), and
its networks are the default short-term model of `GroundHeatExchanger.jl`'s
`outlet_gfunction`.
→ [Documentation](https://GHE-jl.github.io/GroundHeatExchangerANN.jl)

### GroundHeatExchangerTRCM.jl

The *transient borehole* layer. Its quasi-3D thermal resistance and capacity models (TRCM) give the
outlet g-function of a ground heat exchanger, accounting for the fluid transit, the thermal
capacity of the fluid, pipes and grout, and the thermal short-circuit along the depth:

- single U-tube, double U-tube, coaxial and standing column well cross-sections (`SingleUTube`,
  `DoubleUTube`, `Coaxial`, `StandingColumn`), optionally with a steel `Casing`, that reproduce the
  steady-state resistances of `BoreholeResistance.jl` exactly;
- `trcm`, the outlet g-function from seconds to months, or to decades with vertical
  conduction in the ground (buried depth `D`);
- `trcm_pairs`, the single-borehole and borehole-to-borehole outlet response functions (Rose et
  al., 2026).

`GroundHeatExchanger.jl` joins it to the long-term ground models through the extension method of
`outlet_gfunction`.
→ [Documentation](https://GHE-jl.github.io/GroundHeatExchangerTRCM.jl)

### GroundHeatExchanger.jl

The *assembly* layer. It ties resistance, ground response and the short-term models together over
a time-varying load:

- **spatial superposition** of the borehole responses into the borefield *g*-function
  (`gfunction`, `bc_I`, `bc_II`, `bc_III`, and `bc_IV` for parallel single U-tubes fed at the
  same inlet fluid temperature);
- **temporal superposition** via FFT convolution, stationary (`convolution`) and non-stationary
  (`convolution_ns`) for time-varying operating conditions;
- **fluid-temperature simulation** — mean (`fluid_temperature`), outlet (`outlet_temperature`) and
  inlet (`inlet_temperature`);
- **g-function interpolation** (`gfunction` with PCHIP) that makes long
  hourly simulations tractable;
- the **outlet g-function** (`outlet_gfunction`), joining a short-term ANN of
  `GroundHeatExchangerANN.jl` or, through the package extension, the TRCM to a long-term ground
  model;
- utilities — a synthetic annual load (`ground_load_profile`) and pipe head loss
  (`head_loss_Darcy_Weisbach`).

→ [Documentation](https://GHE-jl.github.io/GroundHeatExchanger.jl)

### GroundHeatExchangerSizing.jl

The *sizing* layer. Given ground thermal loads, it finds the borehole length that keeps the
heat-pump fluid temperature within its operating limits, at three levels of load-resolution detail
(L2 three-pulse, L3 monthly, L4 hourly):

- the **alternative ASHRAE sizing equation** (Ahmadfard & Bernier, 2018, 2019), which removes the
  temperature-penalty term by evaluating the finite-line-source *g*-function for the actual
  borefield directly, solved by fixed-point iteration;
- **borehole-outlet g-function sizing** (Dion & Pasquier, 2025), which replaces the
  borehole-wall *g*-function with a dimensionless g-function defined at the borehole outlet,
  solved by a bounded one-dimensional optimisation ([Optim.jl](https://github.com/JuliaNLSolvers/Optim.jl)'s `Brent` method).

It builds on `GroundHeatExchanger.jl` (and therefore transitively on `GroundResponse.jl` and
`BoreholeResistance.jl`) and sizes on **ground** loads. Converting a building load to a ground load
through the heat pump's COP is the job of `GroundSourceHeatPumpDesign.jl`'s `ground_load`; the
sizing package only carries a simple helper, `Q_COP`, for average heating and cooling COPs.

→ [Documentation](https://GHE-jl.github.io/GroundHeatExchangerSizing.jl)

### ThermalResponseTest.jl

The *interpretation* layer, working in the opposite direction from the packages above: instead of
predicting fluid temperature from known ground properties, it infers the ground thermal
conductivity ``k_s``, the effective borehole resistance ``R_b^*``, and (with the moving ground
models) the groundwater Darcy velocity ``v_D``, from a measured thermal response test (TRT) log.
Two complementary interpretation families are provided:

- **first-order approximation (FOA)** — fast closed-form regressions built on the infinite line
  source (Pasquier, 2018), with heating and recovery variants using either the temperature itself
  or its time derivative;
- **model inversion** — bounded least-squares fitting of a full ground-response model (any of the
  `GroundResponse.jl` models, static or moving) to the entire measured signal, using
  [Optimization.jl](https://github.com/SciML/Optimization.jl).

It depends on `GroundHeatExchanger.jl` for the `GroundResponse.jl` ground models, the
`gfunction` spatial superposition and the `convolution` temporal-superposition routine that
both the model inversions and the package's synthetic-TRT tests are built on.

→ [Documentation](https://GHE-jl.github.io/ThermalResponseTest.jl)

### ThermalResponseDeconvolution.jl

The *model-free interpretation* layer, downstream of a thermal response test (TRT) or ground
source heat pump (GSHP) operating record in the same way as `ThermalResponseTest.jl`, but without
fitting a physical ground model. Given paired inlet/outlet fluid temperature and heat-load data at
a constant time step, it recovers the experimental borehole outlet g-function itself, by solving
a constrained multi-objective optimization problem:

- a **non-circular FFT convolution** (`convolution`) between a load and an outlet g-function, used
  both to build the deconvolution inputs and to validate a recovered outlet g-function;
- **deconvolution** (`deconvolution`) of the outlet g-function from measured temperature and load,
  posed as a weighted temperature-misfit plus first-/second-derivative regularization, solved with
  [Optimization.jl](https://github.com/SciML/Optimization.jl) via NLopt's SLSQP algorithm;
- a reduced, log-spaced **node parameterization** of the outlet g-function (`set_nodes`) that keeps
  the optimization tractable on long records, interpolated with
  [PCHIPInterpolation.jl](https://github.com/gerlero/PCHIPInterpolation.jl);
- a small **root-mean-square** helper (`rms`) used throughout for reporting fit residuals.

`ThermalResponseDeconvolution.jl` is not a Julia package dependency of `GroundHeatExchanger.jl`
(or vice versa): its `[deps]` lists neither `GroundHeatExchanger.jl`, `BoreholeResistance.jl` nor
`GroundResponse.jl`. The relationship in the diagram above is conceptual and data-flow only: it
consumes the same `T_in`/`T_out`/load data shape that a TRT or a GSHP produces, and its
`convolution` independently reimplements the same non-circular FFT convolution as
`GroundHeatExchanger.jl`'s internal `convolutionf`, so the two packages can validate against one
another without either depending on the other.

→ [Documentation](https://GHE-jl.github.io/ThermalResponseDeconvolution.jl)

### GroundSourceHeatPumpDesign.jl

The *heat pump* layer, a standalone sibling of `GroundHeatExchangerSizing.jl` and
`ThermalResponseTest.jl` rather than a package built on top of them, it does not depend on either.
It provides heat pump performance interpolation (`heat_pump_performance`, 1D/2D on
source/load entering fluid temperature), building-to-ground load conversion
(`ground_load`), and the simulation of a GSHP system (`gshp_simulation`) with heat pump staging,
part-load degradation, non-stationary flow and source-side mitigation, with its reporting
(`report_gshp_simulation`).

→ [Documentation](https://GHE-jl.github.io/GroundSourceHeatPumpDesign.jl)

## Shared conventions

The packages agree on units and notation so values pass between them without surprises:

| Symbol | Meaning | Unit |
|---|---|---|
| ``R_b^*`` | Effective borehole resistance | m·K/W |
| ``g`` | Ground thermal response | °C·m/W |
| ``q`` / ``Q`` | Heat load per unit length / total | W/m, W |
| ``k_s`` / ``C_s`` | Ground conductivity / volumetric heat capacity | W/m·K, J/m³·K |
| ``T_f, T_{in}, T_{out}`` | Mean / inlet / outlet fluid temperature | °C |

!!! warning "The heat-capacity boundary"
    `BoreholeResistance.jl` works with the **mass-specific** heat ``c_f`` [J/kg·K] (and density
    ``\rho_f`` separately), while the inlet/outlet routines in `GroundHeatExchanger.jl` need the
    **volumetric** specific heat ``C_f = c_f\,\rho_f`` [J/m³·K]. Convert explicitly —
    `Cf = cf * ρf`, with `cf, ρf` from `fluid_property(T, :water)` — when crossing that boundary.
    Each package's documentation flags this at the relevant functions.

## Extensibility

`GroundResponse.jl` exposes `AbstractGroundModel` as an extension point: subtype it and add one
`gmatrix` method returning the pairwise response array, and a new ground model becomes usable by
`GroundHeatExchanger.jl`'s spatial superposition (`bc_I`, `bc_II`, `gfunction`) and
simulation, without changes to either package.
