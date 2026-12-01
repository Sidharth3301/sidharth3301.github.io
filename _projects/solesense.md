---
layout: page
title: SoleSense
description: Insole-guided balance for diffusion-driven physics-based humanoids. M.Sc. thesis at MPI for Informatics.
importance: 1
category: physics & embodied ai
---

**Master's thesis, Max Planck Institute for Informatics** (Visual Computing and AI), with [Prof. Christian Theobalt](https://people.mpi-inf.mpg.de/~theobalt/) and [Dr. Eduardo Alvarado](https://edualvarado.com/). Oct 2025 to present. Manuscript under review.

Diffusion-based controllers produce natural, versatile motion for physics-based humanoids, but they have no explicit notion of balance. Under strong pushes, or while walking, they often fall when a corrective step was available. SoleSense adds that notion at inference time without retraining the controller.

**What I built**

- **Differentiable balance guidance.** A balance objective based on the divergent component of motion (DCM) that steers a frozen physics-based diffusion controller towards dynamically stable motion during sampling.
- **SoleSim dataset.** Paired real insole signals with physics-tracked motion by re-tracking existing insole recordings in simulation.
- **Learned support estimation.** Trained a predictor of per-foot ground reaction force and centre of pressure on SoleSim. It supplies the support point for the guidance, so insoles are only needed at training time.
- **Paired push-recovery evaluation.** Same seeds and perturbations with and without guidance, isolating the effect of the balance objective.

**Results**

Guidance raised survival under pushes by **6 to 10 percentage points when standing** and by **9 to 17 in dynamic walking**. The clearest change was in successful corrective stepping.

**Stack:** PyTorch, Isaac Gym, diffusion policies, SMPL-based humanoids, Slurm.

**Topics:** physics-based character control, diffusion models, inference-time guidance, biomechanics, humanoid balance.
