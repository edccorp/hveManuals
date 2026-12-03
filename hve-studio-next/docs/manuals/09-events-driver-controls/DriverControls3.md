# Driver Controls Brake

Applies longitudinal tire forces that attempt to slow the vehicle.

The **Brake** tab of the [Driver Controls](DriverControls.md) dialog
(**Event › Driver Controls...**).

## Input Method

Selects the type of brake table (HVE's *Table* choice):

A vehicle added to a SIMON, EDVDS or EDVSM event, however it is added (Event
Information, Quick Case, the vehicle library or Case Intake), or an event switched
to one of them, starts with **At Driver** for both throttle and brake until its
tables are edited; the other methods have no pedal path and start with **% of Friction**.

- **At Driver** — HVE's *Pedal Force*. The vehicle's brake system model
  converts the pedal input to brake torque, and thus longitudinal force, at
  each wheel. This is the only option that engages the vehicle's brake system
  (and Brake Designer) data. In SIMON it is also the only method under which
  the yaw stability control runs.
- **Wheel Force** — a table of brake force (attempted longitudinal force
  decelerating the vehicle) versus time at each wheel, one column per wheel
  (*A1-R*, *A1-L*, ...), in the units set in Preferences. Enter magnitudes. The
  force is applied as entered and does not scale with the wheel's load, so an
  unloaded inside wheel keeps its full force.
- **% of Friction** — HVE's *Available Friction*: the fraction (0 to 1) of the
  currently available tire friction force used for braking. The simulation
  multiplies the entered value by the current tire friction and vertical load.

A note beside the method says what the values mean.

## Data Grid

- Under **At Driver**, the table is HVE's **pedal force** table,
  *Time (s) → Pedal force* in the units set in Preferences, used as entered. A
  note above it gives the full-pedal force of the vehicle's brake system (the
  top of its brake-pressure curve). A case that has only a 0–1 brake table (one
  made in an earlier version, or a vehicle that has not had its table edited
  yet) shows it as the force it stands for, each value times the full-pedal
  force; the first edit stores the pedal-force table. A pedal-force table whose
  entries are all zero is labeled as a driver who never braked — it is real
  data and is sent to the engine.
- Under **Wheel Force**, the per-wheel force table, with **Add** and an **X**
  per row. With no rows entered, the run falls back to % of friction.
- Under **% of Friction**, **Table** chooses a single *Time (s) → Brake* table
  (0–1) applied to every wheel (**One value for every wheel**), or a per-wheel
  table (**Per wheel**: HVE's, when the case carries one, or one started from the
  single-value table), which overrides it.

See [Driver Controls](DriverControls.md#editing-a-table) for editing tables.

Anti-lock is set on the vehicle, per wheel in Brake Assembly and in the ABS /
Brake Design dialog (Vehicle menu); the **Brake** tab of **Event › Wheels...**
can force it on or off for one event.

!!! note "HVE Studio"
    HVE's **Copy Cell** and **Copy Row** buttons are the **Copy** button and
    Ctrl+C on a selection of cells or rows (see Throttle above).

<!-- NAV -->

---

← Previous: [Driver Controls Wheel Data](DriverControls2.md)  |  [Index](README.md)  |  Next: [Driver Controls Throttle](DriverControls4.md) →

<!-- /NAV -->
