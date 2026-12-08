---
layout: project
title: Designing a Lightweight Pedestrian Truss Bridge
description: ENGRD 2020 - Portfolio Problem
technologies:
  - Truss analysis, Method of joints
featured: false   # change to true to always show this project on your home page
image: /assets/images/cover.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

## Executive Summary 
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction. I designed a three-panel Warren truss with inclined end posts and two verticals in 6061-T6 aluminum round tube. Based on the project requirements, I designed the bridge to span 12 m, is 2.0 m tall, and uses two identical trusses that are 2.0 m apart. The truss is pin-jointed and symmetric about midspan. Every diagonal is 45° from vertical. Table of final design specifications below: 

| Requirement | Specification | My Design |
|---|---|---|
| Bridge span / Truss height / Bridge width | 12 m / 2.0 - 3.0 m / 2.0 m | 12 m / 2.0 m / 2.0 m |
| Maximum vertical load | 30 kN total | 30 kN live load + self-weight |
| Minimum factor of safety | 2.0 | 5.91 |
| Maximum deflection | 25 mm | 10.22 mm |
| Total mass | minimize | 80.6 kg (both trusses, with a 10 % allowance for joints) |

I compared multiple bridge designs and material choices. Although the final design I chose is not the  lightest option, I chose this one for the reasons justified in a later section. 

## Design Objectives and Requirements
1. Propose a suitable truss configuration (pin and roller supports, rigid, symmetric, planar, pin-jointed truss)
2. Select appropriate material, cross-sectional geometry and dimensions of each member
3. Verify that the structure meets the required 2.0 factor of safety
4. Constructed from straight members connected by idealized pin joints
5. Keep the midspan vertical deflection under 25 mm
6. Minimize the total weight of the structure while satisfying all design requirements

**Loading conditions**
1. The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load --> The loading must be transferred symmetrically to the two longitudinal trusses, so each truss must carry 15 kN
2. Include the self-weight of the truss members in your final design verification
3. Joints are ideal pins 

## Initial Sketches

![Four initial truss sketches]({{ '/assets/images/Proposed_trusses.png' | relative_url }})

<small>*Figure 1: Proposed trusses. Each spans 12 m and are 2.0 m in height.*</small>

**Brief Comparison of Design Iterations**

>With some quick Google searching, I found that generally, Pratt truss and Warren truss designs were good for pedestrian bridges. I started from a Pratt truss (as seen with the top left truss sketch) and then compared Howe and Warren layouts of 3 to 6 panels. My first criteria was making sure that I minimized members while having enough to be stable. Having fewer, longer members for a short, lightly loaded span is sufficient. The six-panel Pratt has 21 members while the Warren layouts have 11 to 15 which is much fewer, so I decided to focus on a Warren design. I then looked into how a Warren layout with V-shaped diagonals puts diagonals alternately in tension and compression, but with load only on the bottom chord, the outer diagonals carry tension and the end posts carry compression, which is a clean load path. I then decided to add in 2 vertical members because without verticals, the top chord is a 4 m compression member. In theory, that needs a large tube, so adding two verticals between the horizontal members splits it into 2 m pieces. The verticals carry almost no force, but they cut the weight of the chord more than they cost.

| Iteration | Key Details | Pros | Trade-offs |
|---|---|---|---|
| Pratt Truss | Up to 21 members | Common truss layout for this purpose | More members and joints for a 12 m span |
| Warren Truss (no verticals) | 11–15 members | Fewer members, straightforward geometry | Longer 4 m top-chord segments |
| A992 Steel Equivalent | Same truss layout in steel (σy = 345 MPa, E = 200 GPa, ρ = 7860 kg/m³) | Higher stiffness (E) and yield strength | ~2.7× heavier due to higher density (ρ) |
| Final: 3-Panel Warren + 2 Verticals (6061-T6 CHS) | 12 m span, 2.0 m height, round tubes, 80.6 kg total | Clean load path, FS = 5.91, δ = 10.22 mm | Slightly above bare-minimum theoretical weight, but meets all targets |


## Final Proposed Truss Geometry

**Dimensioned Engineering Drawing**

![Dimensioned engineering drawing]({{ '/assets/images/final_truss.jpeg' | relative_url }})

<small>*Figure 2: Dimensioned engineering drawing with all dimensions given in m.*</small>

**Calculating the load on each truss**
>Load shared equally between the two trusses:
    30 kN / 2 = 15 kN per truss
Uniform load along each truss (span 12 m):
    w = 15 kN / 12 m = 1.25 kN/m

| Joint | x (m) | Tributary length | Load |
|---|---|---|---|
| A | 0 | 2 m | 1.25 × 2 = 2.5 kN |
| C | 4 | 2 + 2 = 4 m | 1.25 × 4 = 5.0 kN |
| F | 8 | 2 + 2 = 4 m | 1.25 × 4 = 5.0 kN |
| I | 12 | 2 m | 1.25 × 2 = 2.5 kN |

## Free-body Diagrams

![Free-body diagram of one of the two trusses]({{ '/assets/images/live_load_FBD.jpeg' | relative_url }})

<small>*Figure 3: Free-body diagram of one of the two trusses (live load only). All loads given in kN*</small>

**Calculating the reaction forces**
>Total load (per truss): 15 kN

<div style="margin-left: 2em;">
  <p>ΣFy = 0</p>
  <p>ΣFy = Ay + Iy = 15 kN</p>
</div>

>By symmetry: Ay = Iy = 15 / 2 = 7.5 kN

**Method of joints (live load only)**

![Method of joints]({{ '/assets/images/method_of_joints.jpeg' | relative_url }})

<small>*Figure 4: Initial Method-of-Joints Analysis (Pedestrian Live Load Only).*</small>

**Complete Member-force Analysis**

![Member-force Analysis]({{ '/assets/images/member_analysis.jpeg' | relative_url }})

<small>*Figure 5: Complete Member-force Analysis (blue = tension, red = compression, dashed = zero-force member).*</small>

## Material and Cross-section Selection Justification

**Material Selection**

| Property | 6061-T6 aluminum | A992 steel (Gr. 345) |
|---|---|---|
| Yield strength σy (tension) | 240 MPa | 345 MPa |
| Elastic modulus E | 70 GPa | 200 GPa |
| Density ρ | 2710 kg/m³ | 7860 kg/m³ |
| σy / ρ | 88.6 kN·m/kg | 43.9 kN·m/kg |
| E / ρ | 25.8 MN·m/kg | 25.4 MN·m/kg |

<small>***All values taken from Appendix C in textbook.*</small> 

>The strength to weight ratio of aluminum is about double of that of steel while the stiffness to weight ratio is the same and determines the Euler stability resistance for that particular weight. Since the loads are not too heavy and the deflection limits are not reached, I chose aluminum based on its strength and stability. The same truss in steel weighed about 2.7 times as much.

**Cross-section Selection**

>I chose circular hollow sections. A tube buckles equally in all directions, and it gives the largest second moment of area per unit of material. 

## Stress Analysis and Factor of Safety Verification
To verify the structural safety under the 30 kN total live load (15 kN per truss) plus self-weight (with a 10% joint allowance), I calculated the axial stress in each member and calculated the factor of safety against yielding using 6061-T6 aluminum properties (σy = 240 MPa, E = 70 GPa).

* **Axial Stress (σ = abs(N) / A):** I calculated the axial member force (N) divided by cross-sectional area (A). For example, member **CF** (N = 10.31 kN = 10,310 N, A = 254 mm²) has an axial stress of σ = 10,310 / 254 = 40.59 MPa.
* **Yielding Factor of Safety (FS = σy / σmax):** Comparing the 240 MPa yield strength against the highest axial stress (40.59 MPa in member **CF**) gives a minimum axial-yielding factor of safety of 5.91, which exceeds the required 2.0 minimum.
* **Serviceability / Deflection (δmax = 10.22 mm):** Unit-load deflection at midspan is 10.22 mm, below the 25 mm limit. *(Buckling is not included in these calculations since it has not been covered yet.)*

|  | Limit | Result | Status |
| --- | --- | --- | --- |
| **Axial Stress / Yielding** | σ ≤ 240 MPa (6061-T6) | Governing FS = 5.91 (member CF) | Pass (≥ 2.0) |
| **Midspan Deflection** | δmax ≤ 25 mm | 10.22 mm (unit-load method) | Pass (≤ 25 mm) |

## Vertical Deflection 
Calculations made using the unit-load method 

> **δ = Σ (N · n · L) / (E · A)**

| Member | N (kN) | n | L (m) | A (mm²) | N·n·L/(EA) (mm) |
|---|---|---|---|---|---|
| AC | +5.16 | +0.500 | 4.00 | 313 | +0.470 |
| CF | +10.31 | +1.500 | 4.00 | 254 | +3.480 |
| FI | +5.16 | +0.500 | 4.00 | 313 | +0.470 |
| AB | -7.30 | -0.707 | 2.83 | 466 | +0.448 |
| HI | -7.30 | -0.707 | 2.83 | 466 | +0.448 |
| BC | +7.24 | +0.707 | 2.83 | 245 | +0.844 |
| CE | -0.04 | -0.707 | 2.83 | 366 | +0.003 |
| EF | -0.04 | -0.707 | 2.83 | 366 | +0.003 |
| FH | +7.24 | +0.707 | 2.83 | 245 | +0.844 |
| BD | -10.28 | -1.000 | 2.00 | 366 | +0.802 |
| DE | -10.28 | -1.000 | 2.00 | 366 | +0.802 |
| EG | -10.28 | -1.000 | 2.00 | 366 | +0.802 |
| GH | -10.28 | -1.000 | 2.00 | 366 | +0.802 |
| CD | -0.03 | -0.000 | 2.00 | 245 | +0.000 |
| FG | -0.03 | -0.000 | 2.00 | 245 | +0.000 |
| **Σ** |  |  |  |  | **10.22** |

<small>***N = real member force with self-weight included.*</small> 

<div style="margin-left: 2em;">
  <strong>The midspan deflection is 10.22 mm</strong>
</div>

## Total Structural Mass 
**Self-weight Calculation**

<div style="margin-left: 2em;">
  <p><strong>W = ρ · A · L · g · 1.10</strong></p>
  <p>ρ = 2710 kg/m³ (aluminum 6061-T6, from Appendix C)</p>
  <p>A = tube cross-section area</p>
  <p>L = member length</p>
  <p>g = 9.81 m/s²</p>
  <p>1.10 = allowance for joints</p>
</div>

**Example calculations:**
  <p><strong>Member AC</strong> (42.4 × 2.5 mm tube, A = 313 mm², L = 4.00 m):</p>
        
<div style="margin-left: 2em;">
  <p>W    = 2710 × 0.000313 × 4.00 × 9.81 × 1.10      = 36.6 N     ->  18.3 N to each end joint</p>
</div>

  <p><strong>Member AB</strong> (76.1 × 2.0 mm tube, A = 466 mm², L = 2.83 m):</p>
<div style="margin-left: 2em;">
  <p>W    = 2710 × 0.000466 × 2.83 × 9.81 × 1.10      = 38.6 N     ->  19.3 N to each end joint</p>
</div>

**All Member Weights**

| Member | Area (mm²) | Length (m) | Weight (N) |
| --- | --- | --- | --- |
| AC | 313 | 4.00 | 36.6 |
| CF | 254 | 4.00 | 29.7 |
| FI | 313 | 4.00 | 36.6 |
| AB | 466 | 2.83 | 38.6 |
| HI | 466 | 2.83 | 38.6 |
| BC | 245 | 2.83 | 20.3 |
| CE | 366 | 2.83 | 30.3 |
| EF | 366 | 2.83 | 30.3 |
| FH | 245 | 2.83 | 20.3 |
| BD | 366 | 2.00 | 21.4 |
| DE | 366 | 2.00 | 21.4 |
| EG | 366 | 2.00 | 21.4 |
| GH | 366 | 2.00 | 21.4 |
| CD | 245 | 2.00 | 14.3 |
| FG | 245 | 2.00 | 14.3 |
| **Total** | | | **395.5** |

<small>*Used same calculations to find weight of all members.*</small>

* **Single truss weight:** W_truss = 395.5 N (0.396 kN)
* **Two trusses (full bridge weight):** W_bridge = 2 × 395.5 N = 791.0 N (0.791 kN)
* **Estimated mass of both trusses:** m = 791.0 N / 9.81 m/s² = 80.6 kg (including the 10% joint allowance)

Each member's weight (including the 10% joint allowance) was split equally between its two end joints and added to the live load (0.3955 kN self-weight + 15.0 kN live load = 15.3955 kN per truss, giving support reactions Ay = Iy = 7.6978 kN). Re-solving the method of joints with these gives the member forces (N) used in the deflection and stress checks.

| Joint | Live Load (kN) | Self-Weight (kN) | Combined Load (kN) |
|---|---|---|---|
| A | 2.5 | 0.0376 | 2.5376 |
| B | 0 | 0.0401 | 0.0401 |
| C | 5.0 | 0.0656 | 5.0656 |
| D | 0 | 0.0286 | 0.0286 |
| E | 0 | 0.0517 | 0.0517 |
| F | 5.0 | 0.0656 | 5.0656 |
| G | 0 | 0.0286 | 0.0286 |
| H | 0 | 0.0401 | 0.0401 |
| I | 2.5 | 0.0376 | 2.5376 |
| **Total** | **15.0** | **0.3955** | **15.3955** |

**Final Member Forces (Combined Live Load + Self-Weight)**

Initially, in Figure 4 I used method-of-joints for the live-load-only case. The table below shows the final axial member forces I got when combining the 15.0 kN per-truss live load with the 0.3955 kN structural self-weight (Ay = Iy = 7.6978 kN), which are the values used in the stress and unit-load deflection calculations:

| Member | Final Force (kN) |  |
| --- | --- | --- |
| AC, FI | +5.16 | Tension |
| CF | +10.31 | Tension |
| AB, HI | -7.30 | Compression |
| BC, FH | +7.24 | Tension |
| BD, DE, EG, GH | -10.28 | Compression |
| CE, EF | -0.04 | Near-zero / Compression |
| CD, FG | 0.00 | Zero-force member |

### Final Design Reflection and Engineering Recommendations

My 3-panel Warren truss with two verticals in 6061-T6 circular hollow sections keeps the member count low, while maintaining a 5.91 factor of safety, keeps midspan deflection at 10.22 mm, and totals 80.6 kg across both trusses (including the 10% joint allowance). 

Beyond the calculations that I have already provided, I would evaluate compression buckling to verify critical buckling loads for all compression members—especially the top chord and the inclined end posts.
I would also look more into the specifics of the pin connections as my current mass estimate includes a 10% allowance for joints, but further analysis could make this more accurate. 

<div style="border: 1.5px solid #333; border-radius: 6px; padding: 12px 16px; margin: 16px 0; background-color: #f8f9fa;">
  <strong>Final Design Summary:</strong> 3-panel Warren truss with two verticals (6061-T6 aluminum CHS) | Governing FS = 5.91 (≥ 2.0) | Max midspan deflection = 10.22 mm (≤ 25 mm) | Total bridge mass = 80.6 kg.
</div>

**AI Disclosure**
>AI assistance (Gemini) was used only for website formatting/troubleshooting