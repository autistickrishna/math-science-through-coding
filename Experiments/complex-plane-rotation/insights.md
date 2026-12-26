---
title: "Complex Plane Rotation"
type: insights
domain: [math]
framing: static
idea_card: "[[Idea-Box/complex-plane-rotation]]"
archive_file: "archive.html"
---

# Insights — Complex Plane Rotation

**Backlinks:** [[Idea-Box/complex-plane-rotation|Idea Card]] · `archive.html` · [[Experiments/complex-plane-rotation/bridge.md|Bridge]] · [[00-Home-Hub|Home Hub]]

## 1. What Was I Trying to Understand?
Why multiplying by `i` performs a `90°` counterclockwise rotation—and why `i² = -1` is geometrically two quarter-turns.

## 2. Invariants & Edge Cases to Explore
- **Unit circle invariance:** If `|z₂| = 1`, multiplying rotates `z₁` without changing its length.
- **Repeated `× i`:** Cycles `1 → i → -1 → -i → 1` every 4 turns.
- **Length scales multiplicatively:** `|z₁ · z₂| = |z₁| · |z₂|`.

## 3. Graduation Check (Staged Ownership)
- [ ] Read `coreMath(z1, z2)` inside `archive.html`
- [ ] Add a `z₁ / z₂` division view or plot `z^n` powers
- [ ] Summarize polar vs. rectangular multiplication on paper
