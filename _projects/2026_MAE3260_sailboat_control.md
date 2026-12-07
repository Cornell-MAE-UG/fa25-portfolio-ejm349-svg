---
layout: project
title: Linear Control of Sailboat's Heading
description: Designing a linear control system for a sailboat's heading angle under disturbances
technologies: MATLAB
image: /assets/images/sailboat.png
---

### Abstract

We have selected to analyze sailboat autopilot via a heading control system. We chose this system because it incorporates many of the topics we have discussed in class: modeling a system with disturbance, developing closed loop control, and optimizing the control parameters for desired outcome. Furthermore, we found the topic interesting. To analyze the systems, we will derive the governing equations of motion, linearize them, determine the ideal controller logic, and formulate transfer-functions and state space for the closed system. Actuator constraints based on maximum angles will be implemented. From this, a block diagram, bode plot, and control optimization process will be completed utilizing MATLAB. The result will then be simulated in MATLAB to visualize the effectiveness of the control system.


[Download Our Report]({{ "/assets/sailboat.pdf" | relative_url }}) in PDF format. 


Or, see below to view without opening.


<iframe src="{{ '/assets/sailboat.pdf' | relative_url }}" 
        width="100%" 
        height="600px">
</iframe>


Below is a screen recording of the simulation result:

<video width="560" height="315" controls muted>
  <source src="{{ '/assets/images/simulation.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>