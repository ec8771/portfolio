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

The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. This project develops a preliminary structural design for the bridge,
spanning a 12-meter section of the Ithaca Gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. 

---

# 1. Project Background and Engineering Objectives

## 1.1 Project background

The Ithaca community proposes constructing a lightweight pedestrian bridge across a narrow gorge. The bridge must provide safe pedestrian access while minimizing 
the quantity of structural material required. This poses constraint and optimization challenges, since increasing member dimensions improves axial strength and 
buckling resistance, but simultaneously increases material usage. On the other hand, reducing cross-sectional dimensions improves material efficiency, but this may 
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
| Left support | Pin |
| Right support | Roller |
| Structural configuration | Planar, pin-jointed truss |
| Member geometry | Straight |
| Overall configuration | Symmetric |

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

I chose a Pratt truss for design, since it puts long diagonal members in tension, while keeping shorter vertical members in compression. This design type saves material and weight. Because tension members resist buckling, thinner and lighter materials can be used. 

## 3.2 Truss Dimensions
My bridge will use 4 panels, each of the length **12/4=3m**. The diagonal length is **sqrt(3^2+2.4^2)=3.842m**. There are five bottom joints and five top joints, giving ten joints total. There are 17 members (4 bottom, 4 top, 5 vertical, and 4 diagonal). The truss will be supported by a pin at the left end and a roller at the right end.

# 4. Structural Loading and Support Reactions

## 4.1 Pedestrian loading

The total pedestrian load is: **30 kN**.

Assuming equal load distribution, each parallel longitudinal truss carries **30/2=15 kN** load, or the equivalent uniformly distributed load on each truss as **15kN/12m=1.25 kN/m**.

## 4.2 Joint loading
The overall load is transferred to the bottom chord joints. For interior joints: **(1.25)(3)=3.75kN**, while the two end joints receive **1.25(3/2)=1.875 kN**. The total applied pedestrian load on one truss is **2(1.875)+3(3.75)=15 kN**. 

## 4.3 Support reactions

The horizontal reaction is zero: **Ax=0**. Because the pedestrian loading is symmetric, **MA=0, By(12)-15(6)=0**, giving **By=7.6 kN**. **Ay+By=15**, giving **Ay=7.5 kN**. 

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
A uniform 50 × 50 × 3 mm square hollow section is selected for all truss members.

Using an idealized square hollow section: **A=B^2-(B-2t)^2=A=50^2-44^2=564 mm^2**. 
The second moment of area is **I=(B^4-(B-2t)^4)/(12)=208,492 mm^4**.

# 6. Member-Force Analysis

## 6.1 Member-force results

Equilibrium equations (**sum F_x=0**, **sum F_y=0**) are applied at each joint using method of joints. Work is shown in the diagram below, and the following table summarizes the forces for one longitudinal truss.

| Member | Connectivity | Force (kN) | Type |
|---|---|---:|---|
| Bottom chord | B0–B1 | 0.000 | Zero |
| Bottom chord | B1–B2 | +8.028 | Tension |
| Bottom chord | B2–B3 | +8.028 | Tension |
| Bottom chord | B3–B4 | 0.000 | Zero |
| Top chord | T0–T1 | -8.028 | Compression |
| Top chord | T1–T2 | -10.704 | Compression |
| Top chord | T2–T3 | -10.704 | Compression |
| Top chord | T3–T4 | -8.028 | Compression |
| Vertical | B0–T0 | -6.623 | Compression |
| Vertical | B1–T1 | -2.407 | Compression |
| Vertical | B2–T2 | -0.182 | Compression |
| Vertical | B3–T3 | -2.407 | Compression |
| Vertical | B4–T4 | -6.623 | Compression |
| Diagonal | T0–B1 | +10.281 | Tension |
| Diagonal | T1–B2 | +3.427 | Tension |
| Diagonal | T4–B3 | +10.281 | Tension |
| Diagonal | T3–B2 | +3.427 | Tension |

The maximum tensile force is **10.281 kN**, and the maximum compressive force is **10.704 kN**.

## 6.2 Self-weight and updated reactions

The total member length is **4(3)+4(3)+5(2.4)+4(3.842)=51.367 m**. The mass of one truss is **(7850)(564e-6)(51.367)=227.4 kg**. The self-weight is **W=227.4(9.81)=2.23 kN**. The total vertical load per truss is **15+2.23=17.23**. By symmetry, the updated support reactions are: ** A_y=B_y=17.23/2=8.62 kN**.

# 7. Strength and Factor-of-Safety Verification

## 7.1 Factor of Safety

The required minimum factor of safety FOS is **2.0**.

## 7.2 Tensile yielding

The maximum tensile stress is **10281/564=18.23 MPa**; therefore, **FOS_t =345/18.23=18.93**. The tensile members satisfy the required factor of safety. The maximum compressive stress is **10704/564=18.98 MPa**; therefore, **FOS_c= 345/18.98=18.18**. This indicates that compressive yielding is also not the governing failure mode.

## 7.3 Compression-member buckling

Since compression members can fail through buckling before reaching the material yield strength, Euler's buckling equation is used for assessment. For an ideal pin-ended member, K = 1, and the longest compression chord members have a length of 3m. Therefore, **P_cr = {(pi)^2(200e9)(2.08492e-7)}/{(1*3)^2}=45.7kN**. **FOS_buckling = 45.7/10.704 = 4.27. This Euler calculation exceeds the required FOS of 2.0.** Therefore, the preliminary governing failure mode is member buckling. 

# 8. Vertical Deflection Analysis

The bridge must also satisfy the maximum vertical deflection requirement of 25mm.  

# 9. Total Structural Mass Calculation

Recall that the mass of one longitudinal truss is **(7850)(564e-6)(51.367)=227.4 kg**. The self-weight is **227.4(9.81)=2.23 kN**. The total vertical load per truss is **15+2.23=17.23**. Therefore, the total mass is **227.4*2=454.8 kg**, and the total self-weight is **454.8(9.81)=4461.59 kN**.

# 10. Design Comparison


# 11. Final Engineering Recommendations
