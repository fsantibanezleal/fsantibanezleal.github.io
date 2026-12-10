---
title: 'ChancaDEM, a particle study needs a boundary'
date: 2026-12-10
permalink: /rollings/2026/12/chancadem-particle-study-boundary/
tags:
  - product-engineering
  - mining
  - decision-science
---

ChancaDEM now carries a separate nine-run particle study, rebuilt on CrushDEM 0.9.1. The browser replays those results; its live crusher model remains a closed-form population balance.

![ChancaDEM DEM study: discharge per stroke, net power and specific energy across three feed classes](/images/projects/chancadem_dem_study.png)

The release changed how a sphere is counted as escaped: it must leave over the jaw walls, not simply cross the discharge plane. Five runs contained eight escaped spheres (2.76 g in total); the largest single run had three spheres (1.70 g). They are excluded from product and throughput. Throughput changed by at most 0.06 percent; P80, net power and previous case decisions did not change.

For a product manager, this is the value of a definition that reaches the operating record. A frame can look plausible while the accounting rule is wrong. The release makes the rule visible and keeps the survey-based calibration boundary intact.

Source: [ChancaDEM 0.18.000](https://github.com/fsantibanezleal/CAOS_ChancaDEM/releases/tag/v0.18.000) · [CrushDEM 0.9.1](https://github.com/fsantibanezleal/CAOS_CrushDEM/releases/tag/v0.9.1). The particle study is not plant validation.