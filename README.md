## What's This About?

Three increasingly complex gridworld problems that test different aspects of MDP planning:

| # | Problem | Key Challenge | State Space |
|---|---------|--------------|-------------|
| 1 | Differential-drive robot | Orientation matters — robot can't strafe | 400 states |
| 2 | Battery-aware navigation | Finite energy + charging station decisions | 1100 states |
| 3 | Risk-sensitive planning | Hazard zones with catastrophic failure risk | 100 states |

Each problem is solved with **Value Iteration**, **Policy Iteration**, and **Monte Carlo**, then compared on convergence speed, runtime, memory, and policy quality.

---

## Problem Descriptions

### Q1: Differential-Drive Robot

A robot with orientation (East/North/West/South) navigates a 10×10 grid. It can move Forward (stochastic: 80% intended, 10% left slip, 10% right slip) or Turn. Collisions are terminal (-100), goal gives +50.

**The interesting part:** The robot must often *turn first, then advance* — you can't just pathfind in 2D. The slip model means every Forward action near a wall is a gamble.

### Q2: Battery-Aware Navigation

Same grid, but now the robot has battery level `b ∈ {0,...,10}`. Every move drains 1 unit. Three charging stations are scattered across the grid. Battery death = -100.

**The interesting part:** The robot learns *when to recharge* without being told — it develops different recharge thresholds at each station based on distance to goal. A far-from-goal station triggers recharging even at high battery.

### Q3: Risk-Sensitive Navigation

A hazard band across the middle of the grid forces a choice: short risky path (30% catastrophe per step) or long safe detour. We then crank up the danger to 60% and watch the policy shift.

**The interesting part:** Dijkstra would pick the short path. The MDP picks the long path because `E[catastrophe] = 0.30 × (-200) = -60` per step makes the "shortcut" suicidal.

---

## Results at a Glance

### Method Comparison

```
Problem          VI iters   PI iters   MC agree   MC runtime
─────────────────────────────────────────────────────────────
Q1 (orient)         133         10      66.5%      142.2s
Q2 (battery)       1376         16      47.6%        6.6s
Q3 (risk)            23         12      62.5%       17.6s
```

VI and PI always produce identical optimal policies. MC consistently underperforms due to sampling limitations.

### Key Findings

- **Q1:** 133 iterations for VI vs 10 for PI — same policy, different compute tradeoffs
- **Q2 at γ=0.99:** Robot proactively recharges (threshold b≤4 to b≤8 depending on station). At γ=0.7, it only recharges when nearly dead (b≤1)
- **Q3:** 24/96 cells change policy when hazard slip doubles from 30% to 60%. Short path survival drops from 24% to 2.6%
- **Across all:** Model-based methods (VI/PI) are 100-1000× faster and more accurate than model-free MC
