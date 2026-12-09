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

> The Ithaca community is planning to construct a lightweight pedestrian bridge across a 12m  gorge. The bridge must carry its design load and support pedestrians safely while minimizing the amount of material used in its construction.

> I have been hired to develop a suitable truss design!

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

For both designs I used a height of 2.5 m, in the middle of the allowed 2.0 to 3.0 m range. A taller truss lowers the forces in the top and bottom chords, but it also makes the diagonals longer, and longer members in compression buckle more easily. 2.5 m balances those two effects. I split the span into 6 panels of 2 m because this matches the 2 m bridge width, so floor beams can sit at each bottom joint. 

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

Every member is pinned at both ends, so K = 1.0 and the equivalence length is the full member length. For every compression member in this design, the buckling load is much lower than the yield capacity, so the structure fails by buckling first.

Factor of safety = capacity / member force. A member passes when FS ≥ 2.0.

Here is my table for the Warren truss:

![warrenexcel1](/portfolio/assets/images/warrenexcel1.png)


Here is my table for the Pratt truss:

![prattexcel1](/portfolio/assets/images/prattexcel1.png)
