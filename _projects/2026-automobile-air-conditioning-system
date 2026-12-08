---
layout: project
title: Automobile Air Conditioning System
description: Advanced Thermodynamics Problem and Analysis
technologies:
  - Hand Calculations
  - Thermodynamic Tables
featured: false   # change to true to always show this project on your home page
image: /assets/acsystem.png
imagealt: Automobile air conditioning system
---

<style>
  .img-single { display: block; max-width: 100%; height: auto; margin: 1.5rem auto; border-radius: 4px; }
</style>

In this project, I was tasked with redesigning an automobile air-conditioning system with a new refrigerant, R-1234yf, instead of R-134a. Here are the calculations I completed to analyze that switch:

![Page 1 of thermodynamic calculations]({{ "/assets/page1acsyst.png" | relative_url }}){: .img-single}

![Page 2 of thermodynamic calculations]({{ "/assets/page2scsyst.png" | relative_url }}){: .img-single}

![Page 3 of thermodynamic calculations]({{ "/assets/page3acsyst.png" | relative_url }}){: .img-single}

![Page 4 of thermodynamic calculations]({{ "/assets/page4acsyst.png" | relative_url }}){: .img-single}

The last step was to create the state table:

![State table including pressure, phase, enthalpy, entropy, and specific volume]({{ "/assets/statetable.png" | relative_url }}){: .img-single}

Changing refrigerant requires changes to the compressor and expansion valve even though the cooling capacity and evaporator temperature are unchanged.

R-1234yf has a smaller refrigeration effect (96.67 kJ/kg vs. 129.20 kJ/kg, about 25% lower), so the mass flow rate must increase by about 33.6% to deliver the same 6.5 kW.

The R-1234yf vapor is denser at the compressor inlet (v₁ = 0.0482 vs. 0.05625 m³/kg), which offsets part of that increase, but the inlet volume flow still rises 14.5% (11.67 vs. 10.19 m³/h).
With speed and volumetric efficiency unchanged, the compressor displacement must therefore increase by about 14.5%.

Compressor power increases about 10.5% (1.98 vs. 1.79 kW) and the COP drops about 9.5% (3.29 vs. 3.63).
The increase in power is modest because the larger mass flow is partly offset by a smaller specific work (29.4 vs. 35.6 kJ/kg), helped by the lower pressure ratio (3.49 vs. 3.64).

The expansion valve must pass about 34% more mass flow across a slightly smaller pressure drop (9.29 vs. 9.56 bar), and the refrigerant leaves it with a higher quality (0.396 vs. 0.329), so the valve needs a larger flow capacity and must be resized.
