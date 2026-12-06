---
title: 'DinHot, when the device model earns its place'
date: 2026-12-05
permalink: /rollings/2026/12/dinhot-device-model-earned-its-place/
tags:
  - product-engineering
  - decision-science
  - technology-leadership
---

DinHot, when the device model earns its place
======

![Comparison of device-aware refinement and normalized-error optimization across two modeled devices](/images/projects/dinhot_004_device_loss.png)

When two methods are close, adding a more realistic device model does not guarantee a better result. It gives us a more useful decision: the answer can depend on which device we expect to use.

In DinHot 0.02.004, device-aware refinement and normalized-error optimization were compared from the same warm start with the same optimizer and safeguard. On the modeled crosstalk device, device-aware refinement had a slightly lower median spread. On the modeled 4-bit device, normalized-error optimization had the lower median. The small-seed results do not establish a reliable winner between the two.

That distinction matters in a product review. I would choose the model and metric that match the decision, then keep the uncertainty visible. These are simulations, not measurements from a physical instrument. DinHot does not control an SLM or camera.

The results are from the [DinHot 0.02.004 release](https://github.com/fsantibanezleal/CEFOP_DinHot/releases/tag/v0.02.004), published November 20, 2026.
