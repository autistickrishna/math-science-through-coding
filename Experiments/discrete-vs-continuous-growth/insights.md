---
title: "Discrete vs. Continuous Growth"
type: insights
domain: [math]
framing: dynamic
idea_card: "[[Idea-Box/discrete-vs-continuous-growth]]"
archive_file: "archive.html"
---

# Insights — Discrete vs. Continuous Growth

**Backlinks:** [[Idea-Box/discrete-vs-continuous-growth|Idea Card]] · `archive.html` · [[Experiments/discrete-vs-continuous-growth/bridge.md|Bridge]] · [[00-Home-Hub|Home Hub]]

## 1. What Was I Trying to Understand?
Why compounding faster and faster (`n → ∞`) converges to a finite ceiling `e^r` instead of blowing up to infinity.

## 2. Invariants & Edge Cases to Explore
- **At `r = 1`:** `n = 1` gives `2.0000`, `n = 12` gives `2.6130`, `n = 365` gives `2.7146` → approaching `e ≈ 2.7183`.
- **Gap shrinks monotonically** as `n` increases.

## 3. Graduation Check (Staged Ownership)
- [ ] Read `coreMath(t, params)` inside `archive.html`
- [ ] Add a `n = 10000` edge case or negative rate `r < 0` (decay)
- [ ] Explain in one sentence why smaller slices stop adding huge gains
