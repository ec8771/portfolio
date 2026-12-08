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

I chose a Pratt truss for design, since it puts long diagonal members in tension, while keeping shorter vertical members in compression. This
design type saves material and weight. Because tension members resist buckling, thinner and lighter materials can be used. 

## 3.2 Truss Dimensions
My bridge will use 4 panels, each of the length **12/4=3m**. The diagonal length is **sqrt(3^2+2.4^2)=3.842m**. There are five bottom joints and five top joints, giving ten joints total. There are 17 members (4 bottom, 4 top, 5 vertical, and 4 diagonal). The truss will be supported by a pin at the left end and a roller at the right end.

# 4. Structural Loading and Support Reactions

## 4.1 Pedestrian loading

The total pedestrian load is: **30 kN**.

Assuming equal load distribution, each parallel longitudinal truss carries **30/2=15 kN** load, or **15kN/12m=1.25 kN/m**.

## 4.2 Joint loading
The overall load is transferred to the bottom chord joints. For interior joints: **(1.25)(3)=3.75kN**, while the two end joints receive **1.25(3/2)=1.875 kN**. The total applied pedestrian load on one truss is **2(1.875)+3(3.75)=15 kN**. 

## 4.3 Support reactions

The horizontal reaction is zero: **Ax=0**. Because the pedestrian loading is symmetric, **MA=0, By(12)-15(6)=0**, giving **By=7.6 kN**. **Ay+By=15**, giving **Ay=7.5 kN**. 

# 5. Material and Cross-Section Selection

## 5.1 Material

## 5.2 Cross-Section

# 6.Complete Member-Force Analysis

## 6.1 Analysis method

## 6.2 Member-force results

## 6.3 Self-weight and updated reactions

# 7. Strength and Factor-of-Safety Verification

## 7.1 Factor of Safety

The factor of safety is calculated as: **FOS=Nominal member capacity/Calculated member demand**


## 7.2 Tensile yielding

## 7.3 Compression-member buckling

# 8. Design Comparison

# 9. Final Engineering Recommendations
