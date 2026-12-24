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
