---
name: abdiff
description: Use ABDiff on macOS to verify visual changes against reference images. Use when asked to compare screenshots, investigate a visual regression, check a UI fix against a design, localize changed pixels, or validate 3D render silhouettes across camera angles with the abd CLI.
---

# Verify a visual change

1. **Define the expected change.** Identify the approved reference (left), current capture (right), and what must stay unchanged. Use project acceptance criteria. With no baseline, capture the pre-edit state if possible or request a reference. A before/after comparison alone cannot establish that the new design is correct.
2. **Check the tool.** Run `command -v abd` and `abd version`. These recipes require ABDiff CLI 1.3.6 or later on macOS. If missing or stale, explain how to choose File → Install CLI… in ABDiff and verify the copy on PATH. Do not silently substitute a different metric.
3. **Choose a recipe.** Read the relevant file before running the comparison.
   - [UI changes and visual regressions](references/visual-regression.md) for controlled screenshots, intended edits and verification after a fix.
   - [Image comparisons](references/image-comparison.md) for a pair of existing files, pixel budgets, regions and areas.
   - [3D renders](references/3d-render-validation.md) for transparent silhouettes and multiple views.
4. **Compare locally.** Keep inputs intact. Use a fresh private output directory per round, outside the input folders. Treat screenshots, crops and paths as potentially sensitive. Inspect JSON first, then the most relevant crop or sheet. Never upload captures or commit artifacts without authorization.
5. **Act within scope.** If asked to fix a discrepancy, edit the source or model and recapture with the same settings. Keep the approved baseline, area and limits fixed. Stop on success, lack of progress or the agreed iteration limit. Default to two correction attempts. For a review, report findings without changing the product.

## Interpret the result

Capture the exit code even in shells with `set -e`. Exit `0` means all enabled checks passed. Exit `1` is a comparison result. Check for invalid silhouettes before drawing conclusions. Exit `2` means a size mismatch, `3` a processing or I/O failure and `64` invalid invocation or batch inputs. Treat other unexpected exits as failures to verify. Never hide an error with `|| true`.

Report the compared inputs, metric and limits, observed values, affected locations, and any unverified states. Separate expected changes from regressions. Link the smallest useful local artifact. If you made a fix, give both measurements. A matching image says nothing about whether a control works.
