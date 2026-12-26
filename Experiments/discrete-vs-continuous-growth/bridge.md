---
title: "Discrete vs. Continuous Growth"
type: bridge
domain: [math]
framing: dynamic
idea_card: "[[Idea-Box/discrete-vs-continuous-growth]]"
archive_file: "archive.html"
---

# Bridge — Discrete vs. Continuous Growth

**Backlinks:** [[Idea-Box/discrete-vs-continuous-growth|Idea Card]] · `archive.html` · [[Experiments/discrete-vs-continuous-growth/insights.md|Insights]] · [[00-Home-Hub|Home Hub]]

## 1. Math → Code Structure
- **Framing:** Dynamic (`State → Rule → Constraint`)
- **Pure kernel:** `coreMath(t, params) -> { discrete, continuous }`

## 2. Reusable Pattern
When teaching a **limit**, compute the discrete approximation and the analytical limit *inside the same `coreMath` return object*, then plot both together with a live `|error|` readout.

## 3. Where Else to Reuse
- Riemann sums → integrals, secant → tangent slope, Taylor polynomials → smooth functions, and random walks → diffusion.
