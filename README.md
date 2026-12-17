# Shrikrishna Rajule

I want robots to learn to act reliably from what they see and feel. My main interest is perception for manipulation and robot learning, then vision-language-action models, and the data and evaluation behind them. My first-author paper, on learned dense SLAM that fails silently in low light, is on arXiv ([2611.30173](https://arxiv.org/abs/2611.30173)) and under review at IEEE ICRA 2027.

M.S.E. Autonomy, Purdue University (expected May 2027) · Graduate Researcher, IDEAS Lab. Before graduate school, 4+ years at Accenture, about 2 of them building production GenAI and agent systems.

### Robot learning
- [**SmolVLA fine-tuning cache and Jetson deployment**](https://github.com/john-2424/smolvla-feature-cache-tensorrt) (ML System Co-Design): a vision-feature cache made fine-tuning SmolVLA, a vision-language-action robot policy, 2.0x faster. Separately, a TensorRT FP16 build of the public SmolVLA checkpoint on a Jetson Orin NX used 7.3x less GPU time than the same exported model run eagerly in PyTorch FP32. In both, simulated task success was non-inferior at a 3-point margin. Individual project.
- [**Learning from unreliable demonstrations: Factored Intent Bottlenecks**](https://github.com/tristanbrideweser/factored-intent-bottlenecks) (Imitation Learning, team of four): Can a robot policy tell reliable demonstrations from bad ones? I designed and led the data pipeline and co-designed a policy that weighs each demonstration separately on object and destination; a teammate implemented it. 81 of 100 simulated rollouts succeeded on object-destination pairings unseen in training; no baseline was trained, so the benefit of weighing is untested.
- [**Planner-guided residual RL for pick-and-place**](https://github.com/john-2424/planner-guided-residual-rl): a PPO residual on a classical planner held 0.46-0.74 grasp success across 2-12 cm pose perturbation; the planner alone fell from 1.00 to 0.17. Simulation, 3 seeds.

### Reinforcement learning
- [**RL as a probe of revaluation**](https://github.com/john-2424/rl-revaluation-probe): a per-action successor-feature fix raised reward-change success from 0.00 to 0.89, while falsifying the mechanism I had predicted. Gridworld simulation, 3 seeds.
- [**RL for network connectivity**](https://github.com/john-2424/spectral-gap-rl): one PPO policy reached 87.3% of the SDP optimum, 1.31x the best analytic baseline.
- [**Plasticity vs forgetting in lifelong RL on Atari**](https://github.com/winlin12/rl-atari-multigame) (team of five): built the base of the team's shared TorchRL PPO framework and the CReLU variant; plasticity and retention traded off.

### Perception and systems
- [**ROS 2 autonomy stack**](https://github.com/john-2424/ros2-turtlebot-autonomy): frontier exploration with SLAM, A* navigation with local RRT* detours, and colour-object localization for a TurtleBot3. Gazebo simulation.
- [**ConvNeXt from scratch**](https://github.com/john-2424/convnext-cifar10-ablations): on small, low-resolution images a ResNet-18 beat the default ConvNeXt-Tiny; ablations showed a ResNet-style stem closed part of the gap.

### Links
[Website](https://shrikrishna-rajule.me) · [LinkedIn](https://www.linkedin.com/in/shrikrishna-rajule-2101a414b/) · [ORCID](https://orcid.org/0009-0004-7144-0967)
