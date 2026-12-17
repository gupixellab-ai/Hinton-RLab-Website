---
# Leave the homepage title empty to use the site title
title: 'Hinton Research LAB – Artificial Intelligence and Computer Vision Research'
date: 2022-10-24
type: landing
description: 'HRL is a research laboratory at Gauhati University advancing artificial intelligence, computer vision, deep learning, computational imaging, remote sensing, and scientific computing through research, innovation, and academic collaboration.'

keywords:
  - Hinton Research Lab
  - Gauhati University
  - Department of Computer Science
  - Artificial Intelligence
  - Machine Learning
  - Deep Learning
  - Computer Vision
  - Image Processing
  - Computational Imaging
  - Microscopy Image Enhancement
  - Image Super-Resolution
  - Remote Sensing
  - Change Detection
  - Reinforcement Learning
  - Scientific Computing
  - Embedded AI
  - Assam
  - Northeast India
sections:
  - block: hero
    content:
      title: |
        Hinton Research Lab
      image:
        filename: welcome.jpg
      text: |
        <br>
        
        The **Hinton Research Lab** has been a center of excellence for Artificial Intelligence research, teaching, and practice since its founding in 2016.
  
  - block: collection
    content:
      title: Latest News
      subtitle:
      text:
      count: 5
      filters:
        author: ''
        category: ''
        exclude_featured: false
        publication_type: ''
        tag: ''
      offset: 0
      order: desc
      page_type: post
    design:
      view: list
      columns: '1'
  
  # - block: markdown
  #   content:
  #     title:
  #     subtitle: ''
  #     text:
  #   design:
  #     columns: '1'
  #     background:
  #       image: 
  #         filename: coders.jpg
  #         filters:
  #           brightness: 1
  #         parallax: false
  #         position: center
  #         size: cover
  #         text_color_light: true
  #     spacing:
  #       padding: ['20px', '0', '20px', '0']
  #     css_class: fullscreen

  - block: collection
    content:
      title: Latest Articles
      text: ""
      count: 5
      filters:
        folders:
          - publication
        publication_types: 'manuscript'
    design:
      view: citation
      columns: '1'

  - block: markdown
    content:
      title:
      subtitle:
      text: |
        {{% cta cta_link="./people/" cta_text="Meet the team →" %}}
    design:
      columns: '1'
---
