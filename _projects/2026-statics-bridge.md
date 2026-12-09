---
layout: project
title: City of Ithaca Bridge Design
description: Designed a pedestrian walking bridge over a gorge
technologies:
  - Excel
  - Statics
  - Mechanics of Materials
  - Optimization
  - Iteration

featured: false   # change to true to always show this project on your home page
image: /assets/images/stat_cp.jpg
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

As a end of year project for statics and mechanics of solids, I designed a lightweight pedestrian bridge across a
narrow gorge in the Ithaca community. 

The goal was for the bridge to support pedestrians safely while minimizing the amount of material used in its construction.

**Design Constraints:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/bridge_design_criteria.jpg' | relative_url }})

**Design Criteria**
• Rigid.
• Constructed from straight members connected by idealized pin joints.
• Symmetrical about the centerline of the bridge.

**Loading Conditions:**
• The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
• The loading must be transferred symmetrically to the two longitudinal trusses.
• Include the self-weight of the truss members in your final design verification

**Here is my initial design sketch:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/unnamed (1).jpg' | relative_url }})


It is important to note that I assumed all beams will have the exact same cross section in the truss design. especially for assembly purposes.
The cross section design I used for the beams were square.

**FBD for entire structure and handwritten calcs. for the reaction forces of the pin and roller connecting the bridge to the sides of the gorge:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/real_FBD.jpg' | relative_url }})

**All handwritten internal load calculations of members:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/internal_loads.jpg' | relative_url }})

**Calculating the largest truss deflection:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/beam_def_calc.jpg' | relative_url }})


To analyze all of my calculations and for ease of iterating my design, I used an Excel spreadsheet to calulate the exact values, using a dropdown toggle for beam material selection and a user input cross section length. 

**Functions I used for the spreadsheet calculations:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/functions_ss.jpg' | relative_url }})

**Here is the spreadsheet itself, where I compared the final answers of the deflection, mass, and factor of safety and compared them to the targets:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/spreadsheet_bridge.jpg' | relative_url }})

**Below are the toggle material selection and the user input cross section length.**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/dropdown_select.jpg' | relative_url }})
![Requirements, descriptions, assumptions, data]({{ '/assets/images/input_length.jpg' | relative_url }})


As shown from my spreadsheet, I found that Aluminum with a square cross section with length of 16.4mm was best for my truss design. This was the minimum cross section length using intervals of 0.1mm jumps that satisfied both the minimum factor of safety of 2 and the maximum truss deflection of 25mm. I iterated through Titanium and Structural Steel through very similar analysis, but found that these materials were rather heavy and in addition, much more expensive than Aluminum. Consequently, I found ALuminum to be the best choice of material, especially since it kept the self weight of the bridge below 80kg.

**Here is my final engineering design truss, using 16.4mm x 16.4mm cross sections of Aluminum:**
![Requirements, descriptions, assumptions, data]({{ '/assets/images/final_des.jpg' | relative_url }})


Stay tuned for January 2027 when I will attempt to further iterate my design to decrease the mass even more, with a goal of 40kg. I noticed that 2 of my beams were zero force members, and that although I iterated through materials and cross section size, I look forward to achieving my goal of halving the truss's current mass.