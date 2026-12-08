---
layout: project
title: Bridge Truss Design
description: "ENGRD 2020: Statics Project"
technologies:
  - Statics
featured: true   # change to true to always show this project on your home page
image: 
imagealt: 
---

# Executive Summary

The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. This project develops a preliminary structural design for the bridge, spanning a 12-meter section of the Ithaca Gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. 

---

# 1. Project Background and Engineering Objectives

## 1.1 Project background

The Ithaca community proposes constructing a lightweight pedestrian bridge across a narrow gorge. The bridge must provide safe pedestrian access while minimizing 
the quantity of structural material required. This poses constraint and optimization challenges, since increasing member dimensions improves axial strength and 
buckling resistance, but simultaneously increases material usagef. On the other hand, reducing cross-sectional dimensions improves material efficiency, but this may 
lead to deformation.

## 1.2 Design objectives

My goal is to:
1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

---

# 2. Design Requirements

## 2.1 Specifications

| Parameter | Required specification |
|---|---:|
| Bridge span | 12.0 m |
| Bridge width | 2.0 m |
| Truss height | 2.0–3.0 m |
| Total pedestrian load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Left support, Right support | Pin, roller |
| Structural configuration | Planar, pin-jointed truss |

## 2.2 Loading Considerations
• The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
• The loading must be transferred symmetrically to the two longitudinal trusses.
• Include the self-weight of the truss members in your final design verification.
• Rigid.
• Constructed from straight members connected by idealized pin joints.
• Symmetrical about the centerline of the bridge.


# 3. Preliminary Truss Configuration

## 3.1 Truss Type

I chose a Pratt truss for design, since it puts long diagonal members in tension, while keeping shorter vertical members in compression. This design type saves material and weight. Because tension members resist buckling, thinner and lighter materials can be used. Other types of trusses considered were Warren and Howe.

## 3.2 Truss Dimensions
My bridge will use 4 panels, each of the length **12/4=3m**. The diagonal length is **sqrt(3^2+2.4^2)=3.842m**. There are five bottom joints and five top joints, giving ten joints total. There are 17 members (4 bottom, 4 top, 5 vertical, and 4 diagonal). The truss will be supported by a pin at the left end and a roller at the right end.

# 4. Structural Loading and Support Reactions

## 4.1 Pedestrian loading

The total pedestrian load is: **30 kN**.

Assuming equal load distribution, each parallel longitudinal truss carries **30/2=15 kN** load, or the equivalent uniformly distributed load on each truss as **15kN/12m=1.25 kN/m**.

## 4.2 Joint loading
The overall load is transferred to the bottom chord joints. For interior joints: **(1.25)(3)=3.75kN**, while the two end joints receive **1.25(3/2)=1.875 kN**. The total applied pedestrian load on one truss is **2(1.875)+3(3.75)=15 kN**. 

## 4.3 Support reactions

The horizontal reaction is zero: **Ax=0**. Because the pedestrian loading is symmetric, **MA=0, By(12)-15(6)=0**, giving **By=7.5 kN**. **Ay+By=15**, giving **Ay=7.5 kN**. 

# 5. Material and Cross-Section Selection

## 5.1 Material

I chose the material ASTM A500 Grade C structural steel, which is high-strength carbon steel and provides both high strength and stiffness.

Versus concrete, steel is much lighter for a given strength; versus timber: steel handles heavier loads and is more durable. I chose Grade C over Grade B, since Grade C provides a higher minimum yield strength while maintaining approximately the same elastic modulus and density. 

| Property | Value |
|---|---:|
| Yield strength | 345 MPa |
| Elastic modulus | 200 GPa |
| Density | 7,850 kg/m³ |

## 5.2 Cross-Section
I chose a uniform 50 × 50 × 3 mm square hollow section for all truss members. Using an idealized square hollow section: **A=B^2-(B-2t)^2=A=50^2-44^2=564 mm^2**. 
The second moment of area is **I=(B^4-(B-2t)^4)/(12)=208,492 mm^4**.

# 6. Member-Force Analysis

## 6.1 Member-force results

Equilibrium equations (**sum F_x=0**, **sum F_y=0**) are applied at each joint using method of joints. Work is shown in the diagram below, and the following table summarizes the forces for one longitudinal truss.

| Member | Force (kN) | Type |
|---|---|---|
| FG | 0.000 | Zero |
| GH | +8.028 | Tension |
| HI | +8.028 | Tension |
| IJ | 0.000 | Zero |
| AB | -8.028 | Compression |
| BC | -10.704 | Compression |
| CD | -10.704 | Compression |
| DE | -8.028 | Compression |
| AF | -6.623 | Compression |
| BG | -2.407 | Compression |
| CH | -0.182 | Compression |
| DI | -2.407 | Compression |
| EJ | -6.623 | Compression |
| BF | +10.281 | Tension |
| BH | +3.427 | Tension |
| DH | +10.281 | Tension |
| DJ | +3.427 | Tension |

The maximum tensile force is **10.281 kN**, and the maximum compressive force is **10.704 kN**.

## 6.2 Self-weight and updated reactions

The total member length is **4(3)+4(3)+5(2.4)+4(3.842)=51.367 m**. The mass of one truss is **(7850)(564e-6)(51.367)=227.4 kg**. The self-weight is **W=227.4(9.81)=2.23 kN**. The total vertical load per truss is **15+2.23=17.23**. By symmetry, the updated support reactions are: **A_y=B_y=17.23/2=8.62 kN**.

# 7. Strength and Factor-of-Safety Verification

## 7.1 Factor of Safety

The required minimum factor of safety FOS is **2.0**.

## 7.2 Tensile yielding

The maximum tensile stress is **10281/564=18.23 MPa**; therefore, **FOS_t =345/18.23=18.93**. The tensile members satisfy the required factor of safety. The maximum compressive stress is **10704/564=18.98 MPa**; therefore, **FOS_c= 345/18.98=18.18**. This indicates that compressive yielding is also not the governing failure mode.

## 7.3 Compression-member buckling

Since compression members can fail through buckling before reaching the material yield strength, Euler's buckling equation is used for assessment. For an ideal pin-ended member, K = 1, and the longest compression chord members have a length of 3m. Therefore, **P_cr = {(pi)^2(200e9)(2.08492e-7)}/{(1*3)^2}=45.7kN**. **FOS_buckling = 45.7/10.704 = 4.27. This Euler calculation exceeds the required FOS of 2.0.** Therefore, the preliminary governing failure mode is member buckling. 

# 8. Vertical Deflection Analysis

The bridge must also satisfy the maximum vertical deflection requirement of 25mm. Unit-load method calculation is used to analyze the real structure, and to apply a virtual unit load. 

Recall that the total vertical load per truss is **15+2.23=17.23**, and that the support reactions are **A_y=B_y=17.23/2=8.62 kN**. If we apply a 1kN downward vertical load at the center bottom joint H, the virtual support reactions would be **A_y=B_y=0.5kN**, giving a horizontal virtual reaction of zero.

| Member | Virtual Force (kN) | Type |
|---|---|---|
| FG | 0.000 | Zero |
| GH | +0.625 | Tension |
| HI | +0.625 | Tension |
| IJ | 0.000 | Zero |
| AB | -0.625 | Compression |
| BC | -1.250 | Compression |
| CD | -1.250 | Compression |
| DE | -0.625 | Compression |
| AF | -0.500 | Compression |
| BG | -0.500 | Compression |
| CH | -0.000 | Compression |
| DI | -0.500 | Compression |
| EJ | -0.500 | Compression |
| BF | +0.8004 | Tension |
| BH | +0.8004 | Tension |
| DH | +0.8004 | Tension |
| DJ | +0.8004 | Tension |

The diagonal virtual force is calculated to be **0.5/(2.4/3.842)=0.8004**. The resulting deflections are calculated and displayed below.

Given:
• L = 3
• A = 564e-6
• E = 200e9

| Member | N_i | n_i | delta_i |
|---|---|---|---|
| FG | 0.000 | 0.000 | 0.000 |
| GH | +8.028 | +0.625 | 0.133 |
| HI | +8.028 | +0.625 | 0.133 |
| IJ | 0.000 | 0.000 | 0.000 |
| AB | -8.028 | -0.625 | 0.133 |
| BC | -10.704 | -1.250 | 0.356 |
| CD | -10.704 | -1.250 | 0.356 |
| DE | -8.028 | -0.625 | 0.133 |
| AF | -6.623 | -0.500 | 0.070 |
| BG | -2.407 | -0.500 | 0.026 |
| CH | -0.182 | -0.000 | 0.000 |
| DI | -2.407 | -0.500 | 0.026 |
| EJ | -6.623 | -0.500 | 0.070 |
| BF | +10.281 | +0.8004 | 0.280 |
| BH | +3.427 | +0.8004 | 0.093 |
| DH | +10.281 | +0.8004 | 0.280 |
| DJ | +3.427 | +0.8004 | 0.093 |

The sum of all vertical deflections delta_i from all 17 members is 2.185 mm, which is less than the maximum allowable vertical deflection of 25 mm. 

# 9. Total Structural Mass Calculation

Recall that the mass of one longitudinal truss is **(7850)(564e-6)(51.367)=227.4 kg**. The self-weight is **227.4(9.81)=2.23 kN**. The total vertical load per truss is **15+2.23=17.23 kN**. Therefore, the total mass is **227.4*2=454.8 kg**, and the total self-weight is **454.8(9.81)=4,461.59 N = 4.46 kN**.

# 10. Design Comparison

This proposed design satisfies all FOS calculations (tensile and compressive stress, buckling, and vertical deflection requirements). However, by considering alternative cross-sections, the total structural mass can be reduced, while still satisfying design requirements (**FOS_minimum >= 2, delta_maximum <= 25 mm**). Because our original design dimensions are 50 x 50 x 3 mm, below are several example designs of the same steel material and initial truss geometry, but with smaller cross-sectional areas.

| Design | Cross-section (mm) | Cross-sectional Area (mm^2) | Total Mass | FOS_min | delta_max |
|---|---|---|---|---|---|
| A | 50 x 50 x 3 | 564 | 454.8 kg | | |
| B | 40 x 40 x 3 | 444 |


# 11. Final Engineering Recommendations
