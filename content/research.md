---
title: 'Research'
date: 2024-05-19

design:
  spacing: '2rem'

math: true
hide_date: true
reading_time: false
share: false
pager: false
commentable: true
---

<div class="distill-header">
  <div class="distill-meta-grid">
    <div>
      <div class="distill-meta-label">Primary Focus</div>
      <div class="distill-meta-val">Thermoacoustic Instabilities &amp; Hydrogen Combustion</div>
    </div>
    <div>
      <div class="distill-meta-label">Diagnostics</div>
      <div class="distill-meta-val">OH* Chemiluminescence · 10 kHz Mie Scattering · UV Absorption</div>
    </div>
    <div>
      <div class="distill-meta-label">Modeling</div>
      <div class="distill-meta-val">Acoustic Impedance · Flame Transfer Functions · G-Equation</div>
    </div>
  </div>
  <nav class="distill-toc" aria-label="Research sections">
    <span class="distill-toc-title">Sections</span>
    <a href="#introduction">1. Introduction</a>
    <a href="#mode-conversion">2. Mode Conversion</a>
    <a href="#interactive-explorer">2.1 Interactive Explorer</a>
    <a href="#self-excited-oscillations">3. Self-Excited Oscillations</a>
    <a href="#flame-front-kinematics">4. Flame-Front Kinematics</a>
  </nav>
</div>

## Thermoacoustic Instabilities in Clean Combustion Systems

### Introduction {#introduction}

Hydrogen, recognized as a promising carbon-free fuel, has received considerable attention in power generation and propulsion. However, transitioning from natural gas to hydrogen in modern gas turbines—which rely on lean premixed combustion to reduce {{< math >}}$\mathrm{NO}_x${{< /math >}} emissions—substantially increases the risk of flashback and structural damage.

To enable safe and stable pure-hydrogen combustion, the **micro-mix** concept injects fuel close to the burner exit for rapid local mixing with the incoming airflow. Because mixing occurs over a short distance, non-uniformities in the equivalence ratio persist at the flame front, creating a partially premixed (technically premixed) configuration. Understanding how flames respond under these conditions—particularly how equivalence ratio fluctuations couple with velocity perturbations and burner impedance—is essential for designing stable next-generation carbon-free gas turbines.

### Mode Conversion: Acoustic to Equivalence Ratio Fluctuation {#mode-conversion}

<figure class="research-figure">
  <div class="research-canvas">
    <img src="/uploads/Images/GenerationOfEQR.png" alt="Schematic of acoustic-to-equivalence-ratio mode conversion in a partially premixed hydrogen burner" loading="lazy" />
  </div>
  <figcaption><strong>Fig. 1.</strong> Schematic of equivalence ratio fluctuation generation in a partially premixed hydrogen burner.</figcaption>
</figure>

Equivalence ratio fluctuations arise from oscillations in the mass flow rates of both fuel ({{< math >}}$m_f${{< /math >}}) and air ({{< math >}}$m_a${{< /math >}}). Linearizing the definition of the equivalence ratio yields:

<div class="research-equation">
{{< math >}}
$$
\frac{\phi'}{\bar{\phi}} \approx \frac{m_f'}{\bar{m}_f} - \frac{m_a'}{\bar{m}_a} \approx \frac{u_f'}{\bar{u}_f} - \frac{u_a'}{\bar{u}_a}
$$
{{< /math >}}
</div>

where {{< math >}}$\phi${{< /math >}} is the equivalence ratio just downstream of the fuel injection point, {{< math >}}$u_f${{< /math >}} denotes the fuel injection velocity, and {{< math >}}$u_a${{< /math >}} is the airflow velocity immediately upstream of fuel injection. Acoustic oscillations induce velocity perturbations in the air stream and corresponding variations in air mass flow rate. When the fuel supply is non-stiff (unchoked), pressure oscillations at the injection point also modulate the fuel mass flow rate. Together, these mechanisms govern acoustic-to-equivalence-ratio mode conversion in partially premixed systems.

<div class="distill-note">
  <strong>Why non-stiff fuel injection matters:</strong> Under a stiff (choked) fuel-line assumption, fuel mass flow stays constant ({{< math >}}$u_f'/\bar{u}_f = 0${{< /math >}}) and {{< math >}}$\phi'/\bar{\phi} = -u_a'/\bar{u}_a${{< /math >}}. When acoustic pressure modulates a non-stiff injector, {{< math >}}$u_f'/\bar{u}_f${{< /math >}} introduces a second phasor whose amplitude ratio {{< math >}}$\alpha${{< /math >}} and relative phase {{< math >}}$\Delta\theta${{< /math >}} can either cancel or amplify {{< math >}}$\phi'/\bar{\phi}${{< /math >}}.
</div>

<section id="interactive-explorer" class="eqr-explorer" aria-label="Interactive mode conversion explorer">
  <div class="eqr-top">
    <span class="eqr-kicker">Interactive Diagram · Linearized Mode Conversion</span>
    <div class="eqr-presets">
      <button type="button" class="eqr-preset-btn" data-eqr-preset data-alpha="0" data-phase="0">Stiff (α = 0)</button>
      <button type="button" class="eqr-preset-btn" data-eqr-preset data-alpha="0.8" data-phase="0">In-Phase (0°)</button>
      <button type="button" class="eqr-preset-btn" data-eqr-preset data-alpha="0.8" data-phase="180">Out-of-Phase (180°)</button>
      <button type="button" class="eqr-preset-btn is-active" data-eqr-preset data-alpha="0.65" data-phase="130">Non-Stiff H₂</button>
      <button type="button" class="eqr-play-btn" data-eqr="play">Animate cycle</button>
    </div>
  </div>

  <div class="eqr-visuals">
    <div class="eqr-panel">
      <div class="eqr-panel-title">
        <span>Normalized Waveforms (2 cycles)</span>
        <span class="eqr-legend">
          <span class="eqr-legend-item"><span class="eqr-swatch eqr-swatch-air"></span>u′ₐ/ūₐ</span>
          <span class="eqr-legend-item"><span class="eqr-swatch eqr-swatch-fuel"></span>u′_f/ū_f</span>
          <span class="eqr-legend-item"><span class="eqr-swatch eqr-swatch-phi"></span>φ′/φ̄</span>
        </span>
      </div>
      <svg class="eqr-svg" viewBox="0 0 460 198" role="img" aria-label="Waveforms of air velocity, fuel velocity, and equivalence ratio fluctuations">
        <line x1="36" y1="33" x2="446" y2="33" stroke="var(--eqr-grid)" stroke-dasharray="3 3" />
        <line x1="36" y1="69" x2="446" y2="69" stroke="var(--eqr-grid)" stroke-dasharray="3 3" />
        <line x1="36" y1="105" x2="446" y2="105" stroke="var(--eqr-axis)" stroke-width="1" />
        <line x1="36" y1="141" x2="446" y2="141" stroke="var(--eqr-grid)" stroke-dasharray="3 3" />
        <line x1="36" y1="177" x2="446" y2="177" stroke="var(--eqr-grid)" stroke-dasharray="3 3" />
        <line x1="36" y1="22" x2="36" y2="184" stroke="var(--eqr-axis)" stroke-width="1" />
        <text x="29" y="36" text-anchor="end" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">+2</text>
        <text x="29" y="72" text-anchor="end" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">+1</text>
        <text x="29" y="108" text-anchor="end" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">0</text>
        <text x="29" y="144" text-anchor="end" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">−1</text>
        <text x="29" y="180" text-anchor="end" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">−2</text>
        <text x="241" y="194" text-anchor="middle" fill="var(--eqr-svg-text)" font-size="9" font-family="var(--font-mono-tech)">Acoustic phase ωt (0 → 4π)</text>
        <path data-eqr="path-phi-fill" d="" fill="var(--eqr-phi)" fill-opacity="0.1" />
        <path data-eqr="path-air" d="" fill="none" stroke="var(--eqr-air)" stroke-width="1.6" stroke-dasharray="5 3" />
        <path data-eqr="path-fuel" d="" fill="none" stroke="var(--eqr-fuel)" stroke-width="1.6" stroke-dasharray="2.5 2.5" />
        <path data-eqr="path-phi" d="" fill="none" stroke="var(--eqr-phi)" stroke-width="2.4" stroke-linejoin="round" />
      </svg>
    </div>

    <div class="eqr-panel">
      <div class="eqr-panel-title">
        <span>Phasor Plane (φ′ = u′_f − u′ₐ)</span>
      </div>
      <svg class="eqr-svg" viewBox="0 0 220 198" role="img" aria-label="Complex phasor diagram showing vector subtraction of fuel and air velocity perturbations">
        <circle cx="110" cy="105" r="38" fill="none" stroke="var(--eqr-grid)" stroke-dasharray="3 3" />
        <circle cx="110" cy="105" r="76" fill="none" stroke="var(--eqr-grid)" stroke-dasharray="2 4" />
        <line x1="22" y1="105" x2="198" y2="105" stroke="var(--eqr-axis)" stroke-width="1" />
        <line x1="110" y1="18" x2="110" y2="188" stroke="var(--eqr-axis)" stroke-width="1" />
        <text x="194" y="100" text-anchor="end" fill="var(--eqr-svg-text)" font-size="8.5" font-family="var(--font-mono-tech)">Re</text>
        <text x="115" y="26" fill="var(--eqr-svg-text)" font-size="8.5" font-family="var(--font-mono-tech)">Im</text>
        <line data-eqr="vec-guide" x1="148" y1="105" x2="110" y2="105" stroke="var(--eqr-svg-text)" stroke-width="1" stroke-dasharray="3 3" />
        <line data-eqr="vec-air" x1="110" y1="105" x2="148" y2="105" stroke="var(--eqr-air)" stroke-width="2" stroke-linecap="round" />
        <line data-eqr="vec-fuel" x1="110" y1="105" x2="110" y2="105" stroke="var(--eqr-fuel)" stroke-width="2" stroke-linecap="round" />
        <line data-eqr="vec-phi" x1="110" y1="105" x2="72" y2="105" stroke="var(--eqr-phi)" stroke-width="2.6" stroke-linecap="round" />
        <circle data-eqr="dot-air" cx="148" cy="105" r="3" fill="var(--eqr-air)" />
        <circle data-eqr="dot-fuel" cx="110" cy="105" r="3" fill="var(--eqr-fuel)" />
        <circle data-eqr="dot-phi" cx="72" cy="105" r="3.6" fill="var(--eqr-phi)" />
        <text data-eqr="lbl-air" x="154" y="109" fill="var(--eqr-air)" font-size="9.5" font-weight="600" font-family="var(--font-mono-tech)">u′ₐ</text>
        <text data-eqr="lbl-fuel" x="116" y="100" fill="var(--eqr-fuel)" font-size="9.5" font-weight="600" font-family="var(--font-mono-tech)">u′_f</text>
        <text data-eqr="lbl-phi" x="50" y="100" fill="var(--eqr-phi)" font-size="10" font-weight="700" font-family="var(--font-mono-tech)">φ′</text>
      </svg>
    </div>
  </div>

  <div class="eqr-controls">
    <label>
      <div class="eqr-control-head">
        <span>Fuel modulation ratio α = |u′_f/ū_f| / |u′ₐ/ūₐ|</span>
        <span class="eqr-control-val" data-eqr="alpha-val">0.65</span>
      </div>
      <input class="eqr-slider" type="range" min="0" max="1.2" step="0.05" value="0.65" data-eqr="alpha" />
    </label>
    <label>
      <div class="eqr-control-head">
        <span>Fuel–air phase difference Δθ</span>
        <span class="eqr-control-val" data-eqr="phase-val">130°</span>
      </div>
      <input class="eqr-slider" type="range" min="0" max="360" step="5" value="130" data-eqr="phase" />
    </label>
  </div>

  <div class="eqr-metrics">
    <div class="eqr-metric-group">
      <span>|φ′/φ̄| / |u′ₐ/ūₐ| = <strong class="eqr-metric-val" data-eqr="gain-out">1.50</strong></span>
      <span>∠(φ′ / u′ₐ) = <strong class="eqr-metric-val" data-eqr="angle-out">+161°</strong></span>
    </div>
    <span class="eqr-regime" data-eqr="regime-out">Constructive amplification (non-stiff boost)</span>
  </div>

  <div class="eqr-caption">
    <strong>Interactive Fig.</strong> Adjust the fuel-line non-stiffness ratio α and relative phase Δθ to explore how pressure-induced fuel perturbations interfere with air-velocity fluctuations in linearized mode conversion.
  </div>
</section>

<div class="distill-related">
  <span class="distill-related-label">Related Papers &amp; Notes</span>
  <a class="note-pill" href="/publication/w_liang_energy/">Energy (2026)</a>
  <a class="note-pill" href="/presentations/w_liang_aspacc2025conference/">ASPACC (2025)</a>
  <a class="note-pill" href="/publication/zhao_pci2026/">PROCI (2026)</a>
  <a class="note-pill" href="/notes/">G-Equation Notes</a>
</div>

<!--
### External Forcing Flame Dynamics

A single-nozzle micro-mix burner subjected to acoustic excitation at 200 Hz:
- Micromix_200Hz.mp4
- Micromix_200Hz_SI.mp4

A multi-nozzle micro-mix burner subjected to acoustic excitation at 1.4 kHz:
- MultiNozzle_1400Hz.mp4
-->

### Self-Excited Oscillations {#self-excited-oscillations}

High-speed {{< math >}}$\mathrm{OH}^*${{< /math >}} chemiluminescence imaging captures the unsteady heat release dynamics during self-excited thermoacoustic oscillations in a multi-nozzle micro-mix hydrogen burner:

<div class="research-params">
  <span class="research-param-badge">OH* Chemiluminescence</span>
  <span class="research-param-badge">Multi-Nozzle Micro-Mix H₂</span>
  <span class="research-param-badge">Self-Excited Limit Cycle</span>
</div>

<figure class="research-media">
  <div class="research-video-wrap">
    {{< video src="Oscillations.mp4" controls="yes" >}}
  </div>
  <figcaption><strong>Video 1.</strong> Self-excited oscillation snapshot (OH* chemiluminescence) in a multi-nozzle micro-mix burner.</figcaption>
</figure>

<!--
Quasi-periodic oscillation figure reserved for future addition:
/uploads/Images/Quasi_Period_Oscillations.png
-->

### Instantaneous Flame-Front Kinematics {#flame-front-kinematics}

High-speed Mie scattering diagnostics (10 kHz, {{< math >}}$\mathrm{SiO}_2${{< /math >}} seeding, 532 nm laser) are used to extract instantaneous flame fronts and quantify flame-surface kinematics:

<div class="research-params">
  <span class="research-param-badge">10 kHz Mie Scattering</span>
  <span class="research-param-badge">SiO₂ Seeding</span>
  <span class="research-param-badge">532 nm Laser</span>
</div>

<figure class="research-figure">
  <div class="research-canvas">
    <img src="/uploads/Images/Mie_FlowChart.png" alt="Image-processing pipeline for instantaneous flame front extraction from 10 kHz Mie scattering measurements" loading="lazy" />
  </div>
  <figcaption><strong>Fig. 2.</strong> Instantaneous flame-front extraction pipeline from 10 kHz Mie scattering images.</figcaption>
</figure>

<div class="distill-related">
  <span class="distill-related-label">Related Presentation</span>
  <a class="note-pill" href="/presentations/w_liang_wipp2026/">41st ISC WIPP (2026)</a>
</div>

<!--
Reserved video: Mie_Scattering.mp4

Reserved section: Fundamental Research in Equivalence Ratio Fluctuations
Both velocity and equivalence ratio fluctuations play a critical role in unsteady heat release, which can trigger thermoacoustic instability.
-->
