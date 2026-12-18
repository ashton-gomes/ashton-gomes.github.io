---
layout: project
math: true
title: Custom Shock Dynamometer
category_label: Senior design · Mechanical & mechatronics
description: "A crank-driven shock dynamometer our senior design team built for Stony Brook Motorsports. I designed the frame, verified the load path in FEA, and built all of the low-voltage electronics, the Teensy 4.1 firmware, and the Python pipeline that turns 24-bit force and encoder readings into force–velocity curves. It has now measured AFCO, Genesis, and FOX shocks at shaft speeds up to 9.6 in/s."
role: "Frame design, load path verification, electronics, firmware & data analysis"
timeline: "Aug 2025 – May 2026 · Follow-up tests Dec 2026"
team: "Senior design team, for Stony Brook Motorsports"
tags: [SolidWorks, FEA, Teensy 4.1, C++ Firmware, Embedded Electronics, ADS1220 24-bit ADC, Quadrature Encoder, RS-485 Modbus RTU, Nextion HMI, Python, SciPy, TIG Welding, Machining]
hero_image: /assets/shockdyno_genesis.jpg
hero_alt: "Assembled dyno with a Genesis shock between the load cell and guarded crank, beside the controls."
hero_caption: "The finished dynamometer with a Genesis shock installed. The Whiffle Tree load cell mount is at the top of the braced steel frame, the guarded crank drives the lower eye, and the touchscreen control enclosure is to the side."
related:
  - title: "Baja SAE vehicle dynamics"
    url: /projects/baja-sae.html
---

## Overview

Stony Brook Motorsports uses off-the-shelf coilovers on its Baja car. They come with generic off-road valving, and choosing a better setup by feel is slow and subjective. Commercial shock dynamometers are expensive and are usually designed for different shocks and speed ranges. Our senior design team built a dyno for the team's shocks that measures damping force against shaft velocity, so valving changes can be based on data and compared against the curves from my [suspension model]({{ '/projects/baja-sae.html' | relative_url }}#damping-quarter-car-model-and-optimization).

I designed the frame and verified the load path design in FEA. I also did all of the low-voltage electronics: the Teensy 4.1 controller, the load cell ADC, the encoder and its mounting, the RS-485 link to the VFD, the touchscreen, and the firmware that runs them. I wrote the Python analysis and derived the kinematics it uses. The full system goes from the drive motor to the final damping numbers:

<ul class="pipeline">
  <li>3 HP motor + VFD</li>
  <li>Worm gearbox (19.5:1 measured)</li>
  <li>2 in crank, 4 in stroke</li>
  <li>Whiffle Tree + 1000 kgf load cell</li>
  <li>Teensy 4.1 DAQ</li>
  <li>Python F–V analysis</li>
</ul>

<div class="metric-grid">
  <div class="metric"><div class="metric-value">4.0 in</div><span>stroke from a 2.0 in crank radius</span></div>
  <div class="metric"><div class="metric-value">3.1 / 5.8</div><span>minimum FEA factor of safety, frame / Whiffle Tree, at 750 lbf</span></div>
  <div class="metric"><div class="metric-value">9.6 in/s</div><span>fastest measured shaft speed so far (Genesis, 30 Hz drive)</span></div>
  <div class="metric"><div class="metric-value">159,744</div><span>encoder counts measured per crank revolution</span></div>
  <div class="metric"><div class="metric-value">3</div><span>shocks tested: AFCO 63, Genesis, and FOX 2.0</span></div>
</div>

<figure class="figure-single">
  <a href="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}"><img src="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}" alt="Genesis shock at a 30 Hz drive setting. The top row shows force, shaft velocity, and force versus crank angle. The bottom row shows the full force–velocity loop, fitted curves, and measurement checks."></a>
  <figcaption>Genesis shock at a 30 Hz drive setting. I used 19 strokes in each direction to calculate the median force at 9.6 in/s. The lower center plot shows compression in red and rebound in green. <a href="{{ '/assets/dyno_genesis_30hz.png' | relative_url }}">View the full-size graph</a>.</figcaption>
</figure>

### Assembled dyno in operation

<video controls playsinline preload="none" poster="{{ '/assets/shockdyno_mainvideo_poster.jpg' | relative_url }}" aria-label="The crank cycles an AFCO shock on the assembled dyno">
  <source src="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}">Watch the AFCO test.</a>
</video>

*The full system running one of our first tests with an AFCO 63 shock. The crank cycles the shock below the Whiffle Tree mount, with the control enclosure and touchscreen next to the guarded mechanism.*

---

## Design requirements

1. **Actuation:** provide a repeatable 4 in stroke with variable speed, with a design target of 15 in/s peak shaft velocity. This is at the low end of the speeds a Baja shock sees over rough terrain. Speed is changed through the VFD without any mechanical changes.
2. **Structure:** withstand a worst-case load of 750 lbf at 5° off-axis at the crank pin with a minimum factor of safety of 3.0. This design load was based on on-car linear potentiometer and accelerometer data that was used to estimate real shock forces.
3. **Measurement quality:** send only the axial shock force into the load cell, without side loads or frame flex, and correct for the shock's changing angle in software.
4. **Modularity:** fit the team's FOX and AFCO shocks without modifying the frame or drivetrain.

---

<h2 id="mechanism">Mechanical design</h2>

### Scotch yoke to direct-link crank

The first concept was a Scotch yoke, which converts rotation into sinusoidal linear motion using a pin that slides in a slotted yoke. It looked good on paper, but in practice the yoke needed tight tolerances between the slot and pin over the full stroke under cyclic load. It also added a lot of reciprocating mass and would have been the hardest part of the machine to make in our shop.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shock_dyno_render.jpg' | relative_url }}"><img loading="lazy" src="{{ '/assets/shock_dyno_render.jpg' | relative_url }}" alt="Early dynamometer design with a slotted Scotch yoke."></a>
    <figcaption>Early Scotch yoke concept. The sliding yoke at the base was the hardest part to manufacture, which led to the redesign.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/shockdyno_final_assembly_cad.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_final_assembly_cad.png' | relative_url }}" alt="CAD assembly of the finished crank-driven dynamometer."></a>
    <figcaption>Final SolidWorks assembly. The lower eye follows the crank pin in a circle, and the shock runs up through the braced towers to the Whiffle Tree.</figcaption>
  </figure>
</div>

In the final design, the shock itself acts as the connecting link. Its lower eye sits on the crank pin and its upper eye pivots at the Whiffle Tree. This removed the yoke completely and replaced it with one machined pin and bearing stack. The shock's own eyelets, which are already designed for axial cyclic loading, carry the constraint. The downside is that the motion is no longer a pure sinusoid and the shock tilts slightly during each cycle. I accounted for this in the kinematics and the data processing instead of trying to design it out.

### Kinematics of the pivoting-link crank

Since there is no linear guide, the shock length is the distance between the crank pin and the fixed upper pivot. With crank radius $$R$$, pivot distance $$L$$ from the crank center, and crank angle $$\theta$$:

$$d(\theta) = \sqrt{L^2 + R^2 + 2LR\cos\theta}$$

$$x(\theta) = (L + R) - d(\theta), \qquad v(\theta) = \frac{L R \sin\theta}{d(\theta)}\,\omega_{crank}, \qquad \omega_{crank} = \frac{\omega_{motor}}{N}$$

The load cell reading is then resolved along the shock axis using $$\cos\phi = (L + R\cos\theta)/d(\theta)$$. The gearbox is sold as 20:1, but the logs show $$N = 19.5$$ (see [checking the pipeline](#checking-the-pipeline-against-the-hardware) below).

To check this model against the actual machine, I tracked the crank pin and shock body frame by frame through 159 frames of video of the dyno running. The fitted geometry gave $$L/R \approx 9.78$$, which set the pivot distance at $$L = 19.5$$ in for the 2 in crank (the earlier 28 in estimate gave $$L/R = 14$$, which matched neither the video nor the mount). The RMS tracking error was 0.46 pixels with the pivoting-link model, against 1.09 pixels for a pure sinusoid and 2.16 pixels for the standard slider-crank equation. The shock tilts up to ±5.9°, so the cosine correction changes force by at most 0.53%, but the velocity shape matters more: a pure sinusoid is off by up to 5.3% of peak velocity and opens a fake loop in the F–V curve.

<video controls muted loop playsinline preload="metadata" aria-label="Close view of the crank driving the lower end of the shock">
  <source src="{{ '/assets/shockdyno_crankvideo.mp4' | relative_url }}#t=0.1" type="video/mp4">
</video>

*Close-up of the crank. The shock swings slightly about its upper pivot, which is why the velocity and force calculations use the pivoting-link geometry instead of assuming straight-line motion.*

### Drivetrain and crank assembly

A 3 HP, 1750 rpm three-phase motor drives a worm gearbox and is controlled by a VFD. A machined steel crank wheel, 6 in in diameter and 2 in thick, works as both the crank arm and a flywheel to keep the speed steadier through the high-load parts of each stroke. A 1144 steel crank pin runs in two roller bearings pressed into the face of the wheel. Spacing the bearings along the pin lets them react the shock load's bending moment as a couple, instead of relying on a single bearing to keep the pin from tilting.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shockdyno_crank_assembly_exploded.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_crank_assembly_exploded.png' | relative_url }}" alt="Exploded view of the crank wheel, bearings, and pin."></a>
    <figcaption>Exploded view of the crank assembly. The 1144 steel pin runs in two bearings pressed into the face of the crank wheel.</figcaption>
  </figure>
  <figure>
    <img loading="lazy" src="{{ '/assets/shockdyno_front.jpg' | relative_url }}" alt="Front view showing the upper load cell, Genesis shock, 2 in crank radius and touchscreen.">
    <figcaption>The built dyno. A 3 HP motor and VFD turn the crank through the worm gearbox.</figcaption>
  </figure>
</div>

### Whiffle Tree load path

The upper shock mount is a Whiffle Tree that isolates the axial force and sends it through the load cell. A floating lower cross-brace holds the shock and is pinned on one side so it can move vertically. An Omega LCM103B-1K S-beam load cell (1000 kgf) stands vertically between this brace and a fixed upper brace, with Heim joints at both ends so the cell only sees tension or compression. I verified this load path in FEA: the crossbar showed a peak stress of 47.4 MPa against a 275 MPa yield strength (FoS 5.8) and only 0.006 in of deflection at mid-span. This means the structure is stiff enough that the shock force goes through the sensor instead of flexing the frame.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shockdyno_whiffle_tree_assembly.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_whiffle_tree_assembly.png' | relative_url }}" alt="Whiffle Tree CAD with the S-beam load cell between a fixed upper brace and a floating lower brace."></a>
    <figcaption>Whiffle Tree CAD. The load cell is held between a fixed upper brace and a floating lower brace, and the Heim joints keep the loading axial.</figcaption>
  </figure>
  <figure>
    <img loading="lazy" src="{{ '/assets/shockdyno_detail.jpg' | relative_url }}" alt="The upper eye bolts to the floating Whiffle Tree crossbar. The lower eye rides on the crank pin.">
    <figcaption>The built Whiffle Tree. Pinned joints let the floating crossbar line up with the load cell as the shock swings through its stroke.</figcaption>
  </figure>
</div>

<figure class="figure-single">
  <a href="{{ '/assets/shockdyno_whiffle_tree_drawing.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_whiffle_tree_drawing.png' | relative_url }}" alt="Dimensioned Whiffle Tree crossbar drawing with pivot bores and slots."></a>
  <figcaption>Crossbar detail drawing (Rev G), with slotted adjustment holes and toleranced pivot-pin bores.</figcaption>
</figure>

### Frame and structural validation

I designed the frame from 1 × 1 × 0.083 in steel tube. Switching from the Scotch yoke to a rotating crank added off-axis and reciprocating loads, so I added diagonal bracing to the towers to carry these loads and to keep vibration away from the sensors. A worst-case static study applied 750 lbf at 5° off-axis at the crank pin along with the gearbox reaction torque. This gave a minimum FoS of 3.1 at the gearbox mounting plate, against the 3.0 target, with most of the structure above 10 and a maximum displacement of 0.016 in. The study is static only; we have not tested the frame's fatigue life.

<div class="figure-grid">
  <figure>
    <a href="{{ '/assets/shockdyno_frame.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_frame.png' | relative_url }}" alt="Frame CAD with diagonal tower bracing."></a>
    <figcaption>Frame CAD with the diagonal tower bracing added for the crank loads.</figcaption>
  </figure>
  <figure>
    <a href="{{ '/assets/shockdyno_fos_fea.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_fos_fea.png' | relative_url }}" alt="Simulated factor of safety for the steel frame."></a>
    <figcaption>Factor of safety plot. The minimum of 3.1 is at the gearbox mounting plate under 750 lbf at 5° off-axis with the gearbox reaction torque included.</figcaption>
  </figure>
</div>

### Fabrication

1. The frame was TIG welded from steel tube and painted for corrosion resistance.
2. The crank wheel was turned to its final diameter and width on a manual lathe.
3. A keyway was cut with an arbor press so the wheel would not slip on the gearbox output shaft.
4. The bearing housing was CNC machined for bearing seating and shaft alignment.
5. The crank pin was finished on the manual lathe.
6. The upper and lower cross-braces were CNC milled as the mounting interfaces for the drive and Whiffle Tree.

---

## Electronics and firmware

### Signal chain

I did all of the low-voltage side of the dyno: choosing and wiring the components, mounting the encoder, and writing the firmware.

| Subsystem | Hardware | Details |
| --- | --- | --- |
| Controller | PJRC Teensy 4.1 | 600 MHz Cortex-M7; priority-ordered, non-blocking main loop |
| Force | Omega LCM103B-1K S-beam + TI ADS1220 | 1000 kgf, 3.0 mV/V; 24-bit ratiometric ADC over SPI at gain 128 and 330 SPS continuous; automatic multi-sample tare before each test |
| Position | AMT133Q-V encoder + MAX3096 receiver | 2048 PPR on the motor over RS-422, hardware ×4 quadrature decode → 8,192 counts per motor rev. One crank rev measured 159,744 counts (19.5:1), about 0.0023° per count |
| Drive | VFD over RS-485 (MAX3485) | Modbus RTU at 19,200 baud: run/stop coils and frequency register |
| Operator interface | Nextion 10.1 in touchscreen | Preset tests, jog buttons, live force waveform |
| Safety | Hardware e-stop + software stop | Dedicated stop input on the Teensy, plus a stop button on the HMI |

<figure class="figure-single">
  <a href="{{ '/assets/shockdyno_quick_test_bench.png' | relative_url }}"><img loading="lazy" src="{{ '/assets/shockdyno_quick_test_bench.png' | relative_url }}" alt="Bench test of the Teensy 4.1 and ADS1220."></a>
  <figcaption>Early bench test of the Teensy 4.1 and ADS1220, used to check the load cell signal quality before it was mounted on the dyno.</figcaption>
</figure>

### Firmware features

The firmware has three one-button tests that each run for 30 s: a low-speed test (10 Hz on the VFD), a high-speed test (30 Hz), and a sweep that ramps the drive up in 500 ms steps. There is also a 2 Hz forward and reverse jog for homing. Each time the ADS1220 delivers a force reading, the Teensy timestamps it and records the encoder count alongside it, so force and position always come from the same instant. Every sample logs the raw encoder counts, crank angle, revolutions, RPM, raw ADC value, force, and cosine-corrected force, and the data is streamed as framed CSV to a logger on a laptop. The touchscreen shows a live force waveform and the system status.

### Touchscreen reliability fixes

The touchscreen interface was the hardest part of the firmware to get working reliably. Most of the problems came from serial timing on a microcontroller that is handling several tasks at the same time:

| Symptom | Cause | Fix |
| --- | --- | --- |
| Touchscreen buttons were sometimes ignored | Acknowledgement bytes from the display filled the serial buffer and hid the start-of-frame marker | Disabled acknowledgements at boot (`bkcmd=0`), increased the receive buffer to 256 bytes, and serviced the display inside the Modbus wait loops |
| Interface froze during VFD commands | Blocking `delay()` calls and long Modbus waits | Removed the blocking waits, built each display update as a single string, and sent at most one group of updates per loop |
| Stop presses were occasionally lost | A single trigger byte could be dropped | A timer on the display resends the stop command five times. The Teensy handler can safely receive repeats |
| Waveform was blank | This display series needs numeric component IDs | Addressed the waveform by its ID as a compile-time constant |
| RPM spike at the start of every test | The velocity history was out of date after the 3 s tare | Reset the rolling RPM values at the start of each test instead of trimming the data afterwards |

---

## Data processing in Python

`dyno_logger.py` captures the serial stream, finds the CSV block, saves a timestamped file, and creates a set of diagnostic plots. These include force versus time (raw and corrected), RPM and VFD frequency, force versus crank angle, the F–V diagram, raw ADC counts, and total revolutions. Command-line options set the crank radius, filter cutoffs, number of bins, and how much of the start and end of the data to trim.

The first real dataset showed that the processing needed to be done carefully. At low speed the damping signal was only a few pounds peak-to-peak, small enough that offsets, dropped samples, or a wrong velocity model could change the answer. The processing steps are:

1. **Capture.** `dynologger.py` reads the serial port on its own thread so live plotting never blocks data capture. The analysis uses the ADC conversion counter to find gaps and repeated rows, and excludes them instead of interpolating or filtering across them.
2. **Motion.** Shaft velocity comes analytically from crank angle and the logged encoder speed through the pivoting-link equations, never from differentiating position. Older files are recomputed from the raw counts at 19.5:1.
3. **Force.** Force is resolved along the shock axis, and the static gas force is removed as a function of shaft position. I deliberately do not subtract each cycle's mean force: with stronger rebound than compression valving, the cycle-mean damping force is not zero, so subtracting it would move real damping into the offset and make the curve look falsely symmetric. A second estimate from the two zero-velocity points of each cycle is always reported as a cross-check.
4. **Filtering.** The analytic velocity needs no filtering. Force can be low-passed with a zero-phase filter (`sosfiltfilt`), with a cutoff of at least 10× the crank frequency so the real second harmonic of the motion survives.
5. **Binning.** The F–V curve uses the slowing half of each stroke, which avoids reversal effects. Each stroke is reduced to its median force in each speed bin first, then the curve is the median across strokes, so a shock that heats up during a run does not produce jumps.
6. **Fitting.** Each direction gets a single straight-line fit first. A two-slope fit is kept only if it passes every gate: a 30% residual reduction, a BIC gain of at least 10, at least 20% better prediction on five interleaved held-out folds, and a knee that stays within 20% of the speed span across those folds.

### Checking the pipeline against the hardware

Comparing the results with what the machine could physically do caught several mistakes:

| Symptom | Cause | Fix |
| --- | --- | --- |
| First F–V plot peaked near ±60 in/s, far faster than the crank in the video | Code used motor RPM where it should have used crank RPM | Applied the gearbox reduction, which brought that run down to about 3.2 in/s |
| Calculated crank angle drifted by about 9° per revolution | Gearbox labelled 20:1 | Folded the force signal at candidate periods: across 36 logs it repeats every 159,745 ± 15 counts, or 19.5:1. The video agrees: 15.23 crank rpm at 10 Hz is faster than a 20:1 box allows. Using 159,744 removed the drift and a 2.5% low velocity |
| Velocity shape did not match the video | Upper pivot height estimated at 28 in | Set it to 19.5 in from the video tracking (L/R = 9.78) |
| Force scale too low | The cell is an Omega LCM103B-1K, rated 1000 kgf at 3.0 mV/V, but the firmware scale assumed 1000 lbf at 2.0 mV/V | Applied the 1.47× correction in the analysis |
| October run lost 3,770 rows | Redrawing live plots blocked the serial reads | Moved capture to its own thread and limited redraw rate. The four December runs missed one conversion across 39,250 samples |
| Different valving settings produced nearly identical loops | Phase alignment could shift force by up to 200 ms, enough to collapse the real hysteresis | Limited the search to 50 ms, the most lag the drivetrain could add. The December tests use no fitted shift |

In the 30 Hz Genesis run, the force signal lagged the velocity signal by about 4.3° of crank rotation with no shift applied.

---

## Shock testing

### Genesis and FOX 2.0 (December 2026)

We ran the Genesis shock at 10 and 30 Hz on December 5, 2026. At the higher drive setting, the shaft reached 9.6 in/s over the 4 in stroke, short of the 15 in/s design target. A week later we tested the FOX 2.0 at 10 Hz.

| Test | Peak speed (in/s) | Compression (lbf) | Rebound (lbf) |
| --- | ---: | ---: | ---: |
| [Genesis · 10 Hz]({{ '/assets/dyno_genesis_10hz.png' | relative_url }}) | 3.3 | −28.6 | +41.2 |
| [Genesis · 30 Hz]({{ '/assets/dyno_genesis_30hz.png' | relative_url }}) | 9.6 | −70.0 | +72.7 |
| [FOX 2.0 · 10 Hz]({{ '/assets/dyno_fox_10hz.png' | relative_url }}) | 3.3 | −38.5 | +60.8 |

*Each test links to its full data sheet. Peak speed is calculated from the encoder, and force is the median gas-compensated force at peak speed in each direction.*

At 3.3 in/s, the FOX produced 19.6 lbf more rebound force than the Genesis. The FOX rebound curve changed slope near 0.95 in/s, so adjuster settings should be compared on either side of that speed.

<h3 id="afco">First characterization: AFCO 63 (provisional)</h3>

To have something to compare the measurements against, I calculated damping targets from the car itself. Using the earlier suspension numbers (623 lb with driver, a 51/49 weight split, a front ride frequency of 1.65 Hz, a wheel rate of 36.6 lbf/in, a motion ratio of 0.585, and a 28° shock installation angle), critical damping at the wheel, $$C_c = 2\sqrt{K_w m_s}$$, was converted to the shock using $$C_{shock} = C_{wheel}/(MR\cos\theta)^2$$. This gives 26.5 lbf·s/in at the front shock.

| Region | Original target (lbf·s/in) | Measured slope (lbf·s/in) | Damping ratio ζ |
| --- | ---: | ---: | ---: |
| Low-speed compression | 16 – 19 | 4.7 | 0.18 |
| High-speed compression | 7 – 9 | 1.1 | 0.04 |
| Low-speed rebound | 17 – 20 | 9.6 | 0.36 |
| High-speed rebound | 8 – 12 | 6.0 | 0.23 |

*The targets use damping ratios of about 0.6–0.75 at low speed and 0.25–0.45 at high speed, which are typical for Baja. The knee velocities were 2.7 in/s in compression and 1.0 in/s in rebound. These slopes were measured before the 1.47× force scale correction, and the run only reached about 3.2 in/s, so the high-speed slopes are extrapolated.*

Both low-speed slopes are well below their targets, and they stay below them even with the scale correction applied. At low speed, the rebound damping is about twice the compression damping. There is also a flat region in compression at about 10 lbf between roughly 0.3 and 1.5 in/s, which seems to come from blow-off or check-valve behavior instead of a clean digressive knee. The [Python suspension model]({{ '/projects/baja-sae.html' | relative_url }}#motion-ratio-and-shock-mounting) has since revised the motion ratios, so the targets will be recalculated before the AFCO is rerun over a wider speed range.

---

## Next steps

- **Rerun the AFCO** with the corrected force scale and new targets, over a sweep from about 0.5 in/s up to the fastest the drive allows, so the high-speed slopes are measured directly.
- **Reach the 15 in/s design target.** The fastest run so far is 9.6 in/s at 30 Hz.
- **Calibrate the load path** by hanging known weights from the fixture to confirm the load cell sensitivity and the assumed 1:1 Whiffle Tree ratio.
- **Measure the channel delay** with the shock removed, so the phase correction is measured directly instead of searched for.
- **Run a click-by-click valving study**: the same crank speed for every run, one adjuster setting per run, files named by click count, and comparisons made using the fitted slope at a fixed velocity. For the FOX, settings should be compared on both sides of the 0.95 in/s knee.
- **Show results on the touchscreen.** Send the fitted damping coefficients and peak force back to the display so a tuning session can be done without a laptop.

---

## Summary

- Designed the braced steel frame of a crank-driven dynamometer with a 4 in stroke and VFD speed control, and verified the Whiffle Tree load path. FEA showed a minimum factor of safety of 3.1 for the frame and 5.8 for the Whiffle Tree at 750 lbf.
- Derived the pivoting-link kinematics and validated them against video tracking (RMS error 0.46 px vs. 1.09 px for a sinusoid).
- Built all of the low-voltage electronics (Teensy 4.1, load cell ADC, motor encoder and mount, RS-485 VFD link, touchscreen) and wrote the firmware that synchronizes the 24-bit force channel, the crank encoder, Modbus control of the VFD, and the touchscreen, which has one-button test presets and multiple e-stops.
- Wrote a Python pipeline that converts the raw serial data into compression and rebound F–V curves. Checking it against the hardware found and fixed the gear ratio, pivot height, force scale, dropped-sample, and phase-alignment errors.
- Produced the team's first measured damping curves and has since compared three shocks, reaching 9.6 in/s on the Genesis.

---

## Gallery

### Close-up of the dyno running

<video controls playsinline preload="none" poster="{{ '/assets/shockdyno_video2_poster.jpg' | relative_url }}" aria-label="Close view of the shock and crank cycling alongside the dynamometer controls and display">
  <source src="{{ '/assets/shockdyno_video2_web.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/shockdyno_video2_web.mp4' | relative_url }}">Watch the close-up of the shock dynamometer.</a>
</video>

*Closer view of the shock, crank linkage, and controls.*
