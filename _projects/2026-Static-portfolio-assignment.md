---
layout: project
title: Lightweight Pedestrian Bridge | Warren Truss
description: ENGRD 2020 structural design, member sizing, and weight reduction
technologies:
  - Google Sheets
  - Python
featured: false
image: /assets/images/warren/final_design.png
imagealt: Dimensioned four-panel Warren truss with three steel tube sizes
permalink: /projects/warren-truss-bridge/
---

<style>
.project-hero {
    width: 100% !important;
    height: auto !important;
    max-height: none !important;
    aspect-ratio: auto !important;
    object-fit: contain !important;
}
</style>

## Executive summary

This portfolio project develops a conceptual 12 m pedestrian bridge over a narrow gorge. My selected configuration consists of two identical four panel Warren trusses, each with a height of 2.5 m and spaced 2 m apart. I chose a Warren truss based on the recommendation of my TA, Sai Pratyush Akula. My design uses structural steel square hollow sections and idealized pin joints. The objective of this assignment was to minimize the mass of the longitudinal truss members while maintaining a factor of safety of at least 2 and a maximum allowable vertical deflection of 25 mm under the specified 30 kN pedestrian load and member self weight.

To minimize the weight of my design, I compared ten different sizing configurations using equilibrium equations, axial stress calculations, Euler buckling, and the unit load method. I used Python to automate the repetitive engineering calculations associated with changing the cross sectional dimensions of the members.

The lightest configuration that satisfied all the specified numerical design requirements had a total modeled mass of 176.40 kg, a minimum yielding factor of safety of 7.59, a minimum Euler buckling factor of safety of 2.036, and a maximum vertical deflection of 3.54 mm. By adjusting the cross sectional dimensions of the members, I was able to achieve a 62.99% mass reduction compared to my initial design, which used the same cross section for all members. Although my final design meets the specified numerical requirements, its relatively small buckling safety margin makes it suitable as a conceptual classroom design rather than a recommendation for actual bridge construction.

![Final Warren truss with member groups and dimensions]({{ '/assets/images/warren/final_design.png' | relative_url }})


## 1. Design objectives and geometry

| Requirement | Target |
| --- | --- |
| Span | 12 m |
| Truss height | 2–3 m |
| Bridge width | 2 m |
| Total pedestrian load | 30 kN, uniformly distributed |
| Supports | Pin at A; roller at E |
| Configuration | Symmetric, rigid, planar pin-jointed trusses |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Self-weight | Include member self-weight in final verification |

I chose a Warren truss based on the recommendation of my TA, Sai Pratyush Akula. One of the reasons, beside the recommendation, I decided to go with this design was that its triangular geometry provides structural rigidity without the need for additional vertical members. Since the objective of this assignment is to minimize the weight of the structure, I wanted to keep the number of members relatively low. I divided the 12 m span into four equal panels, each measuring 3 m, which also made the member force calculations more manageable. 

For the height of the truss, I considered the given range of 2–3 m and decided to go with 2.5 m. Although increasing the height could reduce the forces acting on the chord members, it would also increase the length of the diagonal members and their weight. I chose 2.5 m as a reasonable balance between these two factors. With these dimensions, each triangle has a horizontal length of 3 m and two diagonal lengths of approximately 2.915 m, making the triangles nearly equilateral.

To simplify my analysis, I made the assumption that the pedestrian load is equally distributed between the two longitudinal trusses and transferred through the five bottom joints of each truss. Since both trusses have identical dimensions and loading conditions, I only needed to perform the structural analysis on one of them. The drawings below show the geometry and overall arrangement of my design.

![Initial dimensioned side elevation with joints A through I]({{ '/assets/images/warren/geometry.png' | relative_url }})

![Plan view showing 2 m spacing between longitudinal trusses]({{ '/assets/images/warren/plan.png' | relative_url }})


Each diagonal has a horizontal projection of 1.5 m and a vertical projection of 2.5 m.

- Panel length: L<sub>panel</sub> = 12 / 4 = 3 m
- Diagonal length: L<sub>d</sub> = √(1.5<sup>2</sup> + 2.5<sup>2</sup>) = 2.915476 m
- Diagonal angle: θ = arctan(2.5 / 1.5) = 59.04°
- Direction cosines: c = cos θ = 0.514496; s = sin θ = 0.857493.

### Joint coordinates

I set joint A as the origin of my coordinate system and assigned coordinates to each of the remaining joints based on the panel length of 3 m and the truss height of 2.5 m. By defining the location of each joint numerically, I was able to use these coordinates as inputs for my Python script to calculate the member lengths and their horizontal and vertical force components.

| Joint | x (m) | y (m) |
| --- | --- | --- |
| A | 0.0 | 0.0 |
| B | 3.0 | 0.0 |
| C | 6.0 | 0.0 |
| D | 9.0 | 0.0 |
| E | 12.0 | 0.0 |
| F | 1.5 | 2.5 |
| G | 4.5 | 2.5 |
| H | 7.5 | 2.5 |
| I | 10.5 | 2.5 |

### Support selection and structural stability

Following the given design requirements, I placed a pin support at joint A and a roller support at joint E. The pin support prevents both horizontal and vertical movement, while the roller support prevents vertical movement but allows horizontal movement. Both supports allow rotation. An advantage of this support configuration is that it allows the steel truss to expand and contract horizontally with changes in temperature without developing unnecessary thermal stresses.

My truss consists of 9 joints, 15 members, and 3 support reactions. To check whether my design is statically determinate, I used the following relationship:

m + r = 15 + 3 = 18 = 2j

Given that the triangular arrangement provides in plane rigidity and the supports prevent rigid body motion, my truss is both stable and statically determinate in its plane. This allows me to calculate the support reactions and internal member forces using the equilibrium equations we learned in class.


## 2. Free body diagram and support reactions

The load per truss is 30/2 = 15 kN. The equivalent distributed load is 15/12 = 1.25 kN/m. Using tributary lengths, the end joint loads are 1.875 kN each and interior joint loads are 3.750 kN each. These sum to 15 kN.

![Pedestrian-load free-body diagram with support reactions]({{ '/assets/images/warren/fbd_initial.png' | relative_url }})

The pin support at joint A provides horizontal and 
vertical reaction components, A<sub>x</sub> and 
A<sub>y</sub>, while the roller support at joint E 
provides only a vertical reaction, E<sub>y</sub>. 
Since all applied loads are vertical and symmetrically 
distributed, A<sub>x</sub> = 0 and 
A<sub>y</sub> = E<sub>y</sub> = 7.500 kN.

For my preliminary analysis, I excluded member self weight and took counterclockwise moments as positive:

- ΣF<sub>x</sub> = 0 gives A<sub>x</sub> = 0.
- ΣM<sub>A</sub> = 12E<sub>y</sub> − 3.75(3) − 3.75(6) − 3.75(9) − 1.875(12) = 0, giving E<sub>y</sub> = 7.50 kN.
- ΣF<sub>y</sub> = A<sub>y</sub> + E<sub>y</sub> − 15 = 0 gives A<sub>y</sub> = 7.50 kN.

## 3. Method of joints

To determine the internal member forces, I used the method of joints and initially assumed that all members were in tension. A positive result indicates tension, while a negative result indicates compression. At each joint, I applied the horizontal and vertical equilibrium equations. Since the geometry and loading are symmetrical, I solved for the member forces on the left half of the truss and used symmetry to determine the remaining member forces.

| Joint | Equilibrium equations | Member forces (kN) |
| :---: | --- | --- |
| A | ΣF<sub>y</sub> = 0: 7.5 − 1.875 + s F<sub>AF</sub> = 0<br>ΣF<sub>x</sub> = 0: F<sub>AB</sub> + c F<sub>AF</sub> = 0 | F<sub>AF</sub> = −6.560<br>F<sub>AB</sub> = +3.375 |
| F | ΣF<sub>y</sub> = 0: −s(F<sub>AF</sub> + F<sub>BF</sub>) = 0<br>ΣF<sub>x</sub> = 0: −c F<sub>AF</sub> + c F<sub>BF</sub> + F<sub>FG</sub> = 0 | F<sub>BF</sub> = +6.560<br>F<sub>FG</sub> = −6.750 |
| B | ΣF<sub>y</sub> = 0: s(F<sub>BF</sub> + F<sub>BG</sub>) − 3.75 = 0<br>ΣF<sub>x</sub> = 0: −F<sub>AB</sub> − c F<sub>BF</sub> + c F<sub>BG</sub> + F<sub>BC</sub> = 0 | F<sub>BG</sub> = −2.187<br>F<sub>BC</sub> = +7.875 |
| G | ΣF<sub>y</sub> = 0: −s(F<sub>BG</sub> + F<sub>CG</sub>) = 0<br>ΣF<sub>x</sub> = 0: −F<sub>FG</sub> − c F<sub>BG</sub> + c F<sub>CG</sub> + F<sub>GH</sub> = 0 | F<sub>CG</sub> = +2.187<br>F<sub>GH</sub> = −9.000 |
| C | ΣF<sub>y</sub> = 0: s(F<sub>CG</sub> + F<sub>CH</sub>) − 3.75 = 0<br>ΣF<sub>x</sub> = 0: −F<sub>BC</sub> − c F<sub>CG</sub> + c F<sub>CH</sub> + F<sub>CD</sub> = 0 | Both equations satisfied by symmetry |

The calculations above determine the member forces under pedestrian loading alone. I applied the same equilibrium equations in the subsequent design iterations while accounting for the self weight of each configuration.

## 4. Material and cross-section selection

For my material selection, I used the properties of ASTM A709 Grade 345 steel provided in the SI material-properties appendix of our textbook (page A7, High-strength low-alloy steel). The material properties used in my calculations are a yield strength of 345 MPa, an elastic modulus of 200,000 MPa, and a density of 7,860 kg/m³. I chose steel because of its high stiffness and its ability to resist deformation under loading. I also decided to use square hollow sections rather than solid sections because they provide bending stiffness about both principal axes while requiring less material. This was particularly important for the compression members, where the area moment of inertia directly affects their resistance to buckling. For my analysis, I assumed that the selected square hollow sections have the material properties listed in the textbook. However, the appendix does not specify whether these tube dimensions are commercially available in ASTM A709 Grade 345 steel.

For an idealized square tube of outer width b and wall thickness t:

- A = b<sup>2</sup> − (b − 2t)<sup>2</sup>
- I = [b<sup>4</sup> − (b − 2t)<sup>4</sup>]/12
- Member mass = ρAL (convert mm<sup>3</sup> to m<sup>3</sup>).

For my initial design, I used a uniform 60 × 60 × 3 mm square hollow section with A = 684 mm<sup>2</sup> and I = 371,412 mm<sup>4</sup>. Each truss consists of seven horizontal and eight diagonal members, totaling 44.3238 m in length. I calculated the combined mass of the two trusses as 2(7860)(684 × 10<sup>−6</sup>)(44.3238) = 476.59 kg.

From my preliminary analysis, I identified GH as the critical compression member with a force of 9.00 kN. I calculated its axial stress as 9000/684 = 13.16 MPa, giving a yielding factor of safety of 345/13.16 = 26.22. Using Euler's buckling equation for ideal pin-ended members, I calculated a critical buckling load of π<sup>2</sup>(200000)(371412)/3000<sup>2</sup> = 81.46 kN, giving a buckling factor of safety of 9.05. These preliminary calculations exclude member self-weight, which I accounted for in the following design iterations.

## 5. Self-weight and safety criteria

For each design configuration, I calculated the mass of each member and distributed half of its weight to each end joint, using a gravitational acceleration of 9.81 m/s<sup>2</sup>. This allowed me to account for member self-weight while maintaining the equivalent vertical force and moment. I then recalculated the support reactions and internal member forces using the updated joint loads.

To evaluate the safety of each design, I used the axial stress and buckling equations we learned in class:

- **Axial stress:** σ = N/A, where positive values indicate tension and negative values indicate compression.
- **Yielding factor of safety:** FS<sub>y</sub> = F<sub>y</sub>/&#124;σ&#124; for both tension and compression.
- **Euler buckling load:** P<sub>cr</sub> = π<sup>2</sup>EI/(KL)<sup>2</sup>, where K = 1 for ideal pin-ended members.
- **Buckling factor of safety:** FS<sub>b</sub> = P<sub>cr</sub>/&#124;N&#124; for compression members.
- Both applicable factors of safety must be at least 2.0.
- Truss deflection is calculated using the unit-load method (Section 8), and the maximum absolute vertical joint displacement must not exceed 25 mm.

## 6. Design iterations and mass reduction

For my initial design, I used the same 60 × 60 × 3 mm square hollow section for all members to establish a conservative baseline. I then tested smaller uniform sections to see how much weight I could reduce.

From my method of joints analysis, I noticed that different members experience different magnitudes and types of internal forces. This meant that using the same cross sectional dimensions for every member was not necessarily the most efficient approach.

Although all members use the same steel material, I divided them into three groups based on their internal forces:

- **Major compression members:** Larger cross sections provide a greater area moment of inertia and increased resistance to Euler buckling.
- **Minor compression members:** Smaller cross sections can be used because these members experience lower compressive forces.
- **Tension members:** These members do not experience Euler buckling under tensile loading, allowing smaller cross sections to be used while satisfying the yielding and deflection requirements.

For my design iterations, I kept the height, panel count, steel grade, and support configuration constant to focus on how changing the cross sectional dimensions affects the weight and structural performance of my truss. The smallest outer width I tested was 25 mm, and the smallest wall thickness was 2 mm.

Since changing the cross sectional dimensions also changes the self weight of the truss, I had to recalculate the support reactions, member forces, stresses, factors of safety, and vertical deflection for each design. Rather than manually repeating these calculations ten times, I used Python to automate the process using the equations discussed throughout this project.

This allowed me to identify the lightest configuration that still satisfied all the numerical design requirements. The results of all ten design iterations are shown in the table below.

| Design / sections (outer width × wall, mm) | Mass (kg), both trusses | Min yield FS | Min buckling FS | Max. deflection (mm) | Result |
| --- | --- | --- | --- | --- | --- |
| D1: uniform 60x60x3 | 476.59 | 22.58 | 7.795 | 1.403 | Pass |
| D2: uniform 40x40x3 | 309.37 | 15.41 | 2.250 | 2.054 | Pass |
| D3: uniform 40x40x2.5 | 261.29 | 13.21 | 1.977 | 2.395 | Fail |
| D4: grouped 45/40/30, t=3 | 278.72 | 12.91 | 3.324 | 2.270 | Pass |
| D5: grouped 45x3 / 35x2.5 / 25x2 | 215.74 | 7.50 | 3.397 | 3.234 | Pass |
| D6: grouped 40x3 / 35x2.5 / 25x2 | 201.75 | 7.53 | 2.334 | 3.336 | Pass |
| D7: grouped 40x2.5 / 35x2.5 / 25x2 | 185.66 | 7.56 | 2.029 | 3.497 | Pass |
| D8: grouped 40x3 / 30x2 / 25x2 | 192.49 | 7.56 | 2.343 | 3.381 | Pass |
| D9: grouped 40x2.5 / 30x2 / 25x2 | 176.40 | 7.59 | 2.036 | 3.540 | Pass |
| D10: grouped 35x3 / 30x2 / 25x2 | 178.50 | 7.59 | 1.524 | 3.516 | Fail |

For designs with grouped cross sections, the three listed sizes correspond to major compression, minor compression, and tension members, respectively. For D4, I used a wall thickness of 3 mm for all three groups.

![Bar chart comparing ten design masses and pass or fail status]({{ '/assets/images/warren/comparison.png' | relative_url }})

Of the ten designs I tested, D3 and D10 failed to meet the buckling requirement. I selected D9 because it had the lowest mass while satisfying all the design requirements. However, D8 is also a reasonable alternative with a mass of 192.49 kg and a buckling factor of safety of 2.343. Although D8 is 16.09 kg heavier than D9, it provides a greater safety margin against buckling. I ultimately selected D9 because the main objective of this assignment was to minimize mass.

## 7. Final design verification (D9)

![Cross sections of the three selected square tubes]({{ '/assets/images/warren/sections.png' | relative_url }})


| Group | Members | Section (mm) | A (mm<sup>2</sup>) | I (mm<sup>4</sup>) |
| --- | --- | --- | --- | --- |
| Major compression | FG, GH, HI, AF, EI | 40 × 40 × 2.5 | 375 | 88281.25 |
| Minor compression | BG, DH | 30 × 30 × 2 | 224 | 29418.67 |
| Tension | AB, BC, CD, DE, BF, CG, CH, DI | 25 × 25 × 2 | 184 | 16345.33 |

### 7.1 Mass and loading

As an example, member AB has A = 184 mm<sup>2</sup> and L = 3000 mm, giving a mass of 7860(184 × 3000 × 10<sup>−9</sup>) = 4.3387 kg. I distributed its weight of 42.563 N equally between joints A and B and applied the same process to all remaining members.

| Member group | Quantity per truss | Mass per truss (kg) |
| --- | --- | --- |
| Major compression | 5 | 43.714 |
| Minor compression | 2 | 10.266 |
| Tension | 8 | 34.221 |
| Total | 15 | 88.201 |

I calculated the combined mass of the two longitudinal trusses to be 176.402 kg, giving a total self weight of 1.7305 kN. Including the pedestrian load and member self-weight, the total downward load acting on one truss is 15 + 0.8653 = 15.8653 kN.

| Joint | Pedestrian (kN) | Self-weight (kN) | Total downward (kN) |
| --- | --- | --- | --- |
| A | 1.8750 | 0.0634 | 1.9384 |
| B | 3.7500 | 0.0884 | 3.8384 |
| C | 3.7500 | 0.0839 | 3.8339 |
| D | 3.7500 | 0.0884 | 3.8384 |
| E | 1.8750 | 0.0634 | 1.9384 |
| F | -0.0000 | 0.1062 | 0.1062 |
| G | -0.0000 | 0.1326 | 0.1326 |
| H | -0.0000 | 0.1326 | 0.1326 |
| I | -0.0000 | 0.1062 | 0.1062 |

By symmetry, A<sub>y</sub> = E<sub>y</sub> = 7.932627 kN; A<sub>x</sub> = 0. Taking moments about A independently gives the same reaction because the vertical load resultant acts at x = 6 m.

![Final free-body diagram including nodal member self-weight]({{ '/assets/images/warren/fbd_final.png' | relative_url }})

### 7.2 Complete member force analysis with self weight

Using the updated joint loads that include both pedestrian loading and member self weight, I repeated the method of joints analysis from Section 3. In the following calculations, P<sub>A</sub> through P<sub>I</sub> represent the total downward loads acting at each joint. All forces are expressed in kN, and the calculations use the unrounded values from the CSV file.

| Joint | Equations and results |
| --- | --- |
| A | F<sub>AF</sub> = (P<sub>A</sub> − A<sub>y</sub>)/s = -6.990373; F<sub>AB</sub> = −c F<sub>AF</sub> = 3.596517 |
| F | F<sub>BF</sub> = −P<sub>F</sub>/s − F<sub>AF</sub> = 6.866518; F<sub>FG</sub> = c(F<sub>AF</sub> − F<sub>BF</sub>) = -7.129311 |
| B | F<sub>BG</sub> = P<sub>B</sub>/s − F<sub>BF</sub> = -2.390186; F<sub>BC</sub> = F<sub>AB</sub> + c(F<sub>BF</sub> − F<sub>BG</sub>) = 8.359052 |
| G | F<sub>CG</sub> = −P<sub>G</sub>/s − F<sub>BG</sub> = 2.235544; F<sub>GH</sub> = F<sub>FG</sub> + c(F<sub>BG</sub> − F<sub>CG</sub>) = -9.509230 |
| C | F<sub>CH</sub> = F<sub>CG</sub>; F<sub>CD</sub> = F<sub>BC</sub>; verify 2s F<sub>CG</sub> = P<sub>C</sub> |
| Right half | F<sub>DE</sub> = F<sub>AB</sub>; F<sub>HI</sub> = F<sub>FG</sub>; F<sub>EI</sub> = F<sub>AF</sub>; F<sub>DI</sub> = F<sub>BF</sub>; F<sub>DH</sub> = F<sub>BG</sub>, using symmetry |

| Member | Length (m) | Section b × t (mm) | Pedestrian only (kN) | Final N (kN) | Stress (MPa) | Yield FS | Euler P<sub>cr</sub> (kN) | Buckling FS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AB | 3.000 | 25 × 2 | 3.375 | 3.597 | 19.55 | 17.65 | — | — |
| BC | 3.000 | 25 × 2 | 7.875 | 8.359 | 45.43 | 7.59 | — | — |
| CD | 3.000 | 25 × 2 | 7.875 | 8.359 | 45.43 | 7.59 | — | — |
| DE | 3.000 | 25 × 2 | 3.375 | 3.597 | 19.55 | 17.65 | — | — |
| FG | 3.000 | 40 × 2.5 | -6.750 | -7.129 | -19.01 | 18.15 | 19.362 | 2.716 |
| GH | 3.000 | 40 × 2.5 | -9.000 | -9.509 | -25.36 | 13.61 | 19.362 | 2.036 |
| HI | 3.000 | 40 × 2.5 | -6.750 | -7.129 | -19.01 | 18.15 | 19.362 | 2.716 |
| AF | 2.915 | 40 × 2.5 | -6.560 | -6.990 | -18.64 | 18.51 | 20.501 | 2.933 |
| BF | 2.915 | 25 × 2 | 6.560 | 6.867 | 37.32 | 9.24 | — | — |
| BG | 2.915 | 30 × 2 | -2.187 | -2.390 | -10.67 | 32.33 | 6.832 | 2.858 |
| CG | 2.915 | 25 × 2 | 2.187 | 2.236 | 12.15 | 28.40 | — | — |
| CH | 2.915 | 25 × 2 | 2.187 | 2.236 | 12.15 | 28.40 | — | — |
| DH | 2.915 | 30 × 2 | -2.187 | -2.390 | -10.67 | 32.33 | 6.832 | 2.858 |
| DI | 2.915 | 25 × 2 | 6.560 | 6.867 | 37.32 | 9.24 | — | — |
| EI | 2.915 | 40 × 2.5 | -6.560 | -6.990 | -18.64 | 18.51 | 20.501 | 2.933 |

Positive values indicate tension and negative values compression. The Euler check applies only to compression members.

![Final member forces labeled in kN]({{ '/assets/images/warren/forces.png' | relative_url }})

### 7.3 Governing safety factors

From my final member force analysis, I found that BC and CD have the lowest yielding factor of safety. Their axial stress is σ = 8359.052/184 = 45.430 MPa, giving FS<sub>y</sub> = 345/45.430 = 7.594.

For buckling, I identified GH as the critical member, with I = 88281.25 mm<sup>4</sup>, L = 3000 mm, and K = 1. Using Euler's buckling equation, I calculated P<sub>cr</sub> = π<sup>2</sup>(200000)(88281.25)/3000<sup>2</sup> = 19.3622 kN, giving FS<sub>b</sub> = 19.3622/9.5092 = 2.036. The critical buckling stress of 51.63 MPa is below the yield strength of steel, supporting the use of elastic buckling analysis for this idealized model. Although both factors of safety meet the minimum requirement, GH has a relatively small buckling safety margin.

## 8. Vertical deflection unit load method

To calculate the vertical deflection of my truss, I used the unit load method permitted by the assignment, which builds on the axial deformation equation ΔL = NL/(AE) that we learned in class. I calculated the downward displacement at each joint using:

**δ = Σ [N<sub>i</sub> n<sub>i</sub> L<sub>i</sub> / (A<sub>i</sub> E)]**

Here, N<sub>i</sub> represents the actual member force including self weight, and n<sub>i</sub> represents the member force per unit virtual load. I used N, mm, and MPa consistently to obtain the displacement in mm.

To calculate the vertical deflection at joint C, I removed the actual loads from the virtual system and applied a downward virtual load of 1 N at C, giving virtual support reactions of 0.5 N each. At joint A, n<sub>AF</sub> = −0.5/s = −0.583095 and n<sub>AB</sub> = −c n<sub>AF</sub> = +0.300. I repeated the method of joints to determine the remaining coefficients shown below.

| Member | N (kN) | n<sub>i</sub> at C | L (mm) | A (mm<sup>2</sup>) | Contribution (mm) |
| --- | --- | --- | --- | --- | --- |
| AB | 3.5965 | 0.300000 | 3000.00 | 184 | 0.087958 |
| BC | 8.3591 | 0.900000 | 3000.00 | 184 | 0.613300 |
| CD | 8.3591 | 0.900000 | 3000.00 | 184 | 0.613300 |
| DE | 3.5965 | 0.300000 | 3000.00 | 184 | 0.087958 |
| FG | -7.1293 | -0.600000 | 3000.00 | 375 | 0.171103 |
| GH | -9.5092 | -1.200000 | 3000.00 | 375 | 0.456443 |
| HI | -7.1293 | -0.600000 | 3000.00 | 375 | 0.171103 |
| AF | -6.9904 | -0.583095 | 2915.48 | 375 | 0.158448 |
| BF | 6.8665 | 0.583095 | 2915.48 | 184 | 0.317203 |
| BG | -2.3902 | -0.583095 | 2915.48 | 224 | 0.090699 |
| CG | 2.2355 | 0.583095 | 2915.48 | 184 | 0.103272 |
| CH | 2.2355 | 0.583095 | 2915.48 | 184 | 0.103272 |
| DH | -2.3902 | -0.583095 | 2915.48 | 224 | 0.090699 |
| DI | 6.8665 | 0.583095 | 2915.48 | 184 | 0.317203 |
| EI | -6.9904 | -0.583095 | 2915.48 | 375 | 0.158448 |

For member BC, I calculated its contribution as (8359.052)(0.9)(3000)/(184 × 200000) = 0.613300 mm. Summing the contributions of all 15 members gave a downward deflection of δ<sub>C</sub> = 3.540413 mm. I repeated this process to determine the vertical deflection at each unsupported joint.

| Joint | Downward deflection (mm) |
| --- | --- |
| A | 0.0000 |
| B | 2.5154 |
| C | 3.5404 |
| D | 2.5154 |
| E | 0.0000 |
| F | 1.1869 |
| G | 3.2198 |
| H | 3.2198 |
| I | 1.1869 |

![Bottom chord joint deflections, exaggerated plot scale]({{ '/assets/images/warren/deflection.png' | relative_url }})

The maximum vertical deflection I calculated was **3.540 mm** at joint C, which is well below the allowable limit of 25 mm. This calculation only accounts for the displacement of the longitudinal truss joints and does not include local bending of the deck.

## 9. Final design and recommendations

![Final dimensioned design with three cross-section sizes]({{ '/assets/images/warren/final_design.png' | relative_url }})


| Requirement | Result | Status |
| --- | --- | --- |
| Span / height / width | 12 / 2.5 / 2 m | Pass |
| Pedestrian load | 30 kN shared by both trusses | Pass |
| Self-weight | 1.731 kN for both trusses | Pass |
| Pin / roller; planar rigidity | Triangulated; full rank equilibrium | Pass (in-plane) |
| Minimum yielding FS ≥ 2 | 7.594 | Pass |
| Minimum buckling FS ≥ 2 | 2.036 | Pass |
| Maximum vertical displacement ≤ 25 mm | 3.540 mm | Pass |
| Minimize modeled structural weight | 62.99% reduction from D1 | Satisfied within tested designs |

My final design satisfies all the specified numerical design requirements under the combined pedestrian loading and member self weight within the assumptions of my truss model.

Throughout my design iterations, I found that buckling of the compression members was the governing constraint rather than material yielding or vertical deflection. By assigning larger cross sections to critical compression members and smaller cross sections to the remaining members, I was able to reduce the total modeled structural mass from 476.59 kg to 176.40 kg, achieving a 62.99% reduction.

I selected D9 because it was the lightest configuration I tested that satisfied all the design requirements. However, I would also consider D8 as an alternative if a greater safety margin against buckling were desired.