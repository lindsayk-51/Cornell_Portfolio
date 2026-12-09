---
layout: project
title: Pedestrian Bridge Design
description: MAE 2020 (Statics and Mechanics) Final Project
technologies:
  - Truss Simulator for JHU Engineering Innovation
featured: true  
image: assets/images/Cornell_University_Logo.png
imagealt: Image of the Cornell University logo
---
# Objective
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction. You have been hired to develop a suitable truss design.
You are responsible for:
- Proposing a suitable truss configuration.
- Selecting appropriate material, cross-sectional geometry and dimensions of each member.
- Verifying that the structure meets the required factor of safety.
- Minimizing the total weight of the structure while satisfying all design requirements.

# Design Requirements

| Parameter | Design Specification|
|-----------|---------------------|
|Bridge span| 12 m|
| Truss height| 2.0 - 3.0 m|
| Bridge width | 2.0 m
| Maximum vertical load | 30 kN| 
|Minimum factor of safety | 2.0
|Maximum allowable vertical deflection| 25 mm|
|Support conditions | Pin and roller|
|Structural configuration | Planar, pin-jointed truss|

##### Loading Conditions
- The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
- The loading must be transferred symmetrically to the two longitudinal trusses
- Include the self-weight of the truss members in your final design verification

##### Additional Requirements
The design must be:
- Rigid
- Constructed from straight members connected by idealized pin joints
- Symmetrical about the centerline of the bridge


# Initial Design
My bridge has two trusses (one on either side), connected by a flat walkway that would be adjusted to meet the 2.0 m width requirement. As there are two trusses, each is under a 15 kN load distributed evenly along the lower pins. The truss itself looks as follows:

![Initial sketches of truss diagram]({{ "/assets/images/bridge-initial.png" | relative_url }})

I made it the most basic truss posible to minimize weight. After calculations if it does not meet the minimum factor of safety, I will add additional members. 

# Force Calculations for Initial Design

## Reaction Force Calculations 

![Calculations for the reaction forces]({{ "/assets/images/reaction-forces.png" | relative_url }})

## Method of Joints Analysis

![Method of joints calculations]({{ "/assets/images/method-of-joints.png" | relative_url }})

## Force Summary
Using symmetry of truss to solve for additional members as we know:
- AB = DE
- BC = CD
- AC = CE

|Member | Magnitude of Force (kN) | Tension vs Compression |
|-------|-------------------------|------------------------|
| AB | 4.51 | Compression|
| AC | 3.75 | Tension |
| BC | 4.51 | Tension |
| BD | 7.5 | Compression|
| CD | 4.51 | Tension|
| CE | 3.75 | Tension | 
| DE | 4.51 | Compression|

# Material and Area Analysis
Density and yield strengths taken from Statics and Mechanics of Materials textbook by Ferdinand P. Beer. Costs taken from various online sources

## Possible materials and relevant values

| Material | Density ($$\frac{\text{kg}}{\text{m}^3}$$) | Yield Strength in Tension (MPa)| Yield Strength in Compression (MPa) | Cost (per kg)| Modulus of Elasticity (GPa) |
|---|---|---|---|---|---|
|Structural Steel (ASTM-A36) | 7860 | 250 | 145 | $1.87| 200|
| Aluminum Alloy 1100-H14 | 2710 | 95 | 55 | $2.81 | 70|
| Cold-Worked Monel Alloy | 8830 | 585 | 345 | $25 | 180|

While cold-worked monel alloy has the highest yeild strengths in tension and compression, it is over 10 times as expensive as the other materials and so it should not be considered. While aluminum and structural steel have roughly the same price point, structural steel has yield strengths that are over twice as large as aluminum. While steel is four times as dense, my bridge has minimal members and so the weight should not reach a concerning limit. So, I will continue my calculations with structural steel, but revisit the material choice at the end if the density causes an extremely large weight. 

## Stress Analysis with Safety Factor to Calculate Area
![Stress calculations]({{ "/assets/images/stress-calculations.png" | relative_url }})
For ease of building we will make all beams the same area, and so we must choose the largest area. Thus, our cross sectional area is $$1.02^{-4} \text{ m}^2$$

## Deflection Calculations
To complete the deflection calculation, I use the unit load method. Rather than re-calculate the virtual load with the method of joints by hand, I will use the Truss Simulator for JHU Engineering Innovation created by Claire VerHulst. This simulation automates the method of joints calculations, and outputs the forces inside the member for given lengths and applied forces with members in compression in red, and members in tension in blue. Each box represents one meter, and the arrows represent the applied forces. 

![Unit load output from simulation]({{ "/assets/images/initial-design-unit-load.png" | relative_url }})

The formula for this method is $$\Delta = \sum \frac{n N L}{A E}$$ where:<br>
- N is the real load force
- n is the virtual load force
- L is the member length
- A is the cross sectional area
- E is the modulus of elasticity
As the deflection will be largest at point C, I am using that joint as my unit load and checking the deflection at that point. 

| Member | N (N) | n | L (m) | A (m²) | E (Pa) | $$\frac{n N L}{A E}$$ (m) |
|------|------|-----|---------|---------|--------------|------------|
| AB | -4510 | -0.9 | 3.605551 | 0.000103 | 200,000,000,000 | 0.000710434 |
| AC | 3750 | 0.75 | 6 | 0.000103 | 200,000,000,000 | 0.000819175 |
| BC | 4510 | 0.9 | 3.605551 | 0.000103 | 200,000,000,000 | 0.000710434 |
| BD | -7500 | -1.5 | 6 | 0.000103 | 200,000,000,000 | 0.003276699 |
| CD | 4510 | 0.9 | 3.605551 | 0.000103 | 200,000,000,000 | 0.000710434 |
| CE | 3750 | 0.75 | 6 | 0.000103 | 200,000,000,000 | 0.000819175 |
| DE | -4510 | -0.9 | 3.605551 | 0.000103 | 200,000,000,000 | 0.000710434 |
| **$$\Delta = \sum \frac{n N L}{A E}$$** | | | | | | **0.007756783 m (7.757 mm)** |

This 7.76 mm deflection falls within the allowed vertical range, so this design is allowed under that given parameter. 

## Total Mass Calculations
Structural Steel has a density of 7860 $$\frac{\text{kg}}{\text{m}^3}$$. Using the "L" column above, we find that the bridge has a total length of steel beams that sums to 32.42 m. <br>
$$\text{Mass} = \text{Length} \cdot \text{Density} \cdot \text{Cross-Sectional Area} = 32.42 \cdot 7860 \cdot 0.000103 = 26.2 \text{ kg}$$<br>
That is the weight of one truss, so the full bridge will be 52.4 kg, with added weight for the walkway between the trusses. <br>
This puts the minimum cost for structural steel material at $98.16. It will likely be larger as the beams will not come in the exact length, so the material must be over-ordered and then cut down to size. 


# Conclusion
While this bridge design meets the minimum requirements for this analysis, it is not the best design for a bridge in the real world. This analysis does not consider buckling (and the steel beams under compression in this design would likely buckle). Additionally, the loads of this bridge are under a highly idealized version. If there were strong weather conditions that put the lower joints under a load greater than 5 kN, the bridge would fail as well. This bridge design exists as the minimum requirements for a bridge given the design specifications. <br>