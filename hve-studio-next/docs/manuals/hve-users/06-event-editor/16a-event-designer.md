# Chapter 16a — Event Designer

The Event Designer is the Vehicle Designer's frame turned on the event: a stage
bar (along the bottom; **Bar position** moves it to the top, left or right; the open
stage is drawn as a selected tab, with the accent line along its top edge), a **Key figures** strip on the left that remembers what
each number was, the event's own dialogs hosted on the stage that asks their
question (the stage's title on a band of the title-bar color, the event's name at
its right end; the dialogs' own tabs carry the same accent line), and a **Guidance** panel under Key figures whose rows name the
fix and the stage that owns it. It is the Event editor's panel: switching to the
Event editor (F5) opens it where the Event Information panel used to open, and
**Event › Event Designer...** (the first item) opens it too. **Event › Event
Information...** still opens that panel.

Like the other designers it is an ordinary docked window, on the left with the 3-D
view beside it, where the vehicles stand: drag its tab to move it, float it, or dock
it anywhere, and the arrangement is kept. The **Key figures** and **Guidance** are one summary row at the top of the stage: a **Key figures** button and a **Guidance** button that reads how many items there are to fix and to consider. Each opens its panel under the row. While Guidance is closed, the first item to fix is shown on one line after it, with its **Go to** button; point at the line for the whole text. Where they go is yours to choose: **Bar position** (on the stage line) also has **Key figures and Guidance** › **Automatic (beside when wide)**, **Beside the stage** (always the column) or **Above the stage, folded (default)** (always the summary row, closed until you open it; the default since 2026-11-09, so they stay at the top however wide the designer is). One choice for all four designers, kept between sessions. **Standard** | **Extended**, beside **Bar position**, chooses how many stages the bar offers: Extended (the default) shows them all, Standard the ones most analyses change, keeping the stage on screen and any stage with something to fix (see the Vehicle Designer, *Standard and Extended*, for each designer's stages). A dialog on a stage is the same
dialog the Event menu opens, drawn in the stage instead of its own window, so a
field has one editor and nothing is reachable in one and not the other.

![Figure 16a-1](../images/hvn-06-event-designer.png)

*Figure 16a-1: The Event Designer on its Event stage, with Event Information
hosted and the 3-D view beside it.*

## The stages

What a stage covers is a tooltip on its title band (the colored bar naming it): hover over the band to read it.

1. **Event**: the **Event Information** panel: the events, the active event's
   name and start time, the calculation method, and the vehicles and
   humans in the event. The vehicles' initial conditions are on the
   Positions stage. **Copy this event**, above it, adds a copy of the event
   (vehicles, positions, driver inputs, options) at the end with no results and
   opens it, also while results are on screen. Beside it,
   **Start from a description** (Quick Case) builds the event from a typed
   description. It is offered only while the event has no vehicles; for an
   event already started, **Tools › Automatic Tools › Quick Case (Text)...**
   still opens it.
2. **Method Options**: the options window of the event's calculation method
   (EDCRASH, EDSMAC and EDSMAC4, EDGEN, EDHIS, SIMON, EDVSM, GATB or the
   single-track model), the one **Method Options...** in Event Information opens.
   A method with no options says so. Pressing **Method Options...** on the Event
   stage brings you here. For SIMON the stage has two tabs: **SIMON Options** and
   **DyMESH Options** (the same window as **Event › DyMESH Options...**), which
   holds **Enable DyMESH (vehicle-to-vehicle)** and every DyMESH setting.
3. **Positions**: Event Information's vehicle section by itself (no
   collapsing header): each vehicle's start state (position, velocity, Auto
   Position, advanced initial state) and its **Named Positions** list.
   **Only the selected vehicle** limits the list and the 3-D view's
   named-position outlines to the vehicle selected in the 3-D view. For EDCRASH
   the stage holds the scene only, **one vehicle at a time**: a tab per vehicle
   (the tab and the 3-D view's selection are one choice), its named positions
   (**Impact sideslip** in the Impact row, **Velocity at rest** in Final/Rest),
   and for the event
   **Time shown before impact (s)**, how much of the approach the drawn playback
   shows (*automatic* by default: from the first surveyed position, or 2 s).
   EDCRASH integrates no motion, so its playback is **drawn**: straight through
   the surveyed positions, each vehicle sliding from its solved separation speed
   to a stop at an even deceleration. It ends at the rest positions because it is
   drawn to, so that match is no check on the reconstruction. Nothing keeps the
   two vehicles apart; when one is drawn well inside the other, the run status
   says when. The damage is the Damage Profiles stage. See
   [Event Information](../../09-events-driver-controls/EventInfo.md#vehicle-initial-conditions).
4. **Driver Controls**: **Driver Controls** (throttle, brake, steer and gear
   against time) for the chosen vehicle, and **From the EDR** (EDR Import): the
   vehicle's event data recorder record, and for SIMON a driver solved so the run
   follows the recorded speed. The solve keeps running while another stage or tab
   is shown. EDCRASH shows only its **Driver Controls** (the wheel data), with a tab per vehicle as its Positions and Damage Profiles stages have: it reads no throttle, brake or steer table, so it has no **From the EDR** tab.
5. **Collision Pulse**: a tab for each dialog the calculation method reads, as
   the Event menu grays the rest: **Collision Pulse** and **Contacts** (EDSMAC4's
   vehicle contacts, or EDHIS and GATB's occupant contacts). A method with
   nothing here (EDVDS, EDSVS, EDVSM, ...) has no Collision Pulse stage: the
   stage bar leaves it out. DyMESH's options are on the Method Options stage. The
   vehicle's mesh and crush stiffness are edited in the Vehicle Designer.

   For EDCRASH this stage is **Damage Profiles**, the damage it reconstructs from,
   one vehicle at a time (a tab per vehicle): the **CDC**, **PDOF** and
   **Auto-calculate PDOF**, the **A Stiffness** and **B Stiffness**, the impulse
   center, **Measured Crush** (**Damage Profile (zones)** is typed, or stepped with its
   - and + buttons) and the **Damage Profile Drawing**; **Crush from Scan**
   (Crush Profile from Scan) beside it measures the crush depths off a scan,
   which it draws over the vehicle in the 3-D view and lets you move and turn
   there (G and R) or fit to the vehicle's body before measuring.
   **Event › Damage Profiles...** (Ctrl+M) opens this stage. See
   [the damage profile](../../09-events-driver-controls/EventInfo.md#the-damage-profile-edcrash).

   ![Figure 16a-2](../images/hvn-06-event-designer-damage.png)

   *Figure 16a-2: EDCRASH's Damage Profiles stage on the EDCRASH tutorial: V1's
   front damage, its stiffness the vehicle's own front values, and the drawing --
   C1 at the left end, the PDOF into the impulse center, its moment arm, and the
   scene agreeing that the force turns the car clockwise.*
6. **Equipment**: the same for what each vehicle carries and does (a method
   none of them applies to, EDCRASH among them, has no Equipment stage): **Payload**,
   **Path Follower**, **Lights**, **Wheels**, **Accelerometers** (SIMON, EDSMAC4,
   EDVDS and EDVSM), and for EDSMAC and EDSMAC4 **Handling Parameters** and
   **Move CG**. Accelerometers belong to the vehicle: the tab edits the same
   devices as the Vehicle Designer's Accelerometers stage, so one placed in
   either is in every event the vehicle runs in. Airbags and belts are edited in
   the Vehicle Designer's Occupant Protection stage.
7. **Run**: the simulation controls and the run. Duration, the trajectory, collision,
   separation, curb-impact and human time steps the method reads, the **Output
   Timestep**, **Termination** and **Stopped Vehicle**, then **Run** with its
   progress, **Reset** and the **Last Result**. A solved event whose inputs
   have changed since its run is marked out of date, and the stage says so. Fix warnings do not stop a run; the
   stage counts them. The run status lists, in brackets, every warning the run
   raised and every assumption HVE Studio made, each with its count. It is one
   line, so a run with many warnings can fill it: the line then ends with
   *[+N more: see the Messages report]*, and the **MESSAGES** tab of
   **Output › HVE Reports...** lists every one of them under *HVE STUDIO RUN
   NOTES*, after the engine's own messages. The list is kept with the event's
   results and saved with the case. Under the Last Result, **Messages** lists
   that page in full -- every message the engine raised and every run note --
   so a second warning is on this stage too, not only on the report. Where a
   part of the status did not fit (it ends in *...*), a note under the status
   says so: *Part of this did not fit*. The part that was cut is under
   **Messages**, in full, and on the **MESSAGES** report.
8. **Results**: what the run gave, in four tabs -- **Key Results**, the
   **Output Graph**, the **Results HUD** (the boxes drawn over the event's
   run; see [Results HUD](../../new-features/11-results-hud.md)) and **Monte
   Carlo**, the event's list of uncertainty analyses, each with its own colors
   in the 3-D view and saved with the case (**Event › Monte Carlo...** opens it;
   see [Analysis Tools](../../new-features/08-analysis-tools.md#monte-carlo-analysis)).
   The first three are the windows the View and Output menus open, hosted here.
9. **Summary**: the event's spec sheet with its was column, **Set as baseline**
   (kept for this case across sessions) and **Copy spec sheet**, the warnings,
   **Provenance** (where each value an automatic tool set came from) and the
   event's **Notes**.

The automatic tools on these stages are the same windows the **Automatic Tools**
menu opens, and like the menu they are not offered on a sealed case.

Every item of the Event menu has a place on a stage. The one exception is
**Impact Plane / Barrier...**, which this port does not implement (model a
barrier as a Fixed Barrier vehicle). Each tab is the dialog the Event menu
opens, drawn in the stage, for the vehicle chosen in its own **Vehicle** picker.

## Key figures

The vehicles and humans in the active event; its duration and output step (--
when the event leaves them to the Run stage); the first and second
vehicles' start speeds; the distance between their CGs at the start; their
closing speed along the line between their CGs (positive when the gap shrinks); and, at
those speeds and headings, when their CGs are closest and how far apart they are then (0 when
they meet). A vehicle offset sideways from the other closes along that line at only part of its
speed: a car at 35 mph whose target is 10 ft ahead and 20 ft to the side closes at 16 mph, and its
CG passes 20 ft from the target's. (Until December 7, 2026 the last figure was "CGs meet at", the gap
over the closing speed, which named a time for CGs that never meet.)

## Guidance

| Grade | Stage | Rule |
|---|---|---|
| Note | Event | The case has no event. |
| Fix | Event | The active event has no vehicle and no human. |
| Fix | Positions | Two of the event's vehicles start with their CGs closer than 1.5 m, so their bodies overlap at t = 0 (not EDCRASH, which states impact positions). |
| Consider | Event | SIMON, EDSMAC or EDSMAC4: at their start speeds the first two vehicles touch (CG gap less 5 m for the two bodies) after the run has ended. |
| Consider | Positions | SIMON, EDSMAC or EDSMAC4: at their start speeds and headings the first two vehicles' CGs pass more than 3 m apart, so they may not meet; check the start positions. |
| Note | Positions | SIMON, EDSMAC or EDSMAC4: the first two vehicles' gap is not shrinking at the start, so they meet only if a driver input turns one toward the other. |
| Consider | Event | SIMON, EDSMAC or EDSMAC4 with two vehicles: the output step is over 0.02 s, a few samples through an impact at most. |
| Note | Driver Controls | SIMON: every vehicle starts at rest with no throttle, so the stopped-vehicle rule ends the run at 0.1 s. |

A rule that lacks its input stays silent, and the count beside the panel's
title lists what is checked on hover.
