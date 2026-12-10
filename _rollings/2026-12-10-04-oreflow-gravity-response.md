---
title: 'OreFlow brings an imported gravity response into circuit review'
date: 2026-12-10
permalink: /rollings/2026/12/oreflow-gravity-response/
tags:
  - product-engineering
  - mineral-processing
  - decision-science
---

OreFlow 0.11.001 adds an imported, size-resolved response curve for a gravity unit to the workbench.

![OreFlow gravity unit response diagram from the released product](/images/projects/oreflow_gravity_response.svg)

The Python and TypeScript engines compute the curve. The browser displays those engine outputs, keeps the imported measurements in the shareable state, and recomputes the circuit from the active response. It does not calculate process results in the browser.

This is an integration improvement for comparing circuit choices. The authored plant cases remain scenarios, not calibrated plants; using the workbench for a specific operation still requires that operation's own metallurgical tests.

Source: [OreFlow 0.11.001](https://github.com/fsantibanezleal/CAOS_OreFlow/releases/tag/v0.11.001) · [Technical report](https://doi.org/10.5281/zenodo.24676727).