# Position/Velocity Dialog Box

HVE's Position/Velocity dialog assigned positions and velocities to each human
and vehicle at up to eight named path locations. In HVE Studio that information is
split between a small **Position / Velocity** dialog for the starting state, the
initial-conditions section of the [Event Information](EventInfo.md) panel, and
the **Named Positions** list in the same section.

## The Position / Velocity dialog

Open it from **Event › Position / Velocity...**, or click a vehicle in the Event
editor's 3-D view: as HVE's *Set Position/Velocity* does, the click opens the same
fields for that vehicle in a panel beside the vehicle, on the side of the view with more
room (so the vehicle and its move handles stay clear; in a narrow view the panel reaches over
the neighboring panel rather than cover the vehicle), which closes when you click elsewhere
(as the Vehicle editor's handle panels do) -- and a click elsewhere in the 3-D view also
acts, so clicking the next vehicle closes this panel and opens that vehicle's;
**Open as a window** at its foot opens this
dialog instead. Turn the panel off with **Show these when a vehicle is clicked in the
Event editor** at the bottom of either. An edit made while the event's results are on
screen marks them out of date. With **Lock inputs while results are shown** on in
**Options › Preferences**, the panel does not open while results are on screen;
**Event › Position / Velocity...** still shows the fields, read-only. It is enabled for every method except
READDATAFILE.

![Position / Velocity dialog](images/hvn-pos-velocity.png)

The vehicle header at the top picks which of the event's vehicles to edit. The
dialog edits the same values as the event's **Vehicle Initial Conditions**
section, so a change in either place shows in both:

For **EDCRASH**, which has no initial conditions, the dialog edits one of the
vehicle's **named positions** instead: **Position** picks which (Initial, Begin
Perception, Begin Braking, Impact, Separation, Point On Curve, End of Rotation
or Final/Rest; one not yet set says so), with **X**, **Y** and **Heading (deg)**,
**Impact sideslip (deg)** at Impact and **Velocity at rest** at Final/Rest. A
click on a vehicle opens it on that vehicle's Impact; a click on a position's
outline in the 3-D view opens it on that position. Entering a value sets the
position (Impact and Final/Rest are set together); **Clear** unsets it. The
position being edited is drawn in the 3-D view even with Scene Ghosts off. The
other methods' fields are:

- **Initial Position** — **X**, **Y** (units set in Preferences) and
  **Heading (deg)**, or for a towed unit (a trailer or dolly on a hitch) its
  **Articulation (deg)** relative to the unit towing it, since its position is
  the hitch's; for a 3-D program **Auto Position (on the ground)** and,
  with it off, **Z Height**; **Roll** and **Pitch** (grayed while Auto Position
  takes them from the ground).
- **Initial Velocity** (**Velocity** for EDCRASH) — **Speed** (units set in Preferences), **Sideslip**,
  **Vertical w** and the **Roll**, **Pitch** and **Yaw rate**. HVE's own speed
  ranges apply by default: above 200 mph (322 km/h) a note under the field asks
  you to check it, and above 400 mph (644 km/h) the entry is not accepted — the
  field keeps its value and says why. A run whose vehicle starts past the allowed
  limit however the speed got into the case (an imported file, for example) is
  not run, and the run status names the vehicle. Both limits can be changed:
  right-click the field and choose **Edit limits...**.
  For EDCRASH the speed is **Drawn approach speed**: EDCRASH solves the impact speed from the scene and does not read
  it, so it is shown only for a study with no rest position, where it sets how fast the playback approaches the impact.
  A case opened from HVE starts it at 0.

The named positions (Impact, Rest, the targets) are in the
[Event Information](EventInfo.md#vehicle-initial-conditions) panel. Vehicles can
also be placed with the viewport gizmo (G move, R rotate).

!!! note "HVE Studio"
    The starting velocity is entered as a **Speed** plus a **Sideslip β** angle
    (Event Information), not as Total / U / V components. There is no
    *Velocity is Assigned* check box and no **Apply** button: edits take effect
    immediately.

## Path locations

HVE's Path Location list is kept as the **Named Positions** list in each
vehicle's block of the [Event Information](EventInfo.md#named-positions) panel
(also on the Event Designer's Positions stage): one collapsible node per named
position, each with a **Set** check box, **X**, **Y**, **Heading (deg)**, **Auto
Position (on the ground)** with **Z Height**, **Roll (deg)** and **Pitch
(deg)**, and a *Read by* note saying what reads it under the event's
calculation method. Each position that is set is outlined in the viewport (View
› Scene Display › Scene Ghosts) and can be dragged there. What EDCRASH does
with each:

- **Initial** and **Begin Perception** — drawn only; they do not change a
  result.
- **Begin Braking** — EDCRASH back-calculates the speed at Begin Braking from
  this position and the pre-impact drag (Driver Controls › Wheel Data,
  *Total Lock-up*).
- **Impact** and **Final/Rest** — the scene the impact speeds are solved from.
  They are set together (ticking either sets both); without them the run is a
  damage-only reconstruction. **Impact sideslip (deg)** is entered in the
  Impact row and **Velocity at rest** in the Final/Rest row, and each row's
  heading shows its value.
- **Separation** — the position where the vehicles separated (the separation
  velocity). Unset, EDCRASH assumes they separated where they met.
- **Point On Curve** — makes the post-impact path an arc through this point
  instead of a straight chord (see the *Curved Path* options in
  [Calculation Options for EDCRASH](../10-calculation-options/CalcOptEDCRASHDlg.md)).
- **End of Rotation** — ends the spinout at this position and treats the rest of
  the path to rest as a separate rollout.

EDSMAC4 reads **Final/Rest**; unset, it defaults a rest position and says so.
For every simulation method, EDGEN included (its path comes from the Path
Follower waypoints), the other named positions are drawn only, to compare with
the run. A simulation's **Initial** is the start of the run: the same values as
the Initial Position fields and the event's initial conditions, so editing one
edits the other.

Each position also has HVE's Z, roll and pitch, entered with **Auto Position (on
the ground)** off. Except at a simulation's Initial they are drawn only (they
place the outline). No velocity is offered for these positions except EDCRASH's
velocity at rest.

!!! warning "Not in HVE Studio"
    - Editing a **human's** positions and velocities, except for EDGEN: on an
      EDGEN event the human's eight named positions (position, orientation,
      sideslip and speed) are edited in Event Information, *Humans in Event*.

<!-- NAV -->

---

← Previous: [Inter-Vehicle Connections Dialog](IntrVehConnsDlg.md)  |  [Index](README.md)  |  Next: [Simulation Controls Dialog Box](SimuCtrlDlg.md) →

<!-- /NAV -->
