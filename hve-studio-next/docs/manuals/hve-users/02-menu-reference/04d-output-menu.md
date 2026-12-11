# Chapter 4D: Output Menu

*HVE User's Manual — Section Two: Menu Reference, HVE Studio edition. A new
chapter. In HVE, results were viewed in the Playback Editor by adding Report
Windows and Playback Windows; in HVE Studio they are panels and dialogs on the
Output menu.*

The Output menu is in every editor. **Key Results...**, **Output Graph...**
and **HVE Reports...** show the results of a run, so they open only in the
**Event** (F5) and **Playback** (F6) editors; elsewhere they are grayed, and
their tooltip says where they are. They show the **active event** after it has
been run (in Playback, the selected sequence where a panel follows one);
before that they say there is nothing to show. Once more than one event has
been run, each of them can be set to **another event** instead — see
[More than one event](#more-than-one-event).

![The Output menu](../images/hvn-02-output-menu.png)
*The Output menu.*

| Item | What it does | HVE equivalent |
|---|---|---|
| **Key Results...** | The Key Results panel — key results, and in its *Variable Output* section the selected variables at each output time | Options › Show Key Results; Key Results windows; Variable Output Table |
| **New Key Results Window** | Another Key Results window, *Key Results 2* (up to *Key Results 4*), on an event of its own; grayed when all are open | more than one Key Results window |
| **Output Graph...** | The Output Graph panel — variables plotted against time | Variable Graphing window |
| **New Output Graph** | Another Output Graph beside the first, with its own variables, X axis and format (up to six); grayed when all six are open | *(new)* |
| **Variable Selection...** | Select Output Variables, for Key Results | Variable Selection dialog |
| **HVE Reports...** | The report pages the engine itself builds, among them its ACCIDENT HISTORY page | the engine's report windows, including the Accident History numeric report |
| **New Report Window** | Another report window, *HVE Reports 2* (up to *HVE Reports 5*), on an event of its own; grayed when all are open | more than one report window |
| **Compare Event Reports...** | One report page of several events side by side — see [More than one event](#more-than-one-event) | *(new)* |
| **Compare Runs...** | Runs the active event with two physics (HVE, HVE-reference, or HVE's own saved run) and shows the differences — see [COMPARE RUNS](#compare-runs) | *(new)* |
| **Playback Options...** | Playback speed, frame step, loop, CG path | Options › Playback |
| **Run Simulation...** | Opens the Event Designer on its Run stage and runs the active event | the Event Controller's execute button |
| **Damage Studio Options...** | What the Damage Studio displays | Damage Studio |
| **Damage Studio Report...** | The Damage Studio report | Damage Studio |
| **Crush Profile...** | DamageStudio's crush table, measured on the crushed vehicle: Number of Zones, elevations, Crush Depth / Free Space / Total Depth, crush vectors in the view — see [CRUSH PROFILE](#crush-profile) | DamageStudio's Damage Profile group |
| **Export Variables...** | Export output to a file | File › Export |

The panels — Key Results and Output Graph — can also
be shown and hidden from the **View** menu, and dock below the viewport by
default.

---

## KEY RESULTS

**Menu Option:** Output › Key Results... · View › Key Results

**Description:** A table of the active event's key results, one column per
vehicle — for a collision, for example, Delta-V, PDOF, impact duration and
force, energy, maximum speed, distance traveled and heading change. With
**Follow playback time** ticked, time-dependent values follow the playback bar.
**Select Variables...** chooses what is listed, **Group columns by** arranges
the columns, **Vehicle name in column titles** labels them, and **Export CSV...**
or **Copy table** take the table out. **Sections...** hides and shows sections.
Right-click a section header for **Move up**, **Move down**,
**Hide this section**, **Show all sections** and **Reset order** (or drag one
header onto another to reorder).

![Key Results under a solved run](../images/hvn-01-playback.png)
*A solved SIMON event part-way through playback, with the Key Results panel
below the viewport.*

See the dialog reference: [Key Results](../../01-user-interface/KeyResDlg.md).

---

## OUTPUT GRAPH

**Menu Option:** Output › Output Graph... · View › Output Graph ·
Output › New Output Graph

**Description:** Plots output variables against time, or against one of them
(**X axis**). **Output › New Output Graph** (or a graph's **New Graph**
button) opens another graph — *Output Graph 2*, *3* and so on, up to six — so
several can be on screen at once. Each one made is listed in the **View** menu
under **Output Graph** (*Output Graph 2*, ...), to show or hide it; a hidden graph
keeps its traces and axes, and **New Output Graph** uses an unused slot first.
**Select Variables...**
chooses the variables; **Fit**, **Reset** and **Whole run** set the axes;
**Format...** and **Reset formatting** change the appearance (gridlines,
colors); **Vehicle name in the legend** labels the traces. **Other Events...**
draws the same traces from up to four other events that have results, dashed
in each trace's color over the active event's solid ones -- for instance an
event and a copy of it (the **Copy** button beside **Add** and **Delete** on the
Events row) with one input changed. Vehicle and occupant traces alike; a
trace is matched by its vehicle slot or occupant.

See the dialog reference: [Variable Output Graph](../../11-reports-output/VarOutGraphDlg.md).

---

## HVE REPORTS

**Menu Option:** Output › HVE Reports... (Event and Playback editors)

**Description:** The report pages the calculation engine builds itself, from its
own resource strings — for example Accident History, Vehicle Data, Driver Data,
Environment Data, Messages, Program Data, References and Results. These are
HVE's pages, not HVE Studio's reconstruction of them, laid out as tables in the
units set in Preferences.

- **The pages are listed down the left**, in print order, and the page clicked
  shows beside the list -- as in the other report windows (**Output › New Report
  Window**), which is how two pages are read side by side. HVE Reports is not
  reopened when HVE Studio starts: its pages are a run's, and a new session
  has none until a run.
- **Event** (when more than one event has results) shows another event's
  pages without changing the active event; *Active event* follows the run on
  screen.
- **Save** opens a menu: **This Page as Text...** and **This Page as HTML...**
  write *this page*, the page chosen in the list; **All Pages as Text...** and
  **All Pages as HTML...** write every page in print order (the HTML with a
  list of contents); a browser prints the HTML or saves it as PDF. **One File
  per Page** writes each page to a file of its own, and **Overwrite Existing
  Files** lets a save replace a file of the same name. Each item asks where to
  save, starting beside the case file, and the window then gives the full path
  of the file written.
- **Print Order...** sets the order in which the **All Pages** items write the
  pages, and which pages they leave out. The order is kept for each engine, in
  the preferences.
- **Export Run Report...** writes HVE Studio's own printable summary of the run
  (inputs, key results, plan view of the trajectories) as HTML, in the units set
  in Options › Preferences, with an EDR delta-V section for each EDR record kept
  for a vehicle of the event.
- **Right-click a table** and choose **Copy Table** to paste it into a
  spreadsheet, a number to a cell.

Before a run, or when a run built no pages, the dialog says so; the motorcycle
(SINGLETRACK) model is not one of HVE's engines and builds none.

The **ACCIDENT HISTORY** page is the accident history of the active event as
the engine itself builds it. There is one accident history in HVE Studio; save it
with **Save › This Page as Text...** or **This Page as HTML...** — see
[Accident History](../../11-reports-output/AcciHistDlg.md).

See the dialog reference: [Common Reports](../../11-reports-output/CommRepDlg.md).

---

## MORE THAN ONE EVENT

**Menu Option:** Output › New Key Results Window · Output › New Report Window ·
Output › Compare Event Reports...

**Description:** Every event that has been run keeps its own results, so a
results window can show an event other than the one on screen — to compare the
damage, the speeds or the reports of two events. Choosing an event in one of
these windows does **not** change the active event or the viewport.

- **Key Results** has an **Event** list beside **HVE Reports...** once more
  than one event has results. **Active event** follows the active event (and, in
  Playback, the sequence), as before, and names it -- *Active event: 2 Barrier*.
  Choosing an event keeps the panel on it until you choose again or, in the
  Event editor, move to another event: then the panel goes back to following the
  Event editor's event.
  **Output › New Key Results Window** opens *Key Results 2*, *3* or *4*, each
  with its own **Event** list, its own table and its own cell selection — two
  windows side by side show two events. Each event keeps its own choice of
  variables (**Select Variables...**).
- **Output Graph** has the same **Event** list, and the same return to the
  Event editor's event. The event chosen is drawn solid;
  **Other Events...** still adds other events dashed over it (the event drawn
  solid is not offered there). With several graphs, each can show its own event;
  graphs 2 and up, and Key Results 2 and up, keep the event chosen in them even
  when the Event editor moves. A graph's value and time axes (**Format...**,
  Auto or Manual) are kept for each event it shows.
- **Output › New Report Window** opens *HVE Reports 2* (up to *HVE Reports 5*):
  an **Event** list, the event's pages listed down the left (drag the edge to
  widen the list), and the page chosen beside them.
- **Output › Compare Event Reports...** shows **one page for several events**:
  tick the **Events** to compare (the active event and the next one are ticked
  to begin with), choose the **Page**, and each ticked event's page appears in a
  column of its own — or one above the other with **Stacked**. An event whose
  report has no such page says so in its column.

The windows read each event's results where they are held; nothing is run
again. An event that has not been run is not offered.

---

## COMPARE RUNS

**Menu Option:** Output › Compare Runs...

**Description:** Answers the active event twice: once with the physics
**shown**, whose run is left on screen, and once with the one it is
**compared against**, which is kept as the comparison and drawn as an orange
ghost in the viewport. The choices are **HVE** (the physics as it now stands),
**HVE-reference** (the same engines frozen as they were validated against
original HVE) and **HVE (imported)** (original HVE's own saved run of the event,
played rather than solved).

| Control | Does |
|---|---|
| **Shown (the run on screen)** | The event's own physics: the same setting as Event Information › **Physics**, used by **Run** and saved with the case. Locked while the event holds results |
| **Compared against (the ghost)** | *the other physics* (the default), or one of the three; the one shown cannot also be the ghost |
| **Compare Runs** | Solves the event with the comparison first, then with its own physics. Grayed, with the reason, while a run is in progress, when the event is already solved (press **Reset** first) or when the comparison cannot run |

When both runs are done the window names the event and the two physics, and
shows the differences between the two runs for each vehicle, and for each
occupant both runs carry (GATB, EDHIS). Every number is read from the two runs'
own trajectories and outputs. If the run on screen is of another event, the
window says so; press Compare Runs again for this one.

Under **A channel from both runs**, choose a vehicle (or, after the vehicles,
an occupant) and one of its output channels: the window plots that channel
from both runs over time (the run on screen in blue, the comparison in
orange) and states the time and value range, the largest difference and when
it occurs, and each run's peak with its own instant.

An *HVE-reference* comparison needs `hve-solver-reference.exe` beside the
program, and *HVE (imported)* a case opened from a `.hve` saved after the event
was executed (see
[Event Information](../../09-events-driver-controls/EventInfo.md#calculation-method)).

!!! tip "New in HVE Studio"
    HVE has no counterpart: HVE Studio carries both its current physics and the
    physics as it was validated against HVE.

---

## PLAYBACK OPTIONS

**Menu Option:** Output › Playback Options... · *HVE: Options › Playback*

**Description:** **Speed** (0.1× to 10×), **Frame Step** (how many output steps
each step button moves), **Loop**, and **CG Path** (draw each vehicle's CG path up
to the current time; the same switch as View › Scene Display › CG Path).

![The Playback Options dialog](../images/hvn-01-playback-options.png)
*The Playback Options dialog.*

---

## PLAYBACK SEQUENCE

**Menu Option:** Playback › Playback Sequence... (the **Playback (F6)** editor)

!!! note "HVE Studio"
    This used to be an Output item in the Event editor, where choosing a
    sequence silently switched the Event viewport to the combined timeline. It
    is the Playback editor's panel now, and the editor decides what plays: the
    Event editor always plays its active event.

**Description:** Combines several solved events of the case into one playback
timeline — what HVE did with a Playback Window and the Video Creator's table.
Create a sequence with **New** (or pick one in **Sequence**; **Delete** removes
it), then **Add Event** for each event, tick the ones to include, and set where
each starts on the master timeline (**Offset**) and which part of it plays
(**Start**, **End**). **Run All Events** solves every event the sequence uses, one after another.
**Add All Events** adds the case's events that are not yet in it, **Stack Sequentially** plays
them one after another, and **Align at Impact** slides each so its impact falls
at the same master time (for comparing reconstructions).
A timeline strip shows each event as a bar that can be dragged.

![The Playback Sequence dialog](../images/hvn-01-playback-sequence.png)
*The Playback Sequence dialog.*

!!! note "HVE Studio"
    HVE's Playback Window could also record the sequence to video. In
    HVE Studio the active sequence is recorded with **File › Record
    Animation...** from the Playback editor (see
    [Chapter 3](03-files-menu.md#video-creator)).

---

## RUN SIMULATION

**Menu Option:** Output › Run Simulation...

**Description:** Opens the **Event Designer** on its **Run** stage and runs the
active event — the same as pressing **Run** on the playback bar under the
viewport or on that stage. While it runs, the progress bar advances and **Pause** /
**Resume** (where the method allows) and **Cancel** are offered; **Esc** also
cancels. When it finishes, the event plays back in the viewport; its inputs stay
editable, and an edit marks the results out of date until the event is run
again.

!!! note "HVE Studio"
    **Ctrl+R** runs the simulation from anywhere in the Event editor.

---

## DAMAGE STUDIO OPTIONS / DAMAGE STUDIO REPORT

**Menu Option:** Output › Damage Studio Options... · Output › Damage Studio Report...

**Description:** **Damage Studio Options** chooses how the PDOF and the crush
vectors are displayed and which key results to show. **Damage Studio Report**
shows the report; **Save...** writes it to a text file.

---

## CRUSH PROFILE

**Menu Option:** Output › Crush Profile... · *HVE: DamageStudio's Damage Profile group and crush table*

**Description:** Measures the crush of a vehicle the run crushed, the way HVE's DamageStudio does, on the body
as the viewport shows it at the playback time -- scrub the playback and it measures again.

- **Vehicle** (with **Prev** and **Next**): a vehicle of the event whose results are loaded.
- **Face**: the damaged face. **Auto** picks the face with the most crush; **Front**, **Back**, **Right** or
  **Left** measures that one.
- **Number of Zones** (1 to 9): zones across the damage width; the crush is measured at zones + 1 stations,
  C1 to Cn. C1 is at the left end of front or back damage and at the rear end of side damage (EDCRASH's order).
- **Elevations** (1 to 5): heights across the damage height at which the stations are measured, spread from its
  top to its bottom. **Elevation No** picks one; its **Elevation** (above the CG) can be moved, and **Even** puts
  it back.
- **Show crush vectors** draws the chosen elevation's measurement on the vehicle: blue from the vehicle's overall
  box in to the undamaged surface (free space), red on in to the damaged surface (crush), a yellow tick at the
  damaged surface.
- **Measure again** measures the body as it is drawn now.

The **Damage Profile** lines give the face, the damage **Width** and its **Offset** from the CG along the face,
the **Damage Height** and its **Height Offset** above the CG, and the **Maximum Crush**. The **Crush Table** lists,
for the chosen elevation, each station's **Crush Depth**, **Free Space** (from the vehicle's overall box in to the
undamaged surface) and **Total Depth** (in to the damaged surface): HVE's definitions. **Every Elevation** shows
the crush depth at every elevation and station, and **Copy Table** copies the profile and that grid,
tab-separated, for a spreadsheet.

The measurement is the drawn body's: with **Smooth crush deformation** on (Vehicle › Editors › Vehicle Mesh) it is the
smoothed shape. A vehicle drawn as a box has no surface to measure, and a time before the impact says nothing is
crushed. The engine's own end-of-run crush tables, at its fixed four zones, stay on the *DAMAGE DATA* page of
**Output › HVE Reports**.

---

## EXPORT VARIABLES

**Menu Option:** Output › Export Variables... · *HVE: File › Export*

**Description:** Writes the selected output variables of one event to a file,
one column per variable and one row per time step, for use in other programs
(e.g., Excel or MATLAB).

The dialog's sections:

- **Event** — the event whose results are on screen. As in HVE, one event is
  exported per file. To export another event, select it and run it (or open
  its saved results) first. With no results loaded, the dialog says so and
  **Export** is unavailable.
- **Variables** — the variables chosen in **Output › Variable Selection...**
  for that event (its **Variable Selection...** button opens the same
  window), grouped by vehicle. The dialog shows how many there are and how
  many change sign under Conventional. With nothing selected, **Export** is
  unavailable; the export never falls back to "every variable".
- **Format** — **CSV** (comma separated), **ASCII text** (tab separated) or
  **MATLAB script** (`.m`). The file name's extension follows the format.
- **Output File** — the file to write; **...** browses.
- **Interval (s)** — the time between rows. It starts at the event's output
  interval. The rows run from 0 to the end of the run:
  *floor(duration / interval) + 1* of them. Values between saved output steps
  are interpolated.
- **Coordinate System** — two choices; SAE by default.
    - **SAE (x forward, y right, z down)** writes the values as solved.
    - **Conventional (x forward, y left, z up)** writes the values in the SAE
      frame turned 180 degrees about x,
      so the y and z components of every vector (position, velocity,
      acceleration, force, moment), yaw and pitch change sign, while x
      components, roll, scalars, counts and magnitudes do not. A reverse gear
      stays negative, a gear number is never flipped into a wrong sign, and a
      tire's normal load stays positive when the tire is loaded.
      Occupant segment, belt and airbag positions and orientations follow the
      same rule; an occupant joint's own angles and moments stay in the
      segment's axes.

    HVE's own export has a third, "Traditional" sign list. HVE Studio does not
    offer it: it also negates values that are not directions (the differential
    gear number, the torque split), so a file written with it contains wrong
    numbers. The tooltip on each choice says the same.

CSV and ASCII files start with four header rows — vehicle, output group,
variable and units (in parentheses) — then the data rows, with time in
seconds in the first column. The values are in the units set in
**Preferences** (imperial or metric), the same units Key Results
shows; units are written in plain text (`ft-lbf`, `deg/s^2`, `degF`). A
MATLAB file assigns the numbers to the matrix `hve_data` (time in column 1)
and the column titles to the cell arrays `hve_columns`, `hve_vehicles`,
`hve_groups`, `hve_names` and `hve_units`. A value the run did not produce is
left empty in CSV and ASCII files and is `NaN` in a MATLAB file.

After **Export**, the dialog reports what it wrote, or why it failed.

!!! note "HVE Studio"
    HVE's dialog lists saved **export formats** (`.hxp` files). An `.hxp` is a
    saved variable *selection*, not a kind of output file; HVE Studio uses the
    event's Variable Selection instead and writes no `.hxp`. HVE wrote only the
    comma-separated file; the tab-separated and MATLAB forms are HVE Studio
    additions with the same numbers.

![The Export Variables dialog](../images/hvn-01-export-variables.png)
*The Export Variables dialog, before the event has been run: Export is unavailable and the dialog says why.*

<!-- NAV -->

---

← Previous: [Chapter 4C: Vehicle, Environment and Occupant Menus](04c-vehicle-environment-occupant-menus.md)  |  [Index](README.md)  |  Next: [Chapter 5: View Menu](05-view-menu.md) →

<!-- /NAV -->
