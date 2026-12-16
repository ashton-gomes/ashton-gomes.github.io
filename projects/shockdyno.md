---
layout: project
title: Custom Shock Dynamometer
category_label: Stony Brook Motorsports · Senior design
description: "Our team built a crank-driven dyno to compare Baja shocks. I helped design the mechanism and wrote the firmware and Python software that convert load cell and encoder readings into force–velocity curves."
role: "Mechanical design, firmware and data analysis"
timeline: "Aug 2025 – May 2026 · Follow-up tests Dec 2026"
team: "Senior design team for Stony Brook Motorsports"
tags: [SolidWorks, FEA, Machining, Teensy 4.1, C++, Modbus RTU, Python, SciPy]
related:
  - title: "Baja SAE control arm redesign"
    url: /projects/baja-sae.html
---

<div class="dyno-overview">
  <figure>
    <img src="{{ '/assets/shockdyno_genesis.jpg' | relative_url }}" alt="Assembled dyno with a Genesis shock between the load cell and guarded crank, beside the controls.">
    <figcaption>Genesis shock on the finished rig.</figcaption>
  </figure>
  <div>
    <h2>What the tests showed</h2>
    <p>The Genesis shock reached <strong>9.6 in/s</strong> with a 4 in stroke at a 30 Hz drive setting. We designed for 15 in/s.</p>
    <p>The FOX 2.0 rebound curve changed slope near <strong>1 in/s</strong> in both tests. I’d compare adjuster settings above and below that speed.</p>
    <a href="#mechanism">Watch the dyno run ↓</a>
  </div>
</div>

## Comparing two FOX runs

At 10 Hz, the rebound knees were 0.96 and 0.95 in/s. Compression force at peak speed differed by **8.9 lbf**. I’d repeat the baseline before attributing smaller differences to a valve adjustment.

<figure class="figure-single">
  <a href="{{ '/assets/dyno_fox_10hz.png' | relative_url }}"><img src="{{ '/assets/dyno_fox_fits.svg' | relative_url }}" alt="Two FOX 2.0 tests. Rebound fits bend near 1 in/s and stay close, while compression fits diverge above 1 in/s."></a>
  <figcaption>December 12, 2026. Lines show fits within the sampled speed range. Dots show median forces at peak speed. <a href="{{ '/assets/dyno_fox_10hz.png' | relative_url }}">Open the second run’s full test sheet</a>.</figcaption>
</figure>

### Force at peak shaft speed

| Test | Peak speed (in/s) | Compression (lbf) | Rebound (lbf) |
| --- | ---: | ---: | ---: |
| [Genesis · 10 Hz]({{ '/assets/dyno_genesis_10hz.png' | relative_url }}) | 3.3 | −28.6 | +41.2 |
| [Genesis · 30 Hz]({{ '/assets/dyno_genesis_30hz.png' | relative_url }}) | 9.6 | −70.0 | +72.7 |
| [FOX · run 1]({{ '/assets/dyno_fox_10hz_first.png' | relative_url }}) | 3.3 | −29.6 | +57.5 |
| [FOX · run 2]({{ '/assets/dyno_fox_10hz.png' | relative_url }}) | 3.3 | −38.5 | +60.8 |

*Open each run for its test sheet. Genesis tests ran December 5, 2026. Speeds come from the encoder. Forces are gas-compensated medians at each direction’s peak speed.*

**Before revalving**, I’d check the rated sensor sensitivity and assumed 1:1 whiffletree ratio with known loads, then measure the delay between channels.

## Fixing the measurement errors

- **Speed.** Using motor rpm as crank rpm gave 60 in/s. Applying the nominal 20:1 reduction brought the early run to 3.2 in/s. Later, I counted about 159,744 encoder counts per crank revolution. Using the implied 19.5:1 ratio removed about 9° of drift per revolution.
- **Data loss.** An October run lost 3,770 rows while live plotting blocked serial reads. I moved capture to its own thread and limited redraws. The four December runs missed **one conversion in total** across 39,250 logged samples.
- **Force.** Identifying the metric load cell led me to rescale the force readings by 1.47. The Teensy now timestamps encoder counts as each force sample becomes available.

<h2 id="mechanism">How the rig works</h2>

<video controls playsinline preload="none" poster="{{ '/assets/shockdyno_mainvideo_poster.jpg' | relative_url }}" aria-label="The crank cycles an AFCO shock on the assembled dyno">
  <source src="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}" type="video/mp4">
  <a href="{{ '/assets/shockdyno_mainvideo_web.mp4' | relative_url }}">Watch the AFCO test.</a>
</video>

We replaced a [sliding Scotch yoke]({{ '/assets/shock_dyno_render.jpg' | relative_url }}) with a crank pin on two bearings. This eliminated the precision slot but let the shock swing. Modeling the changing distance between the eyes reduced RMS error against video tracking from 1.09 pixels for a sinusoid to 0.46 pixels.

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

<details markdown="1">
<summary>Frame design and fabrication</summary>

I added diagonal bracing to the steel towers. With 750 lbf applied 5° off-axis at the crank pin and gearbox reaction torque included, static FEA predicted a minimum frame factor of safety of 3.1 against a target of 3.0. The separate crossbar study predicted 5.8 and 0.006 in of deflection. Fatigue life remains untested.

We TIG welded the frame, turned the crank wheel and pin, and CNC machined the bearing housing and crossbars.

[Assembly CAD]({{ '/assets/shockdyno_final_assembly_cad.png' | relative_url }}) · [Crank assembly]({{ '/assets/shockdyno_crank_assembly_exploded.png' | relative_url }}) · [Crossbar drawing]({{ '/assets/shockdyno_whiffle_tree_drawing.png' | relative_url }}) · [Frame FEA]({{ '/assets/shockdyno_fos_fea.png' | relative_url }}) · [Crank video]({{ '/assets/shockdyno_video2_web.mp4' | relative_url }})
</details>

<details markdown="1">
<summary>Controls and curve fitting</summary>

My Teensy 4.1 firmware controls the drive over Modbus and pairs a 24-bit ADS1220 force reading with the motor encoder count. In Python, I compensate for gas force and position, then group the slowing half of each stroke by speed to avoid reversal effects. I keep a two-slope fit only when it improves held-out error and the knee stays consistent across five folds.

An early 200 ms alignment search suppressed hysteresis, so I narrowed it to 50 ms. The December results use no fitted time shift. Timing checks flagged residual lag in three runs and a force peak outside the expected angle range in the first FOX run.
</details>

<h2 id="afco">Earlier AFCO 63 test</h2>

Our initial 3.2 in/s run gave low-speed fits of **4.7 lbf·s/in in compression** and **9.6 in rebound**. Both fell below the original targets of 16–19 and 17–20 lbf·s/in. The fitted knees were 2.7 and 1.0 in/s, respectively.

These estimates predate the force correction and [new suspension model]({{ '/projects/baja-sae.html' | relative_url }}). Anything beyond 3.2 in/s is an extrapolation. I’d retest the AFCO over a wider range before choosing valving.
