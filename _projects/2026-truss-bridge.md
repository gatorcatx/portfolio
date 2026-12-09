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



