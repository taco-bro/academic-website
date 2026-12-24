---
# Leave the homepage title empty to use the site title
title: "Weiyuan Liang | Thermoacoustic and flow physics"
date: 2025-08-29
type: landing

design:
  # Default section spacing
  spacing: "4.5rem"

sections:
  - block: resume-biography-3
    content:
      username: admin
      text: ""
      # Show a call-to-action button under your biography? (optional)
      # button:
      #   text: Download CV
      #   url: uploads/resume.pdf
    design:
      css_class: dark
      background:
        color: black
        image:
          filename: background.jpg
          filters:
            brightness: 0.6
          size: cover
          position: center
          parallax: false
  - block: markdown
    id: news
    content:
      title: News
      text: |
        <ul class="news-list">
          <li>
            <span class="news-date">2026.09</span>
            <span class="news-text">Our paper on <a href="/publication/zhao_pci2026/">amplitude-dependent swirl-flame response to equivalence ratio oscillations</a> was published in <em>Proceedings of the Combustion Institute</em> (Vol. 42).</span>
          </li>
          <li>
            <span class="news-date">2026.07</span>
            <span class="news-text">Presented our <a href="/presentations/w_liang_wipp2026/">optical FTF correction WIPP</a> at the 41st International Symposium on Combustion in Kyoto, Japan.</span>
          </li>
          <li>
            <span class="news-date">2026.03</span>
            <span class="news-text">First-author paper on <a href="/publication/w_liang_energy/">non-stiff fuel injection in partially premixed pure hydrogen flames</a> was published in <em>Energy</em> (Vol. 351).</span>
          </li>
          <li>
            <span class="news-date">2025.07</span>
            <span class="news-text">Presented a <a href="/presentations/w_liang_poster_2025tp/">research poster</a> at the Tsinghua–Princeton–Combustion Institute 2025 Summer School on Combustion.</span>
          </li>
          <li>
            <span class="news-date">2025.05</span>
            <span class="news-text">Delivered an oral presentation on <a href="/presentations/w_liang_aspacc2025conference/">pure-hydrogen micro-mix flame transfer functions</a> at ASPACC 2025 in Singapore.</span>
          </li>
        </ul>
    design:
      spacing:
        padding: ["3rem", "0", "1.5rem", "0"]
  - block: collection
    id: papers
    content:
      title: Publications
      text: ""
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: Talks & Presentations
      filters:
        folders:
          - presentations
    design:
      view: citation
---
