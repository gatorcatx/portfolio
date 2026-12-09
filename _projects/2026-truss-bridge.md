---
layout: project
title: Pedestrian Bridge Design Project
description: ENGRD 2020 Portfolio project
technologies:
  - Statics
  - Mechanics
  - Python
featured: false   # change to true to always show this project on your home page
image: /assets/images/portfoliopic.png
imagealt: Comparing Warren vs Pratt truss bridges
--- 
> **Executive Summary**

> The goal of this project was to design a lightweight steel truss for a 12 m pedestrian bridge in Ithaca. It had to carry a 30 kN pedestrian load with a factor of safety of at least 2.0 and deflect no more than 25 mm, while using as little material as possible. I compared two common truss types, the Warren and the Pratt, both 2.5 m tall with six 2 m panels. I analyzed each with the method of joints, analyzed the members against yielding and buckling, and calculated deflection with the unit-load method, first under the pedestrian load and then with the self-weight of the steel included. I chose the Warren truss, made of A36 steel pipe in two standard sizes. Each truss weighs 163.8 kg (327.6 kg for the bridge), has a lowest factor of safety of 2.94 and deflects only 2.95 mm at midspan, so it meets every requirement while using less steel and fewer members than the Pratt. Its design is limited by buckling, and my next step would be lowering the truss height to 2.0 m to make it even lighter.

> **Goal**

The Ithaca community is planning to construct a lightweight pedestrian bridge across a 12m  gorge. The bridge must carry its design load and support pedestrians safely while minimizing the amount of material used in its construction.

I have been hired to develop a suitable truss design!

**Design specifications:**

![Design Specifications](/portfolio/assets/images/designspecs.png)

In addition, the design must be rigid, constructed from straight members connected by idealized pin joints, and symmetrical about the centerline of the bridge. 

Loading conditions:
* The bridge must support a uniformly distributed pedestrian load equivalent to a 30kN total vertical load.
* The loading must be transferred symmetrically to the two longitudinal trusses.
* Include the self-weight of the truss members in your final design verification.

In practice, this means each truss carries 15kN. With the deck on the bottom chord and 6 panels of 2m, that is 2.5kN at each interior bottom joint and 1.25kN at each end joint. Self-weight is added in the final check by splitting each member's weight between its two end joints.

I compared two common truss types, Warren and Pratt, both 2.5m tall with 6 panels of 2m members, and chose between them based on mass, deflection and factor of safety.

> **Plan**

I started by researching the most common truss types used for short-span pedestrian bridges: the Warren, Pratt, Howe and K-truss. I narrowed these down to two, the Warren and the Pratt.

I ruled out the Howe truss because its diagonals carry compression and its verticals carry tension. In steel, compression members have to be heavier to resist buckling, and longer diagonals buckle more easily than short verticals, so the Howe arrangement uses more material for the same load. The K-truss works well for long spans and heavy loads, but it has many more members and joints, which adds unnecessary weight for a pedestrian bridge and makes it harder to build for a span of only 12 m.

The Pratt truss is the opposite of the Howe. Its diagonals carry tension, and its shorter verticals carry compression, which makes it efficient in steel. The Warren truss has no verticals. It uses diagonals that alternate between tension and compression, so it needs fewer members and joints than a Pratt of the same span.

For both designs I used a height of 2.5 m, in the middle of the allowed 2.0 to 3.0 m range. A taller truss lowers the forces in the top and bottom chords, but it also makes the diagonals longer, and longer members in compression buckle more easily. I split the span into 6 panels of 2 m because this matches the 2 m bridge width, so floor beams can sit at each bottom joint. 

![Trusses](/portfolio/assets/images/portfoliopic.png)

> **Method of Joints**

I first found the force in every member with the method of joints.
Each truss carries 15 kN spread over 6 panels, so each interior bottom joint (B, C, D, E, F) carries 2.5 kN downward. The end joints A and G each carry 1.25 kN.

I started with the Warren truss first:

![warrenmojpt1](/portfolio/assets/images/warrenmojpt1.png)

![warrenmojpt2](/portfolio/assets/images/warrenmojpt2.png)

Then I calculated the Pratt truss:

![prattmojpt1](/portfolio/assets/images/prattmojpt1.png)

![prattmojpt2](/portfolio/assets/images/prattmojpt2.png)

> **Material and cross-section selection**

**Material**

I chose ASTM A36 structural steel for every member. A36 is one of the most common structural steels. It is inexpensive, easy to weld, widely available, and its properties are well documented.

Elastic modulus, E = 200 GPa
Yield strength, σy = 250 MPa
Density, ρ = 7850 kg/m^3

I also considered aluminum (6061-T6), which is about one third the weight of steel for the same volume. However, its elastic modulus is only 69 GPa. Most of my members fail by buckling, and buckling depends on E, so aluminum members would have to be larger to resist buckling. 

**Cross-section**

I used round hollow steel pipes for every member.

A round tube has the same moment of inertia in every direction, so it’s not limited by a weak buckling direction. This is advantageous compared to shapes like angles or flat bars, which have a weak axis that buckles first.
Also, a hollow tube puts its material far from the center. That gives a high moment of inertia for its weight, which helps minimize weight while still being stiff.
I chose standard Schedule 40 pipe sizes, which can be bought pre-made instead of being made to order, saving cost and time.

**Member size**

To keep construction simple, I used only three pipe sizes and grouped the members by how they carry load:

Bottom members (all tension): NPS 3/4 Schedule 40 pipe, 26.7 mm outer diameter, 2.87 mm wall. A = 214.9 mm^2, I = 15,473 mm^4.

Top members (all compression), Warren diagonals, and Pratt verticals: NPS 1-1/4 Schedule 40 pipe, 42.2 mm outer diameter, 3.56 mm wall. A = 432.2 mm^2, I = 81,338 mm^4.

Pratt diagonals (all tension): NPS 1 Schedule 40 pipe, 33.4 mm outer diameter, 3.38 mm wall. A = 318.8 mm^2, I = 36,365 mm^4.

The bottom members can be a small pipe because tension members only need enough area to stay below yield. Compression members need a larger diameter to raise their moment of inertia and resist buckling.

**Failure checks**

Tension members fail by yielding:
Capacity = σy x A
Stress = N / A

Compression members can fail by yielding or by buckling, so I took the lower of the two:
Yield capacity = σy x A
Buckling load, Pcr = π^2 x E x I / (K x L)^2

Every member is pinned at both ends, so K = 1.0 and the effective length is the full member length. For every compression member in this design, the buckling load is much lower than the yield capacity, so the structure fails by buckling first.

Factor of safety = capacity / member force. A member passes when FS ≥ 2.0.

Here is my table for the Warren truss:

![warrenexcel1](/portfolio/assets/images/warrenexcel1.png)


Here is my table for the Pratt truss:

![prattexcel1](/portfolio/assets/images/prattexcel1.png)

> **Deflection (Unit-Load Method)**

To check that the bridge doesn't sag too much, I calculated the vertical deflection at midspan (joint D) using the unit-load method, also called the virtual work method.

Here are the steps for the unit load method:

1. Find the real force N in every member under the actual loads. I already did this with the method of joints.
2. Remove the real loads, put a single 1 kN downward load at the joint where I want the deflection (joint D), and find the force n in every member again with the method of joints.
3. Combine them with this formula: Deflection = sum of (N x n x L) / (A x E)

N is the real member force, n is the member force from the unit load, L is the member length, A is the cross-sectional area and E is the elastic modulus. 

I placed the unit load at D because the truss and its loading are symmetric, so the largest deflection happens at the midpoint.

Here are my calculations for the Warren truss:

![warrenunitload1](/portfolio/assets/images/warrenunitload1.png)

![warrenunitload2](/portfolio/assets/images/warrenunitload2.png)

Here are my calculations for the Pratt truss:

![prattunitload1](/portfolio/assets/images/prattunitload1.png)

![prattunitload2](/portfolio/assets/images/prattunitload2.png)

Here are my calculations for deflection of the Warren truss:

![warrenexcelunitload](/portfolio/assets/images/warrenexcelunitload.png)

Here are my calculations for deflection of the Pratt truss:

![prattexcelunitload](/portfolio/assets/images/prattexcelunitload.png)

Both trusses deflect less than 3 mm, which is much less than the 25 mm limit. Therefore, deflection does not limit this design.

> **Mass and Self Weight**

The design requirements say to include the self-weight of the truss members in the final verification. So far, all my calculations used only the 15 kN pedestrian load on each truss. 

Mass = ρ × A × L

Weight = mass x 9.81 m/s^2

Total self-weight of one truss:
Warren: 163.8 kg x 9.81 = 1.61 kN
Pratt: 168.4 kg x 9.81 = 1.65 kN

The method of joints only works with loads applied at the joints. So I split each member's weight in half and applied one half at each of its two end joints. The load at each joint is the sum of the half-weights of every member connected to it.

Here is my diagram for the Warren truss self load:

![warrenselfload](/portfolio/assets/images/warrenselfload.png)

Here is my diagram for the Pratt truss self load:

![prattselfload](/portfolio/assets/images/prattselfload.png)

I used AI to help set up my method-of-joints equations in a spreadsheet for the self-weight case, using the same joint equations as my hand calculations.

Here are my calculations for the Warren truss:

![warrenselfloadexcel](/portfolio/assets/images/warrenselfloadexcel.png)

Here are my calculations for the Pratt truss:

![prattselfloadexcel](/portfolio/assets/images/prattselfloadexcel.png)

> **Design comparison and choice**

With both trusses fully analyzed, including self-weight, I compared them on the criteria from the design requirements. All values are for one truss, with pedestrian load plus self-weight.

Warren truss
* Mass: 163.8 kg (327.6 kg for both trusses)
* Lowest factor of safety: 2.94 
* Midspan deflection: 2.95 mm
* Members: 23
* Joints: 13
* Pipe sizes used: 2

Pratt truss
* Mass: 168.4 kg (336.8 kg for both trusses)
* Lowest factor of safety: 3.66 
* Midspan deflection: 3.24 mm
* Members: 25 
* Joints: 14
* Pipe sizes used: 3

Both trusses meet every requirement: FS ≥ 2.0, deflection ≤ 25 mm, rigid, and symmetric. So my choice comes down to minimizing material.

I chose the Warren truss, for these reasons:

1. It is lighter: the Warren uses 9.2 kg less steel for the whole bridge.
2. It is stiffer: it deflects 2.95 mm compared to 3.24 mm for the Pratt.
3. It is simpler to build: it has two fewer members and one fewer joint per truss. It also uses only two pipe sizes instead of three.

> **Iterations/next steps**

My Warren design meets every requirement with room to spare. The lowest FS is 2.94 (2.0 required), and the deflection is 2.95 mm (25 mm allowed). That suggests it could be made lighter. If I continued, I would lower the truss height to 2.0 m. I hypothesize this would be better, because the diagonals would be shorter. That makes them lighter and harder to buckle, which is good because the bridge’s main mode of failure right now is through buckling. 

> **Final drawing**

![finaldrawing](/portfolio/assets/images/finaldrawing.png)


Links to original hand sketches and spreadsheet:
* https://drive.google.com/file/d/1IsGKvO6YCuTiovVt54Xpj1Zi3F7muy-C/view?usp=sharing
* https://docs.google.com/spreadsheets/d/1L0oE6TVDZX0icaR-uVzG_69-ab3VYfjrDWjAlblfdm0/edit?usp=sharing 

