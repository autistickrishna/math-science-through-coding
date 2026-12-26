---
title: "Complex Plane Rotation"
type: bridge
domain: [math]
framing: static
idea_card: "[[Idea-Box/complex-plane-rotation]]"
archive_file: "archive.html"
---

# Bridge — Complex Plane Rotation

**Backlinks:** [[Idea-Box/complex-plane-rotation|Idea Card]] · `archive.html` · [[Experiments/complex-plane-rotation/insights.md|Insights]] · [[00-Home-Hub|Home Hub]]

## 1. Math → Code Structure
- **Framing:** Static (`Input → Transformation → Output / Invariant`)
- **Pure kernel:** `coreMath(z1, z2) -> { re, im }`

## 2. Reusable Pattern
Separate **algebraic kernel** (Cartesian `{re, im}` multiplication) from **polar UI controls** (`r, θ`) so the code proves algebra and geometry agree.

## 3. Where Else to Reuse
- Fourier epicycles, AC phasors, wave interference, and 2D/3D rotations (quaternions).
