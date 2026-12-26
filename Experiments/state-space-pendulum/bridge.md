---
title: "State-Space Pendulum"
type: bridge
domain: [math, physics]
framing: dynamic
idea_card: "[[Idea-Box/state-space-pendulum]]"
archive_file: "archive.html"
---

# Bridge — State-Space Pendulum

**Backlinks:** [[Idea-Box/state-space-pendulum|Idea Card]] · `archive.html` · [[Experiments/state-space-pendulum/insights.md|Insights]] · [[00-Home-Hub|Home Hub]]

## 1. Math → Code Structure
- **Framing:** Dynamic (`State → Rule → Constraint`)
- **Pure kernel:** `coreMath(state, params, dt) -> nextState`

## 2. Reusable Pattern
Represent any second-order differential equation as a first-order state update `{ position, velocity } -> { nextPosition, nextVelocity }`, and plot time series **side-by-side** with phase space.

## 3. Where Else to Reuse
- Springs, orbits, predator-prey systems, RLC circuits, and chaotic attractors.
