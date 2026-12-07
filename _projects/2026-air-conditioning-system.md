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

# Fixed Design Requirements
Add these

# Assumptions
Add these

# Important Data from Given Tables
Add these


# My Calculations
## R-1234yf Pressure Calculations

- The evaporator pressure is the saturated pressure at 5°C which is 3.73 bar
- The condenser pressure is the saturated pressure at 50°C which is 13.02 bar
- The pressure ratio for the compressor is $r_p = \frac{P_\text{condenser}}{P_\text{evaporator}} = \frac{13.02}{3.73} = 3.49$
    - The pressure ratio for the compressor with R-134a is 3.64, so there is a 0.15 or a 4.21% difference

## R-1234yf State Table

|State|Pressure| Temperature or Phase Description|Enthalpy| Entropy, Specific Volume, or Quality if Required
|:----|:-------|:--------------------------------|:-------|:----------------------|:------------------------------|:---------------------|
|State 1: Evaporator Output| 3.73 bar| T = 5°C | $\text{h}_1 = 366.52 \frac{\text{kJ}}{\text{kg}}$| $\text{s}_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$, $\text{v}_1 = 0.0482 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$|
|State 2s: Ideal Compressor Output| 13.02 bar| Saturated liquid| $\text{h}_\text{2s} = 388.59 \frac{\text{kJ}}{\text{kg}}$ | $\text{s}_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$|
|State 2: Actual Compressor Output| 13.02 bar| Saturated liquid | $\text{h}_2 = 395.94 \frac{\text{kJ}}{\text{kg}}$
|State 3: Condenser Output| 13.02 bar | T = 5°C |  $\text{h}_3 = 269.85 \frac{\text{kJ}}{\text{kg}}$| 
|State 4: Expansion Valve Output| 3.73 bar | Saturated liquid | $\text{h}_4 = 269.85 \frac{\text{kJ}}{\text{kg}}$| 0.396|

## R-1234yf State Table Calculations

##### State 1 
Directly pulled from saturated vapor columns of supplied tables in the T = 5°C row
##### State 2s
$\text{s}_\text{2s} = s_1 = 1.5987 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$ <br>
Using the given tables at P = 13.02 bar and T = 50°C: $$\text{s}_\text{f} = 1.2312 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$, $$\text{s}_\text{g} = 1.6092 \frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$, 
$$\text{h}_\text{f} = 269.85 \frac{\text{kJ}}{\text{kg}}$$, and $$\text{h}_\text{g} = 391.98 \frac{\text{kJ}}{\text{kg}}$$ <br>
$$x = \frac{\text{s}_\text{2s} - s_f}{s_g - s_f} = \frac{1.5987 - 1.2312}{1.6092 - 1.2312} = 0.972$$ <br>
$$\text{h}_\text{2s} = h_f + x(h_g - h_f) = 269.85 + 0.972(391.98 - 269.85) = 388.59 \frac{\text{kJ}}{\text{kg}}$$

##### State 2
$$\eta = \frac{\text{h}_\text{2s} - h_1}{h_2 - h_1} $$ <br>
$$h_2 = \frac{\text{h}_\text{2s} - h_1}{\eta} + h_1 = \frac{388.59 - 366.52}{0.75} + 366.52 = 395.94 \frac{\text{kJ}}{\text{kg}}$$

##### State 3
Directly pulled from the saturated liquid columns of the supplied tables in the T = 50°C row

##### State 4
$$h_3 = h_4 = 269.85 \frac{\text{kJ}}{\text{kg}}$$ <br>
Using the given tables at P = 3.73 bar and T= 5°C: $$\text{h}_\text{f} = 206.51 \frac{\text{kJ}}{\text{kg}}$$, and $$\text{h}_\text{g} = 366.52 \frac{\text{kJ}}{\text{kg}}$$ <br>
$$x = \frac{h_4 - h_f}{h_g - h_f} = \frac{269.85 - 206.51}{366.52 - 206.51} = 0.396$$ <br>

