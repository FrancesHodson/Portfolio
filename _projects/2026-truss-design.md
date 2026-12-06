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

My first step was to create a truss design. I made the truss the minimum size requirements (12m long and 2 m tall) to minimize the amount of material I needed. I went with the following design, including a zero-force-member in the middle to provide additional support. I made free body diagrams to decide how I would split of the 30 Kn distributed load among the joints.  

For the purposes of my project, I assumed the structure was simply supported and neglected any change that may happen due to temperature. 

To decide what material and cross-section I should use for this bridge, I first needed to investigate the forces ocurring in each member due to the distributed load it would be required to handle. I started by calculating the reactions at the supports and then turning the distributed loads into point loads at each of the bottom joints.
![Overall free body diagrams of the truss]({{ "/assets/images/firstFBDs.png" | relative_url }}){: .inline-image-l}

Then I used a combination of the method of joints and method of sections to find the loads in every member, and used symmetry so I wouldn't re-calculate everything for the second half of the truss. 
![Calculations and diagrams of forces on each joint]({{ "/assets/images/Calculations1.jpg" | relative_url }}){: .inline-image-l}

Next, since the maximum allowable deflection is 25mm, I would need a way to calculate deflection for my truss to ensure it didn't exceed that. I decided to use the unit load method, so the next step was to recalculate the force in every member as if there were just a 1kN load at the midspan of the bridge. 
![Free body diagram of the truss with a unit load]({{ "/assets/images/firstFBDs.png" | relative_url }}){: .inline-image-l}

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
