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

## Thermoacoustic Instabilities in Clean Combustion Systems

### Introduction

Hydrogen, recognized as a promising carbon-free fuel, has received considerable attention in power generation and propulsion. However, transitioning from natural gas to hydrogen in modern gas turbines—which rely on lean premixed combustion to reduce {{< math >}}$\mathrm{NO}_x${{< /math >}} emissions—substantially increases the risk of flashback and structural damage.

To enable safe and stable pure-hydrogen combustion, the **micro-mix** concept injects fuel close to the burner exit for rapid local mixing with the incoming airflow. Because mixing occurs over a short distance, non-uniformities in the equivalence ratio persist at the flame front, creating a partially premixed (technically premixed) configuration. Understanding how flames respond under these conditions—particularly how equivalence ratio fluctuations couple with velocity perturbations and burner impedance—is essential for designing stable next-generation carbon-free gas turbines.

### Mode Conversion: Acoustic to Equivalence Ratio Fluctuation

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

<!--
### External Forcing Flame Dynamics

A single-nozzle micro-mix burner subjected to acoustic excitation at 200 Hz:
- Micromix_200Hz.mp4
- Micromix_200Hz_SI.mp4

A multi-nozzle micro-mix burner subjected to acoustic excitation at 1.4 kHz:
- MultiNozzle_1400Hz.mp4
-->

### Self-Excited Oscillations

High-speed {{< math >}}$\mathrm{OH}^*${{< /math >}} chemiluminescence imaging captures the unsteady heat release dynamics during self-excited thermoacoustic oscillations in a multi-nozzle micro-mix hydrogen burner:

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

### Instantaneous Flame-Front Kinematics

High-speed Mie scattering diagnostics (10 kHz, {{< math >}}$\mathrm{SiO}_2${{< /math >}} seeding, 532 nm laser) are used to extract instantaneous flame fronts and quantify flame-surface kinematics:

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
