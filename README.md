# Kickstarting Deep Reinforcement Learning for Robotic Manipulation

This project applies **Kickstarting Deep Reinforcement Learning** — the integration of **Imitation Learning (IL)** and **Proximal Policy Optimization (PPO)** — to robotic manipulation in a continuous action space. In a MuJoCo simulation, an 8-DOF robot arm learns to pick cubes from a moving conveyor belt and place them into a basket. Training initially focuses on imitation learning to establish foundational knowledge from a scripted teacher policy, and subsequently shifts the learning signal to reinforcement learning, with the goal of refining the control policy beyond the teacher's performance.

<p align="center">
  <img src="assets/imitation_learning.gif" alt="Learned policy picking a cube from the moving conveyor belt and placing it into the basket" width="720">
</p>
<p align="center">
  <em>The learned policy autonomously grasps a cube from the moving conveyor belt and drops it into the basket — watch the score counter. <a href="media/imitation_learning.mp4">Full rollout video ▸</a></em>
</p>

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Stable--Baselines3](https://img.shields.io/badge/Stable--Baselines3-PPO-2a78d6)
![MuJoCo](https://img.shields.io/badge/MuJoCo-Physics_Simulation-555)
![Gymnasium](https://img.shields.io/badge/Gymnasium-Environment-0081A5)

> [!NOTE]
> This project was developed for the graduate course **Advanced Deep Learning for Robotics (ADLR)** at the **Technical University of Munich (TUM)**. The simulation environment is proprietary to the **German Aerospace Center (DLR)**, so the source code cannot be published. This repository documents the method, experiments, and results — the full [technical report](docs/report.pdf), [poster](docs/poster.pdf), and [milestone presentation](docs/milestone_presentation.pdf) are included.

---

## Task & Environment

<img src="assets/robot_environment.png" alt="8-DOF robot arm reaching for a cube next to the basket" width="260" align="right">

An 8-degree-of-freedom robot arm operates next to a conveyor belt on which cubes appear every 20 seconds. The goal is to grasp each cube and place it into a basket; every successfully deposited cube increases the score by one.

The task is formalized as a Markov Decision Process with a 147-dimensional observation (joint angles and velocities, object positions and velocities) and an 8-dimensional continuous action (target positions for the joints and the gripper). A scripted inverse-kinematics **teacher policy** is available as a demonstration source: it solves the task, but its behavior is fixed — the learned agent should first match it, then improve on it.

## Method

Following **Kickstarting Deep Reinforcement Learning** ([Schmitt et al., 2018](https://arxiv.org/abs/1803.03835)), training proceeds in two stages:

1. **Imitation learning (behavioral cloning)** — a student policy learns to reproduce the teacher's actions from observed states.
2. **Kickstarting** — the imitation loss is combined with the PPO objective into a single auxiliary loss, weighted by a factor $\alpha$ that is annealed from 1 (pure imitation) to 0 (pure reinforcement learning) over the course of training:

$$\mathcal{L}(\pi_{\theta,S}) = (1-\alpha)\,\mathcal{L}_{\text{PPO}}(\pi_{\theta,S}) + \alpha\,\mathcal{L}_{\text{imitation}}(\pi_{\theta,S})$$

This allows the agent to first inherit the teacher's competence and then explore beyond it.

---

## Results

### ✅ Imitation learning: the robot learns the full pick-and-place cycle

Behavioral cloning worked well — the student policy learns the complete manipulation sequence (approach → grasp → lift → transfer → release) purely from teacher actions, as shown in the animation above. The action MSE drops by four orders of magnitude and stabilizes:

<p align="center">
  <img src="assets/imitation_loss_curve.png" alt="Imitation loss converging over 200k training steps" width="760">
</p>

The remaining failure mode is grasp precision: millimeter-level errors at the gripper decide between success and failure, which makes test scores fluctuate between runs.

### ⚠️ Kickstarting: honest negative results — and what they teach

After annealing $\alpha \to 0$, PPO alone was expected to refine the policy beyond the teacher. Four reward designs were evaluated:

| # | Reward function | Idea | Outcome |
|---|---|---|---|
| 1 | **Score increase** | +1 per cube in the basket | Too sparse — once the imitation anchor is removed, the policy **catastrophically forgets** how to grasp |
| 2 | **Object velocity toward basket** | Dense progress signal | **Reward hacking**: the agent discovered it could maximize reward by *stopping the conveyor belt* instead of sorting cubes |
| 3 | **Teacher-FSM state reached** | +1 for each new phase of the pick-and-place cycle | Still too sparse — the agent settles into the easiest reachable state |
| 4 | **Shaped per-state reward** | Dense, monotonically increasing shaping across task phases | Training destabilizes; the visited-state distribution collapses |

**Key takeaways**

- **Reward design dominates everything.** Even with a strong warm start, none of the four reward functions provided a gradient the agent could follow to surpass the teacher — sparse rewards stall, and dense proxy rewards get exploited (experiment 2 is a textbook case of *specification gaming*).
- **The imitation anchor matters.** Hard-annealing $\alpha$ to zero removes the only signal that protects the grasping skill; a KL-constraint on the teacher or a non-zero floor for $\alpha$ would likely mitigate the forgetting.
- **Action-space complexity is a lever.** Controlling 8 joints directly makes exploration hard; moving to workspace (Cartesian) control would shrink the action space to 4 dimensions and is the most promising follow-up.

The full analysis, including loss and state-distribution plots for every experiment, is in the [report](docs/report.pdf).

---

## Repository contents

| Path | Description |
|---|---|
| [`docs/report.pdf`](docs/report.pdf) | Final technical report (IEEE format) |
| [`docs/poster.pdf`](docs/poster.pdf) | Final presentation poster |
| [`docs/milestone_presentation.pdf`](docs/milestone_presentation.pdf) | Milestone presentation slides |
| [`assets/`](assets/) | Result animations and training curves |
| [`media/imitation_learning.mp4`](media/imitation_learning.mp4) | Full rollout video of the imitation-learned policy |

---

## References

1. S. Schmitt et al., [*Kickstarting Deep Reinforcement Learning*](https://arxiv.org/abs/1803.03835), 2018
2. J. Schulman et al., [*Proximal Policy Optimization Algorithms*](https://arxiv.org/abs/1707.06347), 2017
3. S. Ross, G. J. Gordon, J. A. Bagnell, [*A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning*](https://arxiv.org/abs/1011.0686), 2011

## Authors

**Lennart Köhnke** & **Shuyi Shao** — Technical University of Munich

Developed for the course *Advanced Deep Learning for Robotics* (ADLR) at TUM. Simulation environment courtesy of the German Aerospace Center (DLR).
