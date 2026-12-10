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
      about: Biografía
      education: Formación
      interests: Intereses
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
    title: Lo que hago
    subtitle: ''
    text: '**Investigación.** Quince años desarrollando micro y nanosensores: NEMS cointegrados con CMOS en el CEA-Leti, sensores inalámbricos sin energía propia para entornos extremos en el LAAS-CNRS y modelos compactos SPICE en Serma Technologies. Hoy contribuyo a construir la investigación y la docencia en semiconductores en la PUCMM. [Ver mi investigación →](research/)


      **Docencia.** Enseño electrónica, instrumentación de laboratorio y simulación SPICE con metodologías activas: estudios de caso de ingeniería, proyectos integradores y guías de laboratorio diseñadas con el Diseño Universal para el Aprendizaje. [Ver mi docencia →](teaching/)


      **Consultoría y formación.** Acompaño a empresas, universidades y equipos de investigación en diseño de MEMS y sensores, modelado de dispositivos, caracterización eléctrica y formación técnica. [Ver mis servicios →](services/)'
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
    title: Publicaciones destacadas
    text: '[Todas las publicaciones →](publications/)'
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
