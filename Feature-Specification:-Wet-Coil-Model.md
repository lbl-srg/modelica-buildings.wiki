# Feature Specification: Wet Coil Model

|              |                          |
| ------------ | ------------------------ |
| **Author**   | Big Ladder Software LLC  |
| **Revision** | 1.0 (2017-01-18; 16:20)  |
| **Author**   | Michael Wetter (reviewed)|
| **Revision** | 1.1 (2017-01-19; 11:00)  |

## Table of Contents

- [Summary](#1-summary)
- [Rationale](#2-rationale)
- [Overview of Proposed Model](#3-overview-of-proposed-model)
    - [Implementation Strategy](#31-implementation-strategy)
    - [Determining Coil Surface States](#32-detrmining-coil-surface-states-all-wet-all-dry-partially-drypartially-wet)
    - [Testing and Validation Strategy](#33-testing-and-validation-strategy)
- [Questions](#4-questions)
- [Discussion](#5-discussion)
- [Actual Implementation](#6-actual-implementation)
- [References](#7-references)

## 1. Summary

This feature specification describes the proposed implementation and design of a new coil heat exchanger model capable of simulating moisture condensation while also performing faster than the existing `Buildings.Fluid.HeatExchangers.WetCoilCounterFlow` model. The model will be based on an effectiveness-NTU relation following the derivation in [Elmahdy and Mitalas 1977](#elmahdy-and-mitalas-1977) and, specifically, following a similar model based on the same technical paper [offered within EnergyPlus](http://bigladdersoftware.com/epx/docs/8-6/engineering-reference/coils.html#chilled-water-based-air-cooling-coil).

## 2. Rationale

Effectiveness-NTU relations are performant while also allowing for handling of moisture. Furthermore, so long as the effectiveness-NTU relationships exist, it is fairly easy to support multiple coil configurations such as those listed in `Buildings.Fluid.Types.HeatExchangerConfiguration`. An effectiveness-NTU model that supports moisture is currently successfully [used by EnergyPlus](http://bigladdersoftware.com/epx/docs/8-6/engineering-reference/coils.html#chilled-water-based-air-cooling-coil) as a cooling coil. The code that implements the EnergyPlus model can be found [here](https://github.com/NREL/EnergyPlus/blob/develop/src/EnergyPlus/WaterCoils.cc) and [here](https://github.com/NREL/EnergyPlus/blob/develop/src/EnergyPlus/WaterCoils.hh). The model is said to provide "good prediction of the air and water outlet conditions without requiring ... detailed geometric input" \[EnergyPlus Engineering Reference 8.6\].

## 3. Overview of Proposed Model

This overview is largely based on experience from the EnergyPlus implementation of the proposed model and review of the existing literature, especially [Elmahdy and Mitalas 1977](#elmahdy-and-mitalas-1977), which is referenced by the EnergyPlus implementation.

The model supports two configurations: cross-flow and counter-flow. The model calculates the UA values required for a dry, wet, and partially wet/partially dry coil. Specifically, the EnergyPlus implementation can operate in one of two modes:

- a "simple analysis" mode where the coil is seen as either entirely wet with condensation or entirely dry
- a "detailed analysis" mode where the coil is simulated as partially wet and partially dry (requiring iteration to determine where the transition occurs)

Of particular note: the simple analysis mode will switch between "all-wet" and "all-dry" only, causing a possible "sudden jump" in the predicted heat transfer of the coil. The detailed analysis mode should allow for more of a transition between "all-wet" and "all-dry" characteristics that is once continuously differentiable. 

> mwetter: Added that equations need to be once continuous differentiable, see also https://github.com/lbl-srg/modelica-buildings/wiki/Style-Guide#equations-and-algorithms

Unfortunately, however, the EnergyPlus implementation calls out "detailed analysis" mode as being "significantly slower than the simple model".

Because iteration will degrade performance, we would like to investigate whether a model equivalent to the "simple analysis" mode might be sufficient and/or whether we can get good performance using the "detailed analysis" approach. Specifically, in Modelica, we have to flexibility to chain multiple simple-analysis models together to recapture some of what the detailed analysis version does (at the cost of more equations to compute). A parent class chaining the discrete models together could be created similar to the approach used in the `Buildings.Fluid.HeatExchangers.WetCoilDiscretized` and `Buildings.Fluid.HeatExchangers.WetCoilCounterFlow` models where each element would be a simple "all wet" or "all dry" coil model.

> mwetter: This would introduce state events, and would also require an implementation with hysteresis (to avoid
  oscillatory behavior. We should make the model C1. Being C1, I don't see a benefit of having multiple
  elements.

 This would alleviate the need for determination of the exact location of the wet/dry transition point: each element would be either "all wet" or "all dry". In contrast, the "detailed analysis" path would not require discretization but may require iteration when the coil cannot be determined to be all dry or all wet. Further discussion of these modeling modes as related to testing can be found in the [testing and validation section](#testing-and-validation-strategy).

We assume that fluid one is a liquid (nominally, water) and fluid two (nominally, air) is a gas containing water although we won't make any further assumptions beyond that to preserve the generality of the model and fluid media the end-user desires to simulate. The heat transfer from fluid 1 to the coil is sometimes termed *internal* in the literature and similarly the heat transfer from fluid 2 to the coil is termed *external*. Fin resistance is sometimes treated as part of the fluid 2 (i.e., "air-side") resistance.

At the highest level, we can reuse classes in the `Buildings` library to arrive at the following potential implementation:

![Model Overview](http://bigladdersoftware.com/download/modelica-buildings-wiki/model-overview.png)

> mwetter: It would be more efficient to extend `Humidifier_u` and make a `HeaterCoolerHumidier_u` that 
  also takes `Q_flow` as an input. This way, we can avoid one control volume.
  Furthermore, if fluid 2 is configured to be dynamic, it would not be clear whether mass should be
  in the `heatToFluid2` or `hum2`.

This model is a skeleton extending `Buildings.Fluid.Interfaces.StaticFourPortHeatMassExchanger` and composing two instances of `Buildings.Fluid.HeatExchangers.HeaterCooler_u` to transfer heat and one instance of `Buildings.Fluid.MassExchangers.Humidifier_u` to transfer moisture from fluid 2 as condenstate. Our task is then to come up with the relationships for the heat to transfer between the fluids and the condensate flow (if any).

> mwetter: The base class should be `FourPortHeatMassExchanger` rather than
 `StaticFourPortHeatMassExchanger` as the latter already implements the conservation equations.

A high-level pseudo-code of the model structure appears below where the models for `calcHeatTransfer` and `calcCondensate` is where all the work occurs:

```modelica
model WetEffectivenessNTU
  "Heat exchanger using effectiveness-NTU including moisture condensation"
  extends Fluid.Interfaces.FourPortHeatMassExchanger(show_T=false);
  import Blocks=Modelica.Blocks;

  HeaterCooler_u heatToFluid1;
  HeaterCooler_u heatToFluid2;
  MassExchangers.Humidifier_u hum2;
  ??? calcHeatTransfer(...);
  ??? calcCondensate(...);
  Blocks.Math.Gain gain(k=-1)

equation
  // ...
  // connect(...);
  // ...
end WetEffectivenessNTU;
```
> mwetter: Don't use `import ...` as this makes refactoring harder. Also, please use 3 letters (where
  reasonable) with camel case notation.
  See also http://simulationresearch.lbl.gov/modelica/releases/latest/help/Buildings_UsersGuide.html#Buildings.UsersGuide.Conventions

These two models (`calcHeatTransfer` and `calcCondensate`) could, in fact, be contained in just one calculation block. The functionality that occurs within each block can be summarized at the high-level as follows based on the EnergyPlus model:

- initial calculation:
    - determine the coil surface state at design conditions: "all-wet", "all-dry", or (if "detailed analysis") "partially-wet/partially-dry"
    - calculate design-level values from user-inputs for design condition (calculation of required parameters at simulation start)
- for each time-step:
    - determine the coil surface state at current time: "all-wet", "all-dry", or (if "detailed analysis") "partially-wet/partially-dry"
    - calculate the coil heat transfer based on effectiveness-NTU method and calculate condensate flow if all or partially wet (otherwise condensate flow is 0)

The high-level physical equations driving our process are as follows:

```modelica
  ...
  import SI=Modelica.SIunits;

// mwetter: Commented because the base class already declares Q1_flow and Q2_flow.
// Modelica.SIunits.HeatFlowRate Q1_flow
//    "Heat flowing into fluid 1";
// Modelica.SIunits.HeatFlowRate Q2_flow
//    "Heat flowing into fluid 2";
  Modelica.SIunits.HeatFlowRate Q_coil
    "Heat flow in the coil (sign convention assumes cooling fluid 1 cools fluid 2)";
  Modelica.SIunits.Efficiency eps(max=1) = 0.8
    "Effectiveness";
equation
  // From definition and sign convention
  Q_coil = Qflow1
    "Assuming a cooling convention";
  // From physics
  Qflow1 + Qflow2 = 0
    "Assume no heat stored and no heat lost to the surrounding environment";
  // From effectiveness-NTU relations
  Q_coil = effect * Q_max
    "Definition of effectiveness";
  Q_max = C

  // For sensible
  Qflow1 = massFlow1 * Cp1 * (T1b - T1a)
    "Heat transferred into fluid 1 with fluid flowing from port a to port b";

  // mwetter: This violates the first law: Q2_flow need to be based on enthalpy if Q1_flow + Q2_flow = 0.
  //          Also, I assume you will be using the stream functions.
  Qflow2 = massFlow2 * Cp2 * (T2b - T2a)
    "Heat transferred into fluid 2 with fluid flowing from port a to port b";
  // For sensible+latent
```

Heat transfer in the model is based on enthalpy when dealing with moisture rather than temperature so as to model latent effects. This requires the use of enthalpy-based heat transfer coefficients. The relationship between UA based on temperature and UA based on enthalpy is:

```modelica
UA_h = UA / Cp;
```

where

- `UA` is the conventional heat transfer coefficient
- `Cp` is the specific heat of the air

### 3.1 Implementation Strategy

Two `Buildings.Fluid.HeatExchangers.HeaterCooler_u` objects and a `Buildings.Fluid.MassExchangers.Humidifier_u` could be used directly or as examples to build upon to demonstrate adding/removing heat and adding/removing moisture to/from the fluid streams. The new object would then only need to determine the heat values and the moisture values.

Our approach has been to:

1. Read through the EnergyPlus documentation and implementation code related to their cooling coil model in detail, extracting the relevant pieces
2. Read through and extract equations from the primary literature source for the EnergyPlus model, [Elmahdy and Mitalas 1977](#elmahdy-and-mitalas-1977)
3. Sort, organize, simplify and consolidate the above into a Modelica class framework for this task

Step 3 above represents the bulk of the work in implementing the specified model. In this feature specification, we try to show enough to allow review of general direction.

Based on preliminary discussions with Michael Wetter of LBNL, we intend to:

- build graphical models where possible as these are easier to understand and review
- create a base-class for effectiveness-NTU based on enthalpy. If possible, we will separate out the moisture-specific information so as to allow `Buildings.Fluid.HeatExchangers.DryEffectivenessNTU` to be refactored with it.

We plan to extend the following base classes:

- `Buildings.Fluid.Interfaces.FourPortHeatMassExchanger`

> mwetter: Changed from `StaticFourPortHeatMassExchanger` to `FourPortHeatMassExchanger`

And compose the following classes:

- `Buildings.Fluid.HeatExchangers.HeaterCooler_u` to transfer heat from fluid 1 (the "water") to/from fluid 2 (the "air")
- `Buildings.Fluid.MassExchangers.Humidifier_u` to humidify/dehumidify fluid 2 (the "air")

> mwetter: Better to extend `Humidifier_u` as explained above.

### 3.2 Detrmining Coil Surface States: All Wet, All Dry, Partially Dry/Partially Wet

From [Elmahdy and Mitalas 1977](#elmahdy-and-mitalas-1977), the coil state can be determined by comparing the coil surface temperature with the dew point temperature of the air at the inlet.

The coil is "all dry" when the temperature of the coil surface at all points along the passage are higher than the dew-point temperature of air at inlet to the coil.

```modelica
  // ...
  Real frac_wet(min=0.0, max=1.0) "Fraction of the coil surface that is wet";
  // ...
equation
  // ...
  frac_wet =
    if (T_surf_coil_air_inlet < T_air_dp_inlet) then
      1.0
    else if (T_surf_coil_air_outlet > T_air_dp_inlet) then
      0.0
    else
      calcWetFraction(...);
  // ...
```

> mwetter: For the implementation, use the camel case notation, see http://simulationresearch.lbl.gov/modelica/releases/latest/help/Buildings_UsersGuide.html#Buildings.UsersGuide.Conventions

The EnergyPlus algorithm uses slightly different checks for determing the coil surface states. For a "detailed" analysis that includes an ability to determine "partially wet/partially dry":

```modelica
  // ...
  Real frac_wet(min=0.0, max=1.0) "Fraction of the coil surface that is wet";
  // ...
equation
  // ...
  frac_wet =
    if (T_air_dp_inlet < T_water_inlet) then
      0.0
    else
      if (T_air_dp_inlet < T_surf_coil_air_inlet) then
        calcWetFraction(...)
      else
        1.0;
  // ...
```

> mwetter: Use `smooth(1, noEvent(...))` for efficiency reasons.

And for a "SimpleAnalysis" which only chooses between "all dry" and "all wet":

```modelica
  // ...
  Real frac_wet(min=0.0, max=1.0) "Fraction of the coil surface that is wet";
  // ...
equation
  // ...
  frac_wet =
    if (T_air_dp_inlet <= T_water_inlet) then
      0.0
    else
      1.0;
  // ...
```

> mwetter: I don't think we can guarantee that this model, if used with a steady-state model for the
  cooling loop, always has a solution, or that the solution, if it exists, is unique.
  Therefore, and also for efficiency reason, the model should be C1.

These calculations seem to make the assumption that this is a "cooling" coil. We will investigate all of the above during implementation to determine if one is definitively better than another.

### 3.3 Testing and Validation Strategy

The model, when given sufficient operating conditions, should operate completely dry and thus can be compared to the `Buildings.Fluid.HeatExchangers.DryEffectivenessNTU` model for those operating regions. We should also be able to compare to the EnergyPlus version of the model for certain comparisons. Additionally, we should be able to compare to the `Buildings.Fluid.HeatExchangers.WetCoilCounterFlow` although we note it may be difficult to get comparable models due to the differences in parameters.

We want to identify the performance (relative to `Buildings.Fluid.HeatExchangers.WetCoilCounterFlow`) and correctness (relative to the EnergyPlus model in both "simple" and "detailed" analysis modes, the `Buildings.Fluid.HeatExchangers.WetCoilCounterFlow` model, `Buildings.Fluid.HeatExchangers.DryEffectivenessNTU`, and possibly with analytical solutions such as \[Gvozdenac (2012)\]) of:

- a single-element "simple analysis"
- a multi-element "simple analysis" (i.e., coil is broken into discrete pieces with the number of elements being a design variable to study)
- a single-element "detailed analysis" (which uses iteration in the wet/dry regime)

We will test each model to exercise the coil in "all-wet", "all-dry", and "partially wet/partially dry" regimes. We will also exercise the coil in a reasonable example case, such as
`Buildings.Examples.VAVReheat.ClosedLoop`,
to ensure it works with the rest of the library. In addition, we will examine and report on Modelica transformation metrics on number of equations, number of algebraic loops, etc.

## 4. Questions

1. The proposed model switches between dry, wet, and partial dry/wet. Will the "hard switching" between states cause problems for connected components in creating issues with the derivative? Will we need to implement some sort of "differentiable transition" between coil surface states?

> mwetter: Yes. Hard switches are inefficient and can lead to the situation that no solution or
  multiple solutions exist. Hence, models need to be C1 with bounded derivatives (for bounded input).

2. What is the best way to calculate properties of a given fluid state using the Modelica Buildings Library? Specifically, if we need to calculate and get properties from a "design point" that is independent of the fluid's state point at ports, what is the best way to handle this? EnergyPlus has all sorts of "psychrometric functions" but it seems better to leverage the Modelica Media infrastructure.

> mwetter: Psychrometric blocks and functions are in `Buildings.Utilities.Psychrometrics`. 
  See for example https://github.com/lbl-srg/modelica-buildings/blob/master/Buildings/Fluid/Interfaces/ConservationEquation.mo#L140
  for how we compute media properties.


## 5. Discussion

TBD

> mwetter: I don't see why we need to discretize the model. I think a smooth transition
  would suffice. Let's discuss on the call.

## 6. Actual Implementation

TBD

## 7. References

### Elmahdy and Mitalas 1977

> Elmahdy, A. and Mitalas, G. (1977). "A simple model for cooling and dehumidifying coils for use in calculating energy requirements for buildings". ASHRAE Transactions. Vol 83. Issue 2. Available on-line: http://nparc.cisti-icist.nrc-cnrc.gc.ca/eng/view/object/?id=be9bd2b1-2c2d-46e6-a608-ec2e30f2a401

### EnergyPlus Engineering Reference 8.6

> EnergyPlus Development Team. (2016). "Engineering Reference v8.6: Chilled-Water-Based Air Cooling Coil". Available online: http://bigladdersoftware.com/epx/docs/8-6/engineering-reference/coils.html#chilled-water-based-air-cooling-coil

### Gvozdenac 2012

> D. Gvozdenac (2012). Analytical Solution of Dynamic Response of Heat Exchanger, Heat Exchangers - Basics Design Applications, Dr. Jovan Mitrovic (Ed.), InTech, DOI: 10.5772/35944. Available from: http://www.intechopen.com/books/heat-exchangers-basics-design-application/analytical-solution-of-dynamic-response-of-heat-exchangers
