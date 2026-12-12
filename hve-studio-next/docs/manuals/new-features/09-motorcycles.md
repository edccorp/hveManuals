# Motorcycles

!!! tip "New in HVE Studio"
    HVE Studio has a **Motorcycle** vehicle type, a generic motorcycle to start
    from, and a single-track engine, **SINGLETRACK**, that HVE does not have.
    The [Motorcycle Analysis](08-analysis-tools.md#motorcycle-analysis)
    calculators sit beside it.

## Adding a motorcycle

1. In the **Vehicle** editor, add a vehicle (or select one) and, in the
   **Vehicles** panel, set **Vehicle Type** to **Motorcycle**.
2. Changing the type to Motorcycle fills the vehicle with a class-typical
   mid-size machine plus rider: 200 kg + 80 kg, a 1.32 m wheelbase, a 0.60 m
   laden CG height, 25° rake, 120/70-17 front and 180/55-17 rear tires,
   telescopic forks and a swingarm, 1:1 steering (the bars are the steering).
   **Seed Generic Motorcycle** in the same panel does it again on demand.
3. Replace these figures with the real machine's data before anything that
   matters. They are published class figures, not a measured motorcycle.

The same machine is in the generic database, `Generic.hvedb`, as **Generic
Motorcycle (seeded)**: **Add...** finds it (the **Generics** button lists it with
HVE's generic vehicles), and it is also among the built-in vehicles that need no
database.

A motorcycle always has two axles. The generic machine is drawn with a real
motorcycle mesh (`MCYamaha650.h3d`), which is stored inside `Generic.hvedb` (and
in EDC's `EDCVehicles.hvedb`, where it is not licensed data), so it draws on
every computer without a separate mesh file. Where neither database nor the
file is installed it falls back to the generated body, with a warning.

When the motorcycle steers, its front end turns the way the models turn it:
about the **steering axis**, tilted back by the rake and set behind the front
hub by the fork offset (Vehicle Designer › Steering). The front wheel swings
about that axis and tips over a little as it turns, and on a mesh the fork,
fender, headlamp, instruments and bars turn with it. The mesh's file names those
parts with the frame's material, so they are found by where they sit around the
steering axis. A part of the frame very close to the steering head may turn with
them. A wheel drawn by the program, on a motorcycle whose mesh has no wheels of
its own, still turns about a vertical line through its hub.

**In a SIMON collision the turned front end collides turned.** With DyMESH on,
the fork, bars and front wheel of a motorcycle mesh are a part of their own in
the contact: at every step they sit turned by the run's steer about the same
steering axis, and their load goes to the machine. The run status names how
many of the mesh's collision faces turn with the steer, and the DyMESH summary
gives the energy the fork and bars took. The **DyMESH Body** overlay draws them
turned the same way. A generated body has no separate front end and collides
as one piece.

**Drawn as one wheel per axle.** HVE's engines model every axle with two
wheels. For a motorcycle HVE Studio sets the two wheels of an axle side by side
across the tire's own width, so they act as one centerline contact patch, and
the viewport, the glTF export and the Blender link draw **one** wheel per axle,
on the centerline. In a lean the high-side wheel of the pair lifts off and the
low side carries the machine, so the viewport draws the wheel where the loaded
side is (the two sides weighted by their tire loads), and the tire sits on the
road. While a SIMON motorcycle rides the single-track model (before its first
contact) the wheel stays on the centerline, where that model puts it. This is
the same whether the run was solved in the app or by the separate solver
program (the default on Windows), and when a saved case is reopened with its
results. In the viewport the tire is drawn with the machine's crown
radius (a rounded tread), as the model uses it; the exports send plain
cylinders.

**The mesh's own wheels.** A motorcycle mesh that models its wheels (the
generic machine's `MCYamaha650.h3d` names them FTIRE and RTIRE) has them found
and turned with the run: they steer, roll and lean with the solved wheel, and
no second wheel is drawn over them. Where a mesh's wheels cannot be separated
from its frame -- no part is named for a tire, or the whole machine is one
shape, as in `06.106209_Motorcycle.h3d` -- they are drawn fixed to the body and
do not turn. The Vehicle Mesh dialog says which, under **Draw wheels (tire
radius)**; tick it for drawn wheels that turn.

**Tire forces.** The tire channels (Tire Fx', Fy', Fz') and the viewport's tire force
vectors show the forces of the model that carries the machine, on its one wheel per
axle (the other half of the pair reads zero), and each vector starts at that tire's
contact on the drawn wheel. The Nonlinear model's are its tires'. The
Whipple model has rolling contacts rather than tires, so its are derived from its motion:
the load is the weight with the transfer of the machine's own braking or acceleration,
the side force is what the turn needs (split between the wheels by the yaw
acceleration), and the braking force is split by the brake balance. They are the forces
the motion needs, to first order, not a tire model's output. The rest of each wheel's
channels come from the same model: aligning moment, loaded radius, tire deflection, slip
ratio and angle, inclination, skid flag, friction factor, and drive and brake torque (for
the Whipple model, those of a rolling contact with no slip: the unloaded radius, no
deflection, the lean as the inclination). The suspension channels read zero, because the
model's machine is rigid. In a SIMON event this holds while the single-track model carries
the machine; after a hand-back the channels are SIMON's own again.

**The case's CG is the machine's.** The CG position and height entered for a motorcycle are the whole
machine's, rider included, and the model places its four bodies so their combined CG is exactly there. A
SINGLETRACK run's positions and its rest position are the CG's.

**The rider.** Both single-track models ride with the same rider: a regulator
designed from the machine's own equations at each speed, which sees the lean,
the steer, both rates and the torque already in the rider's arms, and reacts
through a 0.1 s lag. It holds the machine upright and holds a commanded lean
from walking pace (2 m/s) up, on the motorcycle and on a bicycle; a commanded
lean the machine can hold is held to within about a degree on the nonlinear
model, where the friction in the steering head leaves a small, steady
oscillation. Below 0.5 m/s no rider balances a machine on its wheels, and the
model does not try.

**Crush stiffness.** The generic motorcycle carries the passenger car's crush
coefficients, the only generic values there are; its 3-D (DyMESH) stiffness
is derived from them as HVE derives a vehicle's that states none (the 2-D
A and B over a 30 in reference height). Replace both with measured values for
a motorcycle where you have them.

## Which method to use

| Method | What a motorcycle is there | Use it for |
| --- | --- | --- |
| **EDCRASH, EDSMAC, EDSMAC4** | A narrow rigid body with two contact patches. These are planar, so lean never arises. | Impacts: impulse-momentum through the collision, then the post-impact slide. This is how most motorcycle reconstructions are done. |
| **SIMON** | By default (**Dynamics model: Nonlinear**, below) the nonlinear single-track model owns the motorcycle for the whole run. With **Dynamics model: Whipple** (and in a case saved before that setting existed) a motorcycle rides the **single-track model** from the start of the event until its first contact, then SIMON and DyMESH take it over from the state the model left it in. Before contact you get the balance, countersteer and lean of the SINGLETRACK method, and the steer table is read the way the Event's single-track options say. The run status says when the machine was handed over (*handed to SIMON at first contact*) or why it was not (*stayed on SIMON's own model*, with the reason, for example steering geometry that is not a motorcycle's). **After** first contact the roll is held by a *rider-control surrogate* (a spring about the roll axis that pulls toward upright), and the run says so: *lateral results are low-lean only*. A roll stiffness you enter yourself replaces the surrogate. The motorcycle's one rider table is its **steer table**, read as a steer torque or a **commanded lean** by **Table means** (on the Driver Controls Steer tab, or under Motorcycle in SIMON Options), exactly as in SINGLETRACK: read as a lean, the rider holds it while the machine rides the single-track model, countersteering to reach it, and the machine turns. SIMON never reads a motorcycle's steer table as a steering angle: **after** first contact it steers straight ahead, has no forced lean angle, the surrogate holds the roll toward upright, and leaning does **not** steer the machine there. (A case saved with the separate **Lean** table of earlier versions has it moved into the SIMON event's steer table, read as a commanded lean, when it is opened.) The run status says which phases happened: a run with no contact says the table was the rider's lean command throughout; a run that meets something says it was the command until the hand-over and that SIMON read no lean after it. With **Dynamics model** set to **Nonlinear** in SIMON Options (Event Information › Method Options, shown when the event has a motorcycle), nothing is handed over: the nonlinear model owns the machine for the **whole run**, and SIMON and DyMESH compute the contact force and moment on the motorcycle's mesh at every step and hand them to the model as a **load**. The rider lets go at the first contact (or once the lean passes 70°), and a machine that goes down slides at the machine drag factor on hard points taken from the outline of its own mesh (a generic body keeps a typical road motorcycle's), or, with the event's DyMESH environment contact on, on its own DyMESH body. The tires and wheels of the motorcycle's own mesh take a tire's law in DyMESH -- the tread springs back over its section, the rim behind it bends -- not the bodywork's crush, and a crushed wheel is drawn where the contact dented it rather than turned with the wheel's spin. The run status says it *rode the nonlinear model the whole run*, from when the contact acted on it, for how many steps and at what peak force, when the rider let go, and when it went down, how far it slid, on what, and when it came to rest; DyMESH 2's energy line says how many of its mesh tires' nodes took the tire law. A single-track wheel is one wheel: where a case gives a motorcycle DyMESH wheel meshes on both sides of an axle, the right side's is used and the run says so. | A motorcycle that rides up to an impact with a car or a barrier. The machine follows a site's terrain and can leave a ramp and land back on its tires before it makes contact; the run status gives the number of flights and the time airborne. A machine that goes down is handed to SIMON where it fell. |
| **SINGLETRACK** | A real single-track model (below) | A machine on its wheels: balance, countersteer, braking, lean |

None of the HVE methods models lean, countersteer, gyroscopic effects, camber
thrust at large lean, the rider as a separate body, or a fall.

## The rider in a SIMON event

To model the rider, add a human to the SIMON event (**Event Information ›
Humans in Event**) and seat it on the motorcycle: **Occupies** the
motorcycle, **Seat X from CG**, **Seat Y from CG** and **Seat Z from CG** where
the rider sits, and **Pose** for its riding posture. Then choose, under
**How SIMON treats the humans**:

- **Carried with the vehicle: mass and inertia only (as in HVE)**, the default
  for a new event: the rider stays on its motorcycle for the whole run, as part
  of the machine, which carries its mass. It is not thrown, and no human of the
  event is a body (a pedestrian is not simulated, occupants ride as rigid mass).
- **Rider thrown as a body, two-way**: the rider rides the machine, drawn on its
  seat, until it **leaves** it -- when the motorcycle first contacts something
  (or, on the nonlinear model, leans past 70°) -- and from that instant is
  solved as a **GATB body of its own**, as below, whose push goes back into the
  vehicle it strikes and into its own motorcycle.

There is no one-way choice (since December 4, 2026; before, the rider had a box
of its own, **Rider's push moves the vehicles**, and was always thrown). A case
saved before then keeps its rider thrown, two way: rerun one that was one way.
Thrown, the rider:

- It starts where it sat, in the posture you gave it, moving as the seat moved.
- It meets the **car nearest the motorcycle at the start of the run** -- that
  vehicle's mesh, as the run crushes it -- its **own motorcycle's** mesh, as
  the machine moves on after it, and the **road** -- the site, when the event
  uses one as terrain. With no other vehicle in the event it meets its own
  machine only. (Until December 5, 2026 the struck vehicle was the one nearest
  the motorcycle at the instant the rider left it; on an event with one car the
  two are the same.)
- It also meets **every other vehicle of the event** (since December 3, 2026),
  by its collision mesh, without its tires. Two way by lockstep, that mesh
  follows the vehicle's crush as it forms (since December 5, 2026), the
  rider's push goes back into those vehicles too, and the run status gives the
  push on each. Solved by passes, the mesh is rigid (its crush does not move
  it), the push goes back only to the struck vehicle and the motorcycle, and
  the status says so. At
  most six vehicles are met, which is GATB's limit. Before December 3, 2026 a
  rider thrown into a third vehicle passed through it; rerun such a case.
- Its **restraints** do not act once it leaves the machine: a belt or airbag the
  event states for the rider is not applied to the thrown body, and the status
  says so.
- **The event is solved in one run** (since December 5, 2026; with another
  human in the event, since December 3, 2026). The rider is a GATB body from
  the start of the run, held on its seat until it leaves the machine. A
  pedestrian in the event is a body the motorcycle and the other vehicles can
  strike, and a car's occupants are bodies in their seats.
  The rider rides its motorcycle until it leaves it: when the motorcycle first
  strikes something in SIMON, or, two way, when the rider itself first meets
  something else, such as a pedestrian the motorcycle runs into. In that case
  the motorcycle lets go of it then. While it rides, it is held within a few
  millimeters of its seat and pushes nothing on the machine, whose model
  carries it. The status gives the instant it left, what released it, and how
  close to its seat it was held. A note under **Humans in Event** says so.
  Where that run cannot be made, the event is solved as before (the rider
  alone, a pedestrian passed through, occupants as rigid mass), and the status
  says so and why. Before December 3, 2026 only the rider was simulated in such
  an event; rerun it. An event whose only human is the rider meets the vehicles
  by their collision mesh, as **Humans meet the vehicle's mesh** does, whether
  or not that box is ticked.
- The thrown rider's motion is stored **in the scene's frame**, as a
  pedestrian's is (since December 4, 2026): it is drawn, exported and listed
  where its own simulation had it, not on the struck vehicle's drawn position.
  On the shipped examples that moves it by under 2 cm; before, a rider lying
  on the road could be drawn that far into it or above it. Rerun a case to
  store its rider this way. Until the rider leaves the motorcycle it is drawn
  on its seat (since December 4, 2026). In 1.0.0-alpha.11, a case run there drew
  the rider from t = 0 where it was at the moment it left the machine, against
  the vehicle it went on to strike, and exported it there (glTF, the Blender
  link). The vehicles and the rider's motion from the moment it left were
  right. A case solved in 1.0.0-alpha.11 is drawn correctly when opened in a
  later release, without rerunning.
- The run status gives the moment it left, what it met, its **head and torso
  peak accelerations** and how far its pelvis ended from where it left the seat;
  the peaks are also the run's occupant results. Playback draws it seated, then
  thrown. While the event runs, the rider moves within SIMON's run: seated,
  then thrown.

Thrown, the rider is solved by lockstep: SIMON and GATB in one run, GATB
stepping inside SIMON's run from its start, the rider's push reaching the
vehicles a step or two late. On the shipped two-way example it takes 61 s
against 37 s for the carried run. Until December 5, 2026 an event whose only
human was the rider was solved in two runs instead: SIMON alone to find the
moment the rider left, then SIMON again with the rider's GATB run started at
that moment (95 s on the same example). On that example the two give the same
release, the struck car at rest within 2 mm, and head peaks inside one another's
range (a change of a millionth in the motorcycle's speed moves either by more
than they differ); the torso peak is about a fifth higher in one run (37.7 to
46.3 g against 36.5 to 37.0 g), because the rider is now a body held on its
seat before it leaves rather than placed at that moment. Rerun a rider case to
solve it the new way. Where the one run
cannot be made, the event is solved the two-run way, and the status says why;
where that cannot run either, by repeated runs (passes). In that case SIMON and
the rider are solved again and again, the push each time a load on that
vehicle. Where a thrown rider lands changes a lot with small changes in the
car's motion, so the vehicle carries the **average** of the pushes solved so
far, and the passes stop when that average settles. The status says how many
passes that took, whether it settled, the average impulse and the range the
passes spread over. It takes several times as long as lockstep. There is no
setting to choose between them.

Read the push as a range, not as one number. The rider's push reaches its own motorcycle too, after it leaves it, whichever
**Dynamics model** the machine rides. A vehicle with no contact surfaces of its own is given a ground
and a body surface in HVE's default vehicle material, and the status says so.
The motorcycle's weight should include its rider (the seeded motorcycle's does).
Nothing about the rider's injury response has been validated against a
measurement.

## The SINGLETRACK method

SINGLETRACK is the **Whipple bicycle model** in the published benchmark form
(Meijaard, Papadopoulos, Ruina and Schwab, *Linearized dynamics equations for
the balance and steer of a bicycle: a benchmark and review*, Proc. R. Soc. A
463, 2007): lean and steer coupled, with countersteer, gyroscopic precession and
the self-aligning effect of trail. Its core reproduces the benchmark's published
coefficients and self-stable speed range (4.29–6.02 m/s).

### Running it

1.  Make an event with **Calculation Method** SINGLETRACK in Event Information,
    with **one** Motorcycle-type vehicle.
2.  Press **Method Options...** in Event Information. The **SINGLETRACK Options**
    window holds:

    | Section | Field | Meaning |
    | --- | --- | --- |
    | Dynamics model | **Dynamics model** | **Nonlinear** is the default; a case saved before this setting existed keeps **Whipple**. **Whipple (linearized benchmark)** — the published model, exact for small lean. **Nonlinear (four-body, slip tires)** — the same bodies with nine rigid degrees of freedom and slip-based tires: lean exact at any angle, braking, load transfer and wheel lift solved; reads the throttle, the per-wheel and wheel force brake tables, the steering stops and each surface's friction; a fall slides on the machine's hard points to rest; in a SIMON event it owns the machine through the impact |
    | Steer table | **Table means** | **Steer torque (N.m)** — what the rider's arms apply; the machine finds its own lean (a torque pulse is fought back upright, so use it for a disturbance, not a corner). **Commanded lean (deg)** — what the machine ended up doing; the rider countersteers to establish and hold it. Use this when the evidence is a lean angle, which is usual. |
    | Machine | **Steering damper (N.m.s/rad)** | 0 = none fitted |
    | | **Tire crown radius** | Negative = derive it from the front tire's width. At lean the contact point moves inboard round the rounded tread, so the machine leans several degrees further than the textbook angle |
    | Braking | **Front brake fraction** | Negative = the ideal split for the machine and surface; 0 = rear only; 1 = front only. The run reports whether friction or pitch-over limited the braking |
    | After a fall | **Machine drag factor**, **Rider drag factor** | The slide of each to rest if the machine goes down. Left at zero, no slide is computed |

3.  Enter the steer table in Driver Controls — as a **torque** or a **lean
    angle**, as chosen above. A steer **angle** cannot be prescribed: it would
    over-constrain the machine and remove the countersteer the model exists to
    capture. Every run says what the steer table meant.

### What it does not do

The limits below are the Whipple model's. With **Dynamics model** set to
**Nonlinear**, the first and third no longer apply: lean is exact at any angle
and braking goes through slip-based tires, with load transfer and wheel lift
solved. A fall slides on the machine's hard points to rest instead of ending
the run, and in a SIMON event the nonlinear model owns the machine through the
impact.

- **It is linearized** about upright, straight running: exact for small lean.
  The run reports the peak lean, says so past 15°, and past 10° reports how far
  a linearized steer angle would be from the exact one. Use the
  [Motorcycle Analysis](08-analysis-tools.md#motorcycle-analysis) cornering
  calculator, which is exact at any lean, for real cornering.
- **No collision** in a SINGLETRACK event. A motorcycle impact goes through
  EDCRASH, EDSMAC or EDSMAC4, or through SIMON, where the nonlinear model rides
  the machine through it (above).
- **No tire slip model.** Braking is a deceleration limited by available
  friction, with load transfer and pitch-over; a locked-wheel slide is reported
  rather than simulated.
- **No wobble.** Front-end wobble needs frame flexibility this rigid model does
  not have; a run that stays upright here is not evidence a real machine would.
  (The Nonlinear model has a tire-driven wobble; see below.)
- **The bridge from the case is an assumption.** The case's mass, wheelbase, CG
  height, rake and tire radii are mapped onto the benchmark's four bodies using
  published class proportions. A lean result depends on them; measured values
  should replace them.

### How far the Nonlinear model has been checked

The **Nonlinear** model is the default. What it has been checked against, and
where its answers stop being supported:

- **Small lean, against the published benchmark.** On stiff tires its balance
  and steer behavior is the Whipple benchmark's: the same four modes and the
  same self-stable speed range (4.30 to 6.01 m/s against the benchmark's 4.29
  to 6.02).
- **Turning.** On measured motorcycle tires, a steady turn has the radius the
  exact calculation gives for its lean and speed, within 2%, up to 30° of lean
  (about 0.5 g), from 5 to 40 m/s. The rider holds turns to about 45° (0.8 g).
  At 50° and beyond the run is at the tires' grip limit: whether it holds or
  goes down depends on the rider model as much as on the machine.
- **Weave and wobble.** The machine's slow sway (weave, 1 to 3 Hz) and the
  front end's shake (wobble, 7 to 12 Hz) have the frequencies the published
  studies describe. Without frame flex the wobble becomes unstable above about
  25 m/s, as published work says a stiff frame does.
- **Steering-head friction matters.** With the head bearings' friction the
  seeded motorcycle carries (8 N·m), straight running at 20 to 60 m/s settles
  after a disturbance. With no friction and no steering damper the front end
  can shake itself loose above about 20 m/s and the machine goes down, so a
  case that states neither is told so in the run status.
- **A leaning machine falls faster than the Whipple model says.** The tires'
  rounded profile and their aligning moment make the slow fall when nobody
  steers (capsize) quicker than the linear model's. The rider catches it in
  every run; it matters for a machine with nobody steering.
- **Not validated:** any number against a real motorcycle's measured response,
  and frame flex, suspension and the rider's own body movement, which the real
  machine's weave and wobble depend on.

The measurements behind each line are in the developer documentation,
`docs/MOTORCYCLE.md` section 9.
