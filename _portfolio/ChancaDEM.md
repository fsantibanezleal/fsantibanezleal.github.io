---
title: "ChancaDEM, Crusher-Comminution Studio (Population-Balance Engine)"
date: "2026-12-08"
excerpt: "The browser runs a live Whiten population-balance crusher model and replays a separate nine-run particle study produced with CrushDEM 0.9.1. Escaped spheres are excluded from product and throughput; calibration remains limited to ten published HP500 surveys."
collection: portfolio
tags: [mining-optimization, comminution, crushing, population-balance, whiten, evertsson, bond, cone-crusher, onnx, mining]
---

ChancaDEM is an in-browser **crusher-comminution studio**. The live browser engine calculates product gradation, throughput and power with a closed-form Whiten population balance. Release 0.18.000 adds a separate, release-baked particle study from nine CrushDEM 0.9.1 runs; the browser replays those records but does not run DEM.

Release 0.18.000 rebuilds the nine particle runs and defines escape by leaving over the jaw walls. Five runs contained eight escaped spheres (2.76 g total); these are excluded from product and throughput. Throughput moved by at most 0.06 percent while P80, net power and prior case decisions stayed unchanged. This is a replayable particle study, not plant validation.

![ChancaDEM particle study from release 0.18.000](/images/projects/chancadem_dem_study.png)


![ChancaDEM: a Whiten population balance solved live by LU, plus Evertsson capacity and Bond power, in the browser](/images/projects/chancadem_app.png)

## The model chain

## Current development, outside release 0.18.000

The repository's current main branch adds three HP500 reparameterisations and a lab-jaw history-matching study using CrushDEM 0.10.0. All three candidate routes were rejected by their pre-registered acceptance criteria. These results are development evidence only: they are not included in the live 0.18.000 build, which continues to replay the nine CrushDEM 0.9.1 runs.

![ChancaDEM HP500 subspace comparison across the three screened routes](/images/projects/chancadem_subspace.png)

A Whiten classification-breakage population balance solved live by LU over a 28-class root-2 sieve grid, a JKMRC t10 energy-fineness law (Narayanan and Whiten 1988), an Austin, Klimpel and Luckie 1984 appearance function, an Evertsson reduced-form flow capacity with its unimodal speed hump, and Bond 1952 power, plus nip-angle geometry and regime detection. Two ONNX models run in-browser: an MLP surrogate that emulates the engine, and a denoising autoencoder over the product-gradation signature that acts as a surrogate-extrapolation guard, not a plant anomaly detector, since it is trained on the engine's own sweep.

## The data, stated plainly

Only the secondary cone has a calibrated lane. It is fitted to 10 published HP500 surveys of a Metso HP500 secondary cone at Minas Rio (Anglo American), crushing itabirite iron ore, transcribed from Rocha et al., Minerals 2024 (DOI 10.3390/min14090919, CC BY), not from any campaign of the author. Jaw, gyratory, tertiary and short-head use illustrative constants that reproduce the correct trends, not any plant absolute numbers.

## The limit

The rigor is in a leave-one-out ridge cross-validation over the 10 real surveys, with negative controls. Strict LOO throughput MAPE 12.09 percent beats both a constant-mean control (18.29 percent) and a label-shuffle control (25.04 percent), a real if modest signal on n=10, and the repo also stores the leaky non-LOO block to show the optimism gap. The ONNX surrogate emulates the engine at R-squared 0.995 (P80) and 0.998 (throughput): that is fidelity to the engine, never accuracy against a plant. It is a cheap closed-form model, not a particle simulation or a plant twin.

[Live demo](https://chancadem.fasl-work.com) · [Source on GitHub](https://github.com/fsantibanezleal/CAOS_ChancaDEM)
