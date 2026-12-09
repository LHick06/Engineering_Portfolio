---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Structural Analysis and Weight Optimization of a Truss Bridge Design
technologies:
  - Engineering Statics
  - Mechanics of Materials
  - Structural Optimization
  - Microsoft Excel
featured: True   # change to true to always show this project on your home page
image: /assets/images/truss-bridge.jpg
imagealt: Rectangular Pratt truss pedestrian bridge
---

## Executive Summary

The Objective of this project is to design a lightweight pedestrian truss bridge spanning a 12-meter gorge in Ithaca, NY. The bridge must be designed to support a total pedestrian load of 30kn while maintaining a minimum factor of safety of 2.0 and a maximum vertical deflection of 25mm.

The initial design uses a symmetrical Pratt truss configuration. Throug structural analysis, material selection, cross-sectional optimization, and desgn iterations, the project aims to minimize the structures total mass while satisfying the requirements defined in the problem.

## Design Objectives and Requirements

The Bridge was designed according to the following constraints

![Design Requirements]({{ "/assets/images/designrequirements.jpeg" | relative_url }})

The pedstrian load the bridge must support was assumed to uniformly distributed across the bridge and transferred equally to the two longitudal trusses.

## Initial Truss Geometry

A rectangular Pratt truss design was selected for the intial design because its symmetrical geomerty simplifies structural analysis and forces the diagonal members in tension under the loading conditions defined in our problem.

The bridge consists of two identical longitudal trusses. Each truss contains six panels with a length of 2 meters and a height of 2.5 meters.

![Initial truss geometry]({{ "/assets/images/truss-geometry.jpeg" | relative_url }})

## Loading Conditions and Free-Body Diagrams

The problem specificies that the 30kN pedestrian load is distrubuted symmetrically between the two longitudal trusses. Using this information I solved for the load per truss and load on the joints.

![Loading Conditions Analysis]({{ "/assets/images/loadingconditions.jpeg" | relative_url }})

The distributed load was converted into equivalent concentrated loads at the bottom joints.

| Joint | Applied Pedestrian Load (kN) |
|---|---:|
| A | 1.25 |
| B | 2.50 |
| C | 2.50 |
| D | 2.50 |
| E | 2.50 |
| F | 2.50 |
| G | 1.25 |
| Total | 15.00 |

![Overall free-body diagram]({{ "/assets/images/truss-fbd.jpeg" | relative_url }})

The reaction forces were solved for using the moment around joint a and equilibrium equations

## Static Determinacy

For a planar truss to be statically determinate, the following relationshio must be satisfied:

m+r=2j

Where:

- m is the number of members.
- r is the number of support reactions.
- $j$ is the number of joints.

For the proposed truss:

25+3=2(14)

28=28


The triangulated geometry and support conditions produce a statically determinate planar truss.

## Member-Force Analysis

The method of joints was used to calculate the axial forces in each member.

Both horizontal and vertical equilibrium equations were applied at each joint to find the member forces.

Due to the symmetry of the truss, only half of the structures joints needed to be analyzed for the uniformly distributed loading. The rest of the forces were mirrored across the vertical centerline through joints D & K.

![Member-Force Analysis]({{ "/assets/images/memberforce.jpeg" | relative_url }})

The preliminary member-force results are show below:

| Members | Force (kN) | Classification |
|---|---:|---|
| AB, FG | 0 | Zero-force |
| BC, EF | 5.000 | Tension |
| CD, DE | 8.000 | Tension |
| HI, MN | -5.000 | Compression |
| IJ, LM | -8.000 | Compression |
| JK, KL | -9.000 | Compression |
| AH, GN | -6.250 | Compression |
| BI, FM | -3.750 | Compression |
| CJ, EL | -1.250 | Compression |
| DK | 0 | Zero-force |
| HB, NF | 8.004 | Tension |
| IC, ME | 4.802 | Tension |
| JD, LD | 1.601 | Tension |

## Material and Cross-Section Selection

Structural steel was selected to build this bridge because of its high strength, stiffness, and availability. Square hollow cross sections were selected because they provide a high moment of intertia while reducing material usage.

![Material Selection]({{ "/assets/images/materialselection.jpeg" | relative_url }})


## Iteration 1: Initial Design

The initial design utilized uniform square hollow cross sections for every member.

The selected dimensions were:

- Outer width: 50 mm
- Outer height: 50 mm
- Wall thickness: 3 mm
- Inner width: 44 mm

![Initial cross section]({{ "/assets/images/initial-cross-section.jpeg" | relative_url }}) 

Structural masses and the corresponding self weights were also solved for. these masses esclude the bridge deck, connections, and transverse bracing.

To account for structural self-weight, half of each members weight was applied to each of its connecting joints.

These new loads were then applied to the initial support reactions and member forces to create an updated version.

The updated support reactions are:

$$
A_y=G_y=\frac{15+2.637}{2}
$$

$$
A_y=G_y=8.818\text{ kN}
$$

### Updated Member Forces

| Members | Force (kN) |
|---|---:|
| AB, FG | 0 |
| BC, EF | 5.843 |
| CD, DE | 9.348 |
| HI, MN | -5.843 |
| IJ, LM | -9.348 |
| JK, KL | -10.517 |
| AH, GN | -7.471 |
| BI, FM | -4.593 |
| CJ, EL | -1.671 |
| DK | -0.141 |
| HB, NF | 9.353 |
| IC, ME | 5.612 |
| JD, LD | 1.871 |

## Axial Stress and Buckling Analysis

## Vertical Deflection Analysis

## Iteration 2: Design Optimization

## Final Design Comparison

## Final Engineering Drawing

## Engineering Recommendations

## Conclusion

## AI Usage Disclosure

