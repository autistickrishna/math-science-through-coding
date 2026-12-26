---
title: "2×2 Matrix Grid Warp"
type: insights
domain: [math]
framing: static
idea_card: "[[Idea-Box/2x2-matrix-grid-warp]]"
archive_file: "archive.html"
---

# Insights — 2×2 Matrix Grid Warp

**Backlinks:** [[Idea-Box/2x2-matrix-grid-warp|Idea Card]] · `archive.html` · [[Experiments/2x2-matrix-grid-warp/bridge.md|Bridge]] · [[00-Home-Hub|Home Hub]]

## 1. What Was I Trying to Understand?
How a 2×2 matrix transforms the entire 2D plane—and why `|det(A)|` equals the area scaling factor of the unit square.

## 2. Invariants & Edge Cases to Explore
- **Origin fixed:** `(0, 0)` never moves under a linear map.
- **Parallel lines stay parallel:** Grid squares become parallelograms, never curves.
- **Negative `det(A)`:** Space flips inside-out (orientation reversed).
- **Singular collapse (`det(A) = 0`):** Both basis vectors become collinear and the entire 2D plane squashes onto a 1D line.

## 3. Graduation Check (Staged Ownership)
- [ ] Read and understand `coreMath(point, matrix)` inside `archive.html`
- [ ] Add an eigenvalue/eigenvector line or compose two matrices `B(A(x))`
- [ ] Write your own 1-paragraph summary after dragging `det = 0`
