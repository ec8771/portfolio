---
layout: project
title: Bridge Truss Design
description: "ENGRD 2020: Statics Project"
technologies:
  - Statics
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge_diagram.jpg
imagealt: "Bridge Truss Diagram"
---

# Executive Summary

This project develops a preliminary pin-jointed truss design for a 12-meter pedestrian bridge across the Ithaca Gorge. The design is evaluated against a 30 kN total pedestrian load, a minimum factor of safety of 2.0, and a maximum vertical deflection of 25 mm. Two longitudinal trusses share the pedestrian load equally.

Three idealized square hollow-section (SHS) sizes were compared: 30 × 30 × 3 mm, 40 × 40 × 3 mm, and 50 × 50 × 3 mm. The 30 mm and 40 mm designs do not meet the specified Euler buckling FOS. The 50 × 50 × 3 mm design is the lightest of the three proposals that meets the design requirements. 

---

# 1. Project Background and Engineering Objectives

## 1.1 Project background

The Ithaca community proposes constructing a lightweight pedestrian bridge across a narrow gorge. The bridge must provide safe pedestrian access while minimizing the quantity of structural material required. This poses constraint and optimization challenges, since increasing member dimensions improves axial strength and buckling resistance, but simultaneously increases material usage. On the other hand, reducing cross-sectional dimensions improves material efficiency, but this may lead to deformation.

## 1.2 Design objectives

Objectives:
1. Propose a suitable truss configuration.
2. Select appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verify that the structure meets the required factor of safety.
4. Minimize the total weight of the structure while satisfying all design requirements.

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

## 2.2 Loading considerations
• The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
• The loading must be transferred symmetrically to the two longitudinal trusses.
• Include the self-weight of the truss members in your final design verification.
• Rigid.
• Constructed from straight members connected by idealized pin joints.
• Symmetrical about the centerline of the bridge.

---
# 3. Preliminary Truss Configuration

## 3.1 Truss type

I chose a modified-Pratt truss for design. A regular Pratt truss puts long diagonal members in tension, while keeping shorter vertical members in compression. The finalized truss is symmetric and four-panel triangulated, with long diagonal members in compression. 

## 3.2 Truss dimensions
My bridge will use 4 panels, each of the length **12/4=3m**. The diagonal length is **sqrt(3^2+2.4^2)=3.842m**. There are five bottom joints and five top joints, giving ten joints total. There are 17 members (4 bottom, 4 top, 5 vertical, and 4 diagonal). The truss will be supported by a pin at the left end and a roller at the right end.

| Member group | Members | # |
|---|---|---:|
| Top chord | AB, BC, CD, DE | 4 |
| Bottom chord | FG, GH, HI, IJ | 4 |
| Verticals | AF, BG, CH, DI, EJ | 5 |
| Diagonals | AG, BH, DH, EI | 4 |

---
# 4. Structural Loading and Support Reactions

## 4.1 Pedestrian loading

The total pedestrian load is: **30 kN**.

Assuming equal load distribution, each parallel longitudinal truss carries **30/2=15 kN** load, or the equivalent uniformly distributed load on each truss as **15kN/12m=1.25 kN/m**.

## 4.2 Joint loading
The overall load is transferred to the bottom chord joints. For the three interior joints: **(1.25)(3)=3.75kN**, while the two end joints receive **1.25(3/2)=1.875 kN**. The total applied pedestrian load on one truss is **2(1.875)+3(3.75)=15 kN**, and the sum of all tributary lengths is **1.875(2)+3.750(3)=12m**. In other words, the three interior joints each carry one full 3m panel length, while the two end joints each carry half a panel length.

## 4.3 Support reactions

The horizontal reaction is zero: **Ax=0**. Because the pedestrian loading is symmetric, **MA=0, By(12)-15(6)=0**, giving **By=7.5 kN**. **Ay+By=15**, giving **Ay=7.5 kN**. 

---
# 5. Material and Cross-Section Selection

## 5.1 Material

I chose the material ASTM A500 Grade C structural steel, which is high-strength carbon steel and provides both high strength and stiffness.

Versus concrete, steel is much lighter for a given strength; versus timber: steel handles heavier loads and is more durable. I chose Grade C over Grade B, since Grade C provides a higher minimum yield strength while maintaining approximately the same elastic modulus and density. 

| Property | Value |
|---|---:|
| Yield strength | 345 MPa |
| Elastic modulus | 200 GPa |
| Density | 7,850 kg/m^3 |

## 5.2 Cross-Section
Three uniform square hollow sections were compared in this proposal. The three candidate sections were evaluated using the same truss geometry, material properties, with the only difference being the cross-sectional area. Using an idealized square hollow section: **A=B^2-(B-2t)^2**. The second moment of area is **I=(B^4-(B-2t)^4)/(12)**.

| Design | Cross-section (mm) | Cross-sectional Area (mm^2) | Second Moment (mm^4) | 
|---|---|---|---|
| A | 40 x 40 x 3 | 444 | 101,972 |
| B | 50 x 50 x 3 | 564 | 208,492 |
| C | 30 x 30 x 3 | 324 | 39,852 |

---
# 6. Member-Force Analysis

## 6.1 Member-force results

Equilibrium equations (**sum F_x=0**, **sum F_y=0**) are applied at each joint using method of joints. Work is shown in the diagram below, and the following table summarizes the forces for one longitudinal truss.

| Member | Force (kN) | Force type |
|---|---|---|
| AB | 0.000 | Zero-force |
| BC | +10.421 | Tension |
| CD | +10.421 | Tension |
| DE | 0.000 | Zero-force |
| FG | −7.816 | Compression |
| GH | −7.816 | Compression |
| HI | −7.816 | Compression |
| IJ | −7.816 | Compression |
| AF | −6.411 | Compression |
| BG | −0.144 | Compression |
| CH | +3.894 | Tension |
| DI | −0.144 | Compression |
| EJ | −6.411 | Compression |
| BF | +10.009 | Tension |
| CG | −3.336 | Compression |
| CI | −3.336 | Compression |
| DJ | +10.009 | Tension |

The maximum tensile force is **10.421 kN**, and the maximum compressive force is **7.816 kN**.

## 6.2 Self-weight and updated reactions

The total member length is **4(3)+4(3)+5(2.4)+4(3.842)=51.367 m**. The mass of one truss is **(7850)(444e-6)(51.367)=179.0 kg**. The self-weight is **W=179.0(9.81)=1756.33 N = 1.756 kN**. The total vertical load per truss is **15+1.756=16.756**. By symmetry, the updated support reactions are: **A_y=B_y=16.756/2=8.378 kN**. The horizontal reaction remains zero.

![Bridge Truss Free Body Diagram](/assets/images/bridge_fbd.jpg)
---
# 7. Strength and Factor-of-Safety Verification

## 7.1 Factor of Safety

The required minimum factor of safety FOS is **2.0**. The following checks are shown for the selected 40 x 40 x 3 mm design.

## 7.2 Tensile yielding

The maximum tensile stress is **10.421/444=23.47 MPa**; therefore, **FOS_t =345/23.47=14.70**. The tensile members satisfy the required factor of safety (14.70 > 2). The maximum compressive stress is **7.816/444=17.60 MPa**; therefore, **FOS_c= 345/17.60=19.60**. The compressive members satisfy the required factor of safety (19.60 > 2).

## 7.3 Compression-member buckling

Since compression members can fail through buckling before reaching the material yield strength, Euler's buckling equation is used for buckling assessment. For an ideal pin-ended member, K = 1, and the longest compression chord members have a length of 3m. Therefore, **P_cr = {(pi)^2(200e9)(1.0197e-7)}/{(1*3)^2}=22.36kN**. **FOS_buckling = 22.36/7.816 = 2.86.** This Euler calculation exceeds the required FOS of 2.0.

---
# 8. Vertical Deflection Analysis

The bridge must also satisfy the maximum vertical deflection requirement of 25mm. Unit-load method calculation is used to analyze the real structure, and to apply a virtual unit load. If we apply a 1kN downward vertical load at the center bottom joint H, the virtual support reactions would be **A_y=B_y=0.5kN**, giving a horizontal virtual reaction of zero.Vertical deflection at the center bottom joint C is evaluated using the unit-load method:

| Member | Virtual Force (kN) |
|---|---|
| BC, CD | +1.250 |
| FG, GH, HI, IJ | −0.625 |
| AF, EJ | −0.500 |
| BF, DJ | +0.800 |
| BH, DH | −0.800 |
| AB, DE, BG, DI | 0.000 |
| CH | +1.000 |

| Member(s) | Virtual force coefficient, \(n_i\) |
|---|---:|
| BC, CD | +1.250 |
| FG, GH, HI, IJ | −0.625 |
| AF, EJ | −0.500 |
| BF, DJ | +0.8004 |
| BH, DH | −0.8004 |
| CH | +1.000 |
| AB, DE, BG, DI | 0.000 |

Given:
• L = 3
• A = 444e-6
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

The sum of all vertical deflections delta_i from all 17 members is 2.743 mm, which is less than the maximum allowable vertical deflection of 25 mm. 

---
# 9. Total Structural Mass Calculation

Recall that the mass of one longitudinal truss is **179 kg**. Therefore, the mass of two longitudinal trusses is **179*2=358 kg**, and the total self-weight is **358(9.81)=3.51 kN**. 

---
# 10. Design Comparison + Final Engineering Recommendations

Out of the three designs, the selected design A (40 x 40 x 3 mm) satisfies all FOS calculations (tensile and compressive stress, buckling, and vertical deflection requirements). In comparison, design B (50 x 50 x 3 mm), though it satisfies design requirements, has a larger structural mass and is thus less desirable. Design C (30 x 30 x 3 mm) fails the required buckling factor of safety (1.15 < 2). The calculations for member forces and deflections are listed below.

| Design | Cross-section (mm) | Area (mm^2) | Total mass (kg) | FOS_min | Deflection_max |
|---|---|---|---|---|---|
| A | 40 × 40 × 3 mm | 444 | 358.1 | 2.86 | 2.78 |
| B | 50 × 50 × 3 mm | 564 | 454.8 | 5.70 | 2.74 | 
| C | 30 × 30 × 3 mm | 324 | 262.0 | 1.15 | 0.55 |

Therefore, the 40 × 40 × 3 mm section is therefore the lightest of the three candidates that satisfies both the 2.0 Euler buckling factor of safety and the deflection limit. The 40 × 40 × 3 mm section is selected as the preliminary design for this project. 

![Bridge Truss Cross Section](/assets/images/bridge_cross_section.jpg)
