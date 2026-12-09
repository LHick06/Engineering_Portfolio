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

A<sub>y</sub> = G<sub>y</sub> = (15 + 2.637) / 2

A<sub>y</sub> = G<sub>y</sub> = 8.818 kN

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

The axial stress in each member and factor of safety against yielding are shown in the picture below along with a sample calculation of member JK.

Also shown is the buckling analysis using Euler's critical buckling equation. I applied this equation to both the horizontal and vertical compression members and then analyzed the factor of safety for each one.

![Axial Stress and Buckling Analysis]({{ "/assets/images/axialandbuckling.jpeg" | relative_url }})

The axial stress result are as follows:

| Members | Stress (MPa) | Yielding FOS |
|---|---:|---:|
| AB, FG | 0 | N/A |
| BC, EF | 10.36 | 24.13 |
| CD, DE | 16.58 | 15.08 |
| HI, MN | -10.36 | 24.13 |
| IJ, LM | -16.58 | 15.08 |
| JK, KL | -18.65 | 13.41 |
| AH, GN | -13.25 | 18.87 |
| BI, FM | -8.14 | 30.70 |
| CJ, EL | -2.96 | 84.36 |
| DK | -0.25 | 998.58 |
| HB, NF | 16.58 | 15.08 |
| IC, ME | 9.95 | 25.13 |
| JD, LD | 3.32 | 75.37 |

The minimum yielding factor of safety is 13.41, which is much larger than 2.


The buckling analysis yielded the following results:

| Members | Compression Force (kN) | Critical Load (kN) | Buckling FOS |
|---|---:|---:|---:|
| HI, MN | 5.843 | 102.89 | 17.61 |
| IJ, LM | 9.348 | 102.89 | 11.01 |
| JK, KL | 10.517 | 102.89 | 9.78 |
| AH, GN | 7.471 | 65.85 | 8.81 |
| BI, FM | 4.593 | 65.85 | 14.34 |
| CJ, EL | 1.671 | 65.85 | 39.40 |
| DK | 0.141 | 65.85 | 466.5 |

The minimum idealized buckling factor of safety occurs in members AH and GN. Their factor of safety was also far above 2.0 at 8.81.

## Vertical Deflection Analysis

The assignment requires a maximum vertical deflection of 25 mm and suggests using the unit-load method, also known as the virtual work method.

![Vertical Deflection Analysis]({{ "/assets/images/verticaldeflection.jpeg" | relative_url }})

The virtual support reactions are:

a<sub>y</sub>=g<sub>y</sub>=0.5

The virtual member forces were calculated using the method of joints.

| Members | Actual Force (kN) | Virtual Force Coefficient |
|---|---:|---:|
| AB, FG | 0 | 0 |
| BC, EF | 5.843 | 0.400 |
| CD, DE | 9.348 | 0.800 |
| HI, MN | -5.843 | -0.400 |
| IJ, LM | -9.348 | -0.800 |
| JK, KL | -10.517 | -1.200 |
| AH, GN | -7.471 | -0.500 |
| BI, FM | -4.593 | -0.500 |
| CJ, EL | -1.671 | -0.500 |
| DK | -0.141 | 0 |
| HB, NF | 9.353 | 0.6403 |
| IC, ME | 5.612 | 0.6403 |
| JD, LD | 1.871 | 0.6403 |

The vertical displacement is calculated using the virtual work equation. An example calculation is provided in the image below.

Also shown is the table containing the summation of all the members.

 ![Displacement Calculations]({{ "/assets/images/displacementcalcs.jpeg" | relative_url }})

Therefore the downward center displacement is 2.06mm. Compared with the allowable deflection of 25mm, tis design is well below the allowable limit.

## Initial Design Evaluation

The initial design used uniform 50mm x 50mm square hollow steel members with a wall thickness of 3 mm. The combined mass of all the members acorss the two tursses was approximately 537.56kg. After incorporating the structures own self-weight, the minimum calculated yielding factor of safety was 13.41, while the minimum idealized Euler Buckling factor of safety was 8.81. These both landed far above the minimum factor of safety value of 2.0. The calculated vertical displacement at the center of the bridge was 2.06mm, which was much lower than the allowable 25mm.

Although this initial design satisfied all the design constraints, the large safety margins imply that the design uses excess material. The next design iterations will deal with reducing individual member cross sections to minimize structural mass while not compromising on performance.

## Iteration 2: Design Optimization

The second design iteration investigated reducing structural mass by changing the cross-sectional dimensions of the tension and compression members.

Since the tension members had a much higher factor of safety compared to the compression members, they were given smaller corss sections. The compression members had a reduced cross section but it was kept large enough to provide buckling resistance.

![Iteration 2 Properties]({{ "/assets/images/iteration2.jpeg" | relative_url }})

## Iteration 2: Structural Mass

Using the member-force classifications from Iteration 1, we can divide the truss into three groups.

| Member Classification | Quantity per Truss | Total Length (m) |
|---|---:|---:|
| Tension | 10 | 27.209 |
| Compression and initially zero-force | 15 | 33.500 |
| Total | 25 | 60.709 |

Below is the calculated tension member mass, compression and zero-force member mass, and total structural mass.

Also shown is the percentage reduction in mass. This value came out to be 55.63% (299.08kg) which is a signifigant reduction.

![Structual Mass]({{ "/assets/images/structuralmass.jpeg" | relative_url }})


The last calculations were the updated self-weight and support reactions which will be used later.

The member forces were then recalculated to account for the reduced self-weight.

| Members | Iteration 1 (kN) | Iteration 2 (kN) |
|---|---:|---:|
| AB, FG | 0 | 0 |
| BC, EF | 5.843 | 5.365 |
| CD, DE | 9.348 | 8.580 |
| HI, MN | -5.843 | -5.365 |
| IJ, LM | -9.348 | -8.580 |
| JK, KL | -10.517 | -9.652 |
| AH, GN | -7.471 | -6.782 |
| BI, FM | -4.593 | -4.117 |
| CJ, EL | -1.671 | -1.438 |
| DK | -0.141 | -0.076 |
| HB, NF | 9.353 | 8.589 |
| IC, ME | 5.612 | 5.146 |
| JD, LD | 1.871 | 1.715 |

## Iteration 2: Axial Stress Analysis

The axial stresses were recalculated using the updated member forces and cross-sectional areas.

These were calculated using the same axial stress equations as before.

| Members | Area (mm²) | Stress (MPa) | Yielding FOS |
|---|---:|---:|---:|
| AB, FG | 304 | 0 | N/A |
| BC, EF | 184 | 29.16 | 8.57 |
| CD, DE | 184 | 46.63 | 5.36 |
| HI, MN | 304 | -17.65 | 14.16 |
| IJ, LM | 304 | -28.22 | 8.86 |
| JK, KL | 304 | -31.75 | 7.87 |
| AH, GN | 304 | -22.31 | 11.21 |
| BI, FM | 304 | -13.54 | 18.46 |
| CJ, EL | 304 | -4.73 | 52.84 |
| DK | 304 | -0.25 | 998.89 |
| HB, NF | 184 | 46.68 | 5.36 |
| IC, ME | 184 | 27.97 | 8.94 |
| JD, LD | 184 | 9.32 | 26.82 |

The minimum yielding factor of safety is 5.36, which is still greater than 2.0 and falls within our design requirements.

## Iteration 2: Buckling Analysis

The updated moment of inertia for the compression members is now 73,365.33 due to a reduction in cross section.

The recalculated buckling results are shown here:

| Members | Compression Force (kN) | Critical Load (kN) | Buckling FOS |
|---|---:|---:|---:|
| HI, MN | 5.365 | 36.20 | 6.75 |
| IJ, LM | 8.580 | 36.20 | 4.22 |
| JK, KL | 9.652 | 36.20 | 3.75 |
| AH, GN | 6.782 | 23.17 | 3.42 |
| BI, FM | 4.117 | 23.17 | 5.63 |
| CJ, EL | 1.438 | 23.17 | 16.11 |
| DK | 0.076 | 23.17 | 304.54 |

The minimum idealized buckling factor of safety is 3.42 which is still larger than 2.0.

However, 3.42<5.36, so buckling of the end vertical members is the governing constrainst in the simplifies structural analysis.

## Iteration 2: Vertical Deflection

The unit-load method was used again to determine the vertical deflection of the optimized design.

Since the geometry and static determinacy of the truss remained unchanged, the virtual member-force coefficients remained the same.

However, the actual member forces and cross-sectional areas were updated.

The vertical displacement at each joint was also evaluated numerically using the direct stiffness method.

| Bottom Joint | Deflection (mm) | Top Joint | Deflection (mm) |
|---|---:|---|---:|
| A | 0 | H | 0.279 |
| B | 2.463 | I | 2.632 |
| C | 4.059 | J | 4.118 |
| D | 4.563 | K | 4.566 |
| E | 4.059 | L | 4.118 |
| F | 2.463 | M | 2.632 |
| G | 0 | N | 0.279 |

## Iteration 2 Evaluation

The second design iteration reduced structural mass by assigning different cross-sectional dimensions to tension and compression members. The tension members were reduced to 25 mm × 25 mm square hollow sections, while the compression and initially zero-force members were reduced to 40 mm × 40 mm sections. Both had a wall thickness of 2 mm.

These changes reduced the total structural mass from 537.57 kg to 238.49 kg, representing a 55.63% reduction. After recalculating the member forces to account for the reduced self-weight, the minimum yielding factor of safety was 5.36, and the minimum idealized buckling factor of safety was 3.42. The maximum calculated vertical deflection increased to 4.566 mm, which remained below the allowable limit of 25 mm. Thus, iteration 2 was also a design that satisfied all of the problem requirements.

## Final Design Comparison

The second design iteration was selected as the proposed final design because it achieved a large reduction in structural material mass while staying in the design constraints of factor of safety and vertical deflection. 

| Parameter | Iteration 1 | Iteration 2 |
|---|---:|---:|
| Structural mass | 537.57 kg | 238.49 kg |
| Structural self-weight | 5.273 kN | 2.340 kN |
| Maximum tensile force | 9.353 kN | 8.589 kN |
| Maximum compressive force | 10.517 kN | 9.652 kN |
| Minimum yielding FOS | 13.41 | 5.36 |
| Minimum Euler buckling FOS | 8.81 | 3.42 |
| Maximum vertical deflection | 2.063 mm | 4.566 mm |
| Mass reduction | 0% | 55.63% |

### Final Design Requirement Verification

| Requirement | Calculated Result | Model Evaluation |
|---|---:|---|
| Span of 12 m | 12 m | Satisfied |
| Height of 2–3 m | 2.5 m | Satisfied |
| Width of 2 m | 2 m | Satisfied |
| Pedestrian load of 30 kN | 30 kN analyzed | Satisfied |
| Yielding FOS ≥ 2.0 | 5.36 | Satisfied |
| Euler buckling FOS ≥ 2.0 | 3.42 | Satisfied |
| Maximum deflection ≤ 25 mm | 4.566 mm | Satisfied |
| Include member self-weight | Included | Satisfied |

The evaluated requirements were satisfied within the assumptions of the planar truss model.

### Final Member Schedule

The following quantities apply to one longitudinal truss.

| Members | Quantity | Length (m) | Cross Section (mm) |
|---|---:|---:|---|
| AB, FG | 2 | 2.000 | 40 × 40 × 2 |
| BC, EF | 2 | 2.000 | 25 × 25 × 2 |
| CD, DE | 2 | 2.000 | 25 × 25 × 2 |
| HI, MN | 2 | 2.000 | 40 × 40 × 2 |
| IJ, LM | 2 | 2.000 | 40 × 40 × 2 |
| JK, KL | 2 | 2.000 | 40 × 40 × 2 |
| AH, GN | 2 | 2.500 | 40 × 40 × 2 |
| BI, FM | 2 | 2.500 | 40 × 40 × 2 |
| CJ, EL | 2 | 2.500 | 40 × 40 × 2 |
| DK | 1 | 2.500 | 40 × 40 × 2 |
| HB, NF | 2 | 3.202 | 25 × 25 × 2 |
| IC, ME | 2 | 3.202 | 25 × 25 × 2 |
| JD, LD | 2 | 3.202 | 25 × 25 × 2 |


## Final Engineering Drawing

![Final Engineering Drawing]({{ "/assets/images/finaldrawing.jpeg" | relative_url }})


## Engineering Recommendations

Based on the structural analysis and comparison of the masses and performance ofthe  two design iterations, the second iteration was selected as the proposed final design. Assigning different, smaller cross-sectional dimension to tension and compression members significantly reduced the structural mass without ocmpromising on factor or safety or maximum deflection.

The govering constraint on this design was buckling in the compression members, rather than material yielding or excessive deflection. Further optimization might include finding how varying dimensions of the compression members according to their internal forces and unsupported lengths could further reduuce material use.

Before implementing the design in a real-world application, additional analysis would be needed to evaluate other areas of interest; such as lateral stability, environmental loading, and fatigue. A three-dimensional model would also provide more insight into the bridges behavior beyond truss analysis.

## Conclusion

The objective of this project was to develop a lightweight pedestrian truss bridge that would span a 12-meter gorge while satisfying specified strength, stability, and deflection requirements.

A rectangular Pratt truss was selected because of its symmetrical geometry, straightforward structural analysis, and efficient distribution of tensile and compressive forces under the prescribed loading conditions.

The first design used uniform square hollow steel members, and had a total structural mass of 537.57 kg. After evaluating the internal member forces, axial stresses, buckling resistance, and vertical deflection, the design was change to decrease the cross section of members in tension and increase the cross section of members in compression.

The final design reduced the combined mass of the two longitudinal trusses to 238.49 kg, creating a 55.63% reduction from the furst design. The minimum calculated factor of safety was 3.42, and the maximum vertical deflection was 4.566 mm. Both values satisfied the specified requirements within the idealized structural model.

This project demonstrated how structural analysis and iterating on designs can be used to improve design efficiency and material reduction while maintaining structural performance. It also highlighted the importance of considering other yield factors, like buckling, rather than only investigating axial stress when optimizing compression members.


## AI Usage Disclosure

For this project, I used the artificial intelligence to answer questions about how to present my work in Github. I used Copilot to inform and show me how to insert my data into tables, present images that I took seamlessly into my project, and navigate the formatting. I also used Copilot to push my edits from codespace onto the website as well as aid me in inputting repeated equations into excel to shorten calculation times.