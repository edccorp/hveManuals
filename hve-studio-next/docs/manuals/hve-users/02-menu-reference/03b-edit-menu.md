# Chapter 3B: Edit Menu

*HVE User's Manual — Section Two: Menu Reference, HVE Studio edition. A new
chapter: HVE's Edit menu served its 3-D Editor and has no chapter of its own in
the HVE manual.*

The Edit menu undoes and redoes changes to the case. It is on the menu bar in
every editor of the workstation build.

![The Edit menu](../images/hvn-02-edit-menu.png)
*The Edit menu. The numbers in brackets are how many steps can be undone and
redone.*

| Item | Shortcut | What it does |
|---|---|---|
| **Undo (*n*)** | Ctrl+Z | Takes back the last change to the case |
| **Redo (*n*)** | Ctrl+Y or Ctrl+Shift+Z | Re-applies a change that was undone |
| **Undo Camera View** / **Redo Camera View** | Ctrl+Z / Ctrl+Y | In place of Undo and Redo while the last change is a move of the view through a camera, with Lock Camera to View on |
| **Undo Hide** / **Redo Hide** | Ctrl+Z / Ctrl+Y | In place of Undo and Redo while the last change is a vehicle hidden or shown in the 3-D view |
| **Undo History...** | — | Opens the Undo History panel |

---

## UNDO / REDO

**Menu Option:** Edit › Undo (Ctrl+Z), Edit › Redo (Ctrl+Y)

**Purpose:** Step backwards and forwards through your edits.

**Description:** Every change to the case — a value typed in a dialog, a vehicle
dragged in the viewport, a vehicle added — is a step. Undo restores the case as
it was before the last step; Redo re-applies it. Making a new change after
undoing discards the steps that could have been redone.

While the cursor is in a text field, Ctrl+Z and Ctrl+Y act on that field's text
instead of on the case.

While you look through a saved camera with **Lock Camera to View** on, moving the
view changes the camera's unsaved *Current* view, which is not yet part of the
case. Each drag (or burst of the mouse wheel) is a step of its own, and the menu
reads **Undo Camera View** while one is the last change: it puts the view back.
Unsaved changes dropped by **Revert**, **Home** or looking through another camera
come back the same way. A change to the case made after the move is undone first.
These steps are not listed in the Undo History panel.

Hiding a vehicle in the 3-D view (**H**, **Shift+H**, **Alt+H**, or a **Shown** box or
eye) does not change the case either, but it is a step the same way: the menu reads
**Undo Hide** while one is the last change, and it shows (or hides) the vehicles as they
were. Dragging across several eyes in one stroke is one step. Hiding a site surface is a
change to the case and is undone like any other.

While results are on screen, Undo and Redo step only over changes that no
program reads -- the sun and sky, the location and cameras, which
stay editable then -- and over changes to events that have not been run, such
as moving a vehicle in another event. A step that changes an input of an event
that holds results — an edit made before you pressed **Run**, say — would change
the inputs of that run, so the results would no longer match the case. Undo,
Redo (from the menu, Ctrl+Z / Ctrl+Y or the Undo History) then asks first:
**Clear Results to Undo?** names the step and the events whose results are on
screen. **Clear Results and Undo** (or **Redo**, or **Go to Step** from the
history list) clears those results and makes the move; run the event again to
see the new results. **Cancel** leaves both the results and the case as they
are. Opening or saving a case clears the undo history.

---

## UNDO HISTORY

**Menu Option:** Edit › Undo History...

**Purpose:** See the edit history and jump to any point in it.

**Description:** The Undo History panel lists every step, newest first, named
after the dialog in which the change was made (for example *Tire Properties*).
The highlighted row is the state now in effect; rows above it are steps that
can be redone. Click any row to go straight to that state, or use the panel's
**Undo** and **Redo** buttons. Like the menu items, the panel is locked while
results are on screen.

![The Undo History panel](../images/hvn-02-undo-history.png)
*The Undo History panel.*

!!! tip "New in HVE Studio"
    HVE's Edit menu also has Undo (Ctrl+Z) and Redo (Ctrl+Y). The Undo History
    panel has no counterpart in HVE.

!!! warning "Not in HVE Studio"
    HVE's Edit menu provided the editing functions used in other parts of HVE,
    such as the 3-D Editor. HVE Studio has no 3-D Editor; see
    [Chapter 6](06-options-menu.md) and the
    [Environment menu](04c-vehicle-environment-occupant-menus.md#environment-menu).

<!-- NAV -->

---

← Previous: [Chapter 3: File Menu](03-files-menu.md)  |  [Index](README.md)  |  Next: [Chapter 4: Event Menu (Part A)](04a-setup-menu.md) →

<!-- /NAV -->
