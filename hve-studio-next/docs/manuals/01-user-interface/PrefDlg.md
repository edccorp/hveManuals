# User Preferences Dialog Box

Choosing **Options › Preferences...** displays the **Preferences** window. Settings take effect as they are changed; close the window with its close button.

![Preferences window](images/hvn-preferences.png)

## Display

### Date Format
**US (MM/DD/YYYY)** or **ISO (YYYY-MM-DD)**.

### Tooltips
When the explanation that appears under the pointer shows: **Show at once** (the default), **Show after a pause**, or **Off**. With **Show after a pause**, **Pause before a tooltip (s)** sets how long the pointer rests on a control first (0.1 to 5 s, 0.5 s to start with); once a tooltip is up it stays while the pointer stays on that control. **Off** hides every tooltip; many fields give their units, limits and what reads them only there, so a pause keeps those within reach. The preview of something being dragged always shows. Kept with your preferences, for every case.

### Hover highlight
How much a button, list row, field or tab changes color while the pointer is over it: **Normal** (the theme's own), **Subtle** (a quarter of the change), or **Off** (no change). For anyone who finds the colors flickering under the pointer tiring as it crosses a screen of controls. A pressed control still shows that it is pressed, and the Style Editor and the themes keep their own hover colors. Kept with your preferences, for every case.

### Keep an HVE Studio folder in Documents
On (the default): **Documents\HVE Studio\Cases** is where **Open** and **Save As** start when no case is open, the
file browser lists it under Places as **HVE Studio Cases**, and the folder is made again if it is missing. Off: nothing
makes that folder; the browser starts in **Documents** itself, does not list the place, and a video, render or export
made with no case open is offered in Documents. A folder that already exists, and the files in it, are never touched
either way, so turn this off first and then delete the folder. Kept with your preferences.

### Coordinates
There is no choice here for now: every field shows and takes **SAE** coordinates — x forward, y right, z down, heading clockwise from above — as the case, its files, the engines and the reports do. (The Conventional choice, y left and z up, is withdrawn until the output panels and reports follow it too.) Heights (Z Height, elevations) stay positive up.

Some fields keep a fixed frame and say so beside the field: an occupant segment's own axes (ellipsoid axes, joint positions, belt anchors on the occupant), the vehicle belt anchors (SAE axes about the CG), an airbag's yaw and roll, and a camera's keyframes in the Dope Sheet (the camera's own frame: x forward, y right, z up). See [Coordinate Systems](../hve-users/11-appendices/appendix-03-coordinate-systems.md).

### Units
**Metric (m, km/h, kg, N)** or **Imperial (ft/in, mph, lb, lbf)**. Every dialog and output that shows a converted value follows this setting at once; see [Units Dialog Box](UnitsDlg.md). A note says that fields still carrying a fixed SI label are being converted.

### Default lens (mm)
The 3-D view's lens when HVE Studio starts, when a case is opened or started and when the view is reset (**Reset Camera**), and the lens a new camera starts with (an on-vehicle driver's-eye camera included), as a focal length on the same 35 mm-equivalent scale the Cameras dialog uses: 50 mm is a natural, undistorted view, a smaller number is wider. The field of view it gives is shown beside it, and **50 mm** sets that value in one click. Changing it sets the 3-D view's lens at once; saved cameras keep their own. It is kept with your preferences, for every case. Until you set it the view keeps the 45° vertical field it has always had (about 29 mm).

### Background Color
The color behind the 3-D scene. Click the swatch for a color picker, or type the values.

## Language

### Language
The language the windows are shown in: **English (as written)**, each language pack found, and **Pseudo (coverage check)**. It changes at once and is saved between sessions.

Only what is shown changes. Every label keeps its place, a case file, a report and the physics never see a translation, and your own wording for a label (**Options › Output Settings... › Terms**) is kept over a language's. A pack that brings its own font (for a script the default font lacks) uses it from the next start.

**Pseudo (coverage check)** is not a language: every label is shown with accents and in brackets. Text that stays plain is text a translation does not reach, and a label whose closing bracket is cut off is one a longer translation would cut off too.

### Import Language Pack...
Reads a language pack and copies it into your languages folder (the note under these buttons names it); choose it in **Language** afterwards. A pack is a JSON file:

```json
{ "language": "Español", "code": "es", "font": "NotoSans-Regular.ttf",
  "strings": [ { "key": "Brake", "text": "Freno" } ] }
```

`key` is the label as the window shows it in English; `font` is optional, a TTF file beside the pack. A pack in which every `text` is empty is refused. Packs are also read from a `languages` folder beside the program.

### Export Translation Template..., Collect labels for a template, Rescan
To make a pack: tick **Collect labels for a template**, open the windows to be translated, then **Export Translation Template...**. The file lists every label collected (and every label the Terms tab lists) with an empty `text` to fill in, or with the current language's text when one is chosen, to revise a pack. The count beside the checkbox is how many labels have been collected. **Rescan** looks for packs again after a file is dropped into a languages folder.

## Diagnostics

### Diagnostic Level
**Off**, **Level 1** or **Level 2**.

## Auto-Save

### Enable Auto-Save, Interval (min)
A switch and an interval in minutes (at least 1).

## Playback

### After a run, show
**Where the vehicles ended (its last instant)** (the default) or **The start
(t = 0)**: where the playback sits when a run finishes. A run that is cancelled
shows what it reached.

## Updates

### Check for updates when HVE Studio opens
**Once a day** (the default), **Every time it opens** or **Only when I ask**.

### Save downloaded updates in
The folder a new version's installer is saved in: your Downloads folder unless you
choose another with **Change...**; **Use Downloads** goes back to it. The update
window shows the same folder and can change it too. A chosen folder that no longer
exists is shown as *Not used*, and the Downloads folder is used instead.

!!! note "HVE Studio"
    - **Date Format** sets how dates are shown in the Audit Log, the file browser and the run report.
    - **Enable Auto-Save** (on by default) and **Interval (min)** write a recovery copy of the case, `<case>.autosave.hvex` beside it, while there are unsaved changes; the case file itself is never written. Saving the case removes the copy, and opening a case whose recovery copy is newer offers to open the copy.
    - **Check for updates when HVE Studio opens**: with an activated license, the program looks for a newer version of itself and for EDC vehicle data your license covers, a few seconds after it starts, and shows a notice only when there is something to install; nothing downloads without your click. **Once a day** still checks at the next start after a new version is installed and whenever your license covers EDC vehicle data that is not installed yet; activating a license checks at once unless this is **Only when I ask**. **Help › Check for Updates** asks at any time (see [Check for Updates](../hve-users/02-menu-reference/07-help-menu.md#check-for-updates)).
    - These settings are saved between sessions.
    - **Language**: HVE's wording comes from its `Language.rsc` and `language_overrides.rsc` files. HVE Studio's language packs translate every window at once, and the Terms tab can read HVE's two files as well.

!!! warning "Not in HVE Studio"
    - **Diagnostic Level** is grayed: it has nothing to control in HVE Studio, where what a run assumed or repaired is always in its run status.
    - **Hide Date/Time From Printed Reports**, **Key Results** (Use Default / Use Previous / Use Custom, Copy to Variable Output), **Vehicle Dimensions Basis** (the Vehicles panel and the Inertia / Mass dialog show the sprung and total bases side by side instead; in HVE it changes no result, because every engine that reads it overwrites it with the total-mass basis), **Skidmark Height**, **Font Size**, **Physical Monitor Width**, **Long Velocity Vectors**, **Cycle Vehicle Colors**, **Resolution Setting** and **Reload language.rsc file on dialog exit**.
    - **Store Vehicle Geometries in case file**: not a preference in HVE Studio. **File › Embed vehicle meshes in the case** (off by default) stores each vehicle's own mesh inside the case at the next save; EDC's licensed meshes are never stored. A saved case also carries the site's geometry and photograph inside it (**File › Embed the environment in the case**, on by default), and **File › Publish Bundle...** writes the case, the meshes it names and its results into one folder.

!!! tip "New in HVE Studio"
    Related settings live elsewhere: **Options › Style Editor...** sets the look of the interface; **View › Show Guidance Text** shows or hides the long explanatory notes in the dialogs (off by default, when each note is a tooltip or a **(?)** beside its control; a message about a problem with the open case is always shown). Most of these notes are in the event's dialogs -- Event Information's later stages, Wheels, Driver Controls and the Environment dialogs -- so an editor's opening page changes by a line or two; the designers' **Guidance** panel is a check of the data and is not affected; **View › Panels Outside the Main Window** lets panels float as separate windows.

<!-- NAV -->

---

← Previous: [Playback Controls (Toolbar)](PlayBackControls.md)  |  [Index](README.md)  |  Next: [Report Window Dialog Box](PrevWnd.md) →

<!-- /NAV -->
