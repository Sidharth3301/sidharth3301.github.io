---
layout: page
title: Egocentric Long-Video QA
description: Training-free dual-view frame selection for VLMs. 4th place, Wearable AI Grand Challenge (EgoLongQA), ECCV 2026.
img: assets/img/egolongqa_method.png
importance: 2
category: physics & embodied ai
github: https://github.com/Agrover112/wearable-ai-eccv/tree/longa-release
---

**4th place, Large Model Division**, EgoLongQA track of the [Wearable AI Grand Challenge](https://wearable-ai-workshop.github.io/) at ECCV 2026. Joint work with Arihant Gaur, Ankit Grover, and Kshitij Kumar (authors listed alphabetically).

Answering questions about long egocentric recordings means finding a few relevant moments in hours of first-person video. We built a training-free method with two complementary views of the video:

- a **uniform branch** that samples the complete timeline for global context, and
- a **query-conditioned branch** that retrieves question-relevant evidence with local temporal context.

A vision-language model (Qwen3.5-27B) decodes both views independently, and separate one-step scoring calls give the label distributions used for late fusion when the two answers disagree. I co-developed the approach and ran the evaluations.

{% include figure.html path="assets/img/egolongqa_method.png" class="img-fluid rounded z-depth-1" %}

[Project page](https://gaurarihant.github.io/waw26/){: class="btn btn-sm z-depth-0" }
[Paper](https://gaurarihant.github.io/waw26/assets/dual-view-frame-selection.pdf){: class="btn btn-sm z-depth-0" }
[Code](https://github.com/Agrover112/wearable-ai-eccv/tree/longa-release){: class="btn btn-sm z-depth-0" }

**Topics:** egocentric video, vision-language models, long-video understanding, embodied perception.
