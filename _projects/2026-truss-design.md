---
layout: project
title: Bridge Design Problem
description: Advanced Statics Problem and Analysis
technologies:
  - Hand Calculations and Excel
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss.png
imagealt: Hand-drawn truss design with calculations.
---

> In this project, I attempted to design a truss for a pedestrian bridge, including cross-section, material, and configuration. My goals for this project were to create a structure that met the required factor of safety and met all design requirements while still minimizing total weight. 
> 

My first step was to create a truss design. I made the truss the minimum size requirements (12m long and 2 m tall) to minimize the amount of material I needed. I went with the following design, including a zero-force-member in the middle to provide additional support.  

For the purposes of my project, I assumed the structure was simply supported and neglected any change that may happen due to temperature. 

To decide what material and cross-section I should use for this bridge, I first needed to investigate the forces occuring in each member due to the distributed load it would be required to handle. I started by making free body diagrams and calculating the reactions at the supports and then turning the distributed loads into point loads at each of the bottom joints.
![Overall free body diagrams of the truss]({{ "/assets/images/firstFBDs.png" | relative_url }}){: .inline-image-l}

Then I used a combination of the method of joints and method of sections to find the loads in every member, and used symmetry so I wouldn't have to re-calculate everything for the second half of the truss. 
![Calculations and diagrams of forces on each joint]({{ "/assets/images/Calculations1.jpg" | relative_url }}){: .inline-image-l}

Next, since the maximum allowable deflection is 25mm, I would need a way to calculate deflection for my truss to ensure it didn't exceed that. I decided to use the unit load method, so the next step was to recalculate the force in every member as if there were just a 1kN load at the midspan of the bridge. 
![Free body diagram of the truss with unit load.]({{ "/assets/images/unitLoadFBD.jpg" | relative_url }}){: .inline-image-l}
![Calculations with the unit load]({{ "/assets/images/unitLoadCalculations.png" | relative_url }}){: .inline-image-l}

Then I put all of my numbers into an excel sheet and used the following equations to account for stress, deflection, and buckling.
![Unit load deflection equation]({{ "/assets/images/Unit load equation.png" | relative_url }}){: .inline-image-l}
![Buckling equation]({{ "/assets/images/bucklingEqn.png" | relative_url }}){: .inline-image-l}

Next I chose my material. Since one of the goals in to minimize weight, I went with a low density material, aluminum. In selecting the cross-sectional shape, I chose an I-beam because it's maximizing moment of inertia and putting the most material where the bending stress is the highest. When changing numbers around in the excel sheet, I quickly realized that the stress was not going to be the problem because I could make unreasonably small beams if only accounting for that. Ti figure out the dimensions for the beam, I found the minimum moment of inertia required to withstand the greatest force (on beam GH/IH) and I got 293107 mm^4. 





