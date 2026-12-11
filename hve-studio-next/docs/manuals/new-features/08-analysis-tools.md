# Analysis Tools

!!! tip "New in HVE Studio"
    The analysis tools are HVE Studio's own: on the **Tools** menu **Quick
    Case (Text)**, **Vehicle Package**, **Provenance**, **EDR
    Import** and **Motorcycle Analysis**, and on the Event Designer's
    **Results** stage the event's **Monte Carlo** analyses. This chapter
    describes Quick Case, Monte Carlo Analysis and Motorcycle Analysis; the
    other three, and Case Intake (the review step of a Quick Case that creates a case), are in
    [Case Intake and Vehicle Data](12-case-intake-and-vehicle-data.md). **Audit
    Log** and the input **Limits** (Output Settings) take the place of similar HVE facilities.

The Tools menu also holds **Cameras**, **Measure** and **Audit Log**;
**Preferences** and **Style Editor** are on the **Options** menu. See
[User Preferences](../01-user-interface/PrefDlg.md) and [Cameras](05-cameras.md).

## Quick Case (Text)

**Tools › Automatic Tools › Quick Case (Text)...** builds an event from a sentence.

![Quick Case](images/hvn-quick-case.png)

### Describe in words

The top of the window reads ordinary English, with no model and nothing sent anywhere.
Positions are **map coordinates**: +X is **east** and +Y is **north**, and a direction is a
compass word or bearing (north, west, north-east, "bearing 90"). The case itself stays SAE;
the sentence is converted at one place, and the review shows both.

*Create a case with a 2020 Honda Accord and a 2016 Ford F-150. Put the Accord at X = 200,
Y = 0, facing west at 50 mph. Put the F-150 at X = 0, Y = 200, facing south at 45 mph.
Use SIMON.*

1. Write or edit the sentence. The list under it shows each change in both frames (map X, Y
   and bearing, and the case's x, y and heading), with the words each value came from.
   Anything the sentence did not say is listed as **Not stated**, an ambiguity appears as a
   **Question**, and a value with no unit or an impossible one is **Rejected**: nothing is guessed.
2. A sentence that creates a case: under the changes, the list says which vehicle data is on offer
   for each vehicle it names (or replaces): how many records in the vehicle databases installed here
   match its make, model and year and the best few, or that it will be the generic vehicle, scaled to
   the values stated. Nothing is picked for you. **Review in Case Intake** opens Case Intake with the
   vehicles filled in, where you choose each vehicle's data and press Build.
3. A sentence that changes the vehicles already in the active event ("move the Accord 20 feet
   north", "face the F-150 east", "use EDSMAC4"): the list shows **Before -> after** for each value
   it would change, in both frames (map X east, Y north and the compass bearing, and the case's x, y
   and heading), taken from the same numbers that are then written. **Apply to the active event**
   writes it as one undo step, and each value written is recorded in **Tools › Provenance** as
   stated, with the words it came from.
   The reader knows which vehicles the active event has. A vehicle is found by its name, by "vehicle 2"
   or "V2", or as "the first / second vehicle". "The other car" is the one that was not named just before,
   when there are exactly two. "Both vehicles" or "all the cars" applies one change to each (a position
   is refused for several at once: they would land on the same point). If the case has only one vehicle,
   a sentence that names none means that one, and the list says it assumed so. "It" or "that one" means
   the vehicle the previous sentence was about (with nothing before it, that is a question). A type word,
   "the truck", "the SUV" or "the sedan", is matched against the model names of the vehicles in the case and
   used only when exactly one fits; the list says which vehicle it chose. A color ("the red car") is never
   matched, because the case holds no colors, and neither is a sentence that names two vehicles by type.
   Anything it cannot tie to exactly one vehicle becomes a **Question**.
   A placement can also be measured from another vehicle, in that vehicle's own frame: "put the F-150 30
   feet behind the Accord", "place the Accord 50 feet to the left of the F-150", "12 feet in front of" or
   "ahead of". Behind and ahead run along the reference's heading, left and right across it. The reference's
   position and heading are read at the moment the change is applied, after the other changes in the same
   sentence, so "put the Accord at X = 200, facing west, and the F-150 30 feet behind it" lands behind where the
   Accord will be. When a case is being created the reference must have stated its position and heading, since
   "behind" has no meaning without a heading; otherwise the sentence is refused and says what is missing. A
   vehicle cannot be placed relative to itself, and a placement and an explicit position together are refused.
4. A sentence that says to run it only shows **Run the active event**: a sentence never
   starts a run, and never changes the case because it asked for one.

### Fixed-grammar entry

1. Type a description in the text box, for example:

    *SIMON event with two vehicles, vehicle 1 at (0, 0) heading 0 speed 50 mph,
    vehicle 2 at (12, -3) heading 180 speed 30 mph*

2. Read the **Preview**, which shows how the sentence was understood: the
   method, and for each vehicle its position (meters), heading (degrees) and
   speed. If the sentence cannot be read, the preview says why.
3. Press **Build Case**, or **Build & Run** to build and solve it at once.

What it recognizes:

| Item | How to write it |
| --- | --- |
| Method | One of the words `SIMON`, `EDSMAC`, `EDSMAC4`, `EDCRASH`, `EDGEN`, `EDHIS`, `GATB`. With none, SIMON. |
| A vehicle | A pair of numbers, its **x y** position in **meters** — `(12, -3)` or `12 -3` — one pair per vehicle, up to 20 |
| Vehicle type | A word before the position: `car`, `sedan`, `pickup`, `van`, `suv`, `truck`, `semi`, `bus`, `trailer`, `barrier`, ... (default passenger car) |
| Heading | After the position: `heading`, `hdg`, `facing`, `yaw`, `bearing`, `direction` followed by degrees |
| Speed | After the position: a number with a unit — `mph`, `km/h` (or `kph`), `m/s` — or `speed`, `spd`, `doing`, `going`, `moving`, ... followed by a number, which is taken as **mph** |

Each vehicle described is a new vehicle seeded from a generic vehicle of its
type (the sentence says where it is and how fast, never which car it is), and
the event is a **new** event added to the case and made active; existing events
and vehicles are kept. Building is disabled while results are on screen.

!!! note "HVE Studio"
    Quick Case only sets method, position, heading, speed and vehicle type.
    Replace the generic vehicles' data with real data, and check the event's
    other inputs, before treating the result as a reconstruction.

## Vehicle Package, Case Intake, Provenance, EDR Import

**Tools › Automatic Tools › Vehicle Package...**, **Tools › Automatic Tools ›
Provenance...** and **Tools › Automatic Tools › EDR Import...** (and Case Intake, through Quick Case) put what is known about a crash
into the case, and record where each value came from. They are described,
with the vehicle's **Aboard** list and **Crush Stiffness from Crash Tests**, in
[Case Intake and Vehicle Data](12-case-intake-and-vehicle-data.md).

## Monte Carlo Analysis

**Event › Monte Carlo...** opens the **Monte Carlo** tab of the Event Designer's
**Results** stage. A Monte Carlo analysis propagates the uncertainty in a few
inputs through the **active event**, solving it many times, to put bounds on a
result. Each event keeps a **list** of its analyses, saved with the case: run
one for speed and another for friction, and show one, the other or both in the
3-D view, each in its own colors.

![Monte Carlo Analysis](images/hvn-monte-carlo.png)

### The list of analyses

**Analyses of this event** has one row per analysis:

| Column | Meaning |
| --- | --- |
| **Show** | Draw this analysis's points in the 3-D view |
| **Rest** | Draw each vehicle's rest position for every run, in the color beside it (click the swatch to change it) |
| **Impact** | Draw every run's impact point, in the color beside it |
| **Name** | The analysis's name; type to rename it |
| **Runs** | How many runs it holds (*partial* when its batch was canceled); click to show its results below |
| **Result** | The result it reports |
| **X** | Delete the analysis. **Edit › Undo** brings it back |

**Point size** sets how large the points are drawn. The points of every shown
analysis of the active event stay in the view whatever panel is open.

### Setting up a new analysis

**New analysis** holds the setup of the next one. **Name** is its name
(*Analysis 2*, and so on); **Copy setup from the selected one** fills the setup
from the analysis selected in the list.

**Sampling**

| Field | Meaning |
| --- | --- |
| **Runs (N)** | How many solves (1–100 000; default 200) |
| **Seed** | The random seed (default 12345). The same seed and settings give the same batch, run for run. |
| **Method** | **Random** sampling, or **Latin Hypercube** (default), which covers each input's range more evenly for the same N |
| **Parallel workers** | How many solves run at the same time (1–64; default 1) |

**Uncertain inputs** — any number the active event reads can be an input: a
speed, a position, a weight, a tire's friction, a spring rate, a crush
coefficient, a driver-control table row. The table has one row per input:

| Column | Meaning |
| --- | --- |
| **Input** | What is varied, named by its vehicle (by its slot in the event), axle and side, and its unit |
| **Distribution** | Normal (mean, std), Uniform (min, max), Triangular (min, mode, max) or Lognormal (mu, sigma) |
| **p1**, **p2**, **p3** | Its parameters, in the units set in Preferences (a lognormal's mu is of the logarithm of the value in that unit) |
| **Check** | Solve the event at this input's low and high ends and show how far the result moves (below) |
| **X** | Remove the input |

There are three ways to add one:

- **Right-click a number** in any dialog — a vehicle's tire, the event's
  positions and velocities, the environment's friction — and choose **Vary in Monte Carlo**. Where the same field is on every wheel or axle of that vehicle,
  **Vary all N scaled together** adds one input that multiplies every copy (so
  their differences are kept), and **Vary all N as one value** writes one
  sampled value into every copy. A number the event does not read (a display
  setting, another engine's field, a vehicle not in the event) is told so
  instead.
- **Add Input...** lists every number the event reads, by group (each
  vehicle's mass and inertia, tires, brakes, suspension and steering, crush
  stiffness, positions and velocities, ...; the event's settings; the
  environment), with a **Search** box. Each field has **Add**, and a field with
  several copies has **Scaled together** and **As one value**. **Surface
  friction (every tire, scaled)** adds the friction input below.
- The first setup offers impact speed (Normal, centered on the case's own
  value) and **Surface friction (mu)** (Uniform, ±0.1 around the case's own
  value), which scales every tire's friction and friction-table rows by the
  sampled value over the case's own.

A new input starts as a Normal centered on the case's value, with a standard
deviation of 5% of it (or a fixed step for a number that can be zero: 0.1 m of
position, 1°, 1 mph, 0.05 s). A number HVE Studio does not know the unit of is
shown as the case stores it, and its row says *as stored*.

**Check** solves the event twice, with the input at its low and high ends (a
Normal's ±2 standard deviations, a range's ends), and shows how far the first
result moved at each end; hover it for every result. **no effect** means
nothing the event reports changed at either end: the engine does not read that
number in this case (for example, a tire's single friction value when its tire
has a friction table, which the engine reads instead). **!** means a run ended
differently from the event as it stands.

**Output** — **Primary result**: the result to summarize: delta-V of
vehicle 1 or 2, final speed of vehicle 1 or 2, rest X or Y of vehicle 1, or
heading change of vehicle 1 (degrees). Speeds and distances are shown in the
units set in Preferences; the exported CSV and HTML report keep the solver's own
names and units (`delta_v_v1_kmh`, `rest_x_v1_m`, ...).

Press **Run as a new analysis**. The batch runs in the background with a
progress bar; **Cancel** stops it and keeps the runs completed so far (marked
as partial). When it finishes it is **added** to the list in new colors:
nothing already in the list is changed or replaced.

!!! warning "Each run is a full solve"
    Every run solves the event with the real engine, in its own solver process.
    Thousands of runs of a slow event take a long time; start with a few hundred
    and watch the **Convergence** section to see whether more are needed.

### Sensitivity screen

**Sensitivity screen** answers "which inputs does this result depend on?"
before an analysis is set up. **Screen this event** solves the event with each
group of inputs at a low and a high value and ranks the groups by how far the
result moved:

| Control | Meaning |
| --- | --- |
| **Step, % of the value** | The low and high are the value less and plus this (default 10%) |
| **x fixed steps** | For a number that can be zero, a fixed step instead (0.1 m, 1°, 1 mph, 0.05 s); this multiplies them |
| **Solver settings too** | Also move the integration steps, durations and tolerances (off by default) |
| **Ranked by** | The result to rank by: the largest rest-position shift, each vehicle's rest shift, heading change, delta-V and PDOF (impact speeds for EDCRASH) |

The screen starts with groups (a vehicle's tires, its brakes, its positions and
velocities, ...), so a large case takes a few dozen solves rather than
thousands. Each row shows the change at the low and high ends and a bar for
each; **Break down** screens a group's fields one at a time, and a field's
copies one wheel at a time. Numbers that can be zero and mean "off", and
display settings, are left out.

The **noise** beside **Ranked by** is how far the result moved when every input
was nudged by a millionth: a change no larger than that is the event's own
numerics, and its row is grayed and marked *(noise)*. **ends differently** marks
a row where a run stopped at another point than the event as it stands.
**Add the top inputs to the next analysis** adds the top N inputs above the
noise to **Uncertain inputs**, each with the screen's step as two standard
deviations.

### Reading the results

**Results:** *name* shows the analysis selected in the list: its setup in one
line, then

- **Result** — which result to summarize (any the runs carry), and **Report
  exceedance** — also report the probability that it exceeds a threshold **t**.
  Both are kept with the analysis.
- **Confidence intervals** — N, mean, median, standard deviation, minimum and
  maximum, the 90% interval (5th to 95th percentile), the 95% interval (2.5th to
  97.5th), and the exceedance probability if asked for.
- **Sensitivity (Spearman rank correlation)** — one bar per input: how strongly,
  and in which direction, the result rises or falls with it.
- **Convergence** — the running mean and the width of its 95% interval as N
  grows. If the width is still falling steeply at the last run, more runs would
  narrow the answer.

### Export and audit

The **Export & audit** section of the results has three buttons:

| Button | Writes |
| --- | --- |
| **Export raw CSV** | `mc_dataset.csv`, one row per run |
| **Write HTML report** | `mc_report.html`, a self-contained report (print it to PDF from a browser), and a tamper-evident audit record of the batch |
| **Verify audit chain** | Checks that the audit records written this session are intact |

The files are written to HVE Studio's working directory. The audit chain lasts
for the session.

## Motorcycle Analysis

**Tools › Motorcycle Analysis...** has two calculators for the questions a
motorcycle case usually asks first. They work from measured evidence, not from
a solved event. (For simulating a motorcycle, see [Motorcycles](09-motorcycles.md).)

![Motorcycle Analysis, Cornering tab](images/hvn-motorcycle-analysis.png)

### Cornering

Could the machine have held that curve at that speed, and how far over would it
have been?

1. **Machine** — **From the case** (the case's first Motorcycle-type vehicle)
   or a machine from HVE Studio's library. A library machine marked
   *class-typical* has plausible proportions for its type, **not** measured
   data: fine for "what would a bike like this do", not a basis for a finding
   about a particular motorcycle.
2. Enter the **Curve radius**, the **Surface friction** and the **Speed in
   question**, in the units set in Preferences.

The window reports:

- **Limit** — the maximum speed round that curve on that surface, and the lean
  it needs. Above 50° it warns that most road machines would ground out first,
  so ground clearance, not friction, is probably the real limit.
- **At the speed in question** — the lateral acceleration and the friction it
  needs; the lean needed (with the point-mass and knife-edge-tire estimates for
  comparison — the tire's width adds several degrees); the steer angle (and what
  a linearized model would say); and whether the speed **exceeds** the limit or
  is within it, by how much.

### Slide to rest

How fast was it going when it went down? Once down, the machine and the rider
slide to rest **independently**, at different drag factors, so each slide is a
separate estimate of the **same** separation speed.

1. For the **Machine** and for the **Rider**, enter the **Slide distance** and
   a **Drag factor low/nom/high**.
2. The window gives each one's speed with its range, and says whether the two
   ranges **overlap** — consistent, with a combined estimate — or **do not
   overlap**, which means they cannot both be right: check the drag factors,
   the measured distances, and whether the two really separated at the same
   moment.

The default drag factors are commonly cited starting ranges, not measurements.
Source them for the surface and the evidence in your own case.

## Audit Log

**Tools › Audit Log...** lists, with a timestamp, actions taken in this
session: a new case, cases opened and saved, simulation runs (including a
failed or canceled run) and resets, undo and redo, glTF exports (with the
summary of what was written and what could not be carried), published bundles,
and playback-sequence actions.

| Button | Does |
| --- | --- |
| **Clear Log** | Empties the list |
| **Print...** | Does nothing yet |
| **Close** | Closes the window |

!!! note "HVE Studio"
    The log is kept for the session only: it is not saved with the case or to a
    file, and the *User* column always reads *analyst*.

## Limits (Output Settings)

**Options › Output Settings... › Limits** edits the lower and upper bounds that several
vehicle dialogs use for their fields — Tire Data, Steering System, Advanced
Suspension and Brake Assembly. A value dragged or typed in one of those
dialogs is held within its bounds.

![The Limits tab](images/hvn-limits-editor.png)

- Fields are grouped by section (Tire, Susp, SuspData, RollSteer, Brake, SCam,
  Disc, Steer, ...); **Search** filters by name.
- **Min** and **Max** are edited in place.
- **Save to File** writes them to `hve_limits.ini` in HVE Studio's working
  directory; that file is read when HVE Studio starts.
- **Reset Defaults** restores the built-in bounds (for this session, until
  saved).

!!! warning "Stored units, not display units"
    The Limits tab shows every bound in HVE Studio's internal **SI** units
    (meters, newtons, kilograms, N·m, kPa, ...) regardless of the units set in
    Preferences, and without a unit label. A tire radius bound reads 0.127 to
    0.762 — meters — even when the Tire Data dialog shows inches.
