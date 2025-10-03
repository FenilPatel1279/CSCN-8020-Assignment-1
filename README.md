Title: CSCN-8020 — Assignment 1 (Reinforcement Learning)

Author: Fenil Dipakbhai Patel (ID: 9001279). Notebook: Assignment1.ipynb.

Overview: This repository contains solutions to three RL tasks implemented in a single Jupyter notebook. The work includes an MDP design for a robot pick-and-place task, a 2×2 gridworld solved with two value-iteration sweeps, and a 5×5 gridworld solved to optimal values and policy, plus an in-place value-iteration variant and brief performance notes.

Problem 1 — Pick-and-Place Robot (MDP): States capture joint angles/velocities, end-effector pose, grasp flag, and target. Actions are low-level motor or joint-velocity commands for fast, smooth control. Rewards combine a terminal success bonus, small step cost, smoothness/jerk penalties, and collision/limit penalties to promote efficiency and safety.

Problem 2 — 2×2 Gridworld: States s1–s4; actions up/down/left/right (invalid ⇒ stay); R(s1)=5, R(s2)=10, R(s3)=1, R(s4)=2; γ=0.95. Iteration 1 initializes V₀=0 and yields V₁=R. Iteration 2 backs up from V₁ to obtain V₂ and the greedy policy (shown step-by-step in the notebook).

Problem 3 — 5×5 Gridworld: Goal s4,4; grey states {s2,2, s3,0, s0,4}; rewards +10 (goal), −5 (grey), −1 (others). Standard value iteration produces V* and π*, visualized as tables/arrows. In-place value iteration reaches the same solution, with comparable complexity and potentially fewer effective sweeps.

Problem 4- implements Off-Policy Monte Carlo with Importance Sampling on the 5×5 gridworld. A random behavior policy generates episodes; a greedy target policy is evaluated via weighted returns (γ=0.9). We estimate V(s), induce a policy, and compare against Value Iteration on time, episodes, and complexity.
