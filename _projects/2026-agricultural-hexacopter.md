---
layout: project
title: Agricultural Hexacopter
description: Creating an agricultural sprayer drone
technologies:
  - Onshape
  - Machining
featured: false
image: /assets/images/hexacopterCAD.png
imagealt: Hexacopter CAD frame completed
---

<style>
  .img-single { display: block; max-width: 100%; height: auto; margin: 1.5rem auto; border-radius: 4px; }
</style>

> Last year, I challenged myself and my teammates to create an agricultural drone. The purpose of this drone is to help farmers apply targeted treatments to parts of their crop to help produce a high, even yield of crops.
>
> I knew I wanted the tank to be around 1.5 gallons, which weighs roughly 13 pounds. This was a heavier payload than I'd ever worked with before, so I knew it would be hard to generate lift. For this reason, I went with a hexacopter rather than a standard quadcopter because six motors can produce more thrust than four. Not long after having this idea, we had created a CAD model of the finished drone.

We needed to resist the vibrations that would be produced by the six motors while also keeping the frame as lightweight as possible. For these reasons, we decided to make the drone primarily out of carbon fiber, with some minor parts made out of PLA. I created manufacturing drawings for carbon fiber plates in Onshape, including hole tables, dimensioned outlines, and tolerances per ASME Y14.5.

![Manufacturing drawing of top plate including hole diagram]({{ "/assets/images/PlateDrawing.png" | relative_url }}){: .img-single}

After the parts were created, we could begin the initial construction. We opted for 25mm diameter carbon fiber tubes for strength and weight and mounted T-Motor MN3510 motors to the ends.

![The hexacopter fully constructed without tank or electronics]({{ "/assets/images/HexacopterReal.png" | relative_url }}){: .img-single}

Now that the frame is figured out, we needed to configure the sprayer system. We started by using silicone tubes, clamps, and Y and elbow connectors to route the water into four different solenoids. This would increase the area the drone is able to spray at once. When testing the setup attached to our 12-volt diaphragm pump, we realized that even on the pump's lowest setting, pressure was building up in the tubes. To fix this problem, we needed to reroute the excess water back into the tank. For this purpose, we used a valve that would allow water to pass only when the water hits a threshold, and water going through there would just return to the tank.

I also realized we would need a way to limit the amount of varying weight distribution in the tank since it could easily offset the balance of the drone. Initially, our plan was to insert 3D-printed walls that would still allow the water to move under to reduce the sloshing.

![CAD of the original tank plan and the pump]({{ "/assets/images/tank%2Bpump%20Cad.png" | relative_url }}){: .img-single}

However, after that proved to be very tricky to do without cutting apart the tank and also wouldn't totally prevent sloshing since the water can move under, we decided to use fuel cell foam blocks. This is the same material used in race car gas tanks to prevent sloshing, so it serves exactly the purpose we need. Before inserting the foam, this is what the water system setup looked like:

![The tank with the tubing, pump, and nozzle attached]({{ "/assets/images/tankimage.png" | relative_url }}){: .img-single}

At this point, the drone is awaiting further construction by the electrical team, but I continue to be hands-on in communicating with them and assisting them, and the drone is expected to fly in the coming weeks.
