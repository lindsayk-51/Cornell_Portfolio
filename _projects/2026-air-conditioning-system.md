---
layout: project
title: Automobile Air-Conditioning System
description: MAE 2210 (Thermodynamics) Final Project
featured: true  
image: assets/images/Cornell_University_Logo.png
imagealt: Image of the Cornell University logo
---
# Objective
An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaporator temperature. First, a complete R-134a baseline is specified. You will then use the supplied R-1234yf property tables to determine the operating conditions and performance of the replacement system. The purpose is to determine what changes when the refrigerant is changed, even though the required cooling service remains the same.

# Schematic

```mermaid
block-beta
  columns 5
  space work["Compressor work input"] space space space 
  space Comp["Compressor<br>η<sub>c</sub> = 0.75"] space Cond["Condenser<br>T<sub>3</sub> = 50°C"] rej["Heat rejected"]
  space space space space space
  abs["Heat absorbed"] Evap["Evaporator<br>T<sub>e</sub> = 5°C"] space Valve["Expansion valve<br>h<sub>4</sub> = h<sub>3</sub>"] space

  Comp -- "2" --> Cond
  Cond -- "3" --> Valve
  Valve -- "4" --> Evap
  Evap -- "1" --> Comp

  classDef box fill:#fff,stroke:#000,stroke-width:1.5px,color:#000
  classDef lbl fill:none,stroke:none,color:#000
  class Comp,Cond,Evap,Valve box
  class work,rej,abs lbl
```
<br>
# Fixed Design Requirements
- Evaporator cooling capacity ($\dot{Q}_e$) = 6.50 kW
- Evaporator saturation temperature = 5°C
- Condenser saturation temperature = 50°C
- Compressor inlet superheat = 0 K
- Condenser outlet subcooling = 0 K
- Compressor isentropic efficiency ($\eta_c$) = 0.75
- Expansion valve is isenthalpic

# Assumptions
- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat).
- Saturated liquid leaves the condenser (zero liquid subcooling).
- The expansion valve is isenthalpic: h4 = h3.
- Compressor isentropic efficiency is 75% for both refrigerants.
- Changes in kinetic and potential energy are negligible.


# My Calculations
## R-1234yf Pressure Calculations

- The evaporator pressure is the saturated pressure at 5°C which is 3.73 bar
- The condenser pressure is the saturated pressure at 50°C which is 13.02 bar
- The pressure ratio for the compressor is $r_p = \frac{P_\text{condenser}}{P_\text{evaporator}} = \frac{13.02}{3.73} = 3.49$
    - The pressure ratio for the compressor with R-134a is 3.64, so there is a 0.15 or a 4.21% difference

## R-1234yf State Table Summary

|State|Pressure| Temperature or Phase Description|Enthalpy| Entropy, Specific Volume, or Quality if Required
|:----|:-------|:--------------------------------|:-------|:----------------------|:------------------------------|:---------------------|
|State 1: Evaporator Output| 3.73 bar| T = 5°C | $\text{h}_1 = 366.52 \frac{\text{kJ}}{\text{kg}}$| $\text{s}_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$, $\text{v}_1 = 0.0482 \frac{\text{m^3}}{\text{kg}}$|
|State 2s: Ideal Compressor Output| 13.02 bar| Two-phase mixture| $\text{h}_\text{2s} = 388.59 \frac{\text{kJ}}{\text{kg}}$ | $\text{s}_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$|
|State 2: Actual Compressor Output| 13.02 bar| Two-phase mixture | $\text{h}_2 = 395.94 \frac{\text{kJ}}{\text{kg}}$
|State 3: Condenser Output| 13.02 bar | T = 50°C |  $\text{h}_3 = 269.85 \frac{\text{kJ}}{\text{kg}}$| 
|State 4: Expansion Valve Output| 3.73 bar | Two-phase mixture | $\text{h}_4 = 269.85 \frac{\text{kJ}}{\text{kg}}$| x = 0.396|

## R-1234yf State Table Calculations
For data that was not pulled directly from the provided R-1234yf tables

##### State 1 
All information pulled directly from saturated vapor columns of supplied tables at T = 5°C

##### State 2s
$\text{s}_\text{2s} = s_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$ <br>
Using the given tables at P = 13.02 bar and T = 50°C: $$\text{s}_\text{f} = 1.2312 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$, $$\text{s}_\text{g} = 1.6092 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$, 
$$\text{h}_\text{f} = 269.85 \frac{\text{kJ}}{\text{kg}}$$, and $$\text{h}_\text{g} = 391.98 \frac{\text{kJ}}{\text{kg}}$$ <br>
$$x = \frac{\text{s}_\text{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.972$$ <br>
$$\text{h}_\text{2s} = h_f + x(h_g - h_f) = 269.85 + 0.972(391.98 - 269.85) = 388.59 \frac{\text{kJ}}{\text{kg}}$$

##### State 2
$$\eta_c = \frac{\text{h}_\text{2s} - h_1}{h_2 - h_1} $$ <br>
$$h_2 = \frac{\text{h}_\text{2s} - h_1}{\eta_c} + h_1 = \frac{388.59 - 366.52}{0.75} + 366.52 = 395.94 \frac{\text{kJ}}{\text{kg}}$$

##### State 3
All information pulled directly from the saturated liquid columns of the supplied tables at T = 50°C

##### State 4
$$h_3 = h_4 = 269.85 \frac{\text{kJ}}{\text{kg}}$$ <br>
Using the given tables at P = 3.73 bar and T= 5°C: $$\text{h}_\text{f} = 206.51 \frac{\text{kJ}}{\text{kg}}$$, and $$\text{h}_\text{g} = 366.52 \frac{\text{kJ}}{\text{kg}}$$ <br>
$$x = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.396$$ <br>

## Additional R-1234yf Calculations
##### Mass-flow rate
$$q_e = h_1 - h_4 = 366.52 - 269.85 = 96.67 \frac{\text{kJ}}{\text{kg}}$$<br>
$$\dot{m} = \frac{\dot{Q}_e}{q_e} = \frac{6.5}{96.67} = 0.0672 \frac{\text{kg}}{\text{s}}$$

##### Compressor Power
$$\dot{W}_c = \dot{m}(h_2 - h_1) = 0.0672(395.94 - 366.52) = 1.98 kW$$

##### Cooling Coefficient of Performance (COP)
$$COP_r = \frac{\dot{Q}_e}{\dot{W}_c} = \frac{6.5}{1.98} = 3.29$$

##### Condenser Heat Rejection Rate
$$\dot{Q}_c = \dot{Q}_e + \dot{W}_c = 6.5 + 1.98 = 8.48 kW$$

##### Compressor Inlet Volume Flow
$$\dot{V}_1 = \dot{m} \cdot \dot{v}_1 = 0.0672 \cdot 0.0482 = 0.00324 \frac{m^3}{s} = 11.66 \frac{m^3}{h}$$

# Summary Table and Numerical Comparisons

| Quantity| R-134a Result | R-1234yf Result | Numerical Difference | Percent Difference $$\frac{\text{R-134a}-\text{R-1234yf}}{\frac{\text{R-134a}+\text{R-1234yf}}{2}} \cdot 100$$| Percent Change   $$\frac{\text{1234yf} - \text{R-134a}}{\text{R-134a}} \cdot 100$$|
|---------|---------------|-----------------|----------------------|----------------------|-----|
| Evaporator pressure (bar absolute) | 3.626 | 3.73 | 0.104 increase | 2.83%| +2.87%|
| Condenser pressure (bar absolute) | 13.189 | 13.02 | 0.169 decrease | 1.29% | -1.28% |
| Refrigeration effect ($$\frac{\text{kJ}}{\text{kg}}$$) | 129.20 | 96.67 | 32.53 decrease | 28.8%| -25.2%|
| Refrigerant mass flow rate ($$\frac{\text{kg}}{\text{s}}$$) | 0.05031 | 0.0672 | 0.0169 increase | 28.7%| +33.6%| 
| Compressor discharge enthalpy ($$\frac{\text{kJ}}{\text{kg}}$$) | 286.22 | 395.94 | 109.72 increase | 32.2%| +38.3%|
| Compressor power (kW) | 1.79 | 1.98 | 0.19 increase | 10.1%| +10.6%|
| Cooling COP | 3.63 | 3.29 | 0.34 decrease | 9.83%| -9.37%|
| Condenser heat rejection (kW) | 8.29 | 8.48 | 0.19 increase | 2.27%| +2.29%|
| Compressor inlet volume flow ($$\frac{m^3}{\text{h}}$$) | 10.19 | 11.66 | 1.47 increase | 13.5%| +14.5%|
| Compressor pressure ratio | 3.64 | 3.49 | 0.15 decrease | 4.21%| -4.12%|

##### Compressor Displacement Change to Keep Same Cooling Capacity
Assuming compressor speed and volumetric efficiency remain unchanged:<br>
Compressor displacement is $$\dot{V}_1 = \eta_v \cdot V_d \cdot N$$ <br>
The ratio between the refrigerants is $$\frac{V_{d, yf}}{V_{d,134a}} = \frac{\dot{V}_{1,yf}}{\dot{V}_{1,134a}} = \frac{11.66}{10.19} = 1.14$$ <br>
So the compressor displacement must increase by a factor of 1.14 to keep the same cooling capacity

# Changes Required to Convert the System
When the refrigerant is changed, the cycle must pump a 33.6% greater mass flow rate at a 14.5% higher inlet volume flow while operating under a similar pressure ratio (4.12% decrease). To do this, the compressor must be swapped for one able to push the higher mass flow rate through while decreasing the pressure properly. The R-1234yf compressor takes 0.19 more kilowatts than the R-134a compressor, so the power source for the system will need to be increased. Additionally, an expansion valve with a larger flow area will be required to take in the higher mass flow rate. Lastly, R-1234yf is mildly flammable while R-134a is not flammable, so any component that is not fire resistant must be swapped to ensure safety. 