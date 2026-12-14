---
layout: project
title: Small Wind Turbine Blade Design
description: Designed and modeled a three-blade wind turbine, then tested its performance in a wind tunnel.
technologies:
  - CAD modeling
  - Wind-tunnel testing
  - Experimental data analysis
image: /assets/blade-design-cad.png
---

*MAE 4272 · Fluid and Heat Transfer Laboratory*

## Project overview

Our team designed, built, and tested a three-blade wind turbine rotor to see how much mechanical power it could extract from low-speed wind at one fixed rotor speed. We used 4.59 m/s, the mean of the assigned wind-speed distribution, as our design condition. Our aerodynamic model predicted about 3.0 W at 1,890 rpm. The rotor also had to meet blade-length and clearance limits so it could mount to the lab’s existing hub and run in the wind tunnel.

## My contribution

I designed the turbine blade and built the CAD model, translating the selected airfoil profile into a blade with a varying chord and twist. The model let our team check how the blade joined the hub and confirm the root-to-tip length and axial clearance before fabrication. I also worked alongside my teammates during the wind-tunnel tests, where we applied brake loads and collected performance data together.

## Design process

We selected the NACA 4412 airfoil based on published research by Yossri, Ben Ayed, and Abdelkefi. Their 2021 study found that the 4412 had the highest lift-to-drag ratio among the profiles they evaluated at a wind speed of 4 m/s. Their 2023 study found that it produced the most power among the four profiles they simulated for both tapered and rectangular blades. We adapted those findings to our rotor by defining the blade at eight stations. We kept the root wide to carry bending loads, tapered the chord toward the tip to limit drag, and reduced twist from 30° at the root to 2.5° at the tip as the direction of incoming airflow changed along the span. The finished blade measured 5.854 in against a 6 in limit. [2021 airfoil study](https://doi.org/10.1016/j.energy.2021.120739) · [2023 blade shape and twist study](https://doi.org/10.3390/en16083430)

![CAD view of the tapered blade showing eight spanwise sections and a 5.854-inch span]({{ '/assets/blade-design-cad.png' | relative_url }})

*CAD model of the final blade, showing the taper from root to tip.*

## Wind-tunnel testing

We ran one wind-tunnel sweep at each of three starting wind speeds (4.30, 4.59, and 4.92 m/s). We increased the magnetic brake load in steps and recorded wind speed, torque, and rpm at each point. Multiplying torque by angular speed gave us shaft power. The sweep that started at 4.59 m/s peaked at 0.522 W at 1,078 rpm, well below the 3.0 W predicted at 1,890 rpm, and the highest output across all sweeps was 0.746 W at 1,172 rpm. The blades and attachments stayed intact. For the next iteration, we would use airfoil data at the rotor’s lower operating Reynolds numbers to refine the chord and twist.

![Shaft power versus rotor speed for three wind-tunnel sweeps, with the peak marked on each curve]({{ '/assets/blade-design-shaft-power.png' | relative_url }})

*Measured shaft power. The filled markers identify the highest measured output in each sweep.*

![Measured power coefficient versus tip-speed ratio for the three sweeps, alongside the higher model prediction]({{ '/assets/blade-design-power-coefficient.jpg' | relative_url }})

*At peak shaft power, the rotor captured about 11% of the available wind power versus the model’s 55% prediction.*
