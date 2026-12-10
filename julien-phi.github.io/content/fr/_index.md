---
title: ''
summary: ''
date: '2026-12-09'
type: landing
sections:
- block: resume-biography-3
  content:
    username: me
    text: ''
    headings:
      about: Biographie
      education: Formation
      interests: Centres d'intérêt
  design:
    background:
      gradient_mesh:
        enable: true
    name:
      size: md
    avatar:
      size: medium
      shape: circle
- block: markdown
  content:
    title: Ce que je fais
    subtitle: ''
    text: '**Recherche.** Quinze ans à développer des micro et nanocapteurs : NEMS co-intégrés au CMOS au CEA-Leti, capteurs sans fil et sans énergie embarquée pour environnements sévères au LAAS-CNRS, modèles compacts SPICE chez Serma Technologies. Aujourd''hui, je contribue à bâtir la recherche et l''enseignement des semi-conducteurs à la PUCMM. [Voir ma recherche →](research/)


      **Enseignement.** J''enseigne l''électronique, l''instrumentation de laboratoire et la simulation SPICE avec des pédagogies actives : études de cas d''ingénierie, projets intégrateurs et fiches de TP conçues selon la Conception universelle de l''apprentissage. [Voir mon enseignement →](teaching/)


      **Conseil et formation.** J''accompagne entreprises, universités et équipes de recherche en conception de MEMS et de capteurs, modélisation de composants, caractérisation électrique et formation technique. [Voir mes services →](services/)'
  design:
    columns: '1'
    spacing:
      padding:
      - 2.5rem
      - 1rem
      - 2.5rem
      - 1rem
- block: collection
  id: papers
  content:
    title: Publications phares
    text: '[Toutes les publications →](publications/)'
    filters:
      folders:
      - publications
      featured_only: true
  design:
    view: citation
    spacing:
      padding:
      - 2.5rem
      - 1rem
      - 2.5rem
      - 1rem
---
