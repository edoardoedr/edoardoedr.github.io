---
layout: page
title: VeScan
description: Anatomical labelling of pulmonary arteries, veins and airways from CT segmentations.
img: assets/img/projects/vescan_overview.png
importance: 1
category: lung surgery with XR
permalink: /projects/vescan/
github: https://github.com/edoardoedr/VeScan-field
---

**VeScan** turns segmented pulmonary vessel trees (arteries, veins, airways) into a fully labelled anatomical graph, a key step in planning and navigating lung surgery. Starting from the segmentation masks and the network's continuous output, it:

- builds a **hierarchical centerline tree** (trunk → bifurcations → branches);
- assigns every branch to its **anatomical segment** (lobar bronchus, artery or vein, main trunk, ...);
- detects **crossing vessels** that pass into a neighbouring lobe, together with the interlobar fissures they cross;
- **cuts the tree** to a chosen number of generations.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/vescan_overview.png" title="VeScan overview" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/vescan_centerlines.png" title="Centerlines" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/vescan_crossings.png" title="Crossing vessels" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Arteries, veins and airways labelled by anatomical segment in 3D Slicer (top); centerline tree (left) and crossing vessels (right).
</div>

VeScan comes in three repositories:

- [**VeScan-field**](https://github.com/edoardoedr/VeScan-field): the core Python library, VMTK-free, which reads the centerlines from the segmentation network's field;
- [**VeScan-vmtk**](https://github.com/edoardoedr/VeScan-vmtk): the same pipeline with VMTK centerline extraction;
- [**SlicerVeScan**](https://github.com/edoardoedr/SlicerVeScan): the [3D Slicer](https://www.slicer.org) extension.

Segmentations come from [haversack](https://github.com/edoardoedr/haversack), which runs nnU-Net-family models on Apple Silicon, CUDA or CPU.
