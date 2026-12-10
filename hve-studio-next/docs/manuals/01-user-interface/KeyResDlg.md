# Key Results Dialog Box

HVE displays a separate Key Results window, titled *Key Results-\<object name\>*, for each human and vehicle in the event. HVE Studio has **one Key Results panel** for the active event, with a column per vehicle. Open it with **View › Key Results** or **Output › Key Results...** in the Event or Playback editor; it is not available in the Human, Vehicle or Environment editors. Like every panel it can be docked or floated. The same panel is the **Key Results** tab of the Event Designer's **Results** stage, beside the Output Graph and the Results HUD. Values are shown in the units set in Preferences. The **HVE Reports...** button at the top of the panel opens the HVE Reports window (the same one as **Output › HVE Reports...**).

## Event

Once more than one event has been run, an **Event** list sits beside **HVE Reports...**. **Active event** (the default) follows the active event, and in Playback the selected sequence; the list names it, for example *Active event: 2 Barrier*. Choosing an event shows that event's results instead, read where they are held: the active event and the 3-D view do not change, and nothing is run again. In the Event editor the panel goes back to the Event editor's event whenever you move to another event there. **Output › New Key Results Window** opens another window, *Key Results 2* (up to *Key Results 4*), on an event of its own, so two events' results can sit side by side; each window has its own table, scroll position and cell selection. The **vs. original HVE** section is shown only for the active event's own run.

The panel has three collapsible sections. Their order can be changed and is remembered.

## Summary

The event's headline results, one column per vehicle: for example impact speed, initial velocity, Delta-V (acceleration based and velocity based), PDOF, impact duration and force, collision energy loss, damage energy, separation speed, final speed, maximum speed, distance traveled, heading change, maximum accelerations, yaw rate and side slip, final position, time to rest, occupant peak accelerations and HIC exceedance, and the number of damaged vertices. Which rows appear depends on the event's calculation method: a reconstruction shows its reconstruction results, a simulation its trajectory results. A simulation's collision results -- Delta-V, PDOF, the pulse's duration and force, the energy and the damaged vertices -- are not in this table: a run can have several impacts, and the simulation reports each one, with its pulse start and end, peak acceleration and force, Delta-V and PDOF, on **HVE Reports** › **Damage Data**.

## vs. original HVE

When the case was opened from an HVE file that carries HVE's own saved results, this section compares HVE Studio's results with HVE's: **Vehicle / quantity**, **Ours**, **Original HVE**, **Difference** and **at t** (the time compared).

## Variable Output

A table of the variables chosen for this event, one row per output time step. It is HVE's key variable grid, shown for the whole run rather than for one instant.

### Select Variables...
Opens the [Variable Selection Dialog Box](../11-reports-output/VarSelDlg.md) to choose the table's columns. Each event keeps its own selection, and the Output Graph keeps a separate one.

### Export CSV...
Writes the table to a CSV file. The file includes every selected variable even when the table shows only the first ones.

### Copy table
Copies the whole table to the clipboard as tab-separated text, so it pastes straight into Excel (or any spreadsheet) one value per cell, with no import step. The copy has three heading rows, as HVE's Variable Output copy does:

| | V1 Tutorial - Ford Escort | V2 ... |
|---|---|---|
| Time | CG X | CG X |
| (s) | (ft) | (ft) |

The first row names the vehicle (or occupant) each column belongs to, whether or not **Vehicle name in column titles** is on; the second names the variable, with the wheel position for a wheel or tire variable; the third gives its units. The values follow, one row per time step, as plain numbers with no thousands separators. A value the run did not compute is an empty cell.

### Selecting and copying cells
Drag over the table to select a block of cells; drag down the **Time** column to select whole rows. **Shift**+click extends the selection from the last cell clicked, and **Ctrl+A** selects every row. **Ctrl+C** copies the selection, with the same three heading rows and the Time column, ready to paste into Excel; with nothing selected it copies the whole table. **Escape** clears the selection. A plain click on a row still moves playback to that instant; a drag selects without moving it. Columns copy in the order and with the visibility shown, so a column you dragged elsewhere or hid from the header's right-click menu copies the same way.

### Follow playback time
Highlights the row at the current playback time and brings it into view whenever the
time moves to another row (playback, the scrubber, the keys). While it is on, the mouse
wheel scrolls the table and the time follows the row in the middle of the view, so the
3-D view and the scrubber show the same instant without the table jumping; the
scrollbar scrolls the table alone, so you can scroll to a row and click it to go there.
**Shift**+wheel scrolls the columns sideways. With it off, the wheel scrolls the table
without changing the time.

### Group columns by Variable / Vehicle, Vehicle name in column titles
Arrange the columns by variable or by vehicle, and prefix each column title with its vehicle.

## In the Playback editor

With a playback sequence selected, the panel follows the **sequence** rather than the active event:

- **The columns are the sequence's vehicles**, in the order they first appear over its tracks, so a vehicle that only a later event moves still has a column.
- **Summary** shows one block per event on the timeline, headed with the event's name and the time it starts on the master clock. An event that has not been solved says so; run it with **Run All Events** in Playback, or in the Event editor.
- **Variable Output** is sampled on the sequence's master clock, and its time column is that clock: the same time the transport, the playback cursor and **Follow playback time** use. Each vehicle's value comes from the event that places that vehicle at that instant, exactly as the 3-D view draws it, so a row can hold values from two events.
- Occupant variables are read from the active event, at that event's own time on its track, and are blank where the active event is not on the timeline.
- **vs. original HVE** compares one event with HVE's saved run, so it is not shown here; open the event in the Event editor to see it.

With no sequence selected, the Playback editor shows the active event as the Event editor does.

Click a row to move playback to that instant (drag to select cells instead). A value the run did not compute (for example a channel that is not finite) is shown as `--` rather than a number. Variable names that no engine computes carry *(not computed)* in their name, and they read zero for every run — in HVE as well.

Position (X, Y), heading and speed are chosen with **Select Variables...** like any other channel. **Output › Export Variables...** writes the selected variables to a file, with a choice of format, interval and coordinate system.

!!! note "HVE Studio"
    One panel for the event instead of one window per object, and a full time history instead of the value at the current time step. The **Select Variables...** button is available for every event.

!!! tip "New in HVE Studio"
    The **Summary** and **vs. original HVE** sections, and CSV export. **Copy table** and **Ctrl+C** copy as HVE's Variable Output did (Ctrl+C), tab-separated under vehicle, variable and units rows.

See also the *Key Results* preference in HVE's User Preferences dialog, which HVE Studio does not have ([User Preferences Dialog Box](PrefDlg.md)).

<!-- NAV -->

---

← Previous: [Camera Setup Dialog Box](CameraSetDlg.md)  |  [Index](README.md)  |  Next: [Light Editor Dialog Box](LightEdDlg.md) →

<!-- /NAV -->
