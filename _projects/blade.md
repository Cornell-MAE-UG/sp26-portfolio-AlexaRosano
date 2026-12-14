---
layout: project
title: "Blade Design Project"
permalink: /blade.html
---

Our blade design project centered around designing and testing a small-scale wind turbine blade that could outperform Blade 7 and produce as much power as possible, given certain design constraints. The constraints given were a maximum blade length of 6 inches, a horizontal projection of less than 2 inches, a fixed hub geometry, a maximum RPM of 2500, and the use of grey resin. Our main goal was to maximize lift and torque to generate as much power as possible while keeping the blade from yielding.

<p align="center">
  <img src="{{ site.baseurl }}/assets/blade1.png" width="500" alt="Blade 1"><br>
  <em>Figure 1: Final Blade Design CAD</em>
</p>

We began by selecting an airfoil that could generate enough lift while maintaining a good lift-to-drag ratio. We chose the HAM-STD HS1-708 due to its cambered profile and common use in propellers. We then selected a six-degree angle of attack to provide good lift while staying a safe distance away from the stalling value. To maximize the blade's surface area, we used the maximum allowed span and chord and chose not to add a taper as it would reduce area. We also added twist along the blade to maintain the same effective angle of attack. We then ran all of our blade’s operating conditions and geometry through a MATLAB script we wrote that calculates the force along the blade using the airfoil data and a cantilever beam model under a distributed load. This verified our blade’s structure would not break when tested. Finally, we modeled the blade in Fusion 360 to check that the CAD met the required dimensions and constraints before submitting the blade to print.

<p align="center">
  <img src="{{ site.baseurl }}/assets/blade2.png" width="500" alt="Blade 2"><br>
  <em>Figure 2: HAM-STD HS1-708 Aerodynamic Polars at 50,000 and 100,000 Re</em>
</p>

We then tested the blade in a wind tunnel at three different wind speeds: 1.8, 4, and 5 m/s. At each speed, we measured the rotation rate, torque, and power as we increased the voltage of the torque brake in 0.5 V steps. We used this data to create power vs. rotation rate graphs, a power curve, to compare our results with Blade 7. Our blade reached a maximum power of approximately 2 W at 5 m/s and 1.2 W at 4 m/s, compared to Blade 7's 0.38 W at 4.6 m/s. We could have reached a higher power at 5 m/s, but we reached the maximum safe allowable wattage per our lab’s restriction. The blade performed well at higher wind speeds; it produced very little power at 1.8 m/s. While we did not expect it to work well at lower speeds, this validated our expectations of our blade performing best closer to the speeds we designed for. It also broke at the hub during assembly and required a cyanoacrylate(CA) superglue repair. Overall, the design successfully outperformed Blade 7, although future improvements should focus on strengthening the hub connection and improving low-wind performance.

<p align="center">
  <img src="{{ site.baseurl }}/assets/blade3.png" width="500" alt="Blade 3"><br>
  <em>Figure 3: Turbine mounted in the wind tunnel</em>
</p>

<p align="center">
  <img src="{{ site.baseurl }}/assets/blade4.png" width="500" alt="Blade 4"><br>
  <em>Figure 4: Final power curves</em>
</p>

My contribution: For most of this project we spread the work evenly when it came to the report, presentation, and testing. I was in charge of creating our CAD model as well as making most of the decisions during the design process about the geometry of the blade. 