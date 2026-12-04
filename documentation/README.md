---
description: 'A 5962 design course: move the robot, carry the gear, fit in the trailer.'
icon: house
---

# Design a cart that works

![Finished Team 5962 cart](.gitbook/assets/assetslesson-cart-hero.png)

Your challenge: move the robot, carry the gear, and fit everything into the trailer.

Goals, concept heights, costs, and scores below are practice examples. Use your team's measurements before choosing a design.

This is not Onshape button training. FRCDesign already teaches which button to click, and they do it way better than we could, so we don't repeat it. When you need a skill, follow the linked FRCDesign lesson or Onshape help page, then come back. This course is 5962 training: how our team designs, from a SMART goal to requirements with real numbers to a weighted decision matrix, and then using them to build and test a real cart.

```mermaid
flowchart LR
    A["Set a goal"] --> B["List requirements"] --> C["Sketch ideas"] --> D["Choose one"] --> E["CAD, build, test"]
    E -->|Improve| C
    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#172554;
    classDef yellow fill:#FEF3C7,stroke:#B45309,color:#78350F;
    classDef green fill:#DCFCE7,stroke:#15803D,color:#14532D;
    class A,B blue;
    class C,D yellow;
    class E green;
```

## Before you start

* **Units: inches.** Set the document units to inches. The tubes and hardware on this cart are sold in inches.
* **Install two tools first.** FRCDesign's Tube Converter and part library. Lesson 4 links both.
* **One Variable Studio.** Shared sizes live in `00 - Cart variables`, so one change updates every part that uses them.
* **Sizes come from the parts list.** Lesson 8 has the cart's parts list, with the stock size of every part. Team members can also open the finished cart model linked in Lesson 5.
* **Names matter.** Name every part, feature and mate the way the lessons do. The drawings and parts list in Lessons 7 and 8 read those names.
* **Stuck?** Try the linked lesson or Onshape help page first, then ask an experienced teammate or a coach.

## What you are building

A **portal** is two posts and the tube across their tops (the crown). The cart has a front portal and a rear portal, and both fold in for the trailer.

The cart has 65 different custom parts, but most of them are the same few shapes: a tube, a plate or a bent sheet. These are the main ones. The full list, with every bolt, is in Lesson 8.

<table><thead><tr><th width="144">Part</th><th width="236">Name in CAD</th><th width="217">Made from</th><th width="82">Qty</th><th>Lesson</th></tr></thead><tbody><tr><td>Front crossmember</td><td><code>FRAME-END-FRONT</code></td><td>Rectangle tube, 2 x 1 in, 0.125 in wall</td><td>1</td><td>4</td></tr><tr><td>Front upright</td><td><code>POST-FRONT-R</code>, <code>POST-FRONT-L</code></td><td>Rectangle tube, 2 x 1 in, 0.125 in wall</td><td>1 each</td><td>5</td></tr><tr><td>Rear post</td><td><code>POST-REAR</code></td><td>Square tube, 2 x 2 in, 0.125 in wall</td><td>2</td><td>5</td></tr><tr><td>Crown</td><td><code>FRAME-CROWN-FRONT</code>, <code>FRAME-CROWN-REAR</code></td><td>Rectangle tube, 2 x 1 in, 0.125 in wall</td><td>1 each</td><td>5</td></tr><tr><td>Base rail</td><td><code>BASE-LONG</code>, <code>BASE-OUTER-RAIL</code></td><td>Rectangle tube, 2 x 1 in, 0.125 in wall</td><td>2 each</td><td>5</td></tr><tr><td>Robot rail</td><td><code>ROBOT-RAIL</code></td><td>Square tube, 2 x 2 in, 0.125 in wall</td><td>2</td><td>5</td></tr><tr><td>Robot contact pad</td><td><code>ROBOT-PAD</code></td><td>Neoprene strip, 1/4 x 2 in</td><td>2</td><td>5</td></tr><tr><td>Portal gusset</td><td><code>PORTAL-GUSSET</code></td><td>Plate, 1/8 in</td><td>4</td><td>5</td></tr><tr><td>Push handle</td><td><code>HANDLE-PIPE-UPRIGHT</code>, <code>HANDLE-CROSS-PIPE</code></td><td>Pipe, 1 in schedule 40</td><td>2 and 1</td><td>5</td></tr><tr><td>Branding panel</td><td><code>FRONT-BRANDING-PANEL-26X14</code></td><td>Sheet, 0.080 in, bent</td><td>1</td><td>5</td></tr><tr><td>Caster</td><td><code>CASTER-ASSEMBLY</code></td><td>Bought complete</td><td>4</td><td>6</td></tr></tbody></table>

<table data-view="cards"><thead><tr><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>🎯 1. Set a SMART goal</strong><br>Define what success looks like.</td><td><a href="1.-set-a-smart-goal.md">1.-set-a-smart-goal.md</a></td></tr><tr><td><strong>📏 2. Decide what it must do</strong><br>Set targets you can check.</td><td><a href="2.-decide-what-it-must-do.md">2.-decide-what-it-must-do.md</a></td></tr><tr><td><strong>⚖️ 3. Compare ideas and choose</strong><br>Score ideas. Pick a direction.</td><td><a href="3.-compare-ideas-and-choose.md">3.-compare-ideas-and-choose.md</a></td></tr><tr><td><strong>🧱 4. Make the front crossmember</strong><br>Sketch, dimension, extrude, cut.</td><td><a href="4.-make-the-front-crossmember.md">4.-make-the-front-crossmember.md</a></td></tr><tr><td><strong>🔩 5. Make the other cart parts</strong><br>Tubes, brackets, handles, panels.</td><td><a href="5.-make-the-other-cart-parts/">5.-make-the-other-cart-parts</a></td></tr><tr><td><strong>🛠️ 6. Assemble the cart</strong><br>Mate parts. Check movement.</td><td><a href="6.-assemble-the-cart/">6.-assemble-the-cart</a></td></tr><tr><td><strong>📐 7. Make drawings</strong><br>Add views and dimensions.</td><td><a href="7.-make-drawings.md">7.-make-drawings.md</a></td></tr><tr><td><strong>📋 8. Export the parts list</strong><br>Export the BOM and quantities.</td><td><a href="8.-export-the-parts-list.md">8.-export-the-parts-list.md</a></td></tr><tr><td><strong>✅ 9. Test and improve</strong><br>Check results. Fix what fails.</td><td><a href="9.-test-and-improve.md">9.-test-and-improve.md</a></td></tr></tbody></table>
