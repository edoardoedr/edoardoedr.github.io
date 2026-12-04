---
layout: page
title: haversack
description: nnU-Net-family segmentation (TotalSegmentator and others) on Apple Silicon, CUDA or CPU.
importance: 3
category: lung surgery with XR
permalink: /projects/haversack/
github: https://github.com/edoardoedr/haversack
---

[haversack](https://github.com/mhalle/haversack) runs nnU-Net-family segmentation models (TotalSegmentator, MOOSE, MRSegmentator and any nnU-Net v2 model) with PyTorch on an Apple Silicon GPU, a CUDA card or the CPU.

My [fork](https://github.com/edoardoedr/haversack) adds batch segmentation of a folder of chest CT scans: lung lobes, trachea, airways, pulmonary arteries and veins, with the model's probability maps. These segmentations are the input of [VeScan](/projects/vescan/) and of the [lung collapse model](/projects/lung-collapse/).
