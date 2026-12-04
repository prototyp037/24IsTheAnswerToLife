# Math Notes — Latest Worksheet

**Live website:** https://prototyp037.github.io/24IsTheAnswerToLife/

This is a static, **dark-themed**, narrow-screen-friendly site with all problems from the **latest uploaded worksheet only**, in a single vertical column. Equations are rendered with MathJax 4.

## Current worksheet: vector calculus

The current uploaded sheet includes three questions:

1. **Name the theorems**
   - Fundamental theorem for 3D regions → **Divergence Theorem** (Gauss's Theorem).
   - Flux of curl equals boundary circulation → **Stokes' Theorem**.
2. **Downward flux** through \(z=x^2+2y^2\) with \(0\le x\le 2,\ 0\le y\le 1\), for the field \(\mathbf G=(x,y,-z)\): **\(12\)**.
3. **Zero circulation** of \(\mathbf F=(x^2-yz,\ y^2-xz,\ z^2-xy)\) around a closed path. The field is conservative with potential

   $$
   f(x,y,z)=\frac{x^3+y^3+z^3}{3}-xyz,
   $$

   so the closed-curve integral is **\(0\)**.

The photograph cuts off part of the parametric curve in Question 3. The proof uses the fact that the curve is closed, not any missing parametrization.

## Website update policy

When the next worksheet photo arrives:

- **Replace the existing worksheet entirely** rather than appending or keeping older questions.
- Put every problem and its worked solution in its own vertically stacked HTML section.
- Keep the **same URL** and the dark theme.
- There should be **no horizontal page scrolling**. MathJax 4 is configured for automatic equation line breaking. Break very wide formulas into shorter individual displays where necessary instead of forcing the page to scroll sideways.
- Keep the content usable on small rectangular screens. Avoid tabs, wide grids, and carousels.
- Do not publish names, IDs, or any other personal data from images.

## Source and hosting

- [index.html](index.html): complete single-page site
- [.nojekyll](.nojekyll): disables Jekyll
- Hosting: GitHub Pages, main branch, repository root
- Math rendering: MathJax 4 tex-chtml.js
- [GitHub Pages settings](https://github.com/prototyp037/24IsTheAnswerToLife/settings/pages)

The repository is public, so old worksheets may still be visible in previous commits even though they no longer appear on the current website.
