---
layout: project
title: Baja SAE Control Arm Redesign
category_label: Stony Brook Motorsports · Vehicle dynamics
description: "For the 2025–26 Baja car, we moved the shock mounts to the upper arms and cut the estimated weight of all eight control arms by 4.9 lb (22%). I modeled the pickup locations and built an adjustable jig for fabrication."
role: "Vehicle Dynamics Lead since June 2025"
timeline: "Aug 2023 – Present"
team: "12 members across suspension, steering and brakes"
tags: [SolidWorks, MATLAB, Python, Suspension Kinematics, FEA, Jig Design, Machining, Quarter-Car Modeling]
related:
  - title: "Shock dynamometer"
    url: /projects/shockdyno.html
---

<div class="figure-grid">
  <figure>
    <img src="{{ '/assets/bajasae_92failedarm.jpg' | relative_url }}" alt="A gap in the control arm tube beside the welded junction below the spring.">
    <figcaption><strong>2025 competition.</strong> A control arm fractured beside a welded tube junction.</figcaption>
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
    <figcaption><strong>2025–26 front-left corner.</strong> The upper arm now carries the shock reaction through a pair of tabs.</figcaption>
  </figure>
</div>

## Where the weight came out

The upper arms gained about a pound each to carry the shocks. With the pickups off the lower arms, we reduced the wall thickness of their 4130 steel tubes from 0.058–0.095 in to 0.049 in. The four lower arms shed **8.77 lb**, more than offsetting the **3.89 lb** added to the uppers.

<details markdown="1">
<summary>Control arm weights by position</summary>

| Position | Old (lb) | New (lb) | Change (lb) |
| --- | ---: | ---: | ---: |
| Front upper | 1.095 | 1.90 | +0.81 |
| Front lower | 4.133 | 2.28 | −1.85 |
| Rear upper | 1.25 | 2.39 | +1.14 |
| Rear lower | 4.43 | 1.90 | −2.53 |
| One side | 10.91 | 8.47 | −2.44 |
| **All eight arms** | **21.82** | **16.94** | **−4.88** |

*Totals assume matching left and right sides. I rounded the results after summing the individual weights.*
</details>

## Choosing the shock pickup

We used straight tubes and revised the tabs for better weld access. Moving the pickup outboard allowed a softer spring but used more shock stroke per inch of wheel travel.

In Python, I swept the pickup along the arm with shock length limited to **14.68–23.68 in eye to eye**. The selected front position gave **3.4 in of droop and 9.3 in of bump** in the model. Another inch outboard left about 2.5 in of droop.

<figure class="figure-single">
  <a href="{{ '/assets/baja_mount_scan.png' | relative_url }}"><img src="{{ '/assets/baja_mount_scan.png' | relative_url }}" alt="The front curve in blue shows increasing motion ratio and decreasing droop and spring rate as the pickup moves outboard."></a>
  <figcaption>Zero marks the CAD position. I compared available droop and spring rate at each offset. Open the plot for full resolution.</figcaption>
</figure>

<details markdown="1">
<summary>How the pickup changes leverage</summary>

<figure class="figure-single">
  <img src="{{ '/assets/baja_arm_leverage.svg' | relative_url }}" alt="A horizontal upper arm pivots inboard. The downward shock component acts at distance b and the upward joint component at distance a." loading="lazy">
  <figcaption>In this planar sketch, the vertical force components balance moments about the pivot. For a fixed joint moment, increasing b reduces the vertical force required at the shock eye. The actual arm rotates about its two inboard pivots.</figcaption>
</figure>
</details>

## What the stress plot shows

<figure class="figure-single">
  <a href="{{ '/assets/FEA.png' | relative_url }}"><img src="{{ '/assets/FEA.png' | relative_url }}" alt="Front-left upper arm von Mises stress in N/m², with a localized peak at the base of the shock tabs." loading="lazy"></a>
  <figcaption>Front-left upper arm simulation. The stress concentration at the tab base is where I’d check the joint constraints and refine the mesh before drawing conclusions about strength.</figcaption>
</figure>

## Building and checking the arms

I built an adjustable aluminum plate jig to accommodate variation in plasma-cut tabs and hand-fitted tubes. We tacked the lower arm first and used it to locate the upper. **Before final welding, we checked the hardpoints against the drawings to within ±0.1 in.**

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

**Next check.** I’d survey the hardpoints after the welds cool and the arms come off the jig, then compare travel and load versus displacement with the model.

## Correcting the spring calculation

The old notebook assumed a constant front motion ratio of 0.625. I calculated the ratio from CAD as shock compression per inch of upward wheel travel. It reached **0.668 at ride height and 0.795 at full bump**. For the same spring, the squared motion ratio term at ride height was 14.2% higher than the notebook estimate.

<figure class="figure-single">
  <a href="{{ '/assets/baja_motion_ratio.png' | relative_url }}"><img src="{{ '/assets/baja_motion_ratio.png' | relative_url }}" alt="Shock compression and local motion ratio through travel. The front ratio rises faster in bump than the rear." loading="lazy"></a>
  <figcaption>With bump travel x and shock compression s, m = ds/dx. I included changing leverage in the wheel rate, k<sub>w</sub> = k<sub>s</sub>m² + F<sub>s</sub> dm/dx, using spring force at each position.</figcaption>
</figure>

I modeled the tire and suspension as springs in series. The installed springs put the predicted front frequency above target and the rear below it.

| Axle | Target | Spring for target | Predicted with installed spring |
| --- | ---: | ---: | ---: |
| Front | 1.65 Hz | 83 lbf/in | 1.80 Hz |
| Rear | 1.815 Hz | 132 lbf/in | 1.73 Hz |

## Damping and testing

My quarter-car model predicted that revised damping would cut front settling time from **0.64 to 0.42 s** after a 1 in bump and reduce mean rear tire-load variation by **7.6%** across five road inputs. I’d measure tire stiffness at operating pressure to replace the 200 lbf/in estimate.

At about 3.2 in/s peak speed, the first [AFCO 63 dyno test]({{ '/projects/shockdyno.html' | relative_url }}#afco) gave low-speed fits below our original targets. I’d retest with the corrected force scale before changing valving.

## More vehicle dynamics work

<details markdown="1">
<summary>Linkage geometry and bump steer</summary>

I wrote a MATLAB double-wishbone solver to sweep 5 in of droop to 10 in of bump. I replaced a roll-center shortcut with the front-view instant center construction and optimized tie-rod placement against toe change from ride height, weighting bump five times more than droop.

[Front-view construction]({{ '/assets/suspension_geometry.jpg' | relative_url }}) · [Kinematic curves]({{ '/assets/baja_kinematic_curves.png' | relative_url }})

My Python solver holds five link lengths fixed and steps wheel height by 0.05 in until the shock reaches its limits. The roughly 4 × 10⁻¹³ in closure residual measures numerical error. Watching the model cycle revealed a CAD coordinate mismatch that initially made the shock extend in bump.

<video controls muted playsinline preload="none" poster="{{ '/assets/baja_corner_motion_poster.jpg' | relative_url }}" aria-label="Front corner moving through bump and droop with live camber and motion ratio curves">
  <source src="{{ '/assets/baja_corner_motion.mp4' | relative_url }}" type="video/mp4">
</video>
</details>

<details markdown="1">
<summary>Quarter-car model and numerical checks</summary>

I modeled sprung and unsprung masses with separate compression and rebound slopes on either side of an assumed 3 in/s knee. I weighted tire-load variation at 70%, body acceleration at 15% and suspension travel at 15%. An independent integrator agreed within about 0.01 lbf of tire force across the five inputs. The model omits roll, pitch and bump-stop contact.

[Simulated bump response]({{ '/assets/baja_quarter_car_bump.png' | relative_url }}) · [Damping optimization]({{ '/assets/baja_damping_optimization.png' | relative_url }}) · [Updated target curves]({{ '/assets/baja_damping_curves.png' | relative_url }})
</details>

<details markdown="1">
<summary>Steering, machining, brakes and composites</summary>

As Steering Lead in 2023–24, I redesigned the rack and column to address binding at full lock and machined the tie rods and rod ends. For 2025–26, we used anti-Ackermann geometry and passive rear steer to help the car turn on loose dirt.

I turned the [bronze bushings]({{ '/assets/lathebushing.jpg' | relative_url }}) on a manual lathe, dialing in a four-jaw chuck for concentricity.

<video controls muted playsinline preload="none" aria-label="Dialing in a four-jaw chuck on the lathe">
  <source src="{{ '/assets/4%20jaw%20chuck.mp4' | relative_url }}" type="video/mp4">
</video>

We traced inconsistent brake bias to flex in the pedal assembly using hydraulic pressure readings and revised the master cylinder mount. I also made a carbon fiber seat, using a double-fold vacuum bag to consolidate the laminate and reduce trapped air.

[Chassis CAD]({{ '/assets/FullAssembly2526.jpg' | relative_url }}) · [Workshop assembly]({{ '/assets/bajasae_VD.jpg' | relative_url }}) · [Car 92 at competition]({{ '/assets/bajasae_92.jpg' | relative_url }})
</details>
