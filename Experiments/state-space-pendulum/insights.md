---
title: "State-Space Pendulum"
type: insights
domain: [math, physics]
framing: dynamic
idea_card: "[[Idea-Box/state-space-pendulum]]"
archive_file: "archive.html"
---

# Insights — State-Space Pendulum

**Backlinks:** [[Idea-Box/state-space-pendulum|Idea Card]] · `archive.html` · [[Experiments/state-space-pendulum/bridge.md|Bridge]] · [[00-Home-Hub|Home Hub]]

## 1. What Was I Trying to Understand?
Using the **Pause Button Test**: why knowing only position `θ` isn't enough to predict the next instant—you need both `(θ, ω)`.

## 2. Invariants & Edge Cases to Explore
- **Zero damping (`damping = 0`):** Phase-space trajectory forms a closed loop (energy conserved).
- **Positive damping:** Spirals inward to the resting attractor `(0, 0)`.
- **Impulse trigger:** Same `θ`, different `ω` produces an entirely different future curve.

## 3. Graduation Check (Staged Ownership)
- [ ] Read `coreMath(state, params, dt)` inside `archive.html`
- [ ] Compare explicit Euler vs. semi-implicit Euler when `damping = 0`
- [ ] Notice the plumbing-vs-math gray zone (numerical energy drift!)
