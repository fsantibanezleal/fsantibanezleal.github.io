---
title: 'DinHot, a tradeoff curve is not automatically a front'
date: 2026-12-05
permalink: /rollings/2026/12/dinhot-tradeoff-curve-is-not-a-front/
tags:
  - product-engineering
  - decision-science
  - technology-leadership
---

DinHot, a tradeoff curve is not automatically a front
======

![Efficiency and uniformity tradeoffs in the DinHot 0.02.004 simulation](/images/projects/dinhot_004_tradeoff_curve.png)

I treat a plotted tradeoff as a set of candidates to inspect, not proof that every point is optimal. In the 0.02.004 release, the continuation curve is explicitly not claimed as a Pareto front: some points are dominated by weighted Gerchberg–Saxton results.

There is also more than one fair way to compare these methods. The release reports ties when comparing stored-curve hypervolume across the available seeds, while a separate equal-time spread reading favors continuation in two ideal-device cases at one second, with lower efficiency. Those findings answer different questions and do not support a broad claim of superiority.

This is the kind of evidence boundary I want visible before a team commits to a method: specify the objective, time budget, device assumptions and comparison basis. The figure is simulation evidence, not a physical instrument result.

Source: [DinHot 0.02.004](https://github.com/fsantibanezleal/CEFOP_DinHot/releases/tag/v0.02.004), published November 20, 2026.
