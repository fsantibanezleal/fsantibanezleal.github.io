---
title: "BlastFrag, Blast-Fragmentation Forecast Review Package"
date: 2026-12-08
excerpt: "BlastFrag 0.6.0 adds two proposed transfer methods to a published package that compares fragmentation forecasts across three split protocols. Site-held-out uncertainty means the release does not establish broad cross-site superiority."
collection: portfolio
tags: [mining, drill-and-blast, decision-support, product-engineering]
---

BlastFrag is a published Python package used by Fragmenta to compare fragmentation forecasts against measured blasts. Release 0.6.0 adds two proposed transfer methods and a portable-form workflow. The package evaluates 97 measured blasts across 10 campaigns under random, published-holdout and leave-one-site-out protocols.

![BlastFrag evaluation split protocols](/images/projects/blastfrag_protocols.svg)

The site-held-out comparison reports higher scores for the proposed variants than the listed comparators, but the uncertainty intervals span zero. These results support continued evaluation; they do not establish broad cross-site superiority.

[PyPI package](https://pypi.org/project/blastfrag/) · [Source and release](https://github.com/fsantibanezleal/CAOS_BlastFrag/releases/tag/v0.06.000) · [Fragmenta](https://fragmenta.fasl-work.com)
