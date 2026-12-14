# DyMESH 2

*HVE Studio only.* DyMESH 2 (called *node contact* until December 6, 2026) is
how SIMON collides two vehicles' meshes, and
bears a vehicle's body and wheels on the site, in HVE Studio's own physics. It
is used whenever **Enable DyMESH (vehicle-to-vehicle)** is on in **Event ›
DyMESH Options**; there is nothing to choose.

HVE's own DyMESH contact, which the other pages of this manual describe, is
what an event runs when its **Physics** is **HVE-reference** (**Event
Information**). A case can still be solved the way HVE solves it, and the two
runs compared (**Output › Compare Runs...**). A case imported from HVE runs
DyMESH 2 unless its event's Physics is HVE-reference.

Before December 5, 2026 it was a choice beside DyMESH (**Vehicle
Contact Method** in DyMESH Options), DyMESH was the default, and a case
imported from HVE used DyMESH. A run made then with DyMESH gives a different
answer now. Set the event's Physics to HVE-reference to get HVE's contact.

## What you enter

Nothing new. The method reads each face's **3-D stiffness** (Vehicle › Crush
Stiffness) as an elastic-plastic law:

| 3-D stiffness field | What it does | If it is not stated |
|---|---|---|
| **Constant** | the yield pressure: the face springs back below it and crushes permanently above it | the face bears no force |
| **Linear** (**Quadratic**, **Cubic**) | how the pressure rises with crush past the yield | the pressure stays at the yield |
| **Unloading Stiffness** | the slope the face unloads on. With a Structure Restitution it is also how stiff the face is before it yields | the face unloads as HVE does with the Relaxation Length (below). With a Structure Restitution: the steeper of two slopes, the face reaching its yield over 0.5 in, or 100 times the Linear slope |
| **Saturation Crush** | the crush past which the pressure stops rising | no limit |
| **Structure Restitution** | how much of the stored energy the structure gives back | the face unloads as HVE does (below) |

The front and back also have a **bumper** in front of the structure, set by
the face's **b0** and **Bumper Depth** (since December 9, 2026). The bumper is
every node of the end within the depth (5 in if none is stated) of its
furthest point, and every bumper's stroke runs back to one plane that deep: a
node at the front has the whole depth to give, a node set back near the edge of
the bumper only what is left to the plane. A barrier square to the end bottoms
them all together as it reaches the plane, so the edge of the bumper does not
spring back proud of its middle. The bumper is a constant-force absorber, like
a bumper's foam or crush cans (since December 9, 2026): it rises to its
pressure over the first tenth of its stroke, holds it to the plane, then goes
solid. That pressure is solved so that the bumpers take the vehicle's kinetic
energy at b0 just as the wall reaches the plane. The bumper and the structure
behind it carry the same pressure, so the weaker of the two gives first. A
bumper stronger than its structure could not compress, so where the pressure
would be above the face's yield, the face's yield is raised to it and its
hardening lowered so the face absorbs the same energy to 28 in of crush (at
most a raise of 3 times; past that the listing says the speed the bumper does
hold). The run listing gives each end's depth, the bumper's pressure as a
multiple of the stated yield, and any raise. Its **Bumper Restitution**
defaults to 0.4; on the way back the bumper returns its restitution squared of
the energy it absorbed.
Below b0 the bumper springs back whole; crushed with a structure that keeps
permanent crush, it keeps a share of its own compression too -- none at the
structure's first permanent crush, all of it once the structure has kept the
node's stroke (since December 7, 2026).

The bumper takes load **along the car's length**. A contact on a front or back
node gets the whole stroke when it pushes within 30 degrees of the end's axis,
none past 60 degrees, and a share in between, set when the contact starts and
kept until it ends. A fender landing on the road upside down, or a corner met
from the side, has no bumper to stroke; a barrier square to the face is within
30 degrees, so a barrier test runs as before. The run listing says "along its
axis" after each bumper (since December 8, 2026).

**Node ties carry the structure's crush, not the bumper's.** A tie drags a
neighbor in by how far a node has crushed past its own bumper stroke, so a
bumper compressing on its crush cans does not drag the structure around it.

Before December 9, 2026 every bumper node had the same stroke, sized from b0.
A node set back near the edge of the bumper then kept a long stroke, sprang
back after a 35 mph barrier test and stood inches proud of the middle, and a
fascia node level with the bumper but outside it kept crush at half of b0. The
library's fronts were refit to their NHTSA tests under the back plane.

**Which nodes are the front and the back.** HVE gives each node of the body
the face whose wedge it lies in, a wedge from the CG to the corners of the
body's box. A car is long ahead of its CG and shallow below it, so the
underside of a fascia or an air dam a few inches behind the front, and a
rounded corner, fall in the undercarriage or a side wedge, and a barrier
reaches them while the bumper is still taking the impact. DyMESH 2 moves such
a node to the front (or the back) when it lies within that end's **reach** of
the frontmost (rearmost) point of the body and does not face the other way.
The reach is how far the face travels in a barrier impact at its b0: the
bumper's depth and the structure's elastic travel behind it, at most 12 in.
A face with b0 = 0 has no reach and keeps HVE's wedge. This is the default
since December 8, 2026; before then only the fleet fits ran it, and an
ordinary run used HVE's wedge alone. The Tahoe of NHTSA test 2311 kept 66 mm
of crush from a 5 mph barrier impact under the wedge alone and keeps none by
reach; at the test's 35 mph its crush moves by less than 3%.

**A vehicle with only HVE's values.** An HVE vehicle states Constant (A),
Linear (B) and a Saturation Crush, and nothing else. A face that states neither
an Unloading Stiffness nor a Structure Restitution is loaded and unloaded as
HVE's DyMESH does it:

- the pressure rises to Constant over the first 0.5 in, then follows Linear
  (and Quadratic, Cubic);
- a part of the face that was crushed past that first 0.5 in keeps all of its
  deepest crush but the event's **Relaxation Length** share (0.05 keeps 95%),
  and the pressure falls on a straight line to zero there;
- a part that was pushed in less than 0.5 in springs back completely.

The Relaxation Length is the one DyMESH uses for that pair of vehicles, or for
the vehicle against the environment.

**A face that also states an Unloading Stiffness** (and no Structure
Restitution) is loaded the same way and unloads on that slope instead: a
crushed part springs back by its peak pressure divided by the Unloading
Stiffness and keeps the rest, which is what HVE's DyMESH does with a stated
slope. A stiffer slope keeps more crush and gives back less energy. The
Relaxation Length is not used for that face. (Until December 5, 2026 such a
face used a Structure Restitution of 0.8.)

Stating a **Structure Restitution** switches the face to the unloading in the
table above. The DyMESH 2 listing on the run's Messages report says which
one each face in contact used.

The front and back still get a bumper for b0 = 5 mph over the default 5 in
depth with Bumper Restitution 0.4, because that is what a new vehicle's b0 is
set to. Set b0 to 0
on a face for no bumper there.

Ten such database vehicles run into NHTSA's 35 mph rigid barrier rebound at
0.20 (median) where the tests measured 0.16. Their crush is as deep as their A
and B make it: 33% deeper than those tests measured.

A part's stiffness and friction multipliers (**Vehicle Mesh › Part contact
materials**) apply as they do in DyMESH. A part's friction multiplier scales
the friction of every contact that part's surface is in, against another
vehicle or against the site: with x0.5 on a part, that part slides at half the
pair's friction. Where two named parts touch, their multipliers multiply, up
to **Max combined friction x**. (Before December 5, 2026 the DyMESH 2
method did not read the friction multiplier.) If the Linear slope
is higher than 0.95 of the Unloading Stiffness, the run uses 0.95 instead and
says so in the DyMESH 2 listing (a face unloading as HVE does has no such
limit).

## The other DyMESH Options

The method reads these settings of **DyMESH Options** as DyMESH does:

- **Also collide against the ENVIRONMENT** and **Contact a vehicle's own
  trailer**;
- the two **Start Times**;
- **Friction** and **Relaxation Length**, and the per-pair rows that override
  them;
- each vehicle's **Contact Mesh Preparation**.

It does not read **Search Option**, **Box Size**, the smoothing version,
**Restitution Model**, **DyMESH Version** or **Force contact forces into the
XY plane**. Those settings are shown only when the event's Physics is
HVE-reference, whose DyMESH reads them; they keep their values either way.
Changing any of them changes nothing in a DyMESH 2 run, and the run is
never refused for one: an imported case that states *Search all vertices*, or
smoothing Version 1 with DyMESH wheels, is refused by DyMESH and runs under
DyMESH 2.

The **Program Data** report's DyMESH table shows **Vehicle Contact Method:
DyMESH 2** and the settings the method reads (environment, tow
vehicle/trailer contact, the accident history option and the start times). It
leaves out the rows above.

## How it behaves

Every node (vertex) of each vehicle is tested against the other vehicle's
surface. A node that has entered the other vehicle:

- is pushed back out along the surface it came in through. When both vehicles
  can crush, the push is midway between the two surfaces, so two fronts crush
  along the line where they meet. Each surface's direction is taken smoothly
  across its mesh, so the push does not jump where a node comes in at the edge
  between two triangles; a car and its mirror image stay mirror images through
  a crash. The direction turns with the vehicle while the node stays in
  contact.
- crushes by how far it has gone past the point where it entered. When both
  vehicles can crush, that depth is shared so both sides push with the same
  pressure, and the other vehicle's surface there is crushed by its share.
- pushes with its law's pressure times the area of its surface facing the other
  vehicle, equal and opposite on both vehicles at the same point, with the
  pair's friction. Momentum is conserved.

A node only starts a contact while moving into the other vehicle, and never one
that would pull the two vehicles together. Crush is kept only at the end of each
integration step.

A node that joins a contact late starts at the surface as it is then. Its
neighbors may already have pushed the other vehicle's surface in ahead of it;
its starting depth is its own crush, the crush already there on the other
vehicle, and how far it moved in during that step. Before December 5, 2026 it
started at the full overlap of the two undamaged shapes, and a door node could
move several inches in one step (up to 4 in on the side impact sample case).

A node stays in contact for as long as it is pushed. That includes when it has
gone deeper than the other body is thick: a door wrapped around a narrow pole is
still pushed out the way it came in. A node is let go only when it is no longer
behind the surface it entered, or when it slides off the end of the other body.
Before December 14, 2026 a node was let go once it was deeper than the other
body is thick. A vehicle could drive through a pole of 0.3 m or less: sliding
sideways at 32 km/h into a 254 mm pole, a car's side kept exactly the pole's
width as its deepest crush and left at up to 19 km/h.

A fixed barrier is rigid: the vehicle's nodes take all the crush.

### Node ties and induced damage

A vehicle's nodes are tied to their neighbors (since December 5, 2026). A
crushed surface may be no steeper than 1 in of crush for every 4 in along the
mesh. A node beside a contact that would stand out more steeply is dragged in
with its neighbor, on its own face's law:

- **It carries load.** The force it takes to drag it reaches the other
  vehicle through the nodes in contact. A stiff front therefore spreads its
  load over its neighbors instead of being wrapped round by a softer one, as a
  real structure does.
- **It keeps crush that it never touched: induced damage.** That crush falls
  off quickly away from the contact, by a factor of e (about 2.7) every 3 in
  along the mesh. Induced damage is drawn and listed like any other crush.

Measured against the RICSAC crash tests' crush profiles, the ties bring each
vehicle's average crush depth to within 4.0 in of the measured one, against
7.1 in without them. Damage width comes within a median of 8.7 in (11.5 in
without). A car hitting a barrier at 2.5 mph still springs back with no
crush. On the side impact sample case the struck car's induced damage reaches
about 8 in past the contact, at a median depth of 0.7 in. On the frontal
cases it reaches 3 to 8 in, at a median depth of 0.7 to 3.6 in.

The ties work only against another vehicle: its body (a fixed barrier
included) or one of its wheels. They never work against the site or a
vehicle's own wheels, and a wheel itself is never tied. There is no control
for them in the case.
The run's **Messages** report states the slope and the falloff (see
**The run status and the Messages report**). Before December 5, 2026 every
node was independent, so a softer front wrapped round a stiffer one and no
node kept crush it had not touched.

**Mesh resolution.** With the ties, a vehicle's answer depends a little on how
finely its body mesh is divided. A node at the edge of a contact that carries
load itself is never dragged, and a coarse mesh has its edge nodes far apart.
Measured on the Focus, Camry and Tahoe barrier cases, refining the striking
car's mesh from its native triangles to about 3 in legs changes three results.
The peak deceleration rises 2.3 to 2.8 g (about 6%), the kept crush falls by 7
to 12 mm and the rebound rises by 0.005 to 0.007. Refining further, to 1.5 in,
changes none of them. The peak crush moves 9 mm or less (about 1%), as it does
without the ties. Refining a mesh makes a run slower, and the barrier
stiffnesses were fitted on the native meshes. To compare two runs, give their
vehicles the same **Tessellate** and **Max triangle leg** settings (see
[Facts of Life](04-facts-of-life.md)).

The result does not depend on which vehicle is listed first in the event:
the same two vehicles in the other order give the same crush, energy and
speeds. Before December 4, 2026 the order could move a result by up to about
1% (more on the kept crush of a much stiffer vehicle), and two identical
vehicles head-on could end with slightly different speeds.

A node is in one other body at a time: where a vehicle's body and its wheel
overlap, a node that entered one takes no contact with the other until it
leaves it.

## Wheels

A wheel takes part when its damage uses DyMESH: on the **Wheel Damage** tab of
**Event › Wheels**, **Displaced / damaged** and **Use DyMESH (wheel contact
mesh)**, from its **Damage time (s)** (or its first contact). It uses DyMESH's
wheel mesh, and nothing new is entered:

- The **tire** is a bumper in front of the rim. It is elastic, at the tire's
  own rate (its ride rate over its contact patch), and keeps no crush. A tire
  that takes a light blow springs back with a restitution of 0.9. The more it
  is flattened, the less it gives back, down to 0.4 when it is flat against
  the rim.
- The **rim** is the structure behind the tire. It is elastic at 11 300 lbf/in
  (a stamped steel rim) to 25 000 lbf, then crushes at 5 300 lbf/in, and keeps
  its crush. Its restitution is 0.8, falling to 0.1 behind a tire that is flat
  against it. Those forces are for a body that bears on the full width of the
  tread, such as a wall or another vehicle's front. A narrower body loads less
  of the tread and meets less force. The rim's forces come from a test that
  crushed a rim 3.76 in; deeper than that they are extrapolated.
- Past that the whole **wheel is pushed back** on the wheel's own Wheel Damage
  inputs: once the force on it passes the *Max No-Damage Force*, it moves back
  at the *Displacement Rate*, however far that takes it. Before December 11,
  2026 it moved at most as far as its rim was crushed (as in DyMESH) and a
  front wheel stopped 1.5 in back. In a deep frontal crush the wheel then
  stood against the wall and stopped the car: a 1975-79 Honda Civic CVCC
  reached 778 mm of its test's 960 at 87 g, where now its wheels go back
  10.5 in and it reaches 861 mm at 50 g with the same front.

The wheel's force reaches its vehicle the way a DyMESH wheel's does: through
the suspension, the sprung mass and the wheel's spin and steer. A wheel driven
into a wall slows down: at 42 mph a Ford Focus's front wheel turns at a
quarter of its speed 60 ms after it meets the wall. Before December 12, 2026
the contact did not reach the wheel's spin, and the wheel kept turning at
nearly full speed after the car had stopped.

**The damage turns with the wheel.** A rim dented at the front turns down and
back as the wheel rolls on, and it is drawn where it is, turning with the
wheel. The tire's own deflection springs back, so the tread at the contact is
whichever rubber has come round to it. A rolling front therefore gives back
more than one whose tread stays flattened in place: a Ford Focus into a wall
at 35 mph rebounds at 1.7 mph, against 0.9 mph before December 12, 2026, when
the damage stayed where it was made.

**A blown tire** (**Event › Wheels**, **Tire Blowout** tab) loses its air in
the wheel's contact as well as on the road. The tire's force falls with its
**Radial stiffness factor**, as the blowout deflates it; the rim is not
changed. With a factor of 0.1 a blown front tire pressed against a wall
carries about a tenth of an intact tire's force. Before December 12, 2026 a
blown tire met a wall, a curb or another vehicle as a full one.

The flattened values (0.4 and 0.1) are fitted, not measured on a tire: with
them, the rebound of 24 NHTSA frontal barrier tests is matched to 0.014
(median error in restitution; 0.034 with 0.9 and 0.8 at every load). They do
not change how deep a vehicle crushes. Before December 4, 2026 the tire gave
back 0.9 and the rim 0.8 however hard the wheel was hit.

For example, a Ford Focus front into a stationary copy's side at its front
wheel: at 35 mph the struck wheel is pushed back 2.4 in and the striker's
front takes 34.9 kJ (30.9 kJ when the struck car's wheels do not take part);
at 4.5 mph the tire takes the blow and springs back, and the wheel is not
pushed back.

## The site

With **Also collide against the ENVIRONMENT** checked in **Event › DyMESH
Options**, a vehicle's body also bears on the site: the road, zone and curb
surfaces DyMESH's environment contact uses. Nothing new is entered.

- The site is **rigid**. The vehicle's nodes take all the crush, each on its
  own face's law. The terrain material's force-deflection terms are not used,
  and the run status says so when the terrain states them.
- A node under the ground is pushed straight out of the surface above it, by
  how far under it is. As the vehicle slides, each node follows the ground it
  is over, and a node that slides off an edge lets go.
- **Friction** is the vehicle's friction with the environment. It is Coulomb
  while the vehicle slides, and it holds at rest: a vehicle on its roof on a
  slope stays where it stopped when friction can hold it.
- A vehicle lying on the site **settles**. Once its body has borne on the
  ground for 0.3 s, the spring-back of its panels is damped, so it does not
  keep bouncing. An impact with the ground is over sooner and keeps the law's
  own rebound.
- A **vertical face** (a wall, a curb's face) stops a vehicle from either side,
  whichever way the face was drawn. A vehicle that starts at rest already
  across a vertical face is not pushed by it.
- A vertical face holds only what **crossed** it. Before December 5, 2026 a
  part moving away from a vertical face within 6 in of it could be taken to
  have come through it and was pushed back toward the face.
- A **wheel** meets the site where its damage uses DyMESH against the
  environment (**Use DyMESH (wheel contact with the environment)** on the
  **Wheel Damage** tab). The bottom of the wheel stays with the tire model:
  where a surface meets the tread square on (the road, the top of a curb the
  wheel climbs), the tire's own springs carry it and the wheel's mesh bears
  nothing. What the mesh takes is what the tire model cannot see: a surface
  that meets the **sidewall** (a curb's face met sliding sideways) and the
  **rim** wherever it reaches. Between 35 and 55 degrees from the wheel's
  plane the two share the surface. **Friction** there depends on the part:
  the **tire** (tread and sidewall) rubs with the tire's own sliding friction
  (its friction table at the tire's load, times the surface's friction under
  the wheel, as the tire model reads it), and the **rim** with the vehicle's
  friction with the environment, as the body does. A tire with no friction
  entered uses the body's. Before December 5, 2026 the tire used the body's
  too, and DyMESH's wheel mesh used 0.75 whatever was entered. The node
  contact listing names the wheels the site bore on, each with its peak force
  and the tire friction it used: "wheels on it (sidewall and rim; the tread is
  the tire model's): V1 axle 1 left 7276 lb (tire friction 0.51)".

For example, a car turned square to its path and sliding at 9 mph into a 6 in
curb: both leading wheels meet the curb's face, each carrying about 7,000 lb
at the peak, pushed straight back from the face with a force along it of no
more than the friction entered. The car's center goes 3 in past where it was
when the first wheel touched. Slid into the curb at 60 degrees to its face, at
11 mph, the sidewalls scrub along it: with a tire sliding friction of 0.60 on
a surface of 0.85 the tire rubs at 0.51, the wheel's force along the face
reaches 0.69 of its push (0.75 with the body's friction on the tire), and the
car slides 2.4 in further along the curb. The same car driven straight over that curb at
13 mph ends where a DyMESH run puts it, and its wheels' meshes carry nothing:
climbing a curb is the tire model's work.

For example, a 3,501 lb car lying on its roof: on flat ground and on a 6%
slope it does not move (less than 0.001 mm in 5 s) and the ground force is
3,501 lb in every output step; sliding on its roof on ground with a friction
of 0.85, the friction force is 0.85 to 0.87 of the normal force. A van dropped
1.5 m on its side comes to rest with the ground bearing its weight, and a wall
1.1 m ahead of a car sliding on its roof at 13 mph stops it.

Before December 4, 2026 a body against the site was DyMESH's contact in a node
contact run too.

## At impact

A DyMESH 2 contact is an impact to SIMON, as a DyMESH contact is:

- The Accident History reports it (impact duration, peak force, energy loss,
  delta-V from the accelerations).
- Whatever the event starts at impact starts then: a damaged wheel with
  **Start at first contact** checked on the **Wheel Damage** tab (its
  displacement and its **Lock-up**), a tire blowout, and the steering handed
  over to a steer degree of freedom.
- A vehicle and its own trailer do not contact unless **Contact a vehicle's
  own trailer** is checked, and no vehicles contact before the
  **Vehicle-to-vehicle** start time.

Before December 4, 2026 a DyMESH 2 run did none of these: a wheel set to
start at first contact never locked, and the Accident History's impact rows
read zero.

With **Accident history basis** set to **Impact Force**, the impact ends
when the contact does: the collision pulse's end time and the separation row
are the first output time at which no node bears force. Before December 5,
2026 a DyMESH 2 impact on that basis never ended: the pulse ran to the end
of the run and no separation was reported. The **Acceleration** basis was
not affected.

## What is drawn during an impact

While two vehicles are in contact each is drawn, recorded and met by a coupled
occupant **as it is at that instant**: every node at its permanent crush plus
whatever it is compressed beyond that. A bumper compresses by its whole
stroke before the structure behind it takes any crush, so during the impact a
front is drawn inches further in than it will stay, and it springs back as the
vehicles part. A node returns toward its permanent crush no faster than 200
in/s.

What the vehicle **keeps** is its permanent crush. The Damage Data report,
the damage profile, Damage Studio and a later event that starts from this
one's damage all use it, whether or not the run ends with the vehicles still
touching. If it does end that way, the last frame of the playback shows more
crush than the damage profile does, and both are right.

Drawing the compression changes no vehicle result: the contact itself reads
the permanent crush only.

Before December 5, 2026 the vehicles were drawn at their permanent crush
throughout. During a 30 mph side impact the striking car's front was
compressed 10 in and drawn 3 in back, so the two cars were drawn standing
several inches inside each other, and an occupant met the front that far from
where it was.

## The Damage Data report

A DyMESH 2 run fills the Damage Data report as a DyMESH run does:

- **CDC**, **Damage Width**, **Width Offset**, **Damage Height**, **Height
  Offset** and **Max Crush** for each impact, and the **Crush Depth Tables**.
  The damage range of an impact is every node of the vehicle that carried
  force from the other vehicle (or from the scene) during it.
- **Number of Damaged Nodes** on the Vehicle Data report is the number of
  nodes that keep crush at the end of the run. In a DyMESH run that row is the
  number of nodes in contact at the last contact calculation, so the two
  numbers differ for the same crash.
- The force on each damaged node, which the damage profile and the `.crush`
  file's end state carry, is the force at the last output time at which a
  node of the vehicle took more permanent crush. That is near the peak of the
  impact. In a DyMESH run the last record is from the rebound.

Before December 5, 2026 a DyMESH 2 run printed a CDC of `*******`, a
crush table of zeros and 0 damaged nodes, and carried no node forces.

## A vehicle with a collision pulse

A collision pulse (**Event › Collision Pulse...**) is one more load on the
vehicle. The vehicle is not held to the table: a contact and its tires move
it too.

- An **Impulse** table (force and moment against time) is added to the
  contact force. This is what SIMON has always done, under DyMESH as well.
- An **Acceleration** table is applied as a load: the vehicle's total mass
  times the forward, lateral and vertical columns, and its roll, pitch and
  yaw inertias times the angular columns, at the center of gravity. It is
  added to the contact force in the same way. The table's sign is the
  vehicle's own (a frontal crash pulse is negative forward).
- A table whose values are all zero states no pulse.

SIMON reads an Acceleration table only with DyMESH 2. Under
DyMESH it is not applied, as in HVE, and the run status says so. On a SIMON
event that uses DyMESH 2 the Collision Pulse dialog offers
**Impulse** and **Acceleration** in its **Pulse type** list; Position and
Velocity stay grayed.

When an acceleration pulse is applied the run status starts with it, for
example: *V1 acceleration pulse (peak 5.0 g) applied as a load, mass x
acceleration, beside the contact force: SIMON under DyMESH does not read it.*
A case that stated an acceleration pulse on a SIMON vehicle therefore gives a
different answer under the two methods.

As for an Impulse table, SIMON does not read the pulse's **Start time** or its
**Scale factors**.

## What it does not do

- A wheel's **tread** on a surface square to it is the tire model's, not the
  method's (see **The site**).
- The site does not give. Soft ground (the terrain material's
  force-deflection terms) is not modeled for body or wheel contact.
- It does not collide a **person**. An occupant's, pedestrian's or rider's
  contacts are GATB's, as in a DyMESH run. An occupant coupled to a vehicle
  that crashes rides that vehicle's motion and crush, so the method the
  vehicles collide by changes what the occupant meets. On the side impact
  sample case the struck driver is still loaded harder than under the earlier
  DyMESH: head 95 g against 53 g, HIC 483 against 276, pelvis 90 g against
  93 g. (It was head 112 g and HIC 944 before December 5, 2026, when the
  striking car's mesh stood rigid and undamaged for the occupant; see **What
  is drawn during an impact**.) Two things are open. The crushed door is a
  rougher surface than DyMESH's, and the two cars' drawn surfaces still
  overlap by up to 2.5 in where the driver is. And the method's unloading
  defaults were set from frontal barrier tests; values for a side, the rear,
  the top and the bottom have not been measured.
- Every node of a face uses that face's law. There is no per-node stiffness.
- A wheel's tire and rim laws are not entered. A wheel whose damage does not
  use DyMESH takes no part.
- A run still stops, as a DyMESH run does, when the force on one wheel passes
  that wheel's **Max force** on the **Wheel Damage** tab ("excessive DyMESH
  suspension force"). Before December 4, 2026 a wheel driven hard into a wall
  carried up to 2.3 times its rim's stated force, and wall runs well above
  test speed stopped this way.

## The run status and the Messages report

After the run, the status carries one short DyMESH 2 clause: the energy
each vehicle took (its wheels' part in parentheses) and the peak contact
force. For example:

*DyMESH 2: energy taken V1 128009 ft-lb (wheels 304) V2 128009 ft-lb
(wheels 304), peak force 109626 lb; faces, wheels and site: on the Messages
report*

The full listing is on the run's **Messages** report page (HVE Reports). It
starts with the same clause and the node ties (their slope, how many node
drags there were and the most nodes dragged at once, how far the load a
vehicle applied was raised, and the falloff), then lists each wheel a contact used and how far
it was pushed back, the tire and rim laws, and every face a contact used with
the law it was given, including any default. Faces with the same law are named
together. For example:

*DyMESH 2: energy taken V1 128009 ft-lb (wheels 304) V2 128009 ft-lb
(wheels 304), peak force 109626 lb; wheels: V1 axle 1 right pushed back 0.00 in,
… V2 axle 1 left pushed back 0.00 in; tire 24.9 psi/in over 4.01 in e 0.90 (0.40
flattened to the rim), rim 11300 lbf/in to 25000 lbf then 5300 lbf/in e_s 0.80
(0.10 behind a flattened tire); V1 front, V2 front yield 51.9 psi,
plastic 0.899 psi/in, elastic 9017 psi/in, e_s 0.36, quad -0.0157 cubic
0.000769, saturation 60.0 in, bumper 5.00 in deep (default) stroking at 27.4 psi (0.53 x the stated yield) e 0.40
along its axis; V1 right, V1
left, V2 right, V2 left yield 3.2 psi over 0.5 in, plastic 2.59 psi/in, HVE
unloading (relaxation 0.05), saturation 60.0 in; …*

(two copies of a Ford Focus head-on at 35 mph each). When no wheel's damage
uses DyMESH, the listing says *no wheel takes part*.

The listing ends with the site: its triangle count, how many are vertical, and
each vehicle that bore on it with the most nodes and the highest force at one
time, for example *site 40 triangles, rigid (8 vertical, met from either
side): bore on V1 up to 172 nodes, 10219 lb*. With **Also collide against the
ENVIRONMENT** unchecked it says *no site contact*.

(Before December 5, 2026 the whole listing was in the run status, where a long
one could push the run's other notes off the line.)

Those are the inputs an analyst testifies to, shown next to the result.
