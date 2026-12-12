# Chapter 21 — Manipulators

## Overview

In HVE, an object selected in the 3-D Editor is positioned and sized with one of seven Open Inventor manipulators — Direct, Trackball, HandleBox, Jack, Centerball, TransformBox and TabBox — chosen from the 3-D Edit menu.

!!! note "HVE Studio"
    HVE Studio has no manipulator menu. It has **one gizmo**, used in the **Event editor (F5)** to place a vehicle's starting position (and the measured scene positions drawn as ghosts), plus Blender-style keyboard operators: **G** to move and **R** to rotate, and, in the Environment and Vehicle editors, **S** to scale (see the notes at the end of [HVE Manipulators](#hve-manipulators)). The camera has its own controls (see [Chapter 19](19-using-3d-editor.md#navigating-the-3-d-view) and [Cameras](#cameras) below).

    The gizmo is available while the event's inputs are editable, which includes while a run's results are on screen: moving a vehicle then marks the results out of date until the event is run again. It is unavailable while a run is in progress, and, with **Lock inputs while results are shown** on in **Options › Preferences**, until **Reset** on the playback bar.

## The Vehicle Gizmo

Click a vehicle in the 3-D view of the Event editor. The vehicle is selected and the gizmo is drawn on it:

- **Forward arrow** — drag to slide the vehicle along its own x axis (forward/back).
- **Lateral arrow** — drag to slide it along its own y axis (right/left).
- **Ring** — drag around the ring to change the heading. It lies flat and is blue, the color of the vertical axis it turns about.
- **Z-lift knob, pitch ring and roll ring** — only for a 3-D calculation method with **Auto Position** turned off for that vehicle. Drag the Z-lift knob above the roof up or down to raise or lower the vehicle (never below the ground). The **pitch ring** (green) stands along the vehicle and the **roll ring** (red) across it, both the heading ring's size and centered on the body; drag around either one to change the pitch or roll (limited to ±90°), as you drag the heading ring. Seen exactly edge-on, a ring follows an up or down drag instead.

A click on the body only selects it; a left drag that does not start on a handle orbits the view. A handle takes a click only on its drawn line — within about 10 pixels of an arrow or ring, or 20 of an arrow's tip, at the default **Gizmo line width** (Options › Preferences › Mouse, which widens the lines and this band together) — so a click on another vehicle selects that vehicle even where the selected one's arrow or ring lies across it (since December 7, 2026; the heading ring used to take any click within a wide band around the vehicle). The middle mouse button never moves a vehicle — it always moves the view.

Hold **Ctrl** while dragging to snap: 0.5 m steps for position (1 ft when Preferences shows imperial units), 0.25 m for Z lift (6 in), 15° for heading and 5° for pitch and roll.

After a run the vehicle plays along its path, and its start position is drawn only as a ghost. **Click the vehicle where it is drawn and the gizmo appears at its start position**, with the start outline, even when **Scene Ghosts** is **None** (since December 12, 2026; until then, with Scene Ghosts off, a click on the car selected nothing and the start could only be typed in or dragged after **Reset**). Drag the gizmo to move where the run starts. With Scene Ghosts off, only the selected vehicle's start outline is drawn, and it goes away when you click empty space. Running an event clears the selection (since December 4, 2026), so a vehicle or ghost selected before the run is no longer outlined at its start position while the vehicle drives away; click the vehicle or its start ghost to select it again. With **Lock inputs while results are shown** in **Options › Preferences** on, the start stays locked until **Reset** on the playback bar, and the line at the bottom of the view says so. The start ghost is labeled **Start** in the view ("drag to move where the run starts"): moving it changes the run's input, so with results on screen they are out of date, and undoing the move offers to clear them (until December 7, 2026 it was labeled Target 3, the name of a target, which no run reads).

A **scene ghost** (a measured position such as Impact or Rest, drawn when **View › Scene Display › Scene Ghosts** is on) can be clicked and moved the same way. A ghost under its own vehicle is behind the body, so the first click takes the vehicle; **click the same spot again** to take the ghost (and again to go back to the vehicle). The gizmo moves a ghost's x, y and heading only, so a ghost has no Z, pitch or roll knobs; a position's Z height, roll and pitch are entered in its node of the vehicle's **Named Positions** list in Event Information.

The fields of **Event › Position / Velocity** and the **Vehicle Initial Conditions** section of Event Information show the same values and change with the gizmo.

## The Human Gizmo

Click a human in the 3-D view of the Event editor. The whole body is selected, and its gizmo is drawn at the pelvis. An occupant sits behind the car's own surface, so the first click there selects the **car**; click again on the same spot and the occupant is selected. (With **View › Scene Display › Humans Through Bodywork** on, the occupant is drawn over the car and the first click takes it.) While the pointer is over a human, a label beside it says what a click there selects:

- **Red arrow** — drag to slide the body along the scene's X axis (forward).
- **Green arrow** — drag to slide it along the scene's Y axis (right).
- **Square** between the arrows — drag to slide it in both at once.
- **Yellow ring** — drag around it to turn the body about the vertical.

Once a body is selected, a **click** on it selects the part under the pointer, and a click on another of its parts selects that one; the label beside the pointer names the part a click would take, and the selected part's name is drawn beside it in the view. A click on the pelvis selects the whole body again, which the pelvis stands for, as in HVE: with the pelvis the body is positioned, with any other part that part is posed. **Esc** steps back up: from a part to the whole body, and from the whole body to nothing (the car clicked before it is the selection again). **Tab** also steps through the body's parts (Abdomen, Chest, Neck, Head, the legs and the arms; **Shift+Tab** goes back), and **Ctrl+click** picks a part of a body that is not selected yet. A part's gizmo is **three rings** on it, red, green and blue, about the part's own axes: drag around one to turn the part about its joint, and every part below it follows (turning the upper arm swings the lower arm with it). A press on a ring turns the part; the gizmo comes first. A click on another human, on the car away from the selected body, or on empty space selects that as usual. The line at the top of the view names the selected part too.

Two quick clicks on the same spot that reach an occupant are two selections, not a double-click: the view does not go Home.

A drag on a handle is the same move or turn as **G** and **R** below, with its axis locked: hold **Ctrl** to snap a turn to 5°, press **Esc** or right-click during the drag to put the body back, and the release keeps it, as one undo step. The gizmo is not offered while results are on screen (**Reset** the run to edit the start).

The key is the **Edit Mode** key (Options › Preferences › Keymap): Tab unless it has been rebound, which the Event editor has no other use for.

## Keyboard Operators (G and R)

With the mouse pointer over the 3-D view of the Event editor, press:

- **G** or **M** — move (grab) the selected vehicle; it follows the mouse over the ground.
- **R** — rotate it about its CG.

**M** is the same key as **G** wherever G moves something in the 3-D view -- a
vehicle, a vehicle's mesh or lamps, a site, a surface, faces or a site light --
for those used to HVE's **M** for move (Ctrl+M is still Event › Damage Profiles).

G and R work on the active vehicle even before it has been clicked, and on a selected ghost. While the operation runs, a line at the top of the view states what is armed (for example *Move: global X*), and:

| Key | Effect |
|---|---|
| X, Y | Lock the move to the global X or Y axis; press the same key again for the vehicle's **local** axis, a third time to release the lock |
| Z | Vertical (only meaningful for a vehicle that can leave the ground) |
| digits, `.` | Type an exact distance or angle — **G X 50** moves exactly 50 along X, **R 30** turns exactly 30°. Once a number is typed the mouse is ignored. A typed distance needs an X or Y axis lock; without one, G keeps following the mouse |
| `-` | Flip the sign of the typed number |
| Backspace | Delete the last typed character |
| Ctrl (held) | Snap: 0.5 m steps (1 ft in imperial) or 15° |
| Enter or left click | Apply |
| Esc or right click | Cancel and return the vehicle to where it was |

!!! note "HVE Studio"
    A typed distance is in **meters** whatever unit system is set in Preferences (the readout says *m*); a typed angle is in degrees.

## HVE Manipulators

The seven HVE manipulators and their HVE Studio counterparts:

| HVE manipulator | Purpose in HVE | HVE Studio |
|---|---|---|
| Direct | Drag the object in the plane of the screen | **G** (the vehicle follows the mouse over the ground) |
| Trackball | Free rotation about the object's center | **R** (heading); pitch and roll rings for 3-D methods |
| HandleBox | Translate and scale with box handles | Arrows for translation; a vehicle's start position is never scaled. **S** scales a site, a site surface or a vehicle's mesh |
| Jack | Translate along and rotate about each axis | Arrows and ring; **G**/**R** with **X**/**Y**/**Z** |
| Centerball | Rotate about each axis, move the center | Heading, pitch and roll rings; the rotation center is always the CG |
| TransformBox | Translate, rotate and scale | **G**, **R** and **S** on a site, a site surface or a vehicle's mesh |
| TabBox | Scale by tabs on the faces | Not available |

!!! note "HVE Studio"
    In the Environment Editor, **G**, **R** and **S** move, turn and scale the whole **site**, or the selected **surface**, with the same axis keys and typed numbers (with **S**, **X**, **Y** or **Z** scales that axis alone, a typed number is the factor, and **Ctrl** steps by 0.1); the Environment panel's **Site Placement** fields and the selected surface's **Placement** fields, including **Scale (x, y, z)**, hold the numbers. The solver drives on the moved ground. A surface turns and scales about its own center and the site about the middle of its box. Several surfaces selected together (Ctrl or Shift in the Outliner, a click on a layer's row, or Shift-clicks in the 3-D view) move, turn and scale as one about their common center; the move is refused if any of them moves only with the whole site. On a site taken from an HVE case the road moves only with the whole site; its scenery moves on its own.

!!! note "HVE Studio"
    In the **Vehicle Editor**, **G**, **R** and **S** move, rotate and scale the vehicle's **mesh** (its picture and the body DyMESH collides). **G** moves it (**X** or **Y** locks an axis, **Z** lifts it), **R** turns it about the vertical (with **X** or **Y**, rolls or pitches it as the mouse moves up or down), and **S** scales it (**X**, **Y** or **Z**: one axis). A typed number is exact (meters, degrees or a factor), **Enter** or a left click keeps it, and **Esc** or a right click puts it back. They edit the same **Translate**, **Rotate** and **Scale** rows as the Vehicle Mesh window (File & Placement tab), as one undo step, and are refused while results are on screen. With a display mesh set, they move the display mesh and the collision mesh stays.

## Cameras

!!! tip "New in HVE Studio"
    **Tools › Cameras…** (also a right-click on the **Camera** button under the view cube, or **Camera Properties…** on the view's right-click menu) has two tabs:

    - **Viewport View** — the live camera: **Orbit** or **Free (Euler)** control; view presets **Top**, **Front**, **Rear**, **Left**, **Right**, **Persp**; azimuth, elevation, distance and target point (orbit) or eye position and pitch/yaw/roll (free); **Perspective** or **Orthographic** projection with focal length or field of view; **Reset Camera**.
    - **Saved Cameras** — the case's named cameras (up to 16). **Add** captures the current view as a new camera; **Delete** and **Rename** act on the selected one; **Select** looks through it (only the selected camera drives the view); **Copy Viewport View** puts the current view into it. Both sit at the top of the tab with the keyframe controls. Re-framing a selected camera in the view makes it *Current*, with **Save as New**, **Overwrite** and **Revert**.

    A saved camera is set up as a Blender camera is, with two independent settings:

    - **Position** — **Carried by** nothing (placed in the scene, at its **Eye**) or a vehicle, at an **Offset** from its CG; **Inherit** says how much of the vehicle's motion it takes (position only — a tracking shot; position and heading — a chase shot; or position, heading, pitch and roll — bolted on).
    - **Aim** — **Points at** its own direction (**Heading** and **Tilt**), a vehicle (an **Aim** offset from its CG, so a camera can look ahead of a vehicle rather than at its CG; **Look ahead** and **Aim at the vehicle** set it), or a fixed point (the **Center**, HVE's Picture Center).

    Cameras on vehicles follow the solved trajectory during playback, or the start layout before a run. **Roll** turns the picture. The **Lens** (perspective/orthographic, millimeters or field of view, shift), **Camera** (sensor fit and size) and **Viewport Display** (show the camera, its name and its clip limits in the view) sections complete the camera.

### Keyframed cameras

A saved camera can be animated over the playback time:

1. Activate the camera and set the playback time (the **Time** field in the **Keyframes** section, or the playback bar).
2. Frame the view and press **Insert Key (I)** — or press **I** with the pointer over the view.
3. Move to another time, re-frame, and key again.

Each key is listed with its time (click to go to it) and an interpolation to the next key: Linear, Constant, Ease, Sine, Quadratic, Cubic, Quartic, Quintic, Exponential, Circular, Back or Bounce, with an easing (Automatic, Ease In, Ease Out, Ease In and Out) for the curved ones. Extrapolation (before the first key and after the last) and Cycles (Off, Repeat, Repeat with Offset, Repeat Mirrored) apply to the whole camera. **Delete Key** removes the key at the current time and **Clear Keys** removes all of them; the arrow buttons step to the previous and next key. **View › Dope Sheet** edits the keys on a timeline.

> **NOTE:** If the view of a keyed camera is re-framed and not keyed, moving the playback time drops the change.

Cameras are display only — no engine reads them. They are carried into the glTF export and the Blender live link ([Chapter 27](../09-video-output/27-video-interface.md)).

![Figure 21-1](../images/hvn-08-cameras.png)
*Figure 21-1 — Tools › Cameras, Saved Cameras tab, for a camera mounted on one vehicle and aimed at another (from a test case). The Keyframes section and the Activate and Capture Current View buttons are further down the window.*

---
*Converted and updated from the legacy HVE User's Manual (Seventh Edition, Jan 2006), Chapter 21; adapted for HVE Studio.*

<!-- NAV -->

---

← Previous: [Chapter 20 — 3-D Editor Object Tools](20-object-tools.md)  |  [Index](README.md)  |  Next: [Chapter 23 — Basic 3-D Editor Tutorial](23-tutorial.md) →

<!-- /NAV -->
