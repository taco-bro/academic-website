---
title: 'Research'
date: 2024-05-19
draft: true

design:
  spacing: '2rem'

math: true
hide_date: true
reading_time: false
share: false
pager: false
commentable: true
---

<figure class="research-hero-art">
  <div class="research-art-frame">
    <img src="/uploads/Images/research-hero-thermoacoustics.jpg" alt="Nature-style scientific cutaway illustration of acoustic waves coupling with a micro-mix hydrogen flame inside a quartz combustor" />
  </div>
</figure>

<p class="research-lead">
  Why do clean hydrogen flames sometimes start to sing, oscillate, and couple with acoustics inside a combustor? Here is a visual walk through the thermoacoustic and flow physics I study—both in the lab and on paper.
</p>

### Mode Conversion: Acoustics to Equivalence Ratio

To burn pure hydrogen safely without flashback, **micro-mix** burners inject fuel right near the exit for rapid local mixing. Because mixing happens over a short distance, acoustic waves modulate both air ({{< math >}}$u_a${{< /math >}}) and—when the fuel line is non-stiff—fuel ({{< math >}}$u_f${{< /math >}}), generating equivalence ratio fluctuations:

<div class="research-equation">
{{< math >}}
$$
\frac{\phi'}{\bar{\phi}} \approx \frac{m_f'}{\bar{m}_f} - \frac{m_a'}{\bar{m}_a} \approx \frac{u_f'}{\bar{u}_f} - \frac{u_a'}{\bar{u}_a}
$$
{{< /math >}}
</div>

<div id="flame-toy" class="cute-lab" aria-label="Interactive micro-mix flame animation">
  <div class="cute-lab-head">
    <span class="cute-lab-title">Mini Micro-Mix Burner · Live Sketch</span>
    <div class="cute-lab-pills">
      <button type="button" class="cute-pill" data-flame-preset data-alpha="0" data-phase="0">Stiff</button>
      <button type="button" class="cute-pill" data-flame-preset data-alpha="0.85" data-phase="0">Cancel</button>
      <button type="button" class="cute-pill is-active" data-flame-preset data-alpha="0.7" data-phase="160">Amplify</button>
      <button type="button" class="cute-pill" data-flame="pause">Pause</button>
    </div>
  </div>

  <div class="cute-lab-stage">
    <svg class="cute-svg" viewBox="0 0 620 205" role="img" aria-label="Animated micro-mix burner with air and hydrogen particles feeding a dancing flame">
      <defs>
        <radialGradient id="flameGlow" cx="50%" cy="60%" r="55%">
          <stop offset="0%" stop-color="var(--flame-glow)" stop-opacity="0.34" />
          <stop offset="100%" stop-color="var(--flame-glow)" stop-opacity="0" />
        </radialGradient>
      </defs>

      <!-- Left: Mini micro-mix duct & dancing flame -->
      <rect x="16" y="72" width="166" height="62" rx="8" fill="var(--toy-duct)" stroke="var(--toy-stroke)" stroke-width="1.5" />
      <!-- Vertical fuel micro-injector -->
      <rect x="82" y="134" width="22" height="44" rx="4" fill="var(--toy-duct)" stroke="var(--toy-stroke)" stroke-width="1.5" />
      <rect x="83.5" y="130" width="19" height="8" fill="var(--toy-duct)" />
      <!-- Exit lip -->
      <line x1="182" y1="62" x2="182" y2="144" stroke="var(--toy-stroke)" stroke-width="2" stroke-linecap="round" />

      <text x="26" y="63" fill="var(--toy-muted)" font-size="10" font-family="var(--font-mono-tech)">air u′ₐ →</text>
      <text x="93" y="191" text-anchor="middle" fill="var(--toy-fuel)" font-size="10" font-family="var(--font-mono-tech)">H₂ u′_f ↑</text>

      <!-- Dynamic particle layer -->
      <g data-flame="particles"></g>

      <!-- Cute dancing flame character -->
      <g data-flame="character" transform="translate(238, 103)">
        <ellipse cx="18" cy="0" rx="52" ry="44" fill="url(#flameGlow)" data-flame="aura" />
        <path data-flame="outer" d="" fill="var(--flame-outer)" fill-opacity="0.88" />
        <path data-flame="inner" d="" fill="var(--flame-inner)" fill-opacity="0.95" />
        <!-- Cute upright face inside the warm flame belly -->
        <g data-flame="face">
          <ellipse cx="-26" cy="4" rx="3.4" ry="1.9" fill="#fb7185" opacity="0.45" />
          <ellipse cx="-4" cy="4" rx="3.4" ry="1.9" fill="#fb7185" opacity="0.45" />
          <ellipse data-flame="eye-l" cx="-22" cy="-2" rx="2.5" ry="2.7" fill="#0f172a" />
          <ellipse data-flame="eye-r" cx="-8" cy="-2" rx="2.5" ry="2.7" fill="#0f172a" />
          <circle data-flame="shine-l" cx="-21.1" cy="-3" r="0.9" fill="#ffffff" />
          <circle data-flame="shine-r" cx="-7.1" cy="-3" r="0.9" fill="#ffffff" />
          <path data-flame="mouth" d="M -18.5 3.5 Q -15 7.2 -11.5 3.5" fill="none" stroke="#0f172a" stroke-width="1.6" stroke-linecap="round" />
        </g>
        <g data-flame="sparks"></g>
      </g>

      <!-- Divider -->
      <line x1="336" y1="24" x2="336" y2="182" stroke="var(--toy-grid)" stroke-dasharray="3 4" />

      <!-- Right: Minimal live waveform -->
      <text x="354" y="34" fill="var(--toy-muted)" font-size="9.5" font-family="var(--font-mono-tech)">live perturbations</text>
      <text x="604" y="34" text-anchor="end" fill="var(--toy-phi)" font-size="9.5" font-weight="600" font-family="var(--font-mono-tech)" data-flame="gain-label">|φ′| = 1.67</text>
      <line x1="354" y1="104" x2="604" y2="104" stroke="var(--toy-grid)" stroke-width="1" />
      <path data-flame="wave-air" d="" fill="none" stroke="var(--toy-air)" stroke-width="1.5" stroke-dasharray="4 3" opacity="0.85" />
      <path data-flame="wave-fuel" d="" fill="none" stroke="var(--toy-fuel)" stroke-width="1.5" stroke-dasharray="2.5 2.5" opacity="0.9" />
      <path data-flame="wave-phi" d="" fill="none" stroke="var(--toy-phi)" stroke-width="2.4" stroke-linejoin="round" />

      <!-- Tiny legend -->
      <g font-size="9" font-family="var(--font-mono-tech)">
        <line x1="354" y1="176" x2="368" y2="176" stroke="var(--toy-air)" stroke-width="1.6" stroke-dasharray="4 2" />
        <text x="373" y="179" fill="var(--toy-muted)">u′ₐ</text>
        <line x1="406" y1="176" x2="420" y2="176" stroke="var(--toy-fuel)" stroke-width="1.6" stroke-dasharray="2 2" />
        <text x="425" y="179" fill="var(--toy-muted)">u′_f</text>
        <line x1="464" y1="176" x2="478" y2="176" stroke="var(--toy-phi)" stroke-width="2.4" />
        <text x="483" y="179" fill="var(--toy-phi)">φ′ = u′_f − u′ₐ</text>
      </g>
    </svg>
  </div>

  <div class="cute-sliders">
    <label class="cute-slider-row">
      <span>Fuel wiggle α <strong data-flame="alpha-val">0.70</strong></span>
      <input type="range" min="0" max="1.1" step="0.05" value="0.7" data-flame="alpha" />
    </label>
    <label class="cute-slider-row">
      <span>Phase shift Δθ <strong data-flame="phase-val">160°</strong></span>
      <input type="range" min="0" max="360" step="5" value="160" data-flame="phase" />
    </label>
  </div>
</div>

<figure class="research-figure">
  <div class="research-canvas">
    <img src="/uploads/Images/GenerationOfEQR.png" alt="Schematic of acoustic-to-equivalence-ratio mode conversion in a partially premixed hydrogen burner" loading="lazy" />
  </div>
  <figcaption><strong>Fig. 1.</strong> Equivalence ratio fluctuation generation in a partially premixed hydrogen burner (see <a href="/publication/w_liang_energy/"><em>Energy</em>, 2026</a>).</figcaption>
</figure>

<!--
### External Forcing Flame Dynamics

A single-nozzle micro-mix burner subjected to acoustic excitation at 200 Hz:
- Micromix_200Hz.mp4
- Micromix_200Hz_SI.mp4

A multi-nozzle micro-mix burner subjected to acoustic excitation at 1.4 kHz:
- MultiNozzle_1400Hz.mp4
-->

### Self-Excited Oscillations: When the Flame Sings

When unsteady heat release falls in phase with pressure oscillations, the flame feeds energy back into the sound field—closing a self-excited thermoacoustic feedback loop. High-speed {{< math >}}$\mathrm{OH}^*${{< /math >}} chemiluminescence imaging captures this limit cycle in a multi-nozzle micro-mix hydrogen burner:

<div class="research-split">
  <figure class="research-split-art">
    <div class="research-art-frame">
      <img src="/uploads/Images/research-rayleigh-loop.jpg" alt="Scientific schematic of the thermoacoustic feedback loop connecting nozzle flow perturbations, unsteady hydrogen flame heat release, and acoustic pressure waves" loading="lazy" />
    </div>
    <figcaption><strong>Thermoacoustic Feedback Loop.</strong> Flow &amp; mixture perturbations → unsteady heat release → acoustic pressure waves feeding back upstream.</figcaption>
  </figure>

  <figure class="research-media research-split-video">
    <div class="research-video-wrap">
      {{< video src="Oscillations.mp4" controls="yes" >}}
    </div>
    <figcaption><strong>Video 1.</strong> High-speed OH* chemiluminescence of self-excited oscillations in a multi-nozzle micro-mix burner.</figcaption>
  </figure>
</div>

<!--
Quasi-periodic oscillation figure reserved for future addition:
/uploads/Images/Quasi_Period_Oscillations.png
-->

### Optical Diagnostics & Flame-Front Kinematics

To see the exact shape of a moving flame front, a 532 nm laser sheet slices through {{< math >}}$\mathrm{SiO}_2${{< /math >}}-seeded gas at 10 kHz: dense Mie-scattering tracer particles light up the unburned reactants and vanish across the flame sheet, letting us track instantaneous flame wrinkles and compare them with G-equation theory.

<figure class="research-figure">
  <div class="research-art-frame">
    <img src="/uploads/Images/research-laser-diagnostics.jpg" alt="Precision 3D laboratory schematic of a 532 nm green laser sheet slicing a hydrogen V-flame for 10 kHz Mie scattering imaging" loading="lazy" />
  </div>
  <figcaption><strong>Optical Diagnostics Setup.</strong> A 532 nm green laser sheet illuminates seeded unburned gas around a rod-stabilized V-flame for 10 kHz high-speed imaging.</figcaption>
</figure>

<div id="vflame-toy" class="cute-lab cute-lab-compact" role="button" tabindex="0" aria-label="Interactive V-flame animation. Click to send an acoustic puff upward.">
  <div class="cute-lab-head">
    <span class="cute-lab-title">Dancing V-Flame · G-Equation Wrinkles</span>
    <span class="cute-hint">Click anywhere to send a puff ↑</span>
  </div>
  <svg class="cute-svg" viewBox="0 0 560 156" role="img" aria-label="Cute animated V-flame whose two arms ripple upward when perturbed">
    <!-- Burner rim & center stabilizer -->
    <rect x="218" y="130" width="124" height="18" rx="4" fill="var(--toy-duct)" stroke="var(--toy-stroke)" stroke-width="1.4" />
    <line x1="280" y1="108" x2="280" y2="132" stroke="var(--toy-stroke)" stroke-width="3" stroke-linecap="round" />
    <circle cx="280" cy="108" r="5" fill="var(--toy-stroke)" />
    <!-- Acoustic pulse rings -->
    <g data-vflame="rings"></g>
    <!-- Soft outer glow & crisp flame front lines -->
    <path data-vflame="left-glow" d="" fill="none" stroke="var(--flame-outer)" stroke-width="9" stroke-linecap="round" opacity="0.22" />
    <path data-vflame="right-glow" d="" fill="none" stroke="var(--flame-outer)" stroke-width="9" stroke-linecap="round" opacity="0.22" />
    <path data-vflame="left-arm" d="" fill="none" stroke="var(--toy-phi)" stroke-width="2.8" stroke-linecap="round" />
    <path data-vflame="right-arm" d="" fill="none" stroke="var(--toy-phi)" stroke-width="2.8" stroke-linecap="round" />
    <!-- Little dancing crest dots -->
    <g data-vflame="sparks"></g>
    <text x="18" y="142" fill="var(--toy-muted)" font-size="9.5" font-family="var(--font-mono-tech)">flame sheet G(x,t) = 0</text>
    <text x="542" y="142" text-anchor="end" fill="var(--toy-muted)" font-size="9.5" font-family="var(--font-mono-tech)">convective wave ↑</text>
  </svg>
</div>

<figure class="research-figure">
  <div class="research-canvas">
    <img src="/uploads/Images/Mie_FlowChart.png" alt="Image-processing pipeline for instantaneous flame front extraction from 10 kHz Mie scattering measurements" loading="lazy" />
  </div>
  <figcaption><strong>Fig. 2.</strong> Instantaneous flame-front extraction pipeline from 10 kHz Mie scattering images.</figcaption>
</figure>

<!--
Reserved video: Mie_Scattering.mp4

Reserved section: Fundamental Research in Equivalence Ratio Fluctuations
Both velocity and equivalence ratio fluctuations play a critical role in unsteady heat release, which can trigger thermoacoustic instability.
-->
