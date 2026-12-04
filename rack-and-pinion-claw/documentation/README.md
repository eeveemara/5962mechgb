---
description: 'A 5962 design course: one servo, one gear, two jaws.'
icon: house
---

# Design a claw that grips

This course walks you through designing a **rack and pinion claw head** in Onshape. One servo turns a gear (the pinion). The gear pushes two toothed bars (the racks) in opposite directions, and each rack carries a flat jaw. So when the gear turns, both jaws close on a foam cube from opposite sides at the same time.

It follows the same steps as the [robot cart course](https://app.gitbook.com/o/58JF9xJGIXLcPxgkijeV/s/1wKwca368iW2jwHozhRo/): **set a goal, list what it must do, compare ideas, then CAD, assemble, draw, list parts, test, and improve.** This is not Onshape button training. FRCDesign already teaches which button to click, and they do it way better than we could, so we don't repeat it. When you need a skill, follow the linked FRCDesign lesson or Onshape help page, then come back. This course is 5962 training: how our team designs, from a SMART goal to requirements with real numbers to a weighted decision matrix, and then using them to build and test a real part.

![The finished rack and pinion head](https://content.gitbook.com/content/ZAUypM5hU0KlV7xDszqN/blobs/MhlCoYqsHMf8gIahgZw2/assets%2Frender_hero.png)

### Where this head came from

You don't need to know any of this to do the course, but it explains the numbers.

FRC Team 5962 perSEVERE runs a short "mini build" every fall. Small student teams each get a few weeks to build a robot for a practice game. In our game, robots move 127 mm (5 inch) foam cubes around to match a picture on a card. One team built a robot with a lifting arm and a claw on the end.

Their first claws swung two arms shut. They opened wide, but they only squeezed about 2 N per jaw, and the jaws only sat flat on the cube at one size, so cubes slipped out. This head was designed to replace just the claw. It bolts onto the end of the same arm with the same two bolts, and it uses the same servo.

That's why a few things in the course are already fixed before we start: the cube size, how wide the claw has to open, and the arm it has to bolt onto. On a different robot, your numbers will be different. The steps are the same.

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

### Before you start

* **Onshape account.** New to Onshape? Do FRCDesign [Stage 1A](https://frcdesign.org/educators-guide/stage1/stage1a/) first, at least [Onshape Fundamentals](https://frcdesign.org/learning-course/stage1/1a/section1-exercise3/) and [Plate Workflow](https://frcdesign.org/learning-course/stage1/1a/section2-exercise1/).
* **Units: millimeters.** The gear sizes are metric, so this whole head is in mm.
* **One origin for every part.** Every Part Studio uses the same origin: the center of the gear, on the bottom face of the channel floor. The jaws close along Y. Up is Z. Because every part is drawn where it sits, each part lands in the right spot when you put the assembly together.
* **Names matter.** Name every sketch, feature, part and mate the way the lessons do. It keeps the feature list readable for whoever opens it next.
* **Stuck?** Try the linked lesson or Onshape help page first, then ask an experienced teammate or a coach.

### Lessons

<table data-column-title-hidden data-view="cards"><thead><tr><th>Lesson</th><th>You make</th><th data-hidden>#</th></tr></thead><tbody><tr><td>🎯 1. <a href="1.-set-a-smart-goal.md">Set a SMART goal</a></td><td>One sentence that says what done looks like</td><td>1</td></tr><tr><td>📏 2. <a href="2.-decide-what-it-must-do.md">Decide what it must do</a></td><td>A requirements table</td><td>2</td></tr><tr><td>⚖️ 3. <a href="3.-compare-ideas-and-choose.md">Compare ideas and choose</a></td><td>A scored decision matrix</td><td>3</td></tr><tr><td>🧱 4. <a href="4.-make-the-rack-channel.md">Make the rack channel</a></td><td>Variables and the first part, the channel</td><td>4</td></tr><tr><td>⚙️ 5. <a href="5.-make-the-other-parts.md">Make the other parts</a></td><td>Pinion, racks, jaws, top plate, horn and arm</td><td>5</td></tr><tr><td>🧩 6. <a href="6.-assemble-the-head.md">Assemble the head</a></td><td>Mates and gear relations, so it moves</td><td>6</td></tr><tr><td>📐 7. <a href="7.-make-drawings.md">Make drawings</a></td><td>A dimensioned drawing of the channel</td><td>7</td></tr><tr><td>📋 8. <a href="8.-export-the-parts-list.md">Export the parts list</a></td><td>The BOM with printed and bought parts</td><td>8</td></tr><tr><td>🧪 9. <a href="9.-test-and-improve.md">Test and improve</a></td><td>A test, what broke, and what to change</td><td>9</td></tr></tbody></table>

### What you are building

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FZAUypM5hU0KlV7xDszqN%2Fuploads%2FPvHjP1MiLuppwjvpMZRx%2Frack_pinion_head_animation.mp4?alt=media&token=10d0ead9-af62-4988-b124-721bf76606f9" %}
Watch the gear: one servo turn closes both jaws the same amount, then they grip the cube flat.
{% endembed %}

<figure><img src=".gitbook/assets/assetsrender_inside.png" alt=""><figcaption><p>Inside: one gear pushes both racks at once</p></figcaption></figure>

<figure><img src=".gitbook/assets/assetsrender_exploded.png" alt=""><figcaption><p>Exploded: servo, top plate, horn, gear, racks, channel and jaws</p></figcaption></figure>

<figure><img src=".gitbook/assets/assetsrender_grip.png" alt=""><figcaption><p>Gripping a 127 mm foam cube</p></figcaption></figure>

### Parts in this head

Every part gets a short part number so the drawings and the parts list match up. R1 to R5 are the rack head parts (R for rack). The arm already had a part number, P05, from the robot it came off, so we kept it.

<table><thead><tr><th width="132.41796875">Part number</th><th width="193.234375">Name</th><th width="71.7578125">Qty</th><th>What it does</th></tr></thead><tbody><tr><td>R1</td><td>Rack top plate</td><td>1</td><td>Holds the servo. Its tongue bolts into the arm.</td></tr><tr><td>R2</td><td>Rack channel</td><td>1</td><td>Floor, two walls, and the post the gear turns on. The racks slide in its floor slots.</td></tr><tr><td>R3</td><td>Pinion</td><td>1</td><td>The gear. 20 teeth, module 1.5. The servo horn screws on top.</td></tr><tr><td>R4</td><td>Rack</td><td>2</td><td>Toothed bar with 11 teeth. Each one carries a jaw.</td></tr><tr><td>R5</td><td>Rack jaw</td><td>2</td><td>A flat arm under the floor and a 70 mm blade that touches the cube.</td></tr><tr><td>P05</td><td>Arm</td><td>1</td><td>The arm the head hangs from (simplified). The head's tongue bolts between its two cheeks. You draw it in lesson 5.</td></tr><tr><td>R-O24</td><td>Servo horn</td><td>1</td><td>The round disc that comes with the servo. Screws onto the gear. R-O24 is Hitec's part number for it.</td></tr><tr><td>(bought)</td><td>Hitec HS-322HD servo</td><td>1</td><td>A standard size hobby servo. You insert Hitec's public CAD in lesson 6. Turns the horn and gear.</td></tr></tbody></table>

Colors in the screenshots: dark grey for the body and jaws, yellow for the gear parts (pinion and racks), light grey for the arm.
