---
layout: page
title: synchrotomo
description: Tomographic reconstruction pipeline for synchrotron CT data (phase-contrast breast CT).
importance: 32
category: medical image analysis
permalink: /projects/synchrotomo/
github: https://github.com/edoardoedr/synchrotomo
---

A Python pipeline for the **tomographic reconstruction of synchrotron CT data**, such as phase-contrast breast CT. It adapts STP-Core, part of the SYRMEP Tomo Project by Elettra – Sincrotrone Trieste, to synchrotron acquisitions and wraps it in a single pipeline driven by a YAML file:

projections (TIFF) → TDF (HDF5) → optional phase retrieval → reconstructed slices.

The long-term goal is a full re-implementation of the pipeline, possibly in Rust. Code on [GitHub](https://github.com/edoardoedr/synchrotomo).
