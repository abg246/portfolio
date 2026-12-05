---
layout: project
title: Bridge Design
description: Statics bridge design project 
featured: false   # change to true to always show this project on your home page
image: /assets/images/Statics-Bridge-Cover.png
imagealt: Final drawings and results of my bridge design
---
**Summary**: I decided to create a truss design that included 5 triangles/panels. I picked this design because I found a similar one in an example problem we did in Homework 3. I looked to minimize weight by 1st making the dimensions of the truss as small as possible (height = 2 meters). I then tried to minimize the number of triangles needed in the truss to 5 which is small enough to minimize mass, but large enough to provide the necessary rigidity needed to meet the design requirements. Furthermore, I looked to see which material (steel or aluminum) would meet the design requirements and minimize weight/mass the most. I calculated the corresponding cross sectional area needed for each material to meet the design requirements, and then looked up actual rod sizes that are slightly larger. I recalculated the FOS and max deflection due to increase in weight in truss by the beams with cross sectional area that was neglected at first. I found that aluminum allowed for the design requirements to be met while minimizing mass more than steel could. I decided to not include buckling in my analysis because when I did this project over thanksgiving break, the professor stated in Ed Discussion that it was ok to not think about buckling because we had not covered it yet.

Below is the design requirements for this project:
![Design_requirements image](/portfolio/assets/images/Design_requirements.png)

Furthermore, I used material property values found in the Prelim 2 formula sheet:
![Material Properties image](</portfolio/assets/images/Material Properties.png>)

Below is the work I did to find the most optimal truss design + beam cross-section + beam material to meet the design requirements, while trying to minimize mass as much as possible. I decided to stick with one truss design from the beginning that was common in past examples we have done. I analyzed different beam member designs by looking at 2 different materials and corresponding cross-section areas (that allow for the above requirements to be achieved) to get the most mass efficient design. As the project only asked to minimize weight and not total cost of materials, I didn't take material cost into account. 

![Statics Portfolio page 1](/portfolio/assets/images/Statics-page-1.jpg)
![Statics Portfolio page 2](/portfolio/assets/images/Statics-page-2.jpg)
![Statics Portfolio page 3](/portfolio/assets/images/Statics-page-3.jpg)
![Statics Portfolio page 4](/portfolio/assets/images/Statics-page-4.jpg)
![Statics Portfolio page 5](/portfolio/assets/images/Statics-page-5.jpg)

**Conclusion + Engineering Recommendations**
Overall, this bridge design optimizes weight while also ensuring the design criteria are met. The cross-section I used for the aluminum (and steel) rods for the truss beams was decided using common sizes you can buy. I decided to pick the beam rod diameter by picking the closest size above the minimum diameter I solved for. I found the next size up by looking up common aluminum (and steel) rod sizes on google. Also, picking a bigger size diameter rod for the beams is necessary to account for the extra weight, and thus deflection and stress, in the truss design. While weight of the bars is very low, it does impact the Factor of safety and max deflection, and as I calculated the minimum beam cross section for the specified design requirements, using the calculated value will cause the design requirements to fail. That is why picking a slightly bigger cross-section area of the aluminum rod than was calculated is necessary (and was enough) to meet the design requirements while minimizing the mass as much as possible.

While I didn’t analyze buckling in my design (because the professor said not to on Ed Discussion during Thanksgiving break when I did the work), talking about it briefly is important. If I were to think about how the truss would buckle, I would need to worry about inertia of the beam. If I needed to account for a greater inertia then my solid rod would give (which is most likely the case), I would need to change the cross section from a solid rod to a hollow one where the area would be the same, but the outer radius and inner radius of the rod would be enlarged to get the minimum inertia I need. 

For future engineers updating this truss design they should look to not only minimize mass, but minimize cost more. The cost of certain materials may cost much more than others, even if the mass of the design is smaller (most likely the case in my design). In addition to analyzing buckling, modeling environmental factors on the bridge such as rain, snow, heavy wind, etc. is important to ensure the safety of those using the bridge. Overall my design minimized mass significantly while ensuring the design requirements were met. 
