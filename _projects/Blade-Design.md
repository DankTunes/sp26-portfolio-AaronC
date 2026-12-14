---
layout: project
title: 4300 Ethics Paper
description: i fail fluid-thermo if i dont publish this
technologies: spaghetti
image: /assets/images/radio-machine-cad.jpg
---

# Small Wind Turbine Blade Design

*MAE 4272 · Fluid and Heat Transfer Laboratory*

## Project overview

Our team designed, built, and tested a three-blade wind turbine rotor to maximize shaft power at a single operating speed. The rotor had to fit the existing wind-tunnel hardware. At the design wind speed of 4.59 m/s, our model predicted about 3.0 W at 1,890 rpm.

## My contribution

I designed the turbine blade and built the CAD model, turning the airfoil profile, chord taper, and spanwise twist into the final blade geometry. I also helped run the wind-tunnel tests alongside my teammates.

## Design process

We modeled a NACA 4412 blade at eight stations along its span. A wider root helped carry bending loads, and the chord narrowed toward the tip to limit drag. Twist decreased from 30° at the root to 2.5° at the tip to account for changes in the direction of airflow along the rotating blade. The final blade measured 5.854 in, within the 6 in limit, and the blades and attachments stayed intact throughout testing.

![CAD view of the tapered blade showing eight spanwise sections and a 5.854-inch span](../assets/blade-design-cad.png)

*CAD model of the final blade, showing the taper from root to tip.*

## Wind-tunnel testing

We varied the magnetic brake load in one sweep at each of three starting wind speeds (4.30, 4.59, and 4.92 m/s). We recorded wind speed, torque, and rotor speed to calculate shaft power and compare how much of the available wind power the rotor captured. The 4.59 m/s sweep peaked at 0.522 W at 1,078 rpm, and the highest output across all sweeps was 0.746 W at 1,172 rpm. For the next iteration, we would refine the chord and twist using airfoil data at the rotor’s operating Reynolds numbers.

![Shaft power versus rotor speed for three wind-tunnel sweeps, with the peak marked on each curve](../assets/blade-design-shaft-power.png)

*Measured shaft power. The filled markers identify the highest measured output in each sweep.*

![Measured power coefficient versus tip-speed ratio for the three sweeps, alongside the higher model prediction](../assets/blade-design-power-coefficient.jpg)

*At peak shaft power, the rotor captured about 11% of the available wind power versus the model’s 55% prediction.*

