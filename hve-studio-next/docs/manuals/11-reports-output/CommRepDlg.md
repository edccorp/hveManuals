# Common Reports Dialog Box

HVE's Common Reports window displayed the numeric (text) output reports of an
event in Playback mode. In HVE Studio the equivalent is the **HVE Reports** window:
**Output › HVE Reports...** in the Event editor (F5).

The pages are the ones **the engine itself builds** during a run, from HVE's own
report resources — the same reports HVE lists: Program Data, Event Data,
Vehicle Data, Human Data, Environment Data, Driver Data, Results, Accident
History, Damage Data, Injury Data, Messages, References and the like. Which
pages exist depends on the calculation method that ran. The numbers are in the
US or SI units set in Preferences, as HVE prints them in its own unit setting.

## The pages

- One row of buttons runs across the top: **Event** (when more than one event
  has results), **Save**, **Print Order...** and **Export Run Report...**,
  then the name of the program that built the pages.
- The pages are the **active event's** to begin with: each event keeps its own
  with its results. The **Event** list shows another event's instead — it
  reads *Active event: 1  name* until another is chosen — without changing the
  active event or the 3-D view. **Active event** at the top of the list goes
  back to following the run on screen.
- A sub-heading row inside a table (*Start of Simulation*, *At Final Rest*)
  runs across the whole table, and a heading over several columns (*Collision
  Pulse*, *Crush Depths (Excl. Free Space)*) is written once, across the columns
  it covers.
- **The pages are listed down the left**, in print order (below), and the page
  clicked in the list shows beside it. The list is as wide as its longest
  name; drag its right edge to widen it.
  A page is named in the list from the page, for example *VEHICLE DATA*; if the
  engine sends the same page twice, the second is marked *(2)*. Pages that
  **Save › All Pages** leaves out are still listed.
- Each page is laid out for reading: the engine's own tables are drawn as
  tables, with headings, the units in the row labels and the numbers
  right-aligned. Text that is not a table — for example the ATB printout of
  GATB — is shown as the engine laid it out. A page scrolls vertically and
  horizontally. If a page holds a record the window cannot read, a note at its
  end says that what is shown is everything before that record.
- **Right-click a table** and choose **Copy Table** to copy it for a
  spreadsheet: one line per row, the columns separated by tabs, the column
  titles first. A heading over several columns is joined to each title it
  covers (*Collision Pulse Start (sec)*), and a sub-heading row is its name
  alone. Paste it into Excel and each number lands in a cell of its own.

![HVE Reports after an EDSMAC4 run](images/hvn-hve-reports-pages.png)

*HVE Reports after an EDSMAC4 run: Accident History showing.*

## Two pages at once

To read two pages next to each other, open a second report window with
**Output › New Report Window** (below) and choose the other page there. To see
one page for several events, use **Output › Compare Event Reports...**.

The window opens on the page it last showed. The engine's Accident History
is its **ACCIDENT HISTORY** page — see [Accident History](AcciHistDlg.md).

## Another event's report

Every event that has been run keeps its own pages. HVE Reports shows any of
them with its **Event** list (above), and two more windows show them as well:

- **Output › New Report Window** opens *HVE Reports 2* (up to *HVE Reports 5*).
  Choose the **Event**; its pages are listed down the left (drag the list's edge
  to widen it) and the page clicked shows beside them. Open two of them to read
  two events' reports next to each other.
- **Output › Compare Event Reports...** shows **one page for several events**.
  Tick the **Events** (the active event and the next one are ticked when it
  first opens), choose the **Page**, and each event's page appears in a column
  of its own; **Stacked** puts them one above the other instead. An event whose
  report has no such page says so in its column.

Only events that have been run are offered. These windows show the pages; to
save one, choose its event in HVE Reports and use **Save** (below).

## This page

*This page* is the page chosen in the list: the one **Save › This Page as
Text...** and **Save › This Page as HTML...** write. It is highlighted in the
list.

## Print Order

**Print Order...** opens a list of the run's pages that sets the order in which
**Save › All Pages as Text...** and **Save › All Pages as HTML...** write them,
and which pages they leave out. It is offered for the active event's pages;
another event's are written in the same order, kept for its program.

- The **tick** beside a page writes it; untick it to leave the page out. A page
  left out is grayed.
- The **up** and **down** arrows move a page one place; a page can also be
  dragged up or down the list.
- **Engine Order, Every Page** goes back to the order the engine built the
  pages in, with every page written.
- **Close** closes the list.

The print order is kept **for each engine** — each calculation method builds
its own set of pages — and is saved with the preferences, so it applies to
every case run with that method until it is changed. A page that the saved
order has never seen (a page another case produced for the first time) goes
after the ordered pages, in the engine's own order. Where the pages sit on
screen does not change the print order: a page beside another on screen is not
next to it on paper.

When pages are left out, the row of buttons says so, for example *Save All
writes 7 of 9*. If every page is left out, the two **All Pages** items of the
**Save** menu are grayed.

## Saving the pages

**Save** (or the arrow beside it) opens a menu:

- **This Page as Text...** writes this page. A text file is the page as the
  engine laid it out, in spaces, so open it in a fixed-width font to print it.
- **This Page as HTML...** writes this page laid out as tables, as in the
  window, even a page left out of the print order.
- **All Pages as Text...** writes every page in print order, each under a line
  naming it (for example `==== RPT_VEHICLE_DATA ====`), the pages left out
  omitted.
- **All Pages as HTML...** writes every page in print order, the pages left out
  omitted, with a list of contents. Open the file in a browser to print it, or
  print it to PDF.
- **One File per Page** (a check mark) makes the two **All Pages** items write
  each page to a file of its own, named with the file's name (less a final
  `_report`), an underscore and the page's name: saving `crash1_report.txt`
  this way writes `crash1_accident_history.txt`, `crash1_vehicle_data.txt` and
  so on.
- **Overwrite Existing Files** (a check mark) lets a save replace a file of the
  same name. Off, the file is written as `name (2).txt`, `name (3).txt` and so
  on, and the earlier one is kept.

Each item asks where to save, in a file browser that starts beside the case
file (in the folder HVE Studio was started from, for a case that has never been
saved) with a name made from the case's and the page's, for example
`crash1_accident_history.txt`; another event's pages add the event number
(`crash1_event2_report.html`). Cancel the browser to save nothing.

**Export Run Report...** writes HVE Studio's own printable summary of the run
(inputs, key results and a plan view of the trajectories) as HTML, asking where
in the same way. It is not one of the engine's pages.

After a save, the last line of the window gives the full path of the file
written, or says it could not be opened for writing.

When there are no pages the window says why:

![HVE Reports window before a run](images/hvn-hve-reports.png)

*HVE Reports before a run.*

- *No run yet* — run the event first.
- *ran and built no pages* — what a refused or aborted run looks like; read the
  run status on the Event Designer's Run stage.
- SINGLETRACK (HVE Studio's motorcycle model) is not an HVE engine and has no
  report pages.
- If an engine's report resource file is missing, the window names the folder
  it looked in.

!!! note "HVE Studio"
    HVE Studio's own views of the same results are the **Key Results**
    and **Output Graph** windows (Output menu), and the
    [Results HUD](../new-features/11-results-hud.md) over the viewport. The HVE
    Reports pages are what the engine printed; the others are what HVE Studio
    computed from the run.

!!! tip "New in HVE Studio"
    In HVE each report was a window of its own in the Playback editor. HVE Studio
    keeps every page of a run in one window, with the page list, the print
    order, the HTML output and Copy Table described above.

!!! note "HVE Studio"
    Two of HVE's graphic reports are drawn in this window as pages of their own,
    beside the text pages: **Damage Profiles** (one plan-view profile per vehicle
    of the event that states a CDC or measured crush: the crush, the impulse
    center and the force line) and **Momentum Diagram** (the vector diagram of the
    collision: each of the two vehicles' momentum before and after, tip to tail,
    with a table of the momenta, their directions and the change, and how closely
    the before and after chains close). They are recreated from the event's own
    inputs and the run on screen, not read from the engine's report, and they are
    not part of **Save › All Pages** or the print order, which write text. The Site
    Drawing is not shown here — see [Common Scene Report](CommSceDlg.md). The
    *Event Notes* entered with **Event › Notes** are kept with the case but are
    not a report page.

<!-- NAV -->

---

← Previous: [Collision Pulse](ColPulse.md)  |  [Index](README.md)  |  Next: [Common Scene Report Dialog](CommSceDlg.md) →

<!-- /NAV -->
