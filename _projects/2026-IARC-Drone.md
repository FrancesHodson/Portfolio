---
layout: project
title: IARC Competition Drone
description: Creating the Mechanical Aspects of IARC Competition Drone
technologies:
  - Onshape
  - SimScale
featured: true   # change to true to always show this project on your home page
image: /assets/images/IARCReal.jpg
imagealt: Image of fully constructed IARC competition drone
---

<style>
  .img-row { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; margin: 1.5rem 0; }
  .img-row img { flex: 1 1 250px; min-width: 0; max-width: 100%; height: auto; border-radius: 4px; }
</style>

Last semester, my team decided to go after the International Aerial Robotics Competition. IARC is a mission-based competition where the missions are deemed "impossible" at the time of assignment. The current challenge has already run for two years (and will continue until it is solved). The goal is simple: identify the locations of several landmines and find a safe path through them. The mines referred to here are "victim-activated," and go off when a victim steps on or near them. While these mines are used to target soldiers, after the fighting clears out of an area, the main victims are civilians and often children that live nearby.

The solution is composed of four parts: one leader drone and three followers. At the beginning of the year, my team trusted me with the mechanical aspects of these drones. There is one very tricky consideration, though: none of the drones are allowed to weigh more than a pound. Another member designed a frame last year, but due to a lack of time, it had several issues.

<div class="img-row">
  <img src="{{ '/assets/images/OldIARC1.png' | relative_url }}" alt="CAD of the old IARC drone with electronics">
  <img src="{{ '/assets/images/OldIARC2.png' | relative_url }}" alt="CAD of the frame and battery of the old IARC drone">
</div>

The propellers didn't have enough clearance and they would sometimes hit the frame during flight tests. Additionally, even with its compact design, it was too heavy. All the computing needs to be self-contained and fully autonomous, so there's not a lot of weight left for the frame to take up. I decided to do a full redesign. Here's what I came up with:

<div class="img-row">
  <img src="{{ '/assets/images/IARCFrameCad.png' | relative_url }}" alt="CAD of new IARC drone frame">
  <img src="{{ '/assets/images/IARCFinishedCAD.png' | relative_url }}" alt="CAD of new IARC drone with electronics">
</div>
