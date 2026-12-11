# Driver Controls

The **Driver Controls** dialog holds the time tables that describe how the
driver attempted to control the vehicle: steering, braking, throttle and gear
selection. Open it from **Event › Driver Controls...** in the Event editor
(F5). It is enabled for the simulation methods and for EDCRASH.

![Driver Controls dialog for a SIMON event](images/hvn-driver-controls.png)

The vehicle header at the top picks which of the active event's vehicles to
edit; it offers only vehicles in the event. As in HVE, driver controls are
stored **per event per vehicle**, and the dialog says which event's tables are
being edited. An edit made while that event's results are on screen marks them
out of date.

The tabs depend on the method:

- **EDCRASH** — a single **Wheel Data** tab. See
  [Driver Controls Wheel Data](DriverControls2.md).
- **Every other method** — **Throttle**, **Brake**, **Steer** and **Gear**
  tabs ([Throttle](DriverControls4.md), [Brake](DriverControls3.md),
  [Gear](DriverControls5.md); Steer is below).
- For a method that does not read driver tables (EDHIS, GATB) a note at
  the top says so.
- For SINGLETRACK the Gear tab is not shown. The **Throttle** tab is shown only when the event's
  **Dynamics model** is **Nonlinear**, which reads the throttle as a fraction of the rear tire's grip
  (see [Driver Controls Throttle](DriverControls4.md)); the Whipple model holds its speed and reads the
  Brake and Steer tables only.

!!! note "HVE Studio"
    The HVE Driver (path follower) is the **Path Follower** tab of this dialog,
    as in HVE; **Event › Path Follower...** opens Driver Controls on it. For EDGEN,
    which has no driver tables but walks the path's waypoints, it is the only tab.
    See [Driver Controls Path Follower](DriverControls7.md).

### Editing a table

A graph above each table draws it as the engines read it: straight lines between
rows in time order, the first and last values held beyond the ends. It is also a
curve editor, like Blender's Graph Editor: each row is a **key** on the curve.

- **Click** a key to select it; **Shift+click** adds it to or removes it from
  the selection. Selected keys are orange, and their rows are highlighted in
  the table (selecting rows in the table selects the keys).
- **Drag** a selected key to move every selected key in time and value, or,
  as in Blender, press **G** over the graph to pick the selected keys up: they
  follow the mouse with no button held, and a **click** or **Enter** puts them
  down (**Esc** or a right click puts them back). While moving, **X** keeps the
  move to time only and **Y** to the value only (press again to free it); the
  line under the graph says which. A value stays inside the column's allowed
  range. When the keys are put down the rows are put in time order. **Type a
  number** while moving with G to move by exactly that much -- in value, or in
  time after **X** (G, X, 0.25, Enter moves the keys 0.25 s later); Backspace
  takes a digit back.
- **Typed values**: with keys selected, a row above the graph shows how many,
  a choice of **Set to** or **Move by**, and **Time** and **Value** fields. Type
  a number and press **Enter**: under Set to every selected key takes that time
  or value exactly; under Move by each moves by it (a negative number moves it
  earlier or down). A field left empty changes nothing.
- **Snap** (above the graph, on by default) lands a moved key on round steps
  of time and value that follow the zoom, about a fortieth of the view (0.05 s
  across a 2 s view); hold **Ctrl** while moving to do the opposite. The choice
  applies to every graph.
- **Drag on empty space** to select the keys inside a box (**Shift** adds to
  the selection).
- **Double-click** or **Ctrl+click** empty space to add a key there.
- **Delete** removes the selected keys (the last row stays). **X** does not
  delete: during a move it locks the move to time.
- **Mouse wheel** zooms the time axis about the pointer, **Ctrl+wheel** zooms
  the value axis, a **middle-button drag** pans, and **Home** or **Fit** (above
  the graph, beside Snap) shows every key again. With Num Lock on, the keypad's
  **7** (its Home key) fits too.
- A value typed in the table that falls outside a zoomed view refits the view,
  so a pedal force typed as 120 lbf into a graph left at 0 to 1 shows the key
  rather than a vertical line. A key dragged out of the view in the graph itself
  leaves the view as it is.
- Faint lines mark the column's usual range. Hover a key to read its time and
  value. The **(?)** after **Fit** lists these mouse and key actions.

Each row is a number (**#**), a **Time (s)** and a value. A cell is never
changed by dragging the mouse: click a cell to select it, then type a number to
replace its value, or double-click it (or press Enter) to edit the value in
place. A time typed out of order puts its row where
it belongs in time when you leave the cell, and the rows are numbered again.
The buttons are **above** the table: **Add** appends a row at the table's own
time step after the last (half a second for a first step); **Sort by Time** puts
the rows in time order; **Delete selected** removes the rows selected on their
numbers; **Delete to end** removes the first selected row and every row after
it; **Copy** and **Paste** are described below. **X** at the end of a row deletes that row (the last
remaining row cannot be deleted). A per-wheel table (one column per wheel,
headed *A1-R*, *A1-L*, ...) has the same buttons above it. Side **R** is the
right wheel. Under **% of Friction** the Throttle and Brake tabs have a **Table**
choice: **One value for every wheel** (the table below sets every wheel alike)
or **Per wheel**, which starts a per-wheel table from the one-value table, each
wheel at its value, and overrides it. Choosing **One value for every wheel**
again discards the per-wheel table; a note under the choice says that
**Edit › Undo** (Ctrl+Z) brings it back.

The tables edit like a spreadsheet:

- **The blank row** — every table ends in an empty row marked **+**. Type a
  value into it and it becomes a row (its time continues the table's step when
  you type the value first). **Enter** moves down to the same column of the
  next row -- the blank row after the last -- so a column of values is typed as
  value, Enter, value, Enter. **Tab** moves across: a time typed into the blank
  row and Tab makes the row and opens its value cell, which starts at the
  table's own value at that time, ready to be typed over. The blank row is never
  stored, so there is nothing to remove afterward. Escape leaves a cell without
  changing it.

- **Paste** — copy the rows from a spreadsheet, a report (a CDR report's
  pre-crash table, for example) or a text file, and either press Ctrl+V while
  typing in a cell, which fills the table from that cell down and across, or
  click **Paste**, which replaces the whole table, first column first. Columns
  may be separated by tabs, commas, semicolons or spaces; a line with no number
  (a heading) is skipped, and a unit after a number (`30 deg`) is ignored. Rows
  are added as needed. Values are read in the units the columns show.
- **Tab** out of the last cell adds a row and moves into it, so a table can be
  typed row after row without the mouse.
- **Select cells** by dragging across them or with Shift+click: the selection
  is a block of cells, and the rows it covers are the selected rows.
- **Select rows** on their numbers: click one, Shift+click for a range,
  Ctrl+click to add one, or drag down the numbers. **Delete selected** or the
  Delete key removes them together; **Delete to end** truncates the table from
  the first selected row. Escape, with the pointer over the table, clears the
  selection.
- **Copy** — Ctrl+C copies the selected cells (or the selected rows) as
  tab-separated text, which a spreadsheet such as Excel pastes into as many
  cells, and which another table pastes back. The **Copy** button above the
  table does the same, or copies the whole table when nothing is selected.
  Ctrl+V with cells selected pastes at the top-left selected cell.
- **Limits** — each value column has HVE's two ranges (Output Settings ›
  Limits). A value outside the **usual** range (a pedal force over 400 lb, a
  steering-wheel angle past ±900°) is accepted with a note under the table
  asking you to check it. A value outside the **allowed** range (0 to 1 for a
  throttle or brake fraction, over 1000 lb of pedal force, past ±3600° of
  steering-wheel angle) is not accepted: the cell keeps its value and the note
  says why. A pasted block with any such value is not pasted at all, and the
  note names the first one. Times have no limit. Right-click a value cell for
  **Edit limits...**.

!!! note "HVE Studio"
    HVE's **Copy Cell** and **Copy Row** buttons are the **Copy** button and
    Ctrl+C on a selection of cells or rows.

## Steer

Applies steer angles that attempt to steer the vehicle.

**Steering-wheel table** — *Time (s) → Angle (deg)*: steering-wheel angle, +right
(clockwise) / −left. HVE's ranges apply: usual ±900°, allowed ±3600°. The engine divides it by each
axle's steering gear ratio to get the nominal road-wheel angle. This is HVE's
*At Steering Wheel* table.

**At the tires** — when the case carries an HVE *At Axle* table (one column per
wheel), it is shown above the steering-wheel table with a note that it
**overrides** it. These are road-wheel angles: the steering gear ratio and
Ackermann geometry are bypassed, and a non-steerable axle's entries are ignored
by the engines. **Table** › **At Steering Wheel** returns to the steering-wheel table
(Edit › Undo brings the At Axle table back).

!!! warning "Not in HVE Studio"
    - A new *At Axle* (at the tires) steer table cannot be created in the
      dialog; it comes from an imported HVE case.
    - The **Use Ackermann Steering** check box.

!!! note "HVE Studio"
    For a **motorcycle** -- a SINGLETRACK event, or a SIMON event with a
    Motorcycle in it -- the steer table is not a steering angle. **Table means**
    on the Steer tab (the same option as in Method Options) says what it is: the
    **steer torque** at the bars (N·m), or the **commanded lean** (deg, + =
    leaning right) that the rider countersteers into and holds, so the machine
    leans and turns. It is the motorcycle's one rider table: a case saved before
    this version with a separate **Lean** table has it moved into the SIMON
    event's steer table, read as a commanded lean, when it is opened. In SIMON the
    rider reads it while the single-track model carries the machine; SIMON itself
    never reads it as a steering angle, and after a hand-back it steers straight
    ahead (the run status says so).

    A **steer torque** is added to what the rider does to hold the machine up:
    a pulse leans it briefly the other way (countersteer) and the rider brings
    it back upright. On the seeded motorcycle at 33 km/h, 5 N·m for 0.3 s leans
    it 0.6° and 5 N·m held for five seconds about 0.7°, so to make a turn choose
    **Commanded lean**. With the **Rider** set to **None** (Vehicle Designer ›
    Steering) the torque alone steers it, and a few N·m held puts it down. The
    run status names SIMON's roll surrogate only when SIMON carried the machine.

## Lights

!!! note "HVE Studio"
    HVE's **Lights** page is a window of its own, **Event › Lights...**,
    enabled for SIMON and EDSMAC4, the methods that switch a vehicle's lamps.
    For each lamp the vehicle's body file defines it sets **Is Active** and the
    activation — **Use Driver Controls** or a **User-Entered** table of **Turn
    On (sec)** / **Turn Off (sec)** times — with **On/Off Cycle Time (sec)**
    and **Min Steer Angle (deg)** where they apply. The lamps themselves are
    defined in **Vehicle › Editors › Vehicle Lights...**.

<!-- NAV -->

---

← Previous: [Contacts Dialog Box](ContactsDlg.md)  |  [Index](README.md)  |  Next: [Driver Controls Path Follower Method](DriverControls1.md) →

<!-- /NAV -->
