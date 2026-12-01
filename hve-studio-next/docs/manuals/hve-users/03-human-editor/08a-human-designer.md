# Chapter 8a — Human Designer

The Human Designer is the Vehicle Designer's frame turned on a human: a stage
bar (along the bottom; **Bar position** moves it to the top, left or right), a
**Key figures** strip on the left that remembers what each number was, the
Human editor's own dialogs hosted on the stage that asks their question, and a
**Guidance** panel under Key figures whose rows name the fix and the stage that
owns it. It is the Human editor's panel: switching to the Human editor (F2)
opens it, and **Human › Human Designer...** opens it too.

Like the other designers it is an ordinary docked window, on the left with the
3-D view beside it, where the body is drawn. The **Key figures** and **Guidance** are one summary row at the top of the stage, as in the Vehicle Designer: a button for each (Guidance reads how many items there are to fix and to consider), and while Guidance is closed the first item to fix on one line with its **Go to** button. Where they go is yours to choose: **Bar position** (on the stage line) also has **Key figures and Guidance** › **Automatic (beside when wide)**, **Beside the stage** (always the column) or **Above the stage, folded (default)** (always the summary row, closed until you open it; the default since 2026-11-09, so they stay at the top however wide the designer is). One choice for all four designers, kept between sessions. **Standard** | **Extended**, beside **Bar position**, chooses how many stages the bar offers: Extended (the default) shows them all, Standard the ones most analyses change, keeping the stage on screen and any stage with something to fix (see the Vehicle Designer, *Standard and Extended*, for each designer's stages). A dialog on a stage is the same
dialog drawn in the stage instead of its own window, so a field has one editor.
Body Segments, Joint Properties, Body Pose and Injury Tolerances used to open as
four separate windows over the view; they are stages now.

The human the designer edits is the one selected in the Humans panel (the Human
stage). A click on a body in the 3-D view also selects it.

## The stages

What a stage covers is a tooltip on its title band (the colored bar naming it): hover over the band to read it.

1. **Human**: the **Humans** panel: **Add Human**, **Delete**, the list of the
   case's humans, and the selected one's Identity and Size (GEBOD): subject
   type, age group and the size on a basis, percentiles or a stated weight and
   height. Changing the size rebuilds the body.
2. **Body Segments**: the 15 segments' mass, inertia, color, contact ellipsoids
   and joint locations. A click on a body part in the 3-D view selects that
   segment here.
3. **Joint Properties**: the 14 joints' stops, stiffness and damping. A click
   on a body part in the 3-D view shows the joint above it (the pelvis shows the
   lumbar joint), and choosing a joint selects its body part in the view.
4. **Body Pose**: the body's posture and initial velocity in the **active**
   event. HVE states a pose per event, so the same human can sit differently
   in each; the Events stage makes another of its events active.

   **Turning a body part in the 3-D view.** Click the part, then press **R**,
   as in Blender: moving the mouse sideways turns it about the view axis, half
   a degree a pixel. **X**, **Y** or **Z** lock the turn to the body's axis
   (forward, right, down); the same key again turns it about the part's own
   axis, and a third time goes back to the view axis. Type a number for an exact
   angle in degrees (**-** makes it negative, Backspace edits it); hold **Ctrl**
   to snap to 5°. **Enter** or a click keeps the turn, **Esc** or a right click
   puts the body back. The part turns about the joint that carries it, so
   everything below it follows (turning the upper leg carries the lower leg and
   the foot), and the pelvis turns the whole body. The angles written are the
   Body Pose stage's own, relative to the parent segment, and posing is switched
   on if it was off. The human must be in the active event. Posing with that
   event's results on screen marks them out of date (with **Lock inputs while
   results are shown** on in **Options › Preferences**, the pose is locked
   instead); the 3-D view says so if R cannot start.

   The same works in the **Event** editor's 3-D view: click a body part of a
   human in the scene, which selects that human (the line at the top of the
   view names the part), then press **R**. Dragging the body still moves the
   whole human, and with a human selected **G** and **R** no longer act on the
   selected vehicle. A part cannot be moved on its own: it hangs from its joint,
   so it is turned; move the whole body by dragging it.
5. **Injury Tolerances**: the limits EDHIS tests the run's head, chest, knee
   and belt loads against.
6. **Events**: every event that lists the human, its calculation method, what
   the human is there (a pedestrian, or seated in a vehicle) and whether the
   event poses it. **Make active** makes that event the active one, whose pose
   the Body Pose stage edits. Which vehicle a human rides in, where it sits and
   its restraint are the event's, edited in the Event editor (F5).
7. **Summary**: the spec sheet (every key figure, what it was and the change),
   **Set as baseline**, **Copy spec sheet**, and the guidance.

## Key figures

Stated mass, Segment mass sum, Segments with mass, Contact ellipsoids, Events
listing it and Events posing it. A mass is shown in kg, or as its weight in lb
in US units. In parentheses, what each was when the stage was opened, or at
**Set as baseline**; a changed value is yellow.

## Guidance

| Grade | Stage | Rule |
|-------|-------|------|
| Note | Human | The case has no human. |
| Fix | Human | The human has no body (no segment data). |
| Consider | Body Segments | The stated mass differs from the 15 segment masses' sum by more than 1%. The engines take the segments' masses. |
| Fix | Body Segments | A segment carries mass and a rotational inertia of zero or less about some axis. |
| Note | Events | The case has events and none lists the human. |
| Note | Events | The human is in some event but not the active one, whose pose the Body Pose stage edits. |

Each row's **Go to** button opens the stage that owns the input (a row about the stage already open has none).

<!-- NAV -->

---

← Previous: [Chapter 8 — Creating and Editing Humans](08-creating-editing-humans.md)  |  [Index](README.md)  |  Next: [Chapter 9 — Human Model Definition](09-human-model-definition.md) →

<!-- /NAV -->
