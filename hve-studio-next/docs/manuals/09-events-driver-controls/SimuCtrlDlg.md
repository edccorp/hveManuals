# Simulation Controls Dialog Box

In HVE Studio the simulation controls are the **Simulation Controls** group at the
top of the Event Designer's **Run** stage, which also holds the **Run** controls
and a summary of the last result. Open it with **Event › Event Designer...** and
choose the **Run** stage; **Output › Run Simulation...** (**Ctrl+R**) opens the
same stage and runs the event. An event can be set up and run without leaving
the designer.

The values belong to the active event. *Event-owned* is shown when the event
(for example an imported HVE case) states its own duration or timesteps. Editing
the duration or a timestep makes it the event's own: it is saved with the case,
**Run All Events** runs the event with it, and on Windows and macOS -- where the
solver runs as a separate program -- the run uses exactly the value shown. The
progress bar under **Run** reads the event's duration before it is run. A
change made while the event's results are on screen marks them out of date.
Each value is typed or dragged; there are no sliders.

!!! note "HVE Studio"
    Only the timesteps and tests the active event's engine actually reads are
    shown. A line says which timesteps the method does not use, and the
    convergence controls appear only for methods that read them.

## Integration Timesteps

- **Duration (s)** — the maximum simulation time (HVE's *Maximum Time*, which HVE
  listed under Termination Conditions).
- **Trajectory Timestep (s)** — integration timestep for the trajectory phase
  (HVE's *Vehicle Trajectory*).
- **Collision Timestep (s)** — integration timestep for the collision phase
  (HVE's *Vehicle Collisions*). EDSMAC and EDSMAC4 use it for the collision and
  separation phases; SIMON switches to it for any step in which an impact is
  detected. Until you enter a value it follows the Trajectory Timestep: the
  field shows that value grayed, and changes with it. Typing or dragging a
  number states a collision timestep of its own; **Follow Trajectory**, beside
  the field, clears it so it follows the Trajectory Timestep again. Shown for
  SIMON, EDSMAC and EDSMAC4. (From October 21 to December 4, 2026 an empty
  collision timestep followed the Trajectory Timestep only up to 0.001 s: a
  0.01 s trajectory step resolved its collisions at 0.001 s. Now it resolves
  them at 0.01 s unless you enter a value; rerun such a case to see the
  difference.)
- **Separation Timestep (s)** — integration timestep for the start of the
  post-impact phase (HVE's *Vehicle Separation*). 0 means use the collision
  timestep. Shown for EDSMAC and EDSMAC4.
- **Curb Impact Timestep (s)** — EDVSM's curb-impact integration timestep
  (HVE's *Curb Impact*); with EDVSM's steer degree of freedom on, the run
  integrates at it. 0 means use the integration timestep. Shown for EDVSM.
- **Human Collision Timestep (s)** — EDHIS's integration timestep, and EDGEN's
  when the event moves a human (HVE's *Human Collisions*). HVE's tutorial
  occupant events use 0.0002 s. 0 means use the output timestep. Shown for EDHIS
  and EDGEN. (GATB ignores it, as in HVE: its ATB step is fixed.)
- **Output Timestep (s)** — how often results are sampled for the trajectory,
  Key Results and playback (HVE's *Output Time Interval*).

## Termination

**Termination** (collapsible) ends the run once every vehicle is below both armed
limits:

- **On** + **Linear** — minimum linear velocity (units set in Preferences).
- **On** + **Angular (deg/s)** — minimum angular velocity.

With both off the run always integrates to the full duration. The defaults are
HVE's, 0.1 m/s (about 0.22 mph) and 0.57 deg/s, except for a SIMON event, below.

!!! tip "New in HVE Studio"
    **Stopped Vehicle** (collapsible) sets the **Linear** and **Angular (deg/s)**
    speeds below which a vehicle is *reported* at rest. These are separate from
    the termination limits; left at zero they track the termination limits
    plus the method's margin.

!!! note "HVE Studio: SIMON's defaults"
    HVE Studio's SIMON does not freeze a vehicle at rest (its tires and its
    body's contact with the ground hold it), so these values only decide when the
    run ends, and with it the reported rest position, and when a vehicle is
    reported at rest. A new SIMON event therefore defaults to **Termination**
    0.5 in/s and 0.25 deg/s and **Stopped Vehicle** 1 in/s and 0.5 deg/s: past
    them a vehicle moves at most about 0.1 in and 0.25 deg further, where HVE's
    0.1 m/s and 0.57 deg/s left up to 0.4 in and 0.4 deg of pitch to come. A
    vehicle at rest still rings at about 0.03 in/s, so values much below these
    only make the run longer. A case that states its own values keeps them, and an
    event run with **HVE-reference** physics keeps HVE's.

## Integrator Convergence

Shown only for the methods that read these (EDSVS, EDVDS, EDVTS and EDHIS):

- **Maximum Bisections** — how many times the integrator may halve its step
  before giving up; exceeding it ends the run with an integration error. HVE's
  default is 12.
- **Velocity Convergence** — the error bound the corrector must meet before a step
  is accepted. HVE's default is 0.12.
- **Velocity Change Limit** and **Acceleration Change Limit** — EDHIS only.
  0 turns that test off, which is HVE's default for both.

!!! note "HVE Studio"
    SIMON and EDSMAC4 read none of the convergence controls (SIMON always
    integrates with a fixed-step Runge-Kutta method), and EDVSM uses its own
    integrator, so the group is hidden for them.

## Run and Last Result

Below the controls, **Run** starts the active event (with progress, cancel and
**Reset**), and **Last Result** shows the run status and each vehicle's delta-V
and PDOF, with the **window** they were taken over. That window is the primary
collision-force pulse: from the force's peak outward while it stays at or above
5% of the peak, so contact that goes on after the impact (one vehicle pushing
the other) is not counted as delta-V. A dip shorter than 10 ms does not end it.

The run status wraps to the width of the panel. A run with a long list of
notes can still fill it; the status then ends in *...* and a note under it,
*Part of this did not fit*, says where the rest is: under **Messages** on the
Run stage, and on the **MESSAGES** page of **Output › HVE Reports...**, both in
full.

<!-- NAV -->

---

← Previous: [Position/Velocity Dialog Box](PosVelDlg.md)  |  [Index](README.md)

<!-- /NAV -->
