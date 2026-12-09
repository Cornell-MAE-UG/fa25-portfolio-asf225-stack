---
layout: project
title: Blade Design Project
description: Aerodynamics of an optimized resim printed blade
technologies: [MATLAB, Wind Tunnel]
image: assets/images/blades.jpeg
---
## Project Overview

Working in a team of four, we designed and experimentally evaluated a 14-inch-diameter, three-bladed wind turbine. The objective was to maximize Weibull-weighted mean shaft power at a fixed rotational speed below 2,000 RPM while satisfying geometric, structural, and test equipment constraints. The project integrated aerodynamic modeling, constrained numerical optimization, structural analysis, additive manufacturing, and experimental performance characterization.

## Design Process

Our team used Blade Element Momentum (BEM) theory and MATLAB's constrained optimization solver, fmincon, to evaluate ten airfoil profiles and optimize blade chord, pitch distribution, and rotational speed. The resulting design utilized the SD7037 airfoil, with chord tapering from 31.35 mm to 10.85 mm and pitch varying from 22.89° at the root to −4.05° at the tip. At a design speed of 1,494 RPM, the model predicted a mean shaft power of 2.05 W. Structural analysis accounted for aerodynamic bending and centrifugal loading, yielding a predicted factor of safety of 6.5 under worst-case design loading. The six-inch blades were 3D printed in Accura 25 resin.

<figure style="text-align: center;">
    <img src="{{ 'assets/images/Technical Airfoil Blade Concept Render.png' | relative_url }}" 
         alt="CAD model of optimized turbine blade"
         style="width: 80%;">
    <figcaption>
        Optimized SD7037 blade geometry featuring variable chord and pitch distributions.
    </figcaption>
</figure>

## Experimental Testing & My Contribution

My primary contribution was executing the physical experiments, operating the wind tunnel controls, adjusting magnetic particle brake loading, and collecting performance data. Testing was conducted in Cornell's Big Blue suction wind tunnel using a Pitot-static tube, tachometer, and LabVIEW interface. We characterized rotor performance at wind speeds of approximately 3.0–4.6 m/s by incrementally increasing brake current and recording steady-state rotational speeds. When unexpected blade vibration occurred near 3,000 RPM, our team modified the testing procedure to prevent excessive free-wheel speeds while continuing to collect loaded performance data.

<figure style="text-align: center;">
    <img src="{{ 'assets/images/IMG_5932.jpeg' | relative_url }}"
         alt="Wind turbine experimental testing setup"
         style="width: 80%;">
    <figcaption>
        Experimental performance characterization using Cornell's Big Blue wind tunnel.
    </figcaption>
</figure>

## Results & Design Iteration

The rotor achieved a peak measured brake power of 1.22 ± 0.13 W at a wind speed of approximately 4.5 m/s, with a maximum power coefficient of 0.22 at a tip speed ratio of 6.9. Across the three tested wind speed bins, the rotor delivered 73% of its predicted power. Experimental measurements informed the recalibration of the BEM model and revealed limitations associated with low-Reynolds-number aerodynamic predictions, test rig friction, and off-design rotor dynamics. A proposed second design iteration introduced free-wheel speed and natural frequency constraints to mitigate potential resonance and improve operational reliability.

<figure style="text-align: center;">
    <img src="{{ 'assets/images/Screenshot 2026-12-09 at 12.11.18 PM.png' | relative_url }}"
         alt="Experimental and predicted turbine performance"
         style="width: 100%;">
    <figcaption>
        Comparison of experimentally measured turbine performance with original and recalibrated BEM predictions.
    </figcaption>
</figure>

Link to Final Report: in [PDF format]({{ "assets/MAE_4272_Final_Design_Report.pdf" | relative_url }}).
