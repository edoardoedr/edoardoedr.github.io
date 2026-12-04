---
layout: page
title: OrthoSeg-CL
description: Continual learning for CT segmentation with orthogonal gradients. Best Doctoral Consortium Paper, AIxIA 2023.
img: assets/img/projects/orthoseg_cl_workflow.png
importance: 12
category: knowledge distillation
permalink: /projects/orthoseg-cl/
github: https://github.com/edoardoedr/OrthoSeg-CL
related_publications: true
---

**OrthoSeg-CL** lets a segmentation network learn new tasks one after the other (here, a new organ in each task) without forgetting the ones it learned before. Data from earlier tasks is not kept: the method only stores the old gradients.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/orthoseg_cl_workflow.png" title="OrthoSeg-CL workflow" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    The continual learning workflow (figure from the paper, CC BY 4.0).
</div>

1. Train the model on the current task and store its gradients.
2. Compare the feature maps of the old and new tasks with cosine similarity, layer by layer, to find which layers must change.
3. Freeze the layers that the tasks share.
4. Remove from the new task the features that are similar to the old task, using Grad-CAM.
5. Train on the new task moving orthogonally to the stored gradients (orthogonal gradient descent), so the predictions on the old task change as little as possible.

Code on [GitHub](https://github.com/edoardoedr/OrthoSeg-CL).

{% cite de2022continual %}
