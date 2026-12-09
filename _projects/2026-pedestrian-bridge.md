---
layout: project
title: Pedestrian Bridge Design
description: MAE 2020 (Statics and Mechanics) Final Project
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
Initial truss design:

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

# Material Analysis
Density and yield strengths taken from Statics and Mechanics of Materials textbook by Ferdinand P. Beer
Costs taken from various online sources

#### Possible materials and relevant values

| Material | Density ($$\frac{\text{kg}}{\text{m}^3}$$) | Yield Strength in Tension (MPa)| Yield Strength in Compression (MPa) | Cost (per kg)|
|---|---|---|---|---|
|Structural Steel (ASTM-A36) | 7860 | 250 | 145 | $1.87$
| Aluminum Alloy 1100-H14 | 2710 | 95 | 55 | $2.81 | 
| Monel Alloy Cold-Worked | 8830 | 585 | 345 | $25 |

