---
title: "2×2 Matrix Grid Warp"
type: bridge
domain: [math]
framing: static
idea_card: "[[Idea-Box/2x2-matrix-grid-warp]]"
archive_file: "archive.html"
---

# Bridge — 2×2 Matrix Grid Warp

**Backlinks:** [[Idea-Box/2x2-matrix-grid-warp|Idea Card]] · `archive.html` · [[Experiments/2x2-matrix-grid-warp/insights.md|Insights]] · [[00-Home-Hub|Home Hub]]

## 1. Math → Code Structure
- **Framing:** Static (`Input → Transformation → Output / Invariant`)
- **Pure kernel:** `coreMath(point, matrix) -> { x, y, det }`

## 2. Reusable Pattern
Any 2D linear transformation can be visualized by applying the same pure `coreMath(p, params)` function to (a) a background grid, (b) a unit square polygon, and (c) draggable basis arrows.

## 3. Where Else to Reuse
- Camera / graphics transforms, eigenvectors, Jacobians of nonlinear maps, and stress/strain tensors.
