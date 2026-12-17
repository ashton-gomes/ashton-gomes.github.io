---
layout: project
title: Custom Shock Dynamometer
category_label: Stony Brook Motorsports · Senior design
description: "For my senior design project, our team built a shock dynamometer for Stony Brook Motorsports. I worked on the mechanical design and wrote the firmware and Python software we used to measure damping force as a function of shaft velocity."
role: "Mechanical design, firmware and data analysis"
timeline: "Aug 2025 – May 2026 · Follow-up tests Dec 2026"
team: "Senior design team for Stony Brook Motorsports"
tags: [SolidWorks, FEA, Machining, Teensy 4.1, C++, Modbus RTU, Python, SciPy]
hero_image: /assets/shockdyno_genesis.jpg
hero_alt: "Assembled dyno with a Genesis shock between the load cell and guarded crank, beside the controls."
hero_caption: "The finished dynamometer with a Genesis shock installed. The load cell sits above the shock and the crank drives the lower eye."
related:
  - title: "Baja SAE vehicle dynamics"
    url: /projects/baja-sae.html
---

## Overview

The coilovers we use on the Baja car come with generic off-road valving. Going by feel alone, it was hard to tell how much a valving change affected the shock at a given speed. We wanted to run the shocks in our shop and compare the compression and rebound curves with the ones I calculated in the [suspension model]({{ '/projects/baja-sae.html' | relative_url }}#quarter-car-model-and-damping).

<figure class="figure-single">
  <a href="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}"><img src="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}" alt="Genesis shock at a 30 Hz drive setting. The top row shows force, shaft velocity, and force versus crank angle. The bottom row shows the full force–velocity loop, fitted curves, and measurement checks."></a>
  <figcaption>For this 30 Hz Genesis run, I used 19 strokes in each direction to calculate the median force at 9.6 in/s. The lower center plot shows compression in red and rebound in green. <a href="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}">View the full-size graph</a>.</figcaption>
</figure>

<video controls playsinline preload="none" poster="{{ '/assets/shockdyno_mainvideo_poster.jpg' | relative_url }}" aria-label="The crank cycles an AFCO shock on the assembled dyno">
  <source src="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}">Watch the AFCO test.</a>
</video>

*One of our first tests with an AFCO 63 shock.*

---

<h2 id="mechanism">Mechanical design</h2>

Our first design used a Scotch yoke. A pin on the crank slid back and forth in a slot as the yoke moved up and down. It gave us sinusoidal motion, but the yoke added a lot of reciprocating mass and the fit between the pin and slot would have been difficult to hold in our shop.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shock_dyno_render.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/shock_dyno_render.jpg' | relative_url }}" alt="Early dynamometer design with a slotted Scotch yoke."></a>
    <figcaption>Our original design used a sliding yoke to keep the shock vertical.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/shockdyno_final_assembly_cad.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_final_assembly_cad.png' | relative_url }}" alt="CAD assembly of the finished crank-driven dynamometer."></a>
    <figcaption>In the final design the lower eye follows the crank pin in a circle.</figcaption>
  </figure>
</div>

We ended up mounting the lower eye of the shock directly to the crank pin. A 3 hp motor drives the crank through a worm gearbox, and we set the motor speed with a variable-frequency drive. The 2 in crank radius gives us a 4 in stroke.

<div class="figure-grid">
  <figure>
    <img loading="lazy" src="{{ '/assets/shockdyno_front.jpg' | relative_url }}" alt="Front view showing the upper load cell, Genesis shock, 2 in crank radius and touchscreen.">
    <figcaption>A 3 hp motor and variable-frequency drive turn the crank through a worm gearbox.</figcaption>
  </figure>
  <figure>
    <img loading="lazy" src="{{ '/assets/shockdyno_detail.jpg' | relative_url }}" alt="The upper eye bolts to the floating whiffletree crossbar. The lower eye rides on the crank pin.">
    <figcaption>Pinned joints help align the S-beam load cell above the floating crossbar.</figcaption>
  </figure>
</div>

The upper eye bolts to a floating crossbar on the whiffletree. The pinned joints let the assembly line up with the S-beam load cell as the shock swings through its stroke.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shockdyno_crank_assembly_exploded.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_crank_assembly_exploded.png' | relative_url }}" alt="Exploded view of the crank wheel, bearings, and pin."></a>
    <figcaption>The crank pin runs in two bearings pressed into the wheel.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/shockdyno_whiffle_tree_drawing.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_whiffle_tree_drawing.png' | relative_url }}" alt="Dimensioned whiffletree crossbar drawing with pivot bores and slots."></a>
    <figcaption>The crossbar drawing shows the adjustment slots and the tolerances on the pivot bores.</figcaption>
  </figure>
</div>

### Frame analysis and fabrication

I added diagonal braces to the steel towers and checked the frame in SolidWorks with 750 lbf applied at the crank pin, 5° off axis. Including the reaction torque from the gearbox, the minimum factor of safety came out to 3.1 against our target of 3.0. A separate study of the crossbar gave a factor of safety of 5.8 and 0.006 in of deflection. We haven't tested the fatigue life of the frame.

<figure class="figure-single">
  <a href="{{ '/assets/shockdyno_fos_fea.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_fos_fea.png' | relative_url }}" alt="Simulated factor of safety for the steel frame."></a>
  <figcaption>The lowest factor of safety in the static analysis was at the gearbox mounting plate.</figcaption>
</figure>

We TIG welded the frame, turned the crank wheel and pin on the lathe, and CNC machined the bearing housing and crossbars.

<video controls playsinline preload="none" poster="{{ '/assets/shockdyno_video2_poster.jpg' | relative_url }}" aria-label="Close view of the crank cycling the shock beside the controls">
  <source src="{{ '/assets/shockdyno_video2_web.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/shockdyno_video2_web.mp4' | relative_url }}">Watch the crank in motion.</a>
</video>

---

## Measuring shaft velocity and force

Without the yoke, the shock swings slightly as the crank turns. To calculate shaft velocity, I used the changing distance between the two shock eyes. When I tracked the motion in a video, the RMS error dropped from 1.09 pixels for a sinusoid to 0.46 pixels using the actual geometry.

The first force–velocity plot showed a peak speed of about 60 in/s, much higher than the crank speed in the video could account for. I had used motor rpm for crank rpm. Applying the nominal 20:1 gearbox reduction brought that run down to about 3.2 in/s.

The calculated crank angle still drifted by about 9° per revolution. When I measured one full turn of the crank, I got about 159,744 encoder counts. That worked out to a 19.5:1 ratio, which eliminated the drift when I used it in the calculation.

### Data acquisition

My Teensy 4.1 firmware controls the drive over Modbus. Each time the 24-bit ADS1220 delivers a force reading, the Teensy records the time and motor encoder count alongside it. After identifying the metric load cell we had installed, I corrected the force scale by a factor of 1.47.

During an October test, the Python program missed 3,770 rows while it was redrawing the live plots. I moved the serial reads to their own thread and limited how often the plots updated. Across the four December tests we logged 39,250 samples and missed one conversion.

### Fitting the damping curves

In Python, I compensate for gas force and position and group the readings by shaft speed. I use the slowing half of each stroke to limit the effects of reversal. I fit one slope first, then keep a two-slope fit only if it predicts the held-out data better and the two slopes meet at a consistent speed across five folds.

---

## Shock testing

<h3 id="afco">AFCO 63</h3>

In our first AFCO test, the low-speed damping coefficients came out to 4.7 lbf·s/in in compression and 9.6 lbf·s/in in rebound. Our original targets were 16–19 and 17–20 lbf·s/in, respectively. The fitted slopes changed at 2.7 in/s in compression and 1.0 in/s in rebound.

This test was before I corrected the force scale and updated the suspension model. We only reached 3.2 in/s, so anything beyond that speed was an extrapolation. I'd like to rerun the AFCO over a wider range before choosing new valving.

### Genesis and FOX 2.0

We ran the Genesis shock at 10 and 30 Hz on December 5, 2026. At the higher drive setting, the shaft reached 9.6 in/s over the 4 in stroke, short of our design target of 15 in/s. A week later we tested the FOX 2.0 at 10 Hz.

| Test | Peak speed (in/s) | Compression (lbf) | Rebound (lbf) |
| --- | ---: | ---: | ---: |
| [Genesis · 10 Hz]({{ '/assets/dyno_genesis_10hz.png' | relative_url }}) | 3.3 | −28.6 | +41.2 |
| [Genesis · 30 Hz]({{ '/assets/dyno_genesis_30hz.png' | relative_url }}) | 9.6 | −70.0 | +72.7 |
| [FOX 2.0 · 10 Hz]({{ '/assets/dyno_fox_10hz.png' | relative_url }}) | 3.3 | −38.5 | +60.8 |

*Each test links to its full data sheet. I calculated peak speed from the encoder and took the median gas-compensated force at peak speed in each direction.*

At 3.3 in/s, the FOX produced 19.6 lbf more rebound force than the Genesis in these runs. The FOX rebound curve changed slope near 0.95 in/s, so I'd compare adjuster settings on either side of that speed.

### Checking the measurements

My original code allowed up to 200 ms of shift between the force and encoder signals. This removed some of the hysteresis I wanted to measure, so I narrowed the search to 50 ms. I used no fitted shift for the December tests. In the 30 Hz Genesis run shown above, the force signal lagged the velocity signal by about 4.3° of crank rotation.

Before revalving the shocks, I'd measure the delay between the channels and hang known loads from the fixture to check the rated load cell sensitivity and the assumed 1:1 whiffletree ratio.
