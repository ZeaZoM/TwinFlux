# TwinFlux: Discrete-Continuous Trajectory Generation via Piecewise-Consistency Flow Matching for End-to-End Autonomous Driving

## Abstract
![Abstract](./figs/Abstract.png)

End-to-end autonomous driving planning benefits from multimodal, scene-compliant, and efficient trajectory generation. Deterministic coordinate regression is efficient but provides limited coverage of multimodal futures. Existing scoring-based trajectory-vocabulary planners select from predefined candidates without refining trajectory coordinates, making their performance depend on vocabulary coverage and candidate quality. Diffusion- and flow-matching-based generators can refine trajectories in continuous space, but some require iterative denoising or numerically sensitive Jacobian-vector products during training. We propose TwinFlux, a SplitMeanFlow-based framework for discrete-continuous trajectory generation. TwinFlux uses data-driven trajectory prototypes as fixed source endpoints and decouples each trajectory into a BEV heatmap for topology-aware localization and grid-relative offsets for continuous geometric refinement. A differentiable trajectory decoupling-and-reconstruction module connects this heatmap-offset representation with physical trajectories. To train the generator, we introduce a piecewise displacement-consistency objective that aligns one-step direct prediction with training-time accumulated flow in reconstructed trajectory space, avoiding Jacobian-vector-product overhead while preserving one-step inference. Hierarchical conditional cross-attention and dual-timestep affine modulation improve scene conditioning and temporal adaptation. Experiments on NAVSIMv1 and NAVSIMv2 show that TwinFlux outperforms recent end-to-end planning baselines while maintaining real-time inference.


## News
- `[2026-05-07]` This Git repository has been created.

## Demo

<img src="./figs/demo_1.png" />

---
<img src="./figs/demo_2.png" />

---
<img src="./figs/demo_3.png" />


## Acknowledgement 
Many thanks to the following open-source projects:
* [NAVSIM](https://github.com/autonomousvision/navsim)
* [MeanFlow](https://github.com/zhuyu-cs/MeanFlow)
* [DiffusionDrive](https://github.com/hustvl/DiffusionDrive)
* [MeanFuser](https://github.com/wjl2244/MeanFuser)
* [GTRS](https://github.com/NVlabs/GTRS)
