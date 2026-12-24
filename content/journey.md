---
title: 'Journey'
date: 2026-12-24

design:
  spacing: '2rem'

hide_date: true
reading_time: false
share: false
pager: false
show_date: false
backlinks: false
commentable: false
---

<!--
  How to add a new node to the tree:
  1. Copy any <article class="rt-node" ...> block below.
  2. Set data-track="research" (left branch, emerald) or data-track="life" (right branch, amber).
  3. Optional image: drop your photo into static/uploads/Images/ and add:
     <div class="rt-media"><img src="/uploads/Images/your-photo.jpg" alt="..." loading="lazy" /></div>
-->

<div class="rt-shell" id="research-tree">
  <p class="rt-lead">
    A branching log of thermoacoustic research highlights and moments beyond the lab — scroll down to trace how the two threads grow alongside each other.
  </p>

  <div class="rt-toolbar">
    <div class="rt-filters" role="group" aria-label="Filter journey tracks">
      <button type="button" class="rt-filter is-active" data-rt-filter="all" aria-pressed="true">
        All
      </button>
      <button type="button" class="rt-filter" data-rt-filter="research" aria-pressed="false">
        <span class="rt-dot rt-dot-research" aria-hidden="true"></span>Research
      </button>
      <button type="button" class="rt-filter" data-rt-filter="life" aria-pressed="false">
        <span class="rt-dot rt-dot-life" aria-hidden="true"></span>Life
      </button>
    </div>
    <div class="rt-legend" aria-hidden="true">
      <span><i class="rt-dot rt-dot-research"></i> Left · Research</span>
      <span><i class="rt-dot rt-dot-life"></i> Right · Life</span>
    </div>
  </div>

  <div class="rt-tree" data-rt-tree>
    <div class="rt-spine" aria-hidden="true">
      <div class="rt-spine-track"></div>
      <div class="rt-spine-fill" data-rt-fill></div>
    </div>

    <div class="rt-year-marker" data-rt-year><span>2026</span></div>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">Sep 2026</span>
        </div>
        <h3 class="rt-title">
          <a href="/publication/zhao_pci2026/">Nonlinear MISO Describing Functions for Swirl Flames</a>
        </h3>
        <p class="rt-desc">
          Published in <em>Proceedings of the Combustion Institute</em> (Vol. 42). Quantified amplitude-dependent CH₄/air swirl-flame responses under equivalence ratio forcing and validated MISO decoupling against third-order QSSA modeling.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/publication/zhao_pci2026/">Paper details &rarr;</a>
          <a class="rt-link" href="/uploads/1-s2.0-S1540748926006073-main.pdf" target="_blank" rel="noopener">PDF</a>
        </div>
      </div>
    </article>

    <article class="rt-node rt-node-life" data-track="life">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M0 12 C 18 12, 26 12, 48 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Life</span>
          <span class="rt-date">2026 · Hong Kong</span>
        </div>
        <h3 class="rt-title">New Chapter at PolyU</h3>
        <p class="rt-desc">
          Beginning PhD life at The Hong Kong Polytechnic University — new lab, harbour walks, coffee stops, and a fresh lens on lean hydrogen flames and unsteady flow physics.
        </p>
      </div>
    </article>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">Jul 2026 · Kyoto</span>
        </div>
        <h3 class="rt-title">
          <a href="/presentations/w_liang_wipp2026/">Correcting Optical FTFs at the 41st Combustion Symposium</a>
        </h3>
        <p class="rt-desc">
          Presented our Work-in-Progress Poster in Kyoto on combining OH* chemiluminescence intensity with instantaneous flame surface area to recover accurate flame transfer functions under equivalence ratio modulation.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/presentations/w_liang_wipp2026/">Poster details &rarr;</a>
          <a class="rt-link" href="/uploads/WIPP2026_Weiyuan_Liang.pdf" target="_blank" rel="noopener">Poster PDF</a>
        </div>
      </div>
    </article>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">Mar 2026 · Energy</span>
        </div>
        <h3 class="rt-title">
          <a href="/publication/w_liang_energy/">Non-Stiff Fuel Injection in Pure Hydrogen Flames</a>
        </h3>
        <div class="rt-media rt-media-figure">
          <img src="/uploads/Images/GenerationOfEQR.png" alt="Equivalence ratio fluctuation mechanism under non-stiff fuel injection" loading="lazy" />
        </div>
        <p class="rt-desc">
          First-author paper in <em>Energy</em> (Vol. 351). Coupled fuel-line aperture acoustic impedance with a mixing transfer function to explain multi-peak FTF interference in partially premixed pure-H₂ micro-mix flames.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/publication/w_liang_energy/">Paper details &rarr;</a>
          <a class="rt-link" href="/uploads/1-s2.0-S0360544226009308-main.pdf" target="_blank" rel="noopener">PDF</a>
        </div>
      </div>
    </article>

    <div class="rt-year-marker" data-rt-year><span>2025</span></div>

    <article class="rt-node rt-node-life" data-track="life">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M0 12 C 18 12, 26 12, 48 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Life</span>
          <span class="rt-date">2025 · Wanderings</span>
        </div>
        <h3 class="rt-title">Pigeons, Streets &amp; Light Between Experiments</h3>
        <p class="rt-desc">
          Away from high-speed cameras and microphones — chasing quiet street light with a camera, hiking ridge trails, and making friends with every cat along the way.
        </p>
      </div>
    </article>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">Jul 2025 · Summer School</span>
        </div>
        <h3 class="rt-title">
          <a href="/presentations/w_liang_poster_2025tp/">Tsinghua–Princeton Combustion Summer School</a>
        </h3>
        <p class="rt-desc">
          A week of intensive combustion lectures, late-evening discussions with peers, and presenting our poster on non-stiff fuel-line acoustics in pure-H₂ micro-mix flames.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/uploads/TP2025_Poster_Weiyuan_Liang.pdf" target="_blank" rel="noopener">Poster PDF &rarr;</a>
        </div>
      </div>
    </article>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">May 2025 · Singapore</span>
        </div>
        <h3 class="rt-title">
          <a href="/presentations/w_liang_aspacc2025conference/">First International Talk at ASPACC 2025</a>
        </h3>
        <p class="rt-desc">
          Oral presentation in Singapore on jet-in-crossflow pure-hydrogen micro-mix flame transfer functions — where the low-frequency multi-peak gain modulation first sparked our impedance model.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/presentations/w_liang_aspacc2025conference/">Talk details &rarr;</a>
          <a class="rt-link" href="/uploads/ASPACC2025_Abstract.pdf" target="_blank" rel="noopener">Abstract PDF</a>
        </div>
      </div>
    </article>

    <div class="rt-year-marker" data-rt-year><span>2023 – 2024</span></div>

    <article class="rt-node rt-node-life" data-track="life">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M0 12 C 18 12, 26 12, 48 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Life</span>
          <span class="rt-date">2023 – 2026 · Shenzhen</span>
        </div>
        <h3 class="rt-title">SUSTech Campus, Lab Nights &amp; Teaching</h3>
        <p class="rt-desc">
          Three formative years in Shenzhen — aligning 532 nm laser sheets, TAing Theoretical Mechanics and Engineering Mathematics, and unwinding on weekend hikes.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/experience/">Full experience &rarr;</a>
        </div>
      </div>
    </article>

    <article class="rt-node rt-node-research" data-track="research">
      <div class="rt-node-dot" aria-hidden="true"></div>
      <svg class="rt-branch" viewBox="0 0 48 24" fill="none" aria-hidden="true">
        <path d="M48 12 C 30 12, 22 12, 0 12" stroke="currentColor" stroke-width="1.5" />
      </svg>
      <div class="rt-card">
        <div class="rt-meta">
          <span class="rt-tag">Research</span>
          <span class="rt-date">2023 – 2024 · Foundations</span>
        </div>
        <h3 class="rt-title">
          <a href="/notes/">G-Equation Kinematics &amp; Acoustic Impedance Notes</a>
        </h3>
        <p class="rt-desc">
          Built analytical intuition from the ground up — deriving flame-front kinematics following Dowling (1999), Helmholtz resonator impedance, and numerical solvers for the forced Burgers equation.
        </p>
        <div class="rt-links">
          <a class="rt-link" href="/notes/">Browse notes &rarr;</a>
        </div>
      </div>
    </article>

    <div class="rt-root-cap" aria-hidden="true">
      <span class="rt-root-dot"></span>
      <span class="rt-root-label">Roots · HUST (2018–2022)</span>
    </div>
  </div>
</div>
