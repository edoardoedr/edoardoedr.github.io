---
layout: page
title: Lung collapse model
description: Finite-element model of lung collapse in VATS surgery, built from CT segmentations.
img: assets/img/projects/lung_collapse_model.png
importance: 2
category: lung surgery with XR
permalink: /projects/lung-collapse/
github: https://github.com/edoardoedr/lung_collapse
---

In video-assisted thoracoscopic surgery (VATS) the lung collapses once the chest is opened, so the anatomy the surgeon sees no longer matches the preoperative CT. **eurelaps_lung** predicts that collapse.

The inflated lung is modelled as an elastic body fixed at the hilum. In the pneumothorax it loses the pleural pressure that kept it open, together with the pressure gradient that carried its weight, so it shrinks and settles on the chest wall. Given the inflated lung, the model predicts the collapsed one from a few physical parameters (stiffness, density, patient position, degree of collapse); given also the collapsed lung, it fits those parameters to it. The simulations are the training data for a **graph neural network surrogate** that runs in real time.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/lung_collapse_model.png" title="Collapse model" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/lung_collapse_workflow.png" title="Workflow" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The collapse model (left) and the project workflow (right).
</div>

- [**lung_collapse**](https://github.com/edoardoedr/lung_collapse): the Python package `eurelaps_lung`;
- [**SlicerEurelapsLung**](https://github.com/edoardoedr/SlicerEurelapsLung): 3D Slicer extension that shows the predicted collapse as a sequence over the CT.
