# Chapter 15 — Creating & Editing Events

The Event Editor is used for creating and editing the events of the current
case — each one a single analysis of the selected humans and vehicles in the
case's environment by one calculation method. In HVE Studio an event is also
played back, reported and graphed in the Event Editor; there is no separate
Playback Editor (see [Section Seven](../07-playback-editor/README.md)).

This chapter describes how to set up and execute events. This process is
central to the user's goals when using HVE Studio.

> **NOTE:** Refer to the next chapter, [Event Model Definition](16-event-model-definition.md),
> for a detailed description of the Event Model parameters.

## Event Editor Components

To use the Event Editor, click the **Event (F5)** tab under the menu bar, or
press F5. This puts HVE Studio in Event mode and displays the Event Editor's
components:

- **Event Information panel** — a docked panel used for adding events to the
  case, selecting the current event and setting up its humans, vehicles,
  calculation method and starting conditions. It replaces HVE's Event
  Editor dialog and Event Information dialog.
- **Viewport** — displays the environment and the current event's humans and
  vehicles, and is used for positioning them. The view cube in its top-right
  corner sets a preset view.
- **Playback bar** — the strip along the bottom of the Viewport. It runs,
  resets and plays back the current event, replacing HVE's Event Controller.
- **Event menu** — the event set-up dialogs (Position / Velocity, Driver
  Controls, Path Follower, Damage Profiles, Collision Pulse, ...); the items
  available depend on the event's calculation method.
- **Output menu** — Key Results, graphs, tables and reports for the solved
  event (see [Chapter 17](../07-playback-editor/17-report-playback-windows.md)).

![Figure 15-1](../images/hvn-06-event-editor.png)
*Figure 15-1: The Event Editor — the Event Information panel, the Viewport and its playback bar, on the CityBlockAccident-tbone case.*

### Event Information Panel

The Event Information panel is the heart of the Event Editor. Its sections
can be collapsed, and right-clicking a section header moves or hides it
(**Sections...** at the bottom of the panel brings a hidden one back). The
sections are:

- **Events** — the **Active Event** list, with the name and calculation
  method of every event in the case, and the **+** (add) and **−** (delete)
  buttons.
- **Event** — the current event's **Name**, and its **Start time (s)**: the
  time shown at the event's start (for example −5, so the impact reads near
  0), which the results, graphs, exports, the playback bar and the Results HUD
  read; the run itself still starts at 0.
- **Calculation Method** — the **Method** list, the **Physics** list (*HVE*,
  *HVE-reference* or *HVE (imported)*; see
  [Event Information](../../09-events-driver-controls/EventInfo.md#calculation-method))
  and the **Method Options...** button.
- **Road Surface Search** — how the engine finds the road polygon under each
  tire (see [Chapter 13](../05-environment-editor/13-environment-model-definition.md)).
- **Vehicles in Event** — the vehicles in the event, one per slot. Each row's
  **Shown** checkbox shows or hides that vehicle in the 3-D view. This is a
  view setting only: the event, its results and the run are unchanged, and
  nothing is saved.
- **Humans in Event** — the humans in the event (shown for the occupant
  methods, EDHIS and GATB, and for SIMON and EDGEN). The 3-D view draws the
  humans listed here and no others; an EDHIS or GATB event that lists none
  runs, and so draws, every human of the case.
- **Vehicle Initial Conditions** (simulations) or **Vehicle Impact Setup**
  (EDCRASH) — each vehicle's starting state or scene data.
- **Lighting** — a summary of the sun and sky, with a button to edit them.

**+** adds a new, empty event that uses the current event's calculation method.
**Copy** (beside **−**; **Copy this event** at the top of the Event Designer's
Event stage; **Event › Copy Event**) adds a copy of the current
event — its vehicles, positions, driver inputs and options, named "*name* copy" —
at the end and makes it the current event. A copy of an executed event keeps
its results (its inputs are the same); **Reset** it to change it and run it
beside the original. Both are available while the results of a
run are on screen; neither touches the solved event.

> **NOTE:** **−** deletes the current event. It is not available while the
> results of a run are on screen, because deleting an event renumbers the
> others; press **Reset** first.

### Branching a run from an instant

**Event › Branch From This Instant** (a SIMON or EDSMAC4 event) adds a new event that
**continues** the run from the current playback instant, as though the run had
been paused there. Use it for avoidance studies: play the run to the moment of
interest, choose the item, change what the driver does from there (brake
earlier, steer less) and run the branch. *(New in HVE Studio.)*

The branch, named "*name* branch at *time* s":

- is the original run up to that instant, and from then on carries **every
  state the run had there**: in SIMON, suspension travel, wheel spin, tire slip,
  brake pressure, engine and gear; in both, the path follower's state, contact
  already under way and the crush so far. Nothing is approximated, so a branch left unchanged
  reproduces the original run exactly;
- follows **its own driver tables** (throttle, brake, steer, gear) from the
  instant on. Edit them after the instant in the usual editors: the tables keep
  the original's times, and the branch's results show the whole run;
- states in its **Notes** (**Event › Notes**, which open when it is made) what it
  continues and what may be changed.

**What a branch may change.** Only the rows of its driver tables and its run
time. Rows before the instant have no effect, because the run up to then is the
original's; the run status says so when there are any. Anything else changed in
the branch (a vehicle, a position, an option, a table's method) stops the run
with the reason, because the state at the instant came from those inputs. Event
Information shows which event the branch continues and from when, and
**Make Independent** turns it into an ordinary event that starts at t = 0 from
its own Position / Velocity.

Running a branch first runs the original to the instant to obtain its state.
That state is kept, so the branch's later runs, and other branches of the same
event at the same instant, start straight from it. Changing the original event
makes the state again from the changed event. A branch cannot be made from a
branch, from an event with humans, or from one with a motorcycle. Deleting the
original makes its branches ordinary events.

### Viewport

The Viewport displays the current event: the environment, and each human and
vehicle in the event at its starting position. Use it to position the
vehicles directly:

- Click a vehicle to select it. Drag the gizmo's handles to move or rotate
  it, or press **G** (move) or **R** (rotate) with the pointer over the
  Viewport; X, Y or Z then locks the motion to an axis (pressed again, to
  the vehicle's own axis), a typed number and Enter sets the distance or
  angle exactly, and Ctrl snaps.
- The selected vehicle is outlined in gold with a dark border, so the outline
  shows on light ground, aerial imagery and a dark site alike. The line below
  the Viewport names it and its slot in the event, for example **Selected
  vehicle: Audi (V1 in Lifted)**, or **(not in ...)** when it is not in the
  current event. When the view does not show it, the same line says so:
  **OUTSIDE THE VIEW, press . to frame it**, or **HIDDEN in the view** (Alt+H
  shows it). The **V1**, **V2** ... labels in Event Information's Vehicles in
  Event list select a vehicle too, and the selected one is highlighted there.
- Click a **human** to select the whole body: the car's gizmo and outline go,
  and the line below the Viewport names the human. Press **G** to move the
  body across the ground (X or Y locks the move to that axis; Enter or a click
  keeps it, Esc or a right click puts it back) or drag it, and **R** to turn
  it about the vertical (X or Y turns it about that axis instead; a typed
  number sets the angle). An occupant sits behind the car's surface: the
  first click there selects the car, a **second click on the same spot**
  selects the occupant. With the body selected, **click a part** of it (or
  press **Tab**) to pose just that part: **R** then turns it about its joint,
  and a click on another part selects that one. A label beside the pointer
  names what a click would select. **Esc** steps back: the part to the whole
  body, the body to the car.
  The vehicle drop-down on the toolbar
  lists the event's humans after its vehicles; choosing one selects it the
  same way.
- A move in the Viewport edits the same starting position the Position /
  Velocity dialog and the Event Information panel show.
- Each named position that is set (Impact, Final/Rest, ...) is outlined as a
  ghost of the vehicle; dragging the outline moves that position. **Only the
  selected vehicle** in Event Information limits the outlines to the selected
  vehicle.
- To see one vehicle where another stands, hide a vehicle in the view: **H**
  hides the selected vehicle, **Shift+H** hides the others, and **Alt+H** shows
  them all (also **View › Scene Display › Vehicles Shown** and the **Shown**
  checkboxes above). A hidden vehicle's ghosts and tire marks are hidden with
  it, and an amber note at the top left of the view names the hidden vehicles,
  with a **Show all** button. Nothing is saved; opening another case shows
  every vehicle again.

### Position / Velocity Dialog

**Event › Position / Velocity...** (Ctrl+P) displays the selected vehicle's
starting position and speed in the current event:

- **Initial Position** — **X**, **Y** and **Heading**.
- **Initial Velocity** — **Speed**, held to HVE's range by default (a note
  above 200 mph; above 400 mph not accepted, and not run); right-click it for
  **Edit limits...**.

![Figure 15-2](../images/hvn-06-position-velocity.png)
*Figure 15-2: Position / Velocity dialog.*

These are the same values as the vehicle's row in the Event Information
panel, which also holds the rest of the starting state:

- **Auto Position (settle onto terrain)** — settle the vehicle onto the
  site. The planar engines always do; for the 3-D engines it may be turned
  off to enter a **Z Height** above the ground.
- **Speed**, **Sideslip β** and **Yaw rate**.
- **Advanced initial state** — **Vertical vel w**, **Roll angle**, **Pitch
  angle**, **Roll rate** and **Pitch rate**.
- **Named Positions** (an EDCRASH event) — HVE's eight named positions
  (Initial, Begin Perception, Begin Braking, Impact, Separation, Point On
  Curve, End of Rotation, Final/Rest), each a collapsed node whose header
  shows where it is (or *not set*). Opened, a node has a **Set** checkbox,
  **X**, **Y**, **Heading (deg)**, **Auto Position (on the ground)** (turn it
  off to enter **Z Height**, **Roll (deg)** and **Pitch (deg)**), and a *Read
  by* note saying what the reconstruction reads it for.
- **Targets** (every other method) — a simulation starts from the state above
  and reads no other position, so the section lists only what you have
  surveyed to compare the run against: a point from a reconstruction, a
  witness mark. **Show in the 3-D view** outlines every set target there (the
  same switch as View > Scene Display > Scene Ghosts). Targets 1 to 7 are also
  the vehicle's Path Follower positions, one list as in HVE: moving a target
  moves the path, and editing the path moves the target. **Add target** sets the next
  target at the start pose:
  **Target 1** to **Target 7** first, then **Target 8**, **Target 9** and on,
  up to 64 in all. Open one to move it (the same X, Y, heading and elevation
  fields as above) or drag its outline in the 3-D view, and **Remove target**
  takes it off the list; from Target 8 on the ones after it move up a number
  (Target 9 becomes Target 8), and a selected one is also removed with the
  **Delete** key in the Viewport, as a path waypoint is. Targets 1 to 7 keep
  HVE's own storage, so a case switched to EDCRASH shows the same points under
  HVE's names, with any past them still listed as targets. No simulation reads
  a target as a target: not EDSMAC4's Final/Rest (measured: a rest moved 13 m
  leaves every result identical). Where the Path Follower is on, Targets 1 to 7
  are its path, which the run follows.

A trailer hitched to another vehicle is positioned by its **Articulation**
relative to the tow vehicle; its X and Y follow from the hitch.

!!! note "HVE Studio"
    HVE's single Position/Velocity dialog, with its Path Location list
    (Initial, Begin Perception, Begin Braking, Impact, Separation, Point on
    Curve, End of Rotation, Final/Rest), is divided in HVE Studio:

    - A simulation's **initial** state is in the Position / Velocity dialog
      and the Event Information panel, as above.
    - The eight path locations are the **Named Positions** list in an
      EDCRASH vehicle's block of the panel (in **Vehicle Impact Setup**), and
      the **Targets** list in any other event's, each set one outlined in the
      Viewport.
    - The path positions of the HVE Driver (path follower) are entered in
      the **Path Follower** dialog (see
      [Chapter 16](16-event-model-definition.md)).

    Velocities are entered as total speed and sideslip; HVE's editable U
    and V components are not shown.

Humans are positioned in the **Humans in Event** section: an occupant by its
seat position relative to the vehicle's CG (**Occupies** chooses the
vehicle), a pedestrian by its scene X and Y. **Pose** opens the human's
pose, and **Restraints (this event)** ticks the **Shoulder Belt**, **Lap Belt**
and **Airbag** the human wears in this event (occupant methods, and SIMON with
its occupants coupled two-way). Before the event is run, such an occupant is drawn wearing them, as after a run:
each belt as a dark strap from its anchors across the front of the body, and
the airbag at its full inflated size where it will deploy. Untick one and it
is no longer drawn. A human
linked into a vehicle's **Aboard** list (Vehicle editor, **Inertia / Mass**)
is seated in that vehicle in every event that does not state its own seating,
and is drawn there.

### Key Results

The **Key Results** panel (Output › Key Results, or View › Key Results)
displays the important results of the current event for each vehicle —
for example impact and separation speeds, delta-V, PDOF, energy, and the
final position, heading change and peak accelerations — grouped in
sections that can be reordered or hidden like the Event Information
panel's.

See [Chapter 17](../07-playback-editor/17-report-playback-windows.md) for the
other output panels.

### Playback Bar

The current event is executed with the playback bar along the bottom of the
Viewport (the same controls are on the **Run** stage of the **Event Designer**,
Event › Event Designer...):

- **Run** — execute the current event. It is not offered for an event that
  is already solved; press Reset first.
- **Pause** / **Resume** and **Cancel** — shown while the event is running.
  Cancel stops the solver and keeps what it has solved so far.
- **Reset** — discard the current event's results and return to editing.
- **Jump to start**, **step back**, **Play** / **Pause**, **step forward**
  and **Jump to end** — play back the results.
- the **camera** list, the **time slider** and a box to type a time and jump
  to it.

!!! note "HVE Studio"
    HVE's Reverse (play backwards) button is not available; use the time
    slider or the step-back button.

## Adding New Events

New events are added in the Event Information panel. To add a new event,
perform the following steps:

1. Click **Add** in the **Events** section. A new event named *Event n* is
   added and becomes the current event. It starts on the active event's
   calculation method; the first event of a case starts on the method you used
   last (EDCRASH only until you have chosen one).
2. Enter a **Name** in the **Event** section.
3. Choose the calculation method from the **Method** list in the
   **Calculation Method** section.

   > **NOTE:** A method that cannot run the event's vehicles is shown
   > grayed, with the reason in its tooltip. A method whose output has not
   > yet been checked against HVE is marked *(unvalidated)*.

4. In **Vehicles in Event**, click **Add Vehicle** and click each vehicle the
   event uses, in slot order: the list stays open, ticks each vehicle as it
   joins its slot, and closes with **Done**. Click a ticked vehicle again, while
   the list is still open, to take it back out; **Remove** takes out a vehicle
   added earlier (after confirmation). Add a tractor and then its trailer, and
   the hitch is mated; if the order was wrong, use the trailer row's **Towed by**
   drop-down to pick its tractor afterward.

   > **NOTE:** The order of the slots may be important. For example, for a
   > tractor-trailer simulation, the first vehicle is the tow vehicle and
   > the next is towed by it.

5. For an occupant or pedestrian study (EDHIS, GATB), click **Add Human** in
   **Humans in Event** and click each human (the list stays open until
   **Done**); for an occupant, choose the vehicle it **Occupies**. An occupant
   starts at the seat its **Location** names in the Human editor, in HVE's
   seated posture; changing the Location later moves it in every event where
   it still sits at the old seat.

![Figure 15-5](../images/hvn-06-event-information.png)
*Figure 15-5: Event Information panel.*

!!! note "HVE Studio"
    There is no OK button: every method HVE Studio has an engine for can be
    chosen, and a change takes effect at once. Running the event needs a
    license that covers its method (Help › License...).

### Event Verify

HVE Studio checks that the event's vehicles and humans are compatible with the
selected method whenever the event is shown — for example the number of
vehicles, the vehicle types and axle counts the engine accepts, and
matching hitch connections for a vehicle-trailer combination. If they are
not, the Calculation Method section shows **Cannot run:** with the reason,
and the event cannot be executed until the vehicles, humans or method are
changed.

The method also decides which set-up items are available on the **Event**
menu, which sections the Event Information panel shows, and which outputs
the event produces. Refer to the following chapter, Event Model Definition,
for a complete description of all outputs.

### Method Options

**Method Options...** in the Calculation Method section opens the options
window of the selected method: *EDCRASH Options*, *EDSMAC Options* (shared by
EDSMAC and EDSMAC4), *EDGEN Options*, *EDHIS Options*, *SIMON Options*,
*EDVSM Options*, *GATB Options* or *SINGLETRACK Options*. EDSVS, EDVDS and
EDVTS have no options window. The button opens the window while a solved run's
results are on screen too; a change made then marks the results out of date.

The integration and output timesteps, the duration and the termination
criteria are on the Event Designer's **Run** stage, under
**Simulation Controls**. Only the timesteps the selected engine reads are
shown.

## Event Set-up

After selecting the humans, vehicles and calculation method, the next step
is to set up the event: positioning the humans and vehicles, providing
velocities, and entering other event-related parameters.

To set up the event, perform the following steps:

1. Select the vehicle to set up — click it in the Viewport or choose it in
   the dialog's vehicle list.
2. Choose the set-up item from the **Event** menu. Items the current
   method does not read are grayed:

   | Event menu item | Available for |
   |---|---|
   | Event Information... | all methods |
   | Position / Velocity... (Ctrl+P) | methods that start from initial conditions (all but EDCRASH and READDATAFILE) |
   | Driver Controls... (Ctrl+D) | simulations with driver controls, and EDCRASH (its Wheel Data page) |
   | Damage Profiles... (Ctrl+M) | EDCRASH |
   | Collision Pulse... (Ctrl+U) | EDCRASH, SIMON, EDHIS and GATB |
   | Vehicle Mesh... | all methods |
   | DyMESH Options... | all methods (read by SIMON) |
   | Path Follower... | all methods |
   | Payload... | SIMON, EDSMAC4, EDSVS, EDVDS and EDVTS |
   | Lights... | SIMON and EDSMAC4 |
   | Wheels... (Ctrl+W) | simulations with driver controls |
   | Accelerometers... | SIMON, EDSMAC4, EDVDS and EDVSM |
   | Contacts... (Ctrl+T) | EDSMAC4 (vehicle contacts), EDHIS and GATB (occupant contacts) |
   | Restraints... › Airbags..., Belt Restraint... | EDHIS and GATB |
   | Notes | all methods |
   | Handling Parameters..., Move CG... | EDSMAC, EDSMAC4 |

   > **NOTE:** Normally, the first thing you'll set is the vehicle's
   > position and velocity.

   > **NOTE:** Each of the event set-up options is described in detail in
   > the following chapter, [Event Model Definition](16-event-model-definition.md).

3. Enter or edit the data. There is no OK button: a change takes effect when
   you leave the field.
4. Choose and edit additional set-up items, as desired.
5. Repeat the above steps for each human and vehicle in the event.

!!! warning "Not in HVE Studio"
    **Event › Impact Plane / Barrier...** (EDCRASH) is shown grayed: HVE Studio
    does not have it. Model a barrier as a Fixed Barrier vehicle in Vehicle
    Information.

## Event Execution

After the event is set up, the next step is to execute it. To execute the
current event, perform the following steps:

1. Click **Run** on the playback bar (or Output › Run Simulation..., Ctrl+R).
   The Event Designer's **Run** stage shows the progress (Output › Run
   Simulation... opens it).

   > **NOTE:** If the current calculation model is a reconstruction, it
   > will finish almost instantly.

2. Click **Pause** to stop the run momentarily, and **Resume** to continue
   it. **Cancel** ends the run and keeps what was solved.

   > **NOTE:** If you do not intervene, the event will continue to
   > completion.

When the event has run, the results stay on screen and the playback bar
plays them back without recalculating. To replay the event, click **Jump to
start**, then **Play**, or drag the time slider.

While the results are on screen, the event's inputs stay editable. To change
the event and re-execute it:

1. Select a human or vehicle and make the desired changes. The results stay on
   screen, marked **out of date** (a note names what changed, and the window
   title counts the events affected).
2. Click **Run** again.

**Reset** discards the results. **Restore inputs as run** puts back the inputs
the run used, and **Restore as copies** adds the vehicles it ran with as new
vehicles for the event.

!!! note "HVE Studio"
    Deleting or reordering vehicles, deleting a human, Quick Case and an
    Undo step that changes a solved event's inputs still wait for **Reset**. To lock a solved event's inputs instead, turn on
    **Lock inputs while results are shown** in **Options › Preferences**. The
    lock then covers **every event that has results**, not only the one on
    screen, because a playback sequence plays them all. A vehicle, an occupant
    or the site that a solved event used stays locked while you look at
    another event; an event that has not been run stays editable. The banner
    names the events that hold the lock, and its button (**Reset Run to Edit**,
    or **Reset 2 Runs to Edit** and so on) discards exactly those events'
    results. An event run by a program that uses no occupant (EDSMAC4, for
    example) does not lock the occupants.

!!! note "HVE Studio"
    In HVE, Reset erased results that had to be kept for the Playback
    Editor. In HVE Studio the results of a run are saved with the case, in a
    results file (`.hver`) beside it — every solved event's, not only the one
    on screen — and are restored when the case is opened again, provided none
    of the inputs that event's run read has changed since; otherwise that event
    opens unsolved. Results for several events at once are produced by **Run
    All Events** in the Playback Sequence dialog, and a sequence saved with
    them plays as soon as the case is reopened (see
    [Chapter 18](../07-playback-editor/18-editing-event-sequence.md)).

## Selecting and Editing the Current Event

All events of the case are listed in the **Active Event** list of the Event
Information panel. The last event added becomes the current event; the
current event is the one displayed in the Viewport and edited.

To select and edit an event, perform the following steps:

1. Choose the event in the **Active Event** list. It becomes the current
   event and is displayed in the Viewport.
2. Change its name, humans, vehicles, calculation method or method options
   in the Event Information panel.
3. If desired, choose a human or vehicle and edit its set-up items.
4. Click **Run** to execute the event.

> **NOTE:** Choosing another event in the Active Event list is allowed
> while results are on screen; it changes which event is looked at, not
> the results.

## Copying an Event

!!! warning "Not in HVE Studio"
    HVE's Edit › Copy for events is not available. To study a change to one
    parameter, add a new event with **Add**, select the same vehicles and set
    it up, or save the case under a new name (File › Save Case As...) and
    change the copy.

## Deleting an Event

To delete the current event, click **−** in the Events section of the Event
Information panel. If results are on screen, click **Reset** first.

## Deleting a Vehicle Position

A vehicle is removed from the current event with **Remove** on its row in
the **Vehicles in Event** section (after confirmation). For EDCRASH, a
surveyed scene position is removed by opening it in the vehicle's **Named
Positions** list and clearing its **Set** check box.

---

*See also (dialog references):*
[Event Information](../../09-events-driver-controls/EventInfo.md) ·
[Event Setup menu](../../09-events-driver-controls/EventSetup.md) ·
[Position/Velocity](../../09-events-driver-controls/PosVelDlg.md) ·
[Driver Controls](../../09-events-driver-controls/DriverControls.md)

<!-- NAV -->

---

← Previous: [Section Six — Event Editor](README.md)  |  [Index](README.md)  |  Next: [Chapter 16 — Event Model Definition](16-event-model-definition.md) →

<!-- /NAV -->
