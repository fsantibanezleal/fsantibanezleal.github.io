---
title: 'Release updates with the decision boundary kept visible'
date: 2026-12-12
permalink: /rollings/2026/12/release-evidence-boundaries/
tags:
  - product-engineering
  - mining
  - decision-science
  - release-management
---

Several product updates landed this week, each with a different implication for the people using or reviewing the tools. The useful management question is not just what changed, but which decisions the released evidence can support.

## A report correction in DinHot

DinHot 0.02.008 corrects the B1 method label in its technical report. The 1,404 benchmark rows, bake and conclusions are unchanged. That is a traceability improvement, not a new performance result.

## A new transfer option in BlastFrag

BlastFrag 0.6.0 adds two proposed transfer methods to comparisons over 97 measured blasts and 10 campaigns. Their site-held-out scores exceed the named comparators in the reported split, but the uncertainty spans zero. The release makes them available for review; it does not establish broad cross-site superiority.

![BlastFrag comparison protocols for testing transfer to unseen sites](/images/projects/blastfrag_protocols.svg)

## ChancaDEM screens routes before promoting them

Current ChancaDEM main adds three HP500 reparameterisations and a lab-jaw history-matching study using CrushDEM 0.10.0. The candidate routes were rejected by pre-registered acceptance criteria. They remain development evidence and are not part of live release 0.18.000, whose nine replay runs were baked with CrushDEM 0.9.1.

![ChancaDEM subspace comparison across the screened routes](/images/projects/chancadem_subspace.png)

This is useful product control: new package capability can support an investigation without silently changing the released baseline. For managers, the practical result is a clear separation between what can be explored now, what is still being evaluated, and what is actually in the deployed tool.

Sources: [DinHot 0.02.008](https://github.com/fsantibanezleal/CEFOP_DinHot/releases/tag/v0.02.008) · [BlastFrag 0.6.0](https://github.com/fsantibanezleal/CAOS_BlastFrag/releases/tag/v0.06.000) · [ChancaDEM development record](https://github.com/fsantibanezleal/CAOS_ChancaDEM/pull/145).
