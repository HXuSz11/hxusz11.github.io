---
layout: page
title: "Adaptive Distillation via Online Drift Projection for Exemplar-Free Class-Incremental Learning"
permalink: /projects/odp/
description: Hongye Xu and Bartosz Krawczyk · ICLR 2027
img: assets/img/publication_preview/odp.png
importance: 0
category: research
published: true
---

[Paper (PDF)](/assets/pdf/ODP_ICLR2027.pdf) · [OpenReview](https://openreview.net/forum?id=1kI6KlrEh1) · [Code on GitHub](https://github.com/HXuSz11/ODP_ICLR2027)

**Which old classes need the most protection when a model learns new ones?** As the encoder changes, the features of some classes shift farther than others. Online Drift Projection (ODP) estimates that shift without storing images from earlier tasks.

<figure>
  <img src="/assets/img/publication_preview/odp.png" alt="The orange triangle for Class 3 moves farthest, and its teal bar rises above the uniform weight of one." width="1584" height="576" style="width: 100%; height: auto;">
  <figcaption>Each arrow connects a stored class mean to its projection. Class 3 moves the farthest, so ODP gives it the largest weight during distillation.</figcaption>
</figure>

We learn to map features in both directions by passing the same new images through the previous and current encoders. A cycle consistency loss encourages each feature to return to its starting point after a round trip. We project each stored class mean into the new feature space and give more weight to classes with larger displacements.

**Results.** In matched experiments with one fixed seed, weighting by drift improved final accuracy over uniform distillation by 0.87 percentage points on CIFAR-100 and 1.03 points on both TinyImageNet and pretrained CUB-200.
