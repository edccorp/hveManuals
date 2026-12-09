# Chapter 2 — Program Input

This chapter defines the objects (humans, vehicles and environment) and the event set-up parameters (positions, velocities, acceleration pulse, etc.) used by the GATB analysis. In general, the chapter is divided into the following sections:

- **Objects** — The number of humans and vehicles, and the specific human and vehicle parameters actually used by GATB.
- **Events** — The various options available for setting up and executing a GATB event.

!!! note "HVE Studio"
    Where the inputs live in HVE Studio:

    | Input | HVE Studio |
    |---|---|
    | Human body (segments, joints, ellipsoids) | **Human (F2)** editor › **Human › Human Information** (*Humans* panel) and its *Body Segments…* and *Joint Properties…* buttons |
    | Contact surfaces | **Vehicle (F3)** › **Vehicle › Editors › Contact Surfaces** |
    | Belt installed, anchors, attachment segment, slack | **Vehicle › Editors › Belt Restraint** |
    | Airbag, per seat (installed, timing, contact segments, reaction panels, bag geometry, gas, vent, membrane, ATB gas dynamics) | **Vehicle › Editors › Airbags** |
    | Which humans, which vehicle, restraint worn | **Event (F5)** › Event Information › *Humans in Event* |
    | Where each human starts (seat or position), its pose, pedestrian velocity | **Event (F5)** › Event Information › *Vehicle Initial Conditions* › *Humans* (and its **Body Pose...** button) |
    | Vehicle initial position and velocity | Event Information › *Vehicle Initial Conditions*, or **Event › Position / Velocity** |
    | Collision pulse | **Event › Collision Pulse** |
    | Combined contact materials | Event Information › *Combined Contact Materials* |
    | Calculation options | Event Information › *Calculation Method* › **Method Options…** (*GATB Options*) |

## Objects Overview

The objects used by the GATB model are:

- **Humans** — At least 1 human, either an occupant or a pedestrian, may be studied by GATB. Up to 4 humans can be studied in the same GATB run.
- **Vehicles** — 1 vehicle may be studied by GATB.

  > **NOTE:** In HVE Studio an event holds at most four humans. Event Information accepts more than one vehicle for a GATB event; this manual describes the one-vehicle case.
- **Environment** — GATB uses an environment if present, but it is not required.

> **NOTE:** The environment is used in any HVE-compatible reconstruction or simulation model.

The following sections describe how the human, vehicle, and environment provide the required inputs to the GATB calculation models.

## Human

GATB uses humans created using the Human Editor. In HVE, humans are selected from the Human Database by choosing the following attributes:

- **Location** — The user may choose from any available occupant position (i.e., R/F, L/F) or, alternatively, choose Pedestrian.

> **NOTE:** HVE displays the human motion relative to the vehicle.

- **Sex** — The user may choose Male or Female.
- **Age** — The user may choose Adult or from a list of child ages. See Table 2-1 and Table 2-2.
- **Weight Percentile** — The user may choose from a list of available percentiles. See Table 2-2 and Appendix A (GEBOD Data Pages).
- **Height Percentile** — The user may choose from a list of available percentiles. See Table 2-2 and Appendix A (GEBOD Data Pages).

*(updated: As of HVE Version 10, new humans are added to the case using the GEBOD Human Information dialog rather than the classic database-driven dialog described above. In the GEBOD dialog the user selects a **Subject Type** (Child, Female, Male or User-defined) and a **Basis** for the body generation (Age, Weight, Height, or All — i.e. age, weight and height together); the GEBOD body generator then produces the full 15-segment data set for the requested subject. The classic dialog is still shown when editing humans created from the pre-Version 10 human database. See [Human Information Dialog](../../07-humans/HumanInfoDlg.md) for full dialog details.)*

| Child Ages | Standing Height (inches) | Weight (lbs) |
|---|---|---|
| 3 yr. old | 38.94 | 23.08 |

**Table 2-1: List of available HVE human children**

*(updated: the classic human database also includes 6-, 9- and 12-year-old children; the GEBOD Human Information dialog can generate a child of any age from regression data.)*

| Weight %'s | Height %'s |
|---|---|
| 2.5, 50, 97.5 | 2.5, 5.0, 50.0, 95.0, 97.5 |

**Table 2-2: List of available HVE human adults (available weight and height percentiles)**

*(updated: the original table listed only the 2.5 weight percentile; the classic database provides 2.5, 50 and 97.5 weight percentiles, and the GEBOD dialog accepts arbitrary values when the Basis includes Weight and/or Height.)*

!!! note "HVE Studio"
    HVE Studio generates every body with GEBOD, from the *Humans* panel's **Subject Type** (Male, Female), **Age Group** (Child, Teen, Adult, Senior) and **Weight Percentile** and **Height Percentile** (5th, 25th, 50th, 75th or 95th). An adult or senior is generated from the two percentiles together (HVE's *All* basis), or, with **Basis** set to **Weight and height**, from a stated weight and standing height (HVE's Weight and Height basis, each in pounds or inches rather than a percentile); a child is generated as a 6-year-old and a teen as a 12-year-old (HVE's *Age* basis), from a stated weight and height where given. The 2.5th and 97.5th percentiles and the 3- and 9-year-old children of the tables above cannot be chosen, and there is no *User* subject type. A body imported from an HVE case is kept as HVE stored it. The GEBOD tables are built into HVE Studio.

To add a human to the current case in HVE Studio:

- Choose the **Human (F2)** editor and open **Human › Human Information**. The *Humans* panel is displayed (Figure 2-2).
- Click **Add Human**. A new human is added and its body generated with GEBOD.
- Choose its **Location**: the seat it nominally occupies, or *Pedestrian*.

> **NOTE:** If you choose a seat, the human will be a vehicle occupant. If you choose Pedestrian, the human will be a pedestrian. Which vehicle a human rides in, and where, are set per event in Event Information › *Humans in Event*.

- Choose the **Subject Type**, **Age Group**, **Weight Percentile** and **Height Percentile**. Changing any of them regenerates the body; **Regenerate GEBOD Body** does so on demand.
- Edit the **Name**. The name does not affect calculations.

![Figure 2-2](images/hvn-occupants-panel.png)
*Figure 2-2: The Humans panel in HVE Studio (Human editor, Human › Human Information).*

The following Human Parameter groups are used by GATB:

- Inertias
- Ellipsoids
- Joints

In HVE Studio the segment inertias, ellipsoids and joint locations are edited in the *Humans* panel's **Body Segments…** dialog (choose the segment, then the *Inertia*, *Ellipsoids* or *Joints* tab), and the joint properties in **Joint Properties…**.

The GATB human is modeled with 15 mass segments connected by 14 joints. Refer to *Chapter 4, Calculation Method*, for important details describing how the GATB human model is derived. See Table 1-1 and the GEBOD Data Pages.

The specific data in each of the above parameter groups that are actually used by GATB are defined in Tables 2-3, 2-4, and 2-5.

### Inertias

The Human Inertial Data used by GATB are shown in Table 2-3. This data is obtained from the GEBOD program [7]. See Tables 2-1, 2-2 and the GEBOD Data Pages for a complete list of humans.

| Parameter | Description |
|---|---|
| Segment Weight | Weight of each of the 15 body segments. |
| Segment Principal Moments of Inertia (X, Y, Z) | Rotational inertias of each segment about its principal axes. |

**Table 2-3: List of Inertial Data used in GATB**

*(updated: the table body was blank in the printed manual; the parameters above are the per-segment inertial data carried by the HVE human — the segment mass together with its three principal rotational inertias — and shown in the GATB Human Data output report.)*

### Ellipsoids

Ellipsoids are used for predicting contact forces between the human and vehicle. Penetration of an ellipsoid into a vehicle contact surface results in the calculation of force on the human.

The Human Ellipsoid Data used by GATB are shown in Table 2-4. HVE allows up to 3 ellipsoids per HVE segment. *(updated: the original manual marked this "Not Implemented Yet"; the current HVE human implements up to 3 contact ellipsoids per segment.)*

> **NOTE:** If principal axes are rotated and you choose to show contact surfaces, you will not be looking at a true picture of the human-vehicle interaction. However, the forces will be correctly calculated according to the inputs being considered.

!!! note "HVE Studio: the true picture"
    HVE Studio draws every ellipsoid oriented by its segment alone -- the way GATB solves it -- so what you see is the contact geometry the run uses. GATB hands an ellipsoid's **Principal Axes** to ATB as the segment's principal-axis rotation: they orient the segment's inertia, and the contact ellipsoid itself stays aligned with the segment. (Drawn with those angles, a head with a 42-degree pitch was shown 42 degrees off from the head that meets the vehicle.)

!!! note "HVE Studio"
    **Which ellipsoid takes part in a contact.** HVE's armed contact pairs name an ellipsoid on each body segment, and GATB uses them as follows — identically in HVE and in HVE Studio:

    - **Segment-to-segment (self) contact:** GATB writes ATB only each segment's **first** ellipsoid ("does not look at additional ellipsoids", in GATB's own source). An armed pair whose body ellipsoid is not the first is not tested at all, and one whose target ellipsoid is not the first is tested against the first. HVE Studio keeps that behavior and says how many such pairs the case has, both under the human in Event Information and in the run status.
    - **Segment-to-vehicle-panel contact:** the ellipsoid index is carried and not used; every pair is tested with the segment's contact geometry as ATB builds it.

| Parameter | Description |
|---|---|
| Ellipsoid Name | Up to 30 characters, used to identify the ellipsoid. |
| Ellipsoid Center Coordinates | Segment-fixed x, y, z coordinates of the ellipsoid center. |
| Ellipsoid Semiaxes | Semi-axis lengths of the ellipsoid along its principal axes. |
| Ellipsoid Principal Axes | Yaw, pitch and roll orientation of the ellipsoid principal axes relative to the segment axes. |

**Table 2-4: List of Ellipsoid Data used in GATB**

*(updated: the printed table listed only the Ellipsoid Name row; the center coordinates, semiaxes and principal-axis rows above are the ellipsoid data actually carried by the HVE human — the ellipsoid name, its center coordinates, its three semi-axis lengths, its principal-axis orientation and its contact material — and echoed in the GATB Human Data report.)*

### Joints

Joints are used to connect together each of the 15 segments. The Human Joint Data used by GATB are shown in Table 2-5.

| Parameter | Description |
|---|---|
| Joint k Location | Distance from segment CG to joint along the segment-fixed k axis. |
| Joint yaw, pitch, and roll stop angles | Articulation yaw, pitch, and roll angles at which joint stop properties are applied. |
| Stop elasticity — i, j, k axes | Elasticity of the joint stops for yaw, pitch, and roll rotations. Applies to both (+) and (−) directions. |
| Linear Elastic Coefficient | Elastic properties of the joint in the normal range of motion (i.e., between the joint stops). |

**Table 2-5: Human Joint Parameters used in GATB**

*(Cross-reference: the full set of joint properties available in HVE — joint type, stop angles and elasticities in both directions, energy dissipation, linear/quadratic/cubic elastic coefficients, damping, and injury tolerance angles — is described in [Human Joint Properties Dialog](../../07-humans/HumJntPropDlg.md). Each segment may carry up to 4 joints.)*

## Vehicle

GATB uses 1 vehicle created using the Vehicle Editor. Vehicles are selected from the Vehicle Database by choosing the following attributes:

- **Type** — GATB supports the following vehicle types: *Passenger Car, Pickup, Sport-Utility, Van, Truck, Trailer, Dolly, Fixed Barrier,* and *Movable Barrier.*
- **Make** — GATB supports all available vehicle makes.
- **Model** — GATB supports all available vehicle models, within the limits defined by number of axles and drive axles.
- **Year** — GATB supports all available vehicle years.
- **Body Style** — GATB supports all available vehicle body styles.

Each vehicle also has the following additional user-editable parameters:

- **Driver Location** — The driver location is used by GATB to determine if the airbag is a driver-type or a passenger-type airbag.
- **Engine Location** — The engine location is not used by GATB.
- **Number of Axles** — GATB supports 2- and 3-axled vehicles.
- **Drive Axle(s)** — The drive axle attribute is not used by GATB.

To add a vehicle to the current case in HVE Studio:

- Choose the **Vehicle (F3)** editor.
- In the *Vehicles* panel, click **Add…**. The *Add Vehicle* dialog is displayed: search the loaded vehicle databases, or pick one of HVE's generic vehicles by type and class.
- Add the vehicle. Its attributes, including *Driver Location*, are edited in the Vehicles panel's *Identity* and *Configuration* sections.

The following Vehicle Parameter groups are used by GATB:

- Move CG
- Contact Surfaces
- Belt Restraints
- Airbag Restraints

The specific data used in each of the above parameter groups are defined in Tables 2-6 through 2-8.

### Sprung Mass

Remember, GATB is not a *vehicle* simulator! The motion of the vehicle is determined by a user-supplied collision (acceleration) pulse, along with initial vehicle position and velocity. Therefore, the vehicle data required by GATB is limited to that which is required to establish interaction forces between the human and vehicle.

### Inertias

Inertial parameters are not used by GATB. The vehicle's motion is supplied by assigning an initial velocity and a collision pulse (see Event Editor later in chapter).

### Move CG

Move CG is not directly used by GATB. Its current value does not show up in the results. However, the Move CG fields may be used to quickly move the vehicle's center of gravity; the x, y, z coordinates for the contact surfaces, belt anchor points and airbag location are updated to reflect the new location.

!!! note "HVE Studio"
    **Event › Move CG** is offered only for EDSMAC and EDSMAC4 events in HVE Studio.

### Geometry File

The geometry file plays no role in the GATB calculations. However, there are some smart things that may be done for occupant simulation. Remembering that an occupant is inside the vehicle, and may be difficult to see, the following two suggestions will help greatly:

- Choose NoBody.h3d as the geometry file. As its name implies, NoBody.h3d is a null geometry file (it has all the required data structures, but no surface polygons), or
- Edit the vehicle's geometry file and remove the roof and roof supports.

> **NOTE:** Remember to save the file with a new name, such as PCFordTaurus4DrSNoRoof.xxx, to avoid losing the original geometry file!

!!! tip "New in HVE Studio"
    **View › Scene Display › Humans Through Bodywork** draws the occupant through the vehicle body, so a cut-down geometry file is not needed just to see inside. The geometry file is chosen in **Vehicle › Editors › Vehicle Mesh**.

### Contact Surfaces

Vehicle contact surfaces are the surfaces that interact with human ellipsoids to produce forces on the human. Up to 25 contact surfaces are allowed by GATB, the properties for which are shown in Table 2-6.

| Parameter | Description |
|---|---|
| Contact Surface Name | Up to 30 characters, used to identify the surface. |
| Contact Surface Location | Interior or Exterior; provides the default status that determines whether a contact surface is allowed or ignored during force calculations. |
| Contact Surface x, y, z corner coordinates | Vehicle-fixed x, y, z coordinates for three consecutive corners of the current contact surface, supplied in a counter-clockwise order. The positive side of the surface is specified by the right-hand rule. |
| Contact Surface Quadratic Stiffness | Second-order stiffness of the ellipsoid vs. contact surface pair. |
| Contact Surface Cubic Stiffness | Third-order stiffness of the ellipsoid vs. contact surface pair. |
| Contact Surface Damping Constant | Velocity-dependent damping properties between the ellipsoid and contact surface. |

**Table 2-6: HVE contact surface information used in GATB**

!!! note "HVE Studio"
    Contact surfaces are edited in **Vehicle › Editors › Contact Surfaces**: by center, size and yaw/pitch/roll angles, or with *Edit corner points instead* by the three corner points; the dialog shows each surface's normal and can **Flip** it, and the panels are drawn in the 3-D view while it is open. *Side* (Interior/Exterior) is stored with the surface. The dialog also offers **Derive from Mesh**, **Seed Standard Interior**, a **Pedestrian preset**, interior templates and **Save/Load Interior…**.

    The stiffness GATB actually uses for a human against a surface is the event's **combined** material (Event Information › *Combined Contact Materials*), which a case imported from HVE states per surface; a surface with none stated uses the surface's own material.

![Figure 2-3](images/hvn-gatb-contact-surfaces.png)
*Figure 2-3: Contact Surfaces dialog in HVE Studio, with the Acura's exterior panels from HVE's `GATB-PedImpact` case (GROUND, Front, Front2, Windshield, Roof, RearWindow, Trunk). The GROUND panel selected here has no area of its own — GATB uses only its name (see [3-D Surface Geometry](#3-d-surface-geometry)).*

### Belt Restraints

Belt restraints are an extremely important aspect of GATB's functionality. The ability to study the effect of restraint system usage (or non-usage) is an important one.

A belt restraint system may be supplied for up to nine seat positions. Although HVE assigns default positions for each belt system, these are arbitrary and may be replaced by user-entered information. Belt Parameters used by GATB are shown in Table 2-7.

> **NOTE:** At this point, you are saying the vehicle has a belt installed at a specific location. Whether or not the belt is used is event-dependent! See Event Set-up, Restraints later in this chapter for more information.

| Parameter | Description |
|---|---|
| Seat Position | Seat position within vehicle (R/F, L/F, etc.). |
| Belt Section | Torso or lap. |
| Belt Anchor Point x, y, z Coordinates | Vehicle-fixed x, y, z coordinates for one end of the belt (the other end of the belt is attached to a human segment). |
| Belt Linear Stretch Rate | Linear stretch rate of the belt material. |
| Belt Quadratic Stretch Rate | Second-order stretch rate of the belt material. |

**Table 2-7: HVE belt restraint data used in GATB**

!!! note "HVE Studio"
    **The belt's force law does not reach GATB, in HVE or in HVE Studio.** GATB writes ATB its own fixed eight-point webbing stress/strain table and harness friction constants, so the belt's stretch rates, damping and breaking strength do not change a GATB run. The geometry does: the vehicle anchors, the attachment points on the body and the slack. In HVE Studio belts are edited in **Vehicle › Editors › Belt Restraint**, whose *Properties* section is labeled "EDHIS reads these. GATB does not". The torso belt attaches to the chest and the lap belt to the pelvis.

    **The belts are drawn as GATB holds them (since November 2026).** Each belt in use is drawn as a dark strap from its vehicle anchor over the points where ATB has it wrap the body and back to its other anchor, following the body every output step -- in the 3-D view, in a glTF export and the Blender link (a node named after the occupant, *_Belt*), and so in the ray-traced render. A point ATB lets go of (the belt has slipped off that part of the body) drops out of the strap, so a belt that slides off the pelvis is seen to. The anchors are the case's. A vehicle from the database carries HVE's own for each seat (shoulder D-ring, outboard lap anchor and buckle); a vehicle built from scratch gets the same four points for both belts, either side of the vehicle's centerline above its CG, which a drawn belt shows plainly -- enter the anchors for the seat before relying on a belted run. A results file saved with the case keeps the belts; a result from before November 2026 carries none to draw.

    **Before a run** the occupant is drawn wearing its belts too (since December 2026), so the route can be checked before the event is executed: each belt this event says the occupant wears runs from its anchors to its points on the body (the case's, or the generic points on the sides of the attached segment GATB uses when the case states none) and across the front of the body between them, clear of it. The anchors are the ones the run will use, including the anchors derived from the seat for a vehicle that states none. It is the route before the run, not where ATB will wrap the webbing once the body loads it; after a run the drawn belt is GATB's.

    **What the belts wrap is drawn too.** For each belt worn, GATB gives ATB one extra contact ellipsoid that a belt point wraps instead of the body segment's own (HVE does the same). The torso belt's sits over the tops of the shoulders, riding the chest: 80% of the chest's depth, the chest's half-width plus the upper arm's, half the chest's height, and centered half the chest's height above the chest's center. The torso belt's added fifth point sits on top of it, between the neck and the shoulder, so the shoulder belt comes over the shoulder there rather than off the front of the chest. The lap belt's rides the pelvis and is as deep and wide as the abdomen; the lap belt's middle point wraps it. The 3-D view draws each as a translucent amber ellipsoid over the body for as long as the belt is drawn. They are contact surfaces of the run, not parts of the body: they cannot be selected, cast no shadow, and are not exported to glTF, the Blender link or the ray-traced render.

*(Note: each belt system has separate left and right lap and torso sections; the human's belt injury tolerances are likewise carried as separate left lap, left torso, right lap and right torso values.)*

### Airbag Restraints

Like belt restraints, airbag restraints are also an extremely important aspect of GATB's functionality.

An airbag restraint system may be supplied for up to nine seat positions. Like belt restraints, default positions for each airbag may be replaced by user-entered information. Airbag Parameters used by GATB are shown in Table 2-8.

> **NOTE:** At this point, you are saying the vehicle has an airbag installed at a specific location. Whether or not the airbag deploys is event-dependent! See Event Set-up, Restraints later in this chapter for more information.

| Parameter | Description |
|---|---|
| Seat Position for Current Airbag | Seat position within vehicle (R/F, L/F, etc.). |
| Bag Anchor Point x, y, z Coordinates | Vehicle-fixed x, y, z coordinates of the airbag. |
| Initial Bag Radius | Initial radius of airbag. |
| Passenger Bag Length | If a passenger seat position (i.e., no steering column), the airbag length. |
| Initial Bag Pressure | Initial pressure inside of the airbag. |
| Bag Membrane Thickness | Thickness of the airbag material. |
| Bag Full Inflation Volume | Volume of the airbag at full inflation. |
| Bag Vent Discharge Coefficient | Thermodynamic discharge coefficient of vent. |
| Bag Vent Area | Area of the vent. |
| Force Convergence Criterion | Allowable difference between force on airbag and force on human. |

**Table 2-8: Airbag restraint data used in GATB**

!!! note "HVE Studio"
    The whole bag is edited in one dialog, **Vehicle › Editors › Airbags** (also **Event › Restraints › Airbags**), one bag per **Seat**, as HVE stores it: **Device Installed**; the **Position** from the vehicle CG; **Begin Fill Time** (default **0.001 s**) and **Fill Duration** (default 0.05 s); the **Contact Segments (GATB)** -- any of the occupant's fifteen segments, at most ten per bag (ATB's limit: the rest gray out once ten are ticked, and a case stating more is refused for GATB in words); the **Reaction Panel** the bag deploys from and up to three **confining panels**, with the deployment **Offset on the Reaction Panel** in that panel's frame; the bag geometry, gas properties, vent, steering column and membrane; and an **ATB Gas Dynamics (GATB)** section (supply gas temperature and volume, sonic discharge coefficient and throat area, gas constant, bag mass, panel spring rate and friction, mass multiplier, bag yaw and roll), whose defaults reproduce the values GATB used to hardcode. Each field's input-use label (the **Used by** filter) says which engine reads it: Begin Fill Time, Fill Duration, Mass Flow Rate, the Contact Segments and the reaction panels reach GATB; Position is read by EDHIS, not by GATB. A vehicle with no contact surfaces cannot support a bag, and GATB refuses the run; the dialog warns of it only in a GATB event whose occupant at that seat wears the bag.

    The bag deploys only in an event where the occupant at that seat wears the **Airbag** -- its own switch, with or without belts (see Restraints).

    **The bag inflates and acts (since November 2026).** In ATB as HVE runs it, a bag never inflates: a gas-pressure value in the input deck that no bag can fill from, a loop that never ends once the bag is full, and several places where single- and double-precision numbers are mixed up all stop it, so the occupant runs as if belted only. HVE Studio repairs these, so the bag fills, takes its shape, and pushes on the occupant's contact segments. One more limit is handled: when ATB's estimate of how much of the bag is pushed into its panels and the occupant exceeds the bag itself (on a vented bag driven into a thin steering-wheel panel it reaches several times the bag), the gas law has no answer, so the gas volume is held at 10% of the bag -- for a vented bag that means no pressure, as ATB gives once the gas is spent. The run status says from when, and how far over the estimate went. The occupant's response to a bag is not validated against HVE or a test: no reference case has a bag that acts.

    **The bag's size and its gas are the case's (since November 27, 2026).** HVE's GATB gives ATB the bag's *Initial Radius* -- its undeployed radius -- as the size of the inflated bag, and HVE stores nothing for ATB's gas cylinder but the bag's initial pressure, which cannot fill it. HVE Studio inflates the bag to its **Full Inflated Volume** (the radius and passenger length set only its shape), fills the cylinder with the gas the inflator states -- **Mass Flow Rate** times **Fill Duration** -- and sizes its throat so that 95% of that gas is out by the Fill Duration. ATB's cylinder empties at a falling rate, so it cannot follow a constant rate exactly; 95% by the stated time is how it honors both. The bag also fires at the **Begin Fill Time** as stated: the input deck rounded it to 0.01 s, so a bag fired at 0.025 s fired at 0.03 s. The run status says what the bag was given. A case that states no rate or duration gets a cylinder holding just enough gas to fill the bag, as before.

    **A vented bag loses volume, and the glass stops it (since November 2026).** In ATB a bag keeps its full size for the rest of the run once it has filled, however much gas has vented, and it meets only its own panels and the occupant -- so a bag pushed up a raked steering wheel could leave the cabin through the windshield and come back full size. HVE Studio changes both. Once the bag is at or below ambient pressure it shrinks to the volume the gas it has left would fill, and never grows back; below a quarter of its full size it is spent. And when the event's humans meet the vehicle's mesh, the bag meets that mesh's glass and body shell from inside, which push it back into the cabin. The run status says when the bag began to shrink and how far, and when the glass held it.

    **The bag is drawn.** From the moment it deploys, the bag is drawn with the occupant whose seat it serves -- an off-white shaded ellipsoid at the size, place and orientation GATB holds it each output step, growing as it inflates, shrinking as it vents and moving with the vehicle. Once it is spent (vented and shrunk, or pushed through its panel, as the run status says) it is drawn deflated: a flat sheet against the panel it deployed from. It appears in the 3-D view, in a glTF export and the Blender link (as a node named after the occupant, *_Airbag*), and so in the ray-traced render. A results file saved with the case keeps it; a result from before November 2026 carries no bag to draw.

    **Before a run** the bag is drawn at its full inflated volume where it will deploy (since December 2026): a sphere of that volume against its reaction panel, centered at the panel's center plus the deploy offset and on the occupant's side of the panel. It is drawn only when the event says the occupant uses the airbag and the vehicle has one installed at that seat. It shows where the bag will be, not when; the run starts it at nothing and inflates it from the begin-fill time.

*(Note: the printed manual labeled the vent-area row "Bag Penetration for Force"; the description — area of the vent — identifies it as the bag vent area.)*

### Inter-vehicle Connections

Inter-vehicle connections are not used by GATB.

### Drag Forces

Drag forces are not used by GATB.

### Unsprung Mass

Unsprung Mass parameters (Wheel Location, Tire, Suspension and Brakes) are not used by GATB.

> **NOTE:** Wheel location and tire size are used to visualize the vehicle, but play no role in GATB simulation calculations.

### Exterior

The Vehicle Exterior Data (Exterior Dimensions, Stiffness) are not used by GATB.

### Steering System Data

Steering System Data are not used by GATB.

### Brake System Data

Brake System Data are not used by GATB.

## Environment

GATB uses the environment created by the Environment Editor. The environment is created by defining the following groups of attributes:

- Visual Data
- Physical Data

### Visual Data

The following visual parameters may be edited:

- **Environment Location** — A database containing the name (City/State/Country), Latitude and Longitude and GMT for the selected location.
- **Time and Date** — The local standard time and date for the event.
- **Angle of X Axis** — The angle of the earth-fixed X axis relative to true north.

The visual data are not used by the event; they are provided for studies related to visibility at the time of an event (e.g., avoidability of an accident).

> **NOTE:** The visual data (Location, Time, Date and Angle of Earth-fixed X axis) affect the lighting of the event! Depending on your view (Camera Position) the scene may be shaded and difficult to see. If the time is after sundown, the view will be dark.

### Physical Data

The Physical Data groups are:

- Wind Speed and Direction
- Atmospheric Temperature and Pressure
- Gravity Constant
- 3-D Surface Geometry

In HVE Studio the environment is edited in the **Environment (F4)** editor with **Environment › Environment Designer…**. A case always has exactly one environment:

- In the *Location* section, enter the site name, *Date*, *Time*, *Latitude* and *Longitude*.
- In the *Terrain* section, load the scene geometry.
- In the *Physical* section, edit the gravity constant and the atmosphere.
- The bearing of the earth-fixed X axis from true north (HVE's *Angle of X Axis*) is the *North* setting of the sky in **View › Shader Editor**, shown there as the offset from east (HVE's angle minus 90).

![Figure 2-6](images/hvn-environment.png)
*Figure 2-6: The Environment dialog in HVE Studio.*

Visual parameters are not used by GATB. The specific physical environment data used by GATB are described below.

### Angle of X Axis

The angle of the X axis is used to position the earth-fixed coordinate system on the surface of the earth.

> **NOTE:** The angle is specified relative to true north. If you are using a compass to determine direction at the scene of an accident, you should provide a correction factor before entering this angle.

> **NOTE:** The angle of the X axis affects how you visualize a GATB event, but does not affect any calculations.

### Wind Speed and Direction

Wind Speed and Direction are not used by GATB.

### Atmospheric Temperature and Pressure

Atmospheric Temperature and Pressure are not used by GATB.

### Gravity Constant

The gravity constant converts mass to force. An object's mass and rotational inertias are properties that are the same throughout the universe; however the weight of an object is dependent on the local gravitational constant.

### 3-D Surface Geometry

The 3-D Surface Geometry is not used by GATB.

> **NOTE:** If a contact panel named GROUND is defined, the program builds a flat contact panel 200 ft × 200 ft, centered at the vehicle x, y position and at z = 0.

!!! note "HVE Studio"
    The same in HVE Studio: a surface named exactly `GROUND` is replaced by that 200 ft square, and the corners entered for it are not used.

## Event

GATB uses the Event Editor to create, set up and execute an event. Each of these topics is described below.

### Creating a GATB Event

A GATB event is created in the Event Information panel of the **Event (F5)** editor. To create a GATB event in HVE Studio:

- Choose the **Event (F5)** editor. The Event Information panel is displayed (**Event › Event Information** opens it if it is closed).
- Click **+** beside *Active Event* to add an event, and enter its **Name**.
- Under *Calculation Method*, choose **GATB** from the *Method* list.
- Under *Vehicles in Event*, choose the vehicle.
- Under *Humans in Event*, click **Add Human** for each human (at least one).

> **NOTE:** If a method cannot run with the objects chosen, the panel says why beside the list.

![Figure 2-7](images/hvn-gatb-event-info.png)
*Figure 2-7: Event Information panel for HVE's `GATB-PedImpact` case in HVE Studio: a GATB pedestrian placed from the vehicle's CG.*

### Setting Up a GATB Event

GATB uses the following *event set-up* options:

- Initial Position/Velocity
- Collision Pulse
- Contacts
- Restraints
- Calculation Options

!!! note "HVE Studio"
    In HVE Studio: vehicle position and velocity are under Event Information › *Vehicle Initial Conditions* (or **Event › Position / Velocity**); each human's vehicle, seat X/Y and **Restraints (this event)** under *Humans in Event*, with its orientation and velocity in the **Pose** dialog; the collision pulse in **Event › Collision Pulse**; the calculation options under **Method Options…**. **Driver Controls**, **Damage Profiles**, **Payload**, **Wheels** and **Accelerometers** on the Event menu are grayed for a GATB event; **Contacts** and **Restraints** are available.

The specific Event Set-up data used by GATB are defined in Table 2-9.

| Parameter | Description |
|---|---|
| Initial Position / Velocity | Vehicle and human initial conditions. |
| Vehicle Collision Pulse | Time-dependent table of the vehicle forward, lateral, and vertical components of linear acceleration, and the yaw, pitch, and roll angular accelerations. |
| Contacts | A table of allowable interactions between human ellipsoids and vehicle contact surfaces. |
| Belt Restraints In-Use Switch | Determines whether the selected belt restraint system (torso or lap) is in use. |
| Segment Attachment | The name of the segment to which the belt ends are attached. |
| Attachment Coordinates | The segment-fixed i, j, k coordinates for the belt attachment point. |
| Belt Slack | Initial slack in the belt. |

**Table 2-9: List of Event Data**

### Position/Velocity

Like all simulations, GATB requires initial positions and velocities to be supplied by the user.

The vehicle is positioned relative to the earth-fixed coordinate system by supplying the X, Y, Z coordinates of its CG, and roll ($\Phi$), pitch ($\Theta$) and yaw ($\Psi$) angles about vehicle x, y, and z axes, respectively. The vehicle velocities are supplied in the form of a total velocity, sideslip angle and vertical velocity.

> **NOTE:** The vehicle-fixed u (forward) and v (side) velocity components are calculated using the total velocity and sideslip angle.

Human positions and velocities are assigned relative to the vehicle-fixed coordinate system.

!!! note "HVE Studio"
    **Human position.** In Event Information › *Humans in Event*, **Occupies** chooses the vehicle (or *Pedestrian (no vehicle)*); under *Vehicle Initial Conditions* › *Humans* (the Event Designer's *Positions* stage) two fields give the pelvis X and Y. For an occupant they are *Seat X/Y from CG*; for a GATB **pedestrian** they are *X/Y from vehicle CG* — GATB measures a pedestrian from the first vehicle's CG and converts it to the scene itself (EDHIS, by contrast, places a pedestrian in scene coordinates). A third field gives Z (SAE, + down). All three are measured from a vehicle CG for a GATB event, so they are in the vehicle-dimension unit (in, or m in metric); a scene position (an EDHIS or EDGEN pedestrian) is in the site unit (ft, or m). A human can also be dragged across the ground in the 3-D view.

    **Orientation.** Click **Body Pose...** beside the human's position (*Vehicle Initial Conditions* › *Humans*, beside **HVE default seat**), so the pose is set where the seat is: the *Body Pose* dialog edits this event's pose — roll, pitch and yaw for each of the 15 segments, each relative to its parent segment — once *Pose this body* is ticked. *Reset to default posture* returns a seated occupant to HVE's seated posture (pelvis pitched 35°, thighs 60°, knees bent 35°, feet 85°, upper arms 20° forward, elbows 45°, the one **HVE default seat** applies), and a pedestrian to standing.

    **Where a human starts.** Adding a human to an event puts a seated occupant where HVE itself starts a passenger in that seat: 15 inches behind the CG in the front row (45 in the rear row, 75 in the back row), 15 inches to the side (right seats to the right, left and center seats to the left), at the CG height, and in HVE's seated posture: the pelvis pitched back 35 degrees (which is what HVE's own passenger placement sets), the thighs 60 degrees forward of it, the knees bent 35, the feet at 85, the upper arms 20 degrees forward and the elbows at 45, as HVE's own saved occupants carry it. **HVE default seat** (Event Designer › *Positions* › *Humans*) puts the human back there, posture included, after you have moved it. The seat and a pedestrian's position are under **Positions**, beside the vehicles' own start positions; who is in the event, which vehicle it occupies, its pose and its restraint stay under *Event & Participants*. With *Humans Through Bodywork* on, a seated occupant can be clicked in the 3-D view and dragged on its own, independently of the vehicle.

    **Walking at the start.** For a GATB **pedestrian**, tick **Walking at the start (this event)** to begin the event mid-stride instead of standing. **Walking speed** is the pelvis speed along the human's own forward axis, and **Gait phase at start (deg)** places the body in the stride (0 is right heel strike, 180 left heel strike; it wraps at 360). The solver starts each segment from the gait's orientation and angular velocity and the pelvis at that speed, and lowers the pelvis so the feet start on the ground. Off, the human stands exactly as before. The setting is per event and per human, and the run status says when it was applied.

    **Holding the gait.** Under **Walking at the start**, tick **Hold the gait until released** to keep the walker walking instead of letting the start state collapse: joint moments pull each joint toward the gait's angle while a stride goes on, so the legs and arms keep swinging. **Release at first vehicle contact** (the default) ends the hold at the first loaded contact between the walker and the vehicle; the road and the walker's own segments never end it, and a walker the vehicle never touches keeps walking for the whole event. Clear it to release at **Release at (s)** seconds into the event instead. **Fade over (s)** is how long the moments take to hand the body back to passive ATB, along 1 - 3u² + 2u³ (smooth, with zero slope at both ends); 0 releases at once. The run status says when the hold is on and what ends it.

    !!! warning "The hold uses placeholder gains"
        The moments are a critically damped joint controller with one stiffness for every joint. They are not fitted to muscle behavior, and they hold the gait described below. Measured over the hold, the largest joint angle error is about a third of what the same body shows with the hold off (0.25 rad against 0.66), with the walker in free fall; on the ground and under impact it is smaller than passive but far from zero.

    !!! note "Where the gait comes from"
        The **legs** follow measured walking: the hip, knee and ankle angles over the stride and the stride time come from the treadmill trials of the *Walking Biomechanics Data Set* (WBDS) -- 42 healthy adults, each at up to eight speeds -- averaged in speed bands from 0.62 to 1.82 m/s, with the hip angle taken against the vertical rather than against the subject's tilted pelvis. Between bands the curves and the stride time are interpolated by speed; **outside 0.62-1.82 m/s the nearest band is held** (a 2.4 m/s walk uses the 1.82 m/s curves and a 0.86 s stride, about 2.06 m), and the run status says so. It is the group's **average** walk in the side view only: no pelvis rotation or side-to-side motion, no hip ab/adduction, on a treadmill rather than over ground, and not a particular person. The **arm swing is synthetic** (WBDS has no arm markers): a counter-swing of the shoulders with a steady elbow bend.

        Data: Fukuchi, C. A., Fukuchi, R. K., and Duarte, M. (2018). *A public dataset of overground and treadmill walking kinematics and kinetics in healthy individuals.* PeerJ 6:e4640, doi:10.7717/peerj.4640; data doi:10.6084/m9.figshare.5722711. Licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); HVE-Next pools the trials into speed bands and averages the two sides.

    !!! warning "The start state is all the engines take by default"
        Unless **Hold the gait until released** is ticked, the occupant engines apply only the start state: nothing keeps the legs moving after the event begins. The control is offered only for a GATB pedestrian: EDHIS has no limbs to swing and the other engines run no occupant body, so they ignore the setting. A GATB run that cannot apply it (the human is not a pedestrian, or the speed is 0) says so in its status.

    **Meeting the vehicle's own mesh.** A GATB event with humans has **Humans meet the vehicle's mesh** in its event information. Ticked, every body segment that has a contact against the vehicle also meets the vehicle's own triangles, with the material of that segment's own contact. ATB's own plane contact (force-deflection, energy absorption, friction) makes the force; what the mesh contact works out, each step, is the one plane or the few planes a body part is given. It does that in one of two ways, by what the mesh is. HVE has no mesh contact for occupants, so there is no HVE result to compare either with, and neither has been compared with measured tests.

    **An occupant in an interior that has closed parts (since November 29, 2026).** Seats, headrests, a dash and trim are closed parts, and against a mesh that has them a body part has ONE contact, made from every triangle under it at once. Each triangle pushes along its own facing by how much of it lies under the body part -- its area there -- and the pushes add as arrows. That sum is what an even pressure on the part of the body inside the interior would add up to, so no triangle is counted twice and none is chosen, ranked or dropped: one comes under the body part, or leaves, with an area of nothing, and the direction of the push changes smoothly as the body and the crushing mesh move. The depth ATB is given is that of a flat surface with the same area under the body part. The facets of one surface therefore give what a single flat panel there would -- exactly ATB's own depth for a flat surface, whether it is 2 triangles or 800 -- the two walls of a corner push along the diagonal, and two walls facing each other push against each other, leaving their difference. The depth is never more than how far the body part would have to move, along the push, to be clear of the triangles it is on: a surface that wraps the body part (a bolstered seat, a corner) has a large area under it while it is barely in. A body part pressed right through a part is pushed back the way it came, however far it has gone, and the far face of the part never pushes; one that passes a thin part's edge is pushed off the edge, not through the part. The force acts where the triangles are under the body part (the center of their area there), not at the body part's lowest point: a calf resting against the front of a seat cushion is pushed where the cushion is, which a single flat surface under the whole shin would put 5 to 8 inches further down it. Measured on the frontal airbag example in `examples/human-dynamics` and on a side-impact test case with the driver coupled: in the frontal airbag example the push on some body part used to turn by more than 30 degrees in a single step, while more than half an inch deep, 29 to 47 times a run, and in the coupled side impact with the driver seated 129 to 402 times; with this contact, never in the frontal example, where no push changes by more than a quarter inch in one step either, and 0 to 4 times in the side impact, each time a forearm meeting the door at 20 m/s, which moves a tenth of its own size in one of the occupant's 0.5 ms steps. The frontal example's HIC is 939 whether its pulse is changed by parts per million or not (939.2 in all five runs; it was 933) and its head peak 89 g. The side impact's HIC still moves with such a change, 175 to 253 (it was 161 to 374): whether the head catches the side glass and its frame goes either way in that crash, so read its occupant results as a range.

    **A pedestrian against the car, a human on the site's terrain, a rider on a motorcycle, and an occupant in a vehicle whose geometry has no closed interior parts (since November 29, 2026)** meet the mesh the same way: one contact per body part, from every triangle under it. Until then they met it as separate contact patches, one per side of a crease, and a patch that appeared or changed between two steps moved the push at once. On the pedestrian example in `examples/human-dynamics` with **Humans meet the vehicle's mesh** ticked, five runs with the impact speed changed by one or two parts per million gave head peaks of 137 to 1102 g and torso peaks of 111 to 1477 g; they now give 137 to 153 g at the head in four of the five, with no push changing by more than 0.3 in in one step (1.2 in before). The fifth has a 426 g head and 508 g chest peak at 0.56 s, while the pedestrian is in the air and nothing is touching him: a joint reaching its stop, which the run status calls non-physical. On the case's own six contact panels the head peak is 117 g in all five. A plane is reserved for each armed body part (two for the road).

    **The tires are part of that mesh (since November 30, 2026).** The vehicle's body geometry ends at the sill and has an open arch at each wheel, so a human outside the vehicle also meets each tire: a cylinder on the wheel's center with the tire's unloaded radius and maximum width (a dual set as two), drawn where the wheel is drawn. A leg that reaches a tire, or a body lying in a wheel's path, is pushed by it; before this it passed through the tire with no force and the run said nothing. The run status shows **+tires** after the mesh's name, and the Messages report says how many tires are in the mesh. **What the tires do not do:** each stands where it is at rest on the body. It does not steer, turn or move on the suspension, and in a GATB event the vehicle follows the motion you gave it, so it **does not ride up over a body**: a body in a tire's path is pushed along the road ahead of the tire, and one caught under a tire is pressed between tire and road by however far it is inside both. Do not read such a run as a run-over. (In a **SIMON** event with the pedestrian coupled, the car is solved and the wheel does ride over the body: see *A wheel can drive over a pedestrian* in the SIMON manual.) With the example's pedestrian lying across the left front wheel's path and the car at 2 m/s (4.5 mph), the tire pushes the body along the road (peak pelvis acceleration 12 g); without the tires the pelvis's center was inside the tire for a quarter of a second with nothing touching it.

    **Which side of a triangle is met.** A pedestrian meets the face of a triangle its winding faces, as it meets a panel: the car's skin from outside. For an occupant, the interior's closed parts (seats, headrests, dash, trim) are met from outside. The run works out which way is out for each part when the mesh is loaded, so a geometry file that winds some of a part's triangles backward is met the same (the Messages report says how many were turned). The **glass**, the **body shell** and any part with an open edge are sheets, with two sides: each of a sheet's triangles is met from the side the body part's center is on when that triangle first comes under it, and from that side until the contact ends. A head that goes out through an open window meets the window frame from outside as it comes back, and the way a geometry file winds its glass does not matter (files commonly wind it facing out of the car, as part of the car's outside). At a free EDGE -- the top of a door, the rim of a window -- the body part meets only as much of the sheet as lies under it, so the push fades to nothing as it slides off the edge. A triangle the crush has turned over (its facing reversed) is not met. The run status says how many glass triangles are met as sheets.

    **How deep a contact is (since November 2026).** ATB pushes with how far the body part reaches past the plane it is given. For a case's panel that is right: the plane is the panel, and ATB treats its edges. The interior mesh is not panels, so an occupant meeting it is given a plane placed so that ATB's depth is the depth the mesh contact worked out: against an interior with closed parts, the depth described above; otherwise the **overlap** -- how far the body part would have to move straight out to stop touching that contact's triangles. Over the middle of a flat face all of these are the same. A pedestrian meeting the car's mesh is pushed as by a panel. A contact also deepens no faster than the body part (its center and its turning) and the crushing mesh move, plus a catch-up of about 5 inches per millisecond: a depth found in a single step, such as a seat edge swept across a limb by the crush, is taken up over about a millisecond instead of striking as one blow. The starting overlap of a seated occupant is carried with the surface it started in: while the body stays against that surface the carried depth stays, and it shrinks only as the body moves out along it. ATB works out the forces several times per integration step and again when it cuts a step short; what a contact remembers between steps (the carried depth, how deep it was, which triangles it is on) is kept only from the steps ATB accepts, not from the tries it throws away. A later strike in the rebound -- the head reaching the windshield frame, or not -- can still go either way, so read a rebound peak as a range. A finer integration step does not settle it: the occupant runs at ATB's own steps (at most 1 ms), as in HVE.

    **An airbag against the body (since November 2026).** ATB takes the bag's overlap with a body part from the deepest point of each inside the other, found by a search that starts from its last answer. That search can settle on the wrong point: as a driver's chest first grazed the bag it reported an overlap ten times the bag's own volume, and the bag pushed with 71 psi. A deepest point that lies outside the bag is now searched for again from a fresh start, and if that fails too the bag and that body part have no overlap at that instant. And the overlap itself -- how much of the bag a body part fills, and the area it presses on -- is now worked out from the two ellipsoids' actual shapes, not ATB's estimate from the curvature at the deepest point, which reads too much once a body part sinks in (on two spheres of the same sizes it read 24% high, and in a run it read more than the whole bag). The run status says when either acted and how far ATB's estimate would have read over the true overlap.

    **Seat belts (since November 2026).** A belt wraps the body over points in play, and points come into and out of play as the body moves. Two things in ATB's bookkeeping of that are corrected. When a point comes into or leaves play, the belt's slack is shared out by the lengths of the new pieces of belt, not by the lengths before the change (ATB's way stretched a shoulder belt by half in an instant, about 16 000 lb on the chest). And a point that has left play comes back only once the belt actually reaches the body there; ATB brought it back as soon as the belt would bend toward it, even with the point well clear of the belt (a lap belt was rerouted 23 inches at once). It also has to lie between the two points the belt runs between there: a point beyond one of them would route the belt out past it and back (a shoulder belt was lengthened 8 inches at once, 150% stretch). The run status says how often each acted. One limitation remains: a belt meets the body only at its points, so a body part can slip through the straight stretch of belt between two of them, and the belt then tightens around it suddenly when a point there comes back into play. Read a late peak in a belted run as a range.

    - **A pedestrian** meets the vehicle's collision mesh (the body DyMESH collides), and the mesh replaces the car's contact panels (the ground stays): the panels are the car's outside drawn as a few planes, and the mesh is that outside.
    - **An occupant** meets the vehicle's **interior**: the triangles of its geometry file's INTERIOR group (seats, headrests, dash, steering wheel, door trim -- the group **Derive from Mesh** on the Contact Surfaces dialog reads) and its glass groups, in the same frame as the contact surfaces. That mesh replaces the vehicle's **Interior** contact surfaces, except a surface an installed **airbag** reacts off or is confined by, which stays a surface because the bag is built on it -- for the **bag only**: the body meets the mesh's own steering wheel there, and that surface's contacts with the body are not used (the run notes say how many). Each surface counts once for each thing that meets it: the body the mesh, the bag the surface. (Until November 2026 the surface met the body too and its piece of the mesh was cut out, so the case's flat rectangle stood in for the car's wheel; a flat surface that does not fit the car can then meet the legs or arms deep inside it and throw the occupant.) **Belts** are unaffected: they are anchored to the vehicle, not to a surface. A seated occupant usually starts a little inside the mesh's seat or headrest, since the case placed it against its own surfaces; that overlap is carried as the seated state -- only penetration beyond it makes force, so the seated start makes none, and it shrinks as the body moves away -- rather than pushed out at t = 0. **Seat in Interior Mesh**, beside **HVE default seat** in the event's human position (shown when the event's humans meet the mesh), moves the human out of the interior mesh without changing its posture and settles it: down onto the cushion, then back against the seatback. It counts what the run counts -- each segment's first ellipsoid, and a body part whose center is inside a closed part such as a headrest -- and never moves a body part into one. The line under the button gives the move and the overlap before and after; an overlap left over means the posture does not fit this seat (for example an upright head against a reclined headrest), which only **Body Pose** can change. A vehicle whose geometry has no INTERIOR group keeps its interior surfaces and adds the body shell instead.

    **A vehicle with no contact surfaces.** GATB (as HVE) needs at least one contact surface on a vehicle in the event, and without mesh contact it refuses the run and says so (add one in **Vehicle › Editors › Contact Surfaces**). With **Humans meet the vehicle's mesh** ticked, such a vehicle carries a stand-in surface for the run -- HVE's *Default Vehicle Material*, placed well away from the vehicle so it never meets anything itself -- every body segment is armed against it, and the occupant meets the vehicle's mesh with that material. The run status says so. Nothing is added to the case. An airbag on such a vehicle is **not deployed**: a bag inflates off one of its vehicle's contact surfaces (its reaction panel, **Vehicle › Airbags**), and the vehicle has none. The run status says so (*the airbag ... was NOT deployed*); add the surface it reacts off to use the bag. **A pedestrian's road is a contact surface named GROUND** on one of the event's vehicles, as HVE's own pedestrian cases carry it; a vehicle picked from the library has none, so when an event's human is a pedestrian and no vehicle in it carries a GROUND surface, the run gives the first vehicle one (the same *Default Vehicle Material*, every segment armed against it) and the run status says so. Without it the pedestrian has no road and falls through it. Nothing is added to the case. With **Humans meet the vehicle's mesh** off and no other contact surface on any vehicle in the event, that road is all the pedestrian can meet: the run completes, a vehicle passes through the pedestrian, and the peaks reported are the body's own fall onto the road. The Messages report says so (*pedestrian MEETS THE ROAD ONLY*) -- tick **Humans meet the vehicle's mesh**, or add surfaces to the vehicle. **The site is the humans' ground.** When the environment has a site used as terrain, the human meets the site's own triangles near the event -- the ones the vehicles drive on, a crowned lane, a curb, a ditch or a slope -- instead of a flat plane at ground level. Every body segment armed against the GROUND surface meets the site with that surface's material (the event's combined material for it where one is stated, Event Information › *Combined Contact Materials*), and the flat GROUND plane moves to just under the site's lowest point, as a floor for a body thrown past the site's edge. The run status says so (*road: the site's terrain is the humans' ground*). A wall's side is the one its file winds toward, as the vehicles see it. On a slope the body behaves as that material's friction says: lying on a 30° slope it slides down at 0.65 m/s² with a friction of 0.5 and 2.38 m/s² with 0.3 (a sliding block gives 0.66 and 2.36), and on a 15° slope with 0.5 it stays where it fell. The site's own per-surface friction is the vehicles' and is not read for a human. With no site, the flat plane at ground level is the road, as in HVE.

    **Where the interior has no wall, the body shell stands in.** A geometry file's INTERIOR group is often only part of the cabin: a door may have no trim beside the driver's arms, or the footwell no side panel. The occupant also meets the vehicle's collision mesh (the body DyMESH collides) from the inside, but only where no interior or glass triangle lies within 6 in (15 cm) inside it, so where there is trim, the trim is the wall and the skin behind it does not act a second time. Nor does a part the collision mesh shares with the interior: its seats and headrests lie at the interior's own coordinates, and since November 27, 2026 a skin triangle lying on an interior one is not added (before, the same headrest was met twice, as a solid and as a sheet, and the two could push a head opposite ways). The skin follows the crush exactly, since its points are the crushed body's own. The run status calls the mesh *interior+shell*; the Messages report gives how many shell triangles stand in and names, for each occupant, the body segments with no interior wall within 60 cm to their side of the car at the start ("the body shell stands in there"). Without that shell they would pass through the door.

    **Intrusion: the crush moves the mesh.** When the event's collision pulse was taken from a SIMON run with DyMESH -- **Take pulse from this event** in the pulse's *Source*, or the two-way coupling -- the occupant meets that run's crush as it forms: the door, pillar or dash comes in when and as far as the struck vehicle's body did. Each point of the mesh near the crushed body follows a weighted average of the body's nearby movement (within about 15 cm), so the trim inside a crushed door moves with the door's skin and the trim next to an undamaged sill does not. The source event must have results (run it first); the run status says how far the mesh moved and when, or why the crush did not apply. Editing the pulse table by hand makes it no longer that event's pulse, and the mesh stays rigid. The speed of the moving surface is part of the contact's damping -- ATB takes a contact's rate from how fast its depth changes, and the depth is measured to the surface where the crush has put it -- but not of its friction, whose direction comes from the body part's motion against the vehicle as a whole. HVE does not move the mesh with the crush, so there is no HVE result to compare it with, and it has not been compared with measured intrusion.

    The run status says which mesh was met and how large it is, which surfaces it replaced and kept, how many segments started inside it and by how much, and how many contact planes the deck carried. Check the starting overlap: inches inside a headrest or seatback mean the occupant is placed for a different interior, and the answer is about that placement. Limits: one vehicle (the first the event's contact blocks arm against); ATB's contact planes, 12 288 in all (each armed body segment reserves one for the vehicle's mesh and two for the road, and each vehicle surface one per five armed body segments) -- a run that would need more is refused and says which occupants' body parts did not fit, since a body part with no plane would pass through the vehicle; a mesh triangle takes its segment's contact material, not a material of its own; a mesh contact does not appear in the occupant contact channels; and a body part whose center is already inside a closed interior part when its contact would begin, other than at the start of the run, is not pushed until its center is out of that part (a part the crush moves ONTO a body part does push it: the contact begins when the part's face first touches the body part and stays with it).

    **Restraint type and pose are per event (since v3.0.132)**, as HVE stores them: the same human can be posed and belted differently in each event.

    **Initial velocity.** The *Body Pose* dialog's *Initial velocity (segment frame, u/v/w)* reaches GATB. For an occupant it is relative to the vehicle and normally zero; for a pedestrian it is the walking speed, in the body's own frame. GATB reads the main segment's (pelvis's) velocity only.

> **NOTE:** The same is true for output reports: all the kinematic data displayed in Variable Output is reported relative to the vehicle for humans.

The position of a human is defined by the center of gravity of its pelvis segment (this is called the *main segment*). Thus, the positions and velocities are actually those assigned for the pelvis. (However, human positions may be further defined for each additional segment (i.e., *Head, Left Upper Leg*, and so forth) by $\Phi$, $\Theta$, $\Psi$ articulations (supplied in that order) at the joints. Angular velocities may be supplied as well.)

GATB is a 15-mass, 14-joint model. Articulation angular positions and velocities may be entered by clicking on the neck segment (to set the initial conditions for the C7-T1, or Neck, joint), and by clicking on the Right and Left Upper Leg segments (to set the initial conditions for the Hip joint). These joints are modeled by GATB and their motion will be affected by subsequent human-vehicle interaction. Any of the other segment positions may be supplied as well. Position/Velocity Data used by GATB are shown in Table 2-10.

| Parameter | Description |
|---|---|
| Vehicle Initial Position | The earth-fixed x, y, z coordinates and the roll, pitch, and yaw orientations of the vehicle at the start of the run. |
| Vehicle Initial Velocity | The forward, lateral, and vertical linear velocities, and the roll, pitch, and yaw angular velocities of the vehicle at the start of the run. |

**Table 2-10: Position and velocity data used in GATB**

*(Note: the second row was mislabeled "Vehicle Initial Position" in the printed manual; its description identifies it as the initial velocity.)*

### Driver Controls

The Driver Controls Data are not used by GATB.

### Damage Profile

The Damage Profile Data are not used by GATB.

### Payload

The Payload Data are not used by GATB.

### Collision Pulse

The collision pulse provides the vehicle acceleration vs. time history for the event. The data are provided in the form of a table. The current value of forward, side and vertical linear accelerations, and roll, pitch and yaw angular accelerations is obtained from this table using linear interpolation. Once obtained, the accelerations are integrated during each time step to determine vehicle velocity and position.

> **NOTE:** HVE allows you to supply a collision pulse directly from a previously run EDSMAC event, or any physics program that produces a collision pulse, as well as from a directory of user-saved collision pulses. See References 5 and 6 for additional information.

> **NOTE:** There are also options available to define the vehicle motion using a velocity-time data file or a position-time data file.

!!! warning "HVE Studio: GATB does not interpolate the table linearly"
    The paragraph above is HVE's, and for GATB it is not what the engine does. GATB writes the rows as Cards C.5 with `LFIT = 3`, and ATB fits an interpolating **cubic spline** through them and drives the vehicle with the fit. A spline through sparse rows rings between them, and past the last row ATB **extrapolates** the last piece of the fit rather than holding the last value. A table that stops before the end of the run, or that has a long gap after a sharp change, is therefore applied as something it never says. Measured examples:

    - a 10 g, 2 ms half-sine that ends at 0.1 s, in a 0.5 s run, is applied as −2952 g at 0.5 s;
    - five rows are applied as +75 g where the table says 0.

    HVE does exactly the same, so HVE Studio does not change it; it says it instead. The **Collision Pulse** dialog states where the fit leaves the table and offers **Resample onto ATB's grid**. The run status begins *COLLISION PULSE NOT AS STATED*, naming the instant, the value and how far it leaves the vehicle off the table's speed. A table with a row at every instant ATB tabulates (2 ms for runs up to 1 s) is applied exactly as stated.

!!! note "HVE Studio"
    **Event › Collision Pulse** edits the pulse of one vehicle in the active event. GATB accepts a **Position**, **Velocity** or **Acceleration** table (*Pulse type*); the table is shown in the units of that type (acceleration in g and deg/s²). A pulse can be typed (**Add row**), imported from a text file of seven numbers a line (time, x, y, z, roll, pitch, yaw) with **Import file…**, or taken from another event of the case that runs the same vehicle (**Take pulse from this event** — forward, lateral and yaw acceleration from that run; vertical, roll and pitch zero). The dialog also has *Start time*, *Threshold (g)* (which reaches no engine, in HVE or in HVE Studio) and the six *Scale factors*. HVE's binary `.AccPulse` files cannot be imported. With no pulse stated the run still completes, the vehicle following its own initial motion, and the run status says so.

> **NOTE:** Because of the significant difference in the mass of a human compared to a vehicle, a collision pulse is not normally required for a pedestrian impact simulation.

### Contacts

The Contacts dialog allows the user to selectively remove specific human ellipsoid vs vehicle contact surface interactions for consideration by the event. This practice is useful because every interaction requires computational overhead. Removing unnecessary calculations reduces calculation time.

By default, the Contacts dialog assumes interaction between every human ellipsoid and vehicle contact surface. When an ellipsoid name is selected from the ellipsoids list box, all the vehicle contact surface names will be highlighted in the Contacts list box. Click on any highlighted contact surface to remove it from consideration.

> **NOTE:** Actually, GATB does some pre-screening: If the current human is an occupant, only interior contact surfaces will be highlighted; if the current human is a pedestrian, only exterior surfaces will be highlighted.

!!! note "HVE Studio"
    **Event › Contacts...** (Ctrl+T) opens the **Human Contacts** dialog for a GATB event, in two parts.

    **Human vs Vehicle.** An occupant against the vehicle it rides (a pedestrian: the event's first vehicle). One row per human segment (one per ellipsoid where a segment has more than one), one column per vehicle contact surface; a ticked box is an armed pair, and GATB reads every segment.

    - **Every occupant has its own list**, as in HVE (one block per human and vehicle). With more than one occupant in the event a **Human** selector chooses whose list the grid shows, and GATB arms each list for its own occupant only. An occupant with no list of its own has nothing to strike; the dialog says so and offers **Create This Human's List** (every ellipsoid against every surface of the vehicle it rides, with that vehicle's combined materials), and the run status says how many occupants have none.

    - A case opened from an HVE `.hve` file carries **HVE's own list**, and the grid shows it. Entries stating the same pair more than once are kept as stated, because GATB arms each entry as its own contact; un-ticking removes every entry for the pair.
    - A case built in HVE Studio has **no stored list**; the dialog says so and shows the default the run generates — every ellipsoid of every segment except the neck against every contact surface (a pedestrian's neck too), with no interior/exterior pre-screening and no self contact. That is EDC's own seated list (HVE's `GATB.hve` driver): ATB's neck ellipsoid lies inside the head and chest, and against a vehicle's interior mesh it starts inside the headrest. An EDHIS event's default is different; see the EDHIS manual. The first click stores that default with the click applied.
    - **Arm All** stores every ellipsoid of every segment against every surface (HVE's starting selection), **Pelvis Only** just the pelvis against each surface, and **Use Run-Time Default** forgets the stored list. The last armed pair cannot be removed (an empty list means "use the default", and with no panel armed GATB refuses the run).
    - If more than 250 pairs are armed, only the first 250 reach the engine; the dialog and the run status say so.
    - Further contact blocks HVE stores for a human against **another** vehicle's panels are listed **read-only**, each with the occupant it belongs to; GATB counts them against that occupant's own vehicle exactly as HVE's GATB does. A block naming no occupant of the event is armed on nobody, and the run says so.

    **Human vs Same Human (self contact).** Per human in the event, a 15 × 15 grid: row = base segment, column = target segment (ATB's segment-to-segment contact, directional as HVE stores it). A self-contact pair carries a combined material; HVE combines the two ellipsoids' own materials, which HVE Studio's body model does not carry, so a newly ticked pair copies the first stored pair's material and a human with no stored pair cannot have one added (the dialog says so). **Clear All** removes them all — a limb may then pass through the torso. Under the human, Event Information also says how many self-contact pairs are armed.

### Combined Contact Materials

!!! note "HVE Studio"
    The per-surface combined material — stiffness, damping, friction, maximum force and deflection, unloading slope, maximum penetration and edge constant — that GATB turns into ATB's force-deflection functions is edited in Event Information › **Combined Contact Materials**. A case imported from HVE states these per surface; a surface with none stated uses the surface's own material with an edge constant of 0.5.

    GATB needs a **Max Force** above 0 that the force law reaches: it works out each contact's energy absorption by solving the law for that force. A Max Force of 0, which EDHIS reads as unlimited, stops a GATB run with a message naming this panel, unless the surface's force law is all zero (a surface that pushes on nothing). An unloading slope of 0 runs with no energy restored and no permanent set.

### Restraints

The Restraints dialog determines if a belt or airbag restraint system is in use for the current event.

!!! note "HVE Studio"
    **Event › Restraints** opens the vehicle's Airbags and Belt Restraint dialogs (the same as **Vehicle › Editors › Airbags** and **Vehicle › Editors › Belt Restraint**). What each occupant wears in the event is three independent switches, as in HVE -- **Shoulder Belt**, **Lap Belt** and **Airbag** -- beside the human in Event Information › *Humans in Event* (*Restraints (this event)*) — each belt only where the vehicle has it installed at the occupant's seat, and the airbag with or without belts. The attachment points and slack are part of the belt in **Vehicle › Editors › Belt Restraint**; the airbag's Begin Fill Time (default 0.001 s) and Fill Duration (default 0.05 s) are in **Vehicle › Editors › Airbags**.

> **NOTE:** If the current vehicle does not have a restraint system installed at the position specified for the current human, no restraints will be available for selection. If necessary, use the Vehicle Editor to install a restraint system at the desired seat position.

For belt restraint systems, Torso and Lap belt sections may be supplied individually. The following in-use parameters are required for each belt section:

- **Attached To** — The name of the human segment (Pelvis, Abdomen, Chest…) to which the belt is attached.
- **Attachment Coordinates** — The segment-fixed coordinates of the anchor point for the left and right belt sections. In HVE Studio, a section that states none (it still has the placeholder on the body's centerline) is put on the sides of the occupant's chest or pelvis for the run, and **Place on the Body's Sides** in **Vehicle › Editors › Belt Restraint** writes the same points into the case (see that dialog).
- **Belt Slack** — The initial slack in the belt for the left and right belt sections.

> **NOTE:** Negative slack may be supplied to model belt pre-loading.

For airbag restraint systems, the following in-use parameters may be supplied:

- **Deployment Time** — The simulation time at which the bag begins to inflate.
- **Fill Duration** — The time interval during which airbag filling occurs.

### Simulation Controls

GATB uses the current simulation control parameters in the Simulation Controls dialog (in HVE, Options Menu › Simulation Controls; in HVE Studio, the **Run** stage of the **Event Designer**). The Simulation parameters used by GATB are shown in Table 2-11.

| Parameter | Description |
|---|---|
| Human Collision Integration Time Step | Not adjustable — set to 0.0005 sec. |

**Table 2-11: Simulation control data used in GATB**

!!! note "HVE Studio"
    **The ATB integration step is fixed at 0.002 sec.** GATB's source sets ATB's time step to 0.002 sec itself and does not read the Human Collision Integration Time Step — in HVE's source exactly as in HVE Studio — so a different step entered for an imported case leaves a GATB run unchanged. (The 0.0005 in the table above is one of ATB's other step-control fields; see [Chapter 4](04-calculation-method.md#integration-timestep).) In HVE Studio the run's *Duration* and *Output Timestep* are set on the Event Designer's **Run** stage.

### Calculation Options

There are several calculation options available in GATB. Each of these options allows for special situations where the default data may not sufficiently model the event being analyzed.

!!! note "HVE Studio"
    In HVE Studio these options are in the *GATB Options* dialog: Event Information › *Calculation Method* › **Method Options…**. It has *Use external ATB input file* (grayed), *Use pulse file* with the *Pulse File* name and *Type of Pulse* (Position, Velocity, Acceleration), and *Belt Contacts* (All, Some or No belts slide on segments).

**Use External File** — This option is used when the user wants to make detailed changes to the existing input file (gatb.ain) and have this input file used again without regenerating all the data. This is useful when very specific data in the input file needs to be changed, but the GATB implementation does not allow the user a dialog to enter it. It is also useful when running someone else's .ain file. Use this option with extreme care; there is no error checking on the input values outside of the ATB model and unexpected results may cause computational errors that are not handled by HVE. Before making any changes to a .ain file or using this option, the user must be very familiar with ATB and all the options available in the base version of ATB.

!!! warning "Not in HVE Studio"
    *Use external ATB input file* is shown grayed, with the reason. HVE Studio feeds ATB from the assembled data in memory rather than from a `gatb.ain` file, so there is no path by which an external input file could reach the solver. Ticking it would leave the answer unchanged; a case that has it set is run as though it were not, and the run says so.

**Use Pulse File** — This option is available to allow users to utilize an external pulse file. This allows someone to produce a pulse file using a non-HVE program and then to use it in the GATB run. The basic format of the pulse file is: Time, X, Y, Z, Yaw, Pitch, Roll for position-based pulse in seconds, inches, and degrees; Time, V-x, V-y, V-z, Roll velocity, Pitch velocity, Yaw velocity for velocity-based pulse in seconds, in/sec, deg/sec; Time, A-x, A-y, A-z, Roll acceleration, Pitch acceleration, Yaw acceleration in seconds, g's, and deg/sec².

> **NOTE:** The input data is in a different order for position-based pulse than for velocity-based or acceleration-based pulse file.

**Belt Contacts** — This option allows the user to determine how the restraint contact points are moved during the simulation. GATB automatically generates additional contact points based on the 2 points entered by the user for each segment. These points consist of a point on the centerline of the segments, for the pelvis and torso, and a point on the top of the shoulder for the torso belt. These points can all move along the surface of the segments but stay in the same place along the belt webbing (option 1 — All Slide), or the user-entered points can move along the surface while the additional points generated can stay in the same place on the segment, but move along the belt webbing (option 2 — Some Slide), or all the points used, both those entered and those generated, can stay at the same place on the segment but move along the webbing (option 3 — None Slide).

> **NOTE:** If the belt points are allowed to move on the surface of the segment some of the points may be "dropped" from the belt as they "slide" off the segment. Setting the option to None Slide prevents this, but may not model the belt interaction as accurately.

### Executing An Event

To execute a GATB event in HVE Studio, use the playback controls in the toolbar (or **Output › Run Simulation**, Ctrl+R):

- **Run** — Execute the active event. On a solved event it solves the event again (with **Lock inputs while results are shown** in **Options › Preferences** on, it is grayed until **Reset**).
- **Reset** — Clear the results.
- **|<** — Jump to the start.
- **<<** — Step back one output step.
- **Play / Pause** — Play the results forwards, or pause.
- **>>** — Step forward one output step.
- **>|** — Jump to the end.

While a run is in progress the bar offers **Pause**/**Resume** and **Cancel**.

> **NOTE:** After a run you can still edit the event; its results stay on screen, marked out of date, until you run it again. To keep a solved event's inputs read-only until **Reset**, turn on **Lock inputs while results are shown** in **Options › Preferences**.

> **NOTE:** Use the **View** menu for display options such as Key Results, Vectors, Occupant Equipment and Humans Through Bodywork.

<!-- NAV -->

---

← Previous: [Chapter 1 — Program Description](01-program-description.md)  |  [Index](README.md)  |  Next: [Chapter 3 — Program Output](03-program-output.md) →

<!-- /NAV -->
