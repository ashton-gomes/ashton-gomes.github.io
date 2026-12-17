---
layout: project
title: Baja SAE Vehicle Dynamics
category_label: Stony Brook Motorsports · Vehicle dynamics
description: "For our 2025–26 Baja SAE car, we moved the shock mounts from the lower control arms to the uppers. I used a suspension model to choose the mount locations and built an adjustable jig so we could put them in the same place on the car."
role: "Vehicle Dynamics Lead since June 2025"
timeline: "Aug 2023 – Present"
team: "12 members across suspension, steering and brakes"
tags: [SolidWorks, MATLAB, Python, Suspension Kinematics, FEA, Jig Design, Machining, Quarter-Car Modeling]
hero_image: /assets/bajasae_finalimage.jpg
hero_alt: "The completed Stony Brook Motorsports Baja SAE car in the competition paddock."
hero_caption: "Our Baja SAE car in the paddock at competition."
related:
  - title: "Shock dynamometer"
    url: /projects/shockdyno.html
---

## Overview

I joined Stony Brook Motorsports in August 2023 as a VIP member and later became Steering Lead and Secretary of the club. I've been the Vehicle Dynamics Lead since June 2025. I coordinate design reviews, purchasing, and shop time for the 12 of us working on the steering, suspension, and brakes.

---

## Control arm design

When one of our control arms broke at competition in 2025, we took another look at how we mounted the shocks. On that car, the shock loaded the lower arm in bending. For the new car we moved the mount to the upper arm, used straight tubes, and reshaped the tabs to give us more room to weld.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/bajasae_92failedarm.jpg' | relative_url }}" alt="A gap in the control arm tube beside the welded junction below the spring.">
    <figcaption>One of our control arms fractured next to a welded joint during the 2025 competition.</figcaption>
  </figure>
  <figure>
    <div class="annotated-photo">
      <img src="{{ '/assets/bajasae_frontleftsuspension_setup.jpg' | relative_url }}" alt="Revised front-left suspension. The blue coilover attaches to tabs near the outboard end of the upper arm.">
      <svg viewBox="0 0 450 600" aria-hidden="true">
        <path d="M285 322 L335 253 H425 M214 389 L271 404 H391 M228 464 L265 531 H385 M106 361 L60 291 H15 M55 532 L34 473 H15"/>
        <text x="425" y="243" text-anchor="end">Shock eye</text>
        <text x="391" y="395" text-anchor="end">Upper arm</text>
        <text x="385" y="522" text-anchor="end">Lower arm</text>
        <text x="15" y="282">Inboard pivot</text>
        <text x="15" y="464">Inboard pivot</text>
      </svg>
    </div>
    <figcaption>On the 2025–26 car, the lower eye of the shock bolts to two tabs on the upper arm.</figcaption>
  </figure>
</div>

The upper arms got heavier because they now carry the shocks. That left the lower arms carrying mostly axial loads, so we could reduce the wall thickness of their 4130 tubing from 0.058–0.095 in to 0.049 in. The four uppers gained 3.89 lb, but the lowers lost 8.77 lb. Across all eight arms, we saved an estimated 4.9 lb (22%).

| Position | Old (lb) | New (lb) | Change (lb) |
| --- | ---: | ---: | ---: |
| Front upper | 1.095 | 1.90 | +0.81 |
| Front lower | 4.133 | 2.28 | −1.85 |
| Rear upper | 1.25 | 2.39 | +1.14 |
| Rear lower | 4.43 | 1.90 | −2.53 |
| One side | 10.91 | 8.47 | −2.44 |
| All eight arms | 21.82 | 16.94 | −4.88 |

*I used the same weights for the left and right sides and rounded the totals after adding the individual weights.*

### Shock mount location

The farther out I moved the shock on the upper arm, the more it compressed for each inch of wheel travel. This let us use a softer spring for the same wheel rate, but we also ran out of shock travel sooner.

<figure class="figure-single">
  <img src="{{ '/assets/baja_arm_leverage.svg' | relative_url }}" alt="A horizontal upper arm pivots inboard. The downward shock component acts at distance b and the upward joint component at distance a." loading="lazy">
  <figcaption>In this planar sketch, the vertical force components balance moments about the pivot. For a fixed joint moment, increasing b reduces the vertical force required at the shock eye. The actual arm rotates about its two inboard pivots.</figcaption>
</figure>

I moved the pickup along the arm in Python, keeping the eye-to-eye length of the shock between 14.68 and 23.68 in. The front location we chose gave us 3.4 in of droop and 9.3 in of bump in the model. Another inch outboard would have left us with about 2.5 in of droop.

<figure class="figure-single">
  <a href="{{ '/assets/baja_mount_scan.png' | relative_url }}"><img src="{{ '/assets/baja_mount_scan.png' | relative_url }}" alt="The front curve in blue shows increasing motion ratio and decreasing droop and spring rate as the pickup moves outboard."></a>
  <figcaption>Each offset is measured from the pickup location in CAD. Moving the pickup outboard increases the motion ratio and reduces the amount of droop available.</figcaption>
</figure>

### Finite element analysis

I used SolidWorks to see how the shock load went through the tabs and into the upper arm. The stress peak was confined to a small area at the base of the tabs. I'd check the joint constraints and refine the mesh there before using that value to judge the strength of the arm.

<figure class="figure-single">
  <a href="{{ '/assets/FEA.png' | relative_url }}"><img src="{{ '/assets/FEA.png' | relative_url }}" alt="Front-left upper arm von Mises stress in N/m², with a localized peak at the base of the shock tabs." loading="lazy"></a>
  <figcaption>Von Mises stress in the front-left upper control arm. The highest stresses in the model occur where the shock tabs meet the plate.</figcaption>
</figure>

### Fabrication

Tolerances add up quickly with plasma-cut tabs and hand-fitted tubes, so I built an adjustable aluminum plate jig. We tacked the lower arm first and used it to locate the upper. Before final welding, we checked that the hardpoints were within ±0.1 in of the drawings.

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/bajasae_lowercontrolarm.jpg' | relative_url }}" alt="Lower control arm clamped to the adjustable plate during tack-up." loading="lazy">
    <figcaption>The jig locates the joints while the tubes and tabs are fitted.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/bajasae_heightgauge.jpg' | relative_url }}" alt="Height gauge set up beside the chassis on the fabrication table." loading="lazy">
    <figcaption>Setting a common height reference for the suspension points.</figcaption>
  </figure>
</div>

I'd like to measure the hardpoints again once the arms cool and come off the jig, then use those dimensions to compare the model with wheel travel and load versus displacement on the car.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/FullAssembly2526.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/FullAssembly2526.jpg' | relative_url }}" alt="CAD assembly of the Baja chassis and suspension."></a>
    <figcaption>The 2025–26 assembly in SolidWorks.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/bajasae_VD.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/bajasae_VD.jpg' | relative_url }}" alt="Baja car assembled in the workshop."></a>
    <figcaption>The suspension installed on the car in our shop.</figcaption>
  </figure>
</div>

---

## Suspension kinematics

I originally wrote a double-wishbone solver in MATLAB to see how our hardpoint locations affected the suspension geometry from 5 in of droop to 10 in of bump. I replaced an approximation in the roll center calculation with a front-view construction using the instant centers. I also used the solver to place the tie rods by minimizing the change in toe from ride height, weighting bump five times as heavily as droop.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/suspension_geometry.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/suspension_geometry.jpg' | relative_url }}" alt="Front view of the suspension geometry."></a>
    <figcaption>I used the front view of the upper and lower arms to locate the instant center on each side of the car.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/baja_kinematic_curves.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/baja_kinematic_curves.png' | relative_url }}" alt="Suspension kinematics plotted against wheel travel."></a>
    <figcaption>The kinematic curves show how the suspension geometry changes as the wheel moves through bump and droop.</figcaption>
  </figure>
</div>

The spring calculations were still in a separate notebook that assumed a constant motion ratio. To use the same hardpoints for both calculations, I built a Python model of the front and rear corners. It holds five link lengths fixed and moves the wheel in 0.05 in increments until the shock reaches either end of its stroke.

The link lengths closed to within about 4 × 10⁻¹³ in, but when I watched the suspension cycle, the shock was extending as the wheel went into bump. I traced that back to a mismatch in the coordinates I had taken from CAD.

<video controls muted playsinline preload="none" poster="{{ '/assets/baja_corner_motion_poster.jpg' | relative_url }}" aria-label="Front corner moving through bump and droop with live camber and motion ratio curves">
  <source src="{{ '/assets/baja_corner_motion.mp4' | relative_url }}" type="video/mp4">
</video>

### Motion ratio and spring selection

I calculated motion ratio as the amount the shock compresses per inch of upward wheel travel. The notebook used 0.625 for the front, whereas the model gave 0.668 at ride height and 0.795 at full bump. Since the spring rate is multiplied by the square of the motion ratio, that part of the wheel rate was already 14.2% higher at ride height than I had estimated.

<figure class="figure-single">
  <a href="{{ '/assets/baja_motion_ratio.png' | relative_url }}"><img src="{{ '/assets/baja_motion_ratio.png' | relative_url }}" alt="Shock compression and local motion ratio through travel. The front ratio rises faster in bump than the rear." loading="lazy"></a>
  <figcaption>With bump travel x and shock compression s, m = ds/dx. I included changing leverage in the wheel rate, k<sub>w</sub> = k<sub>s</sub>m² + F<sub>s</sub> dm/dx, using spring force at each position.</figcaption>
</figure>

I treated the tire and suspension as two springs in series to calculate the ride frequencies. With the springs we had on the car, the predicted front frequency was higher than our target and the rear was lower. I assumed a tire stiffness of 200 lbf/in, which I'd like to measure at the pressure we run on the car.

| Axle | Target | Spring for target | Predicted with installed spring |
| --- | ---: | ---: | ---: |
| Front | 1.65 Hz | 83 lbf/in | 1.80 Hz |
| Rear | 1.815 Hz | 132 lbf/in | 1.73 Hz |

---

## Quarter-car model and damping

To see how the damping affected tire contact over uneven ground, I modeled the sprung and unsprung masses at each corner. I used separate slopes for compression and rebound above and below an assumed shaft speed of 3 in/s. When comparing settings, I gave tire load variation 70% of the weight and split the remaining 30% evenly between body acceleration and suspension travel.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/baja_quarter_car_bump.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/baja_quarter_car_bump.png' | relative_url }}" alt="Simulated response to a one-inch bump."></a>
    <figcaption>I compared how long the front of the car took to settle after a 1 in bump.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/baja_damping_optimization.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/baja_damping_optimization.png' | relative_url }}" alt="Comparison of damping settings in the quarter-car model."></a>
    <figcaption>I ran each set of damping coefficients over the same five road inputs.</figcaption>
  </figure>
</div>

In the model, the revised damping reduced front settling time from 0.64 to 0.42 s after a 1 in bump. At the rear, tire load variation dropped by an average of 7.6% across the five inputs. I checked the calculation with a second integrator, which gave tire forces within about 0.01 lbf of the first. The model leaves out roll, pitch, and contact with the bump stops.

<figure class="figure-single">
  <a href="{{ '/assets/baja_damping_curves.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/baja_damping_curves.png' | relative_url }}" alt="Target damping force versus shock shaft velocity for the front and rear shocks."></a>
  <figcaption>These are the compression and rebound curves I would like to compare with the shocks on the dyno.</figcaption>
</figure>

The first [AFCO 63 test on our shock dynamometer]({{ '/projects/shockdyno.html' | relative_url }}#afco) reached about 3.2 in/s. The low-speed damping coefficients came out below our original targets. I've since corrected the force scale on the dyno, so I'd like to rerun that shock over a wider speed range before changing the valving.

---

## Steering, brakes, and composites

As Steering Lead in 2023–24, I redesigned the rack and column to address binding at full lock and machined the tie rods and rod ends. On the 2025–26 car we used anti-Ackermann geometry and passive rear steer to help the car turn on loose dirt.

I also turned the bronze bushings on a manual lathe. I used a four-jaw chuck so I could dial in the part before machining it and keep the bore concentric with the outside diameter.

<video controls muted playsinline preload="metadata" aria-label="Dialing in a four-jaw chuck on the lathe">
  <source src="{{ '/assets/4%20jaw%20chuck.mp4' | relative_url }}#t=0.1" type="video/mp4">
</video>

<figure class="figure-single">
  <a href="{{ '/assets/lathebushing.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/lathebushing.jpg' | relative_url }}" alt="Bronze bushing turned on the lathe."></a>
  <figcaption>One of the bronze bushings after turning.</figcaption>
</figure>

When we had trouble getting consistent brake bias, we used hydraulic pressure readings to trace the problem to flex in the pedal assembly and revised the master cylinder mount. I also made a carbon fiber seat for the car, using a double-fold vacuum bag to consolidate the laminate and reduce trapped air.

<figure class="figure-single">
  <a href="{{ '/assets/bajasae_92.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/bajasae_92.jpg' | relative_url }}" alt="Stony Brook Motorsports car number 92 at competition."></a>
  <figcaption>Car 92 at competition.</figcaption>
</figure>
