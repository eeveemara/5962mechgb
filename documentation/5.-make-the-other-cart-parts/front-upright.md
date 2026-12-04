---
description: A tube with pivot and lock holes, then its mirrored twin.
icon: ruler-vertical
---

# Front upright

**Start here:** [FRCDesign: First Tubes](https://frcdesign.org/learning-course/stage1/1a/section1-exercise1/) · [Part Mirror example](https://frcdesign.org/learning-course/stage1/1c/exercise1/#part-studio-instructions).

**First:** [Set up shared variables](../4.-make-the-front-crossmember.md#shared-dimensions).

* `02 - Uprights` → Top plane → centered rectangle, `#tubeWidth × #tubeDepth`.
* **Extrude New:** `#uprightHeight` → **Tube Converter:** `#wall`, Hole Pattern off.
* Broad face → two **0.39-in** circles → **Remove Through all**, both walls.

<table><thead><tr><th width="150">Hole</th><th width="180" align="right">Height from bottom</th><th width="230" align="right">From right edge in picture</th></tr></thead><tbody><tr><td>Pivot</td><td align="right">0.6 in</td><td align="right">0.4 in</td></tr><tr><td>Upright lock</td><td align="right">3.1 in</td><td align="right">1.0 in, centered</td></tr></tbody></table>

* Remaining holes and end details: copy them from the cart reference model if you can open it. For practice, the two holes in the table are enough.
* Name: `POST-FRONT-R`; **Mirror > Part > New** across a broad face → `POST-FRONT-L`.
* Check: both lower pivots toward cart interior; one-sided holes on the correct faces.
* Try: change `#uprightHeight` to 14 in. The pivot and lock holes should stay 0.6 and 3.1 in from the bottom. If they move, you dimensioned them from the wrong end. Set it back to 12.95 in when you are done.

![Finished front upright](../.gitbook/assets/assetslesson-front-post.jpg)
