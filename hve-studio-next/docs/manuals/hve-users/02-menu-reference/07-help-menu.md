# Chapter 7: Help Menu

*HVE User's Manual — Section Two: Menu Reference, HVE Studio edition. Replaces
HVE's Chapter 7, Help Menu.*

HVE Studio's Help menu has four items: **Manual**, **License...**, **Check for Updates**
and **About HVE Studio...**.

| HVE item | HVE Studio |
|---|---|
| Help Topics | Help › **Manual**, or **F1** for the window under the pointer — see [HELP TOPICS](#help-topics) |
| User Manuals | Help › **Manual** — see [USER MANUALS](#user-manuals) |
| Tech Support | Not in HVE Studio — see [TECH SUPPORT](#tech-support) |
| About | Help › **About HVE Studio...** |
| Online Licensing | Help › **License...** — see [ONLINE LICENSING](#online-licensing) |
| — | Help › **Check for Updates** — see [CHECK FOR UPDATES](#check-for-updates) |

---

## ABOUT

**Menu Option:** Help › About HVE Studio...

**Purpose:** Show what program this is.

**Description:** The About HVE Studio box shows **HVE Studio**, Human
Vehicle Environment and Engineering Dynamics Company, a short description
(HVE's own physics programs in a new cross-platform interface) and the version, with the preview build's identifier
in brackets. Quote the version when you report a problem. **OK** closes it.

![The About HVE Studio box](../images/hvn-01-about.png)
*Help › About HVE Studio.*

---

## HELP TOPICS

**Menu Option:** Help › Manual

**Purpose:** Open this manual set, the reference for HVE Studio, in your web browser.

**Description:** **Manual** opens the published HVE Studio manual
(manuals.edccorp.com/studio/) in your default browser. HVE Studio has no help
browser of its own; help in the program is also given in place: hover over a
control to see its tooltip (with **View › Show Guidance Text** off, the
longer explanations are in those tooltips, or behind a dim **(?)**), and turn
the option on to show them in the dialogs. If no browser can be started, the address
is copied to the clipboard and the Help menu says so, under the item.

**F1 — help on the window you are in.** Press **F1** with the pointer over a window (a
designer, the 3-D view, the Shader Editor, a dialog) and its page of this manual opens,
at the section about it where there is one. With the pointer over no window, F1 is about
the window that has the keyboard. A window with no page of its own opens the manual's
search for its title, and F1 over the menu bar opens the front page. F1 can be bound to
another key in **Options › Preferences › Keymap** (*Help on the window under the pointer*).

---

## USER MANUALS

**Menu Option:** Help › Manual

**Description:** There is no User Manuals submenu: the HVE Studio edition of the
HVE manuals — this User's Manual, the dialog reference and the program manuals
for each calculation method — is the one manual set that **Help › Manual** opens.
Start at [What is HVE Studio?](../../getting-started/01-what-is-hve-studio.md).

---

## TECH SUPPORT

!!! warning "Not in HVE Studio"
    HVE Studio's Help menu has no Tech Support item. Questions and
    problem reports about the preview go to EDC. When reporting a problem,
    include the case file, the steps that produce the problem, the version
    shown in Help › About HVE Studio..., and on Windows the program's log
    `hve-next.log` (and `hve-next.crash.txt`, if there is one; see
    [Installing and Running](../../getting-started/02-installing-and-running.md#log-and-crash-files)).

---

## ONLINE LICENSING

**Menu Option:** Help › License...

**Purpose:** Show this computer's license, and activate, refresh or release it.

**Description:** The **License** window opens with **This computer**: who the
license is for, the license number and whether it is for one computer per seat
or company-wide, the engines it covers, the date updates run through, and how
long it works without reaching the license server. When no license is active it
says why.

- **Activate.** Paste the EDC Software secret you received by email when you
  bought HVE (the same one EDC's Blender add-ons use) and press
  **Activate this computer**. **Computers on this license** lists the computers already
  activated. Activation sends the secret, the computer's name and three hashed
  hardware identifiers to EDC's license server; no raw hardware identifier
  leaves the computer.
- **This computer has no internet.** **Save activation request...** writes a
  request file (it holds no secret). On any computer with internet, open the
  offline page the window names, enter your secret and upload the request; it
  gives you a license file. **Import license file...** brings it in. An offline
  license works for a year.
- **Manage** (once activated): **Refresh now** (the program also refreshes the
  license on its own when it is due and the server can be reached), **Computers
  on this license**, and **Release this computer**, which frees its seat after
  asking you to confirm.
- **Replace.** If EDC has changed the key it signs licenses with (it does so
  only after a security incident), a license signed with the old key stops
  working once the program has seen the new one, and the window says so. The
  program replaces it on its own the next time it reaches the license server;
  **Refresh now** does it immediately. No new activation or seat is needed.

!!! note "HVE Studio"
    An installed release needs a license covering the program of the event you
    run; without one, **Run** is refused and the run status gives the reason.
    A copy that does not require a license (a preview folder or development
    build) says so in this window, and runs every engine. HVE's user ID code is
    not used; the EDC Software secret takes its place.

---

## CHECK FOR UPDATES

**Menu Option:** Help › Check for Updates

**Purpose:** Find a newer version of HVE Studio, and install a newer edition of
EDC's vehicle data.

**Description:** This item asks EDC whether a newer version of the program, or a
newer edition of EDC's vehicle data, is available to your license. EDC signs the
list of updates; a list that does not verify is ignored and the notice says so.

The program also checks by itself, in the background, a few seconds after it
starts: once a day by default, or every time it opens, or never (**Options ›
Preferences... › Updates**, *Check for updates when HVE Studio opens*). On the
once-a-day setting it still checks at the next start after a **new version is
installed**, and whenever your license covers EDC vehicle data that is **not
installed yet** -- so on a newly set-up computer the vehicle data is offered
without asking. **Activating a license** (or importing a license file) checks at
once. These checks show a notice only when there is something to install.

Anything you can act on -- a newer version, newer vehicle data, a download in
progress, an installer ready to run -- appears in one **HVE Studio Updates**
window in the middle of the screen. It waits until any open menu or dialog is
closed, and it does not take the keyboard from a field you are typing in. A run
in progress is never interrupted: the window appears after the run. Its close
button (X) hides everything in it for this session, like **Later**. Only the
result of a check you asked for from this menu that finds nothing new ("Checking
for updates...", then that you have the newest version) is a small note in the
bottom-right corner, with **OK**.

**A newer version of HVE Studio.** The window opens with the HVE Studio icon,
**New Version** and the version offered, the version you have and the date the new
one was released. Under *What's new* is that version's release notes, in a box of
its own that scrolls: what is new, what is fixed and what can change in your
results. The installer is saved in the folder shown as *Save in* (your Downloads
folder unless you chose another); **Change...** picks another folder. The choice
is remembered, and is also under **Options › Preferences... › Updates** (*Save
downloaded updates in*). If the folder you chose no longer exists, the window says
so and the Downloads folder is used.

**Download** (with the download's size) saves the installer for your computer's
platform in that folder. While it downloads, the button reads *Downloading...*,
and a thin bar under it shows the progress, with the percentage, how much has
arrived of how much, and the speed (for example *Download progress: 9% (51 MB /
544 MB, 4.9 MB/s)*). The installer is kept only if it matches EDC's signed list.
**Later** hides the window for this session; a download in progress carries on.
**Release notes on the web** opens the same notes in your browser.

When the installer is saved, the window asks to close HVE Studio and install it.
**Exit and Install** closes HVE Studio, exactly as **File › Exit** does (if the
case has unsaved changes you are asked about them first: **Save** saves and then
closes, **Discard** closes without saving, and **Cancel**, or canceling the Save
As browser of a case not yet saved, keeps HVE Studio open and installs nothing),
then starts the installer. **Later**
leaves the installer where it was saved, and **Show in Folder** opens that folder.
The new version installs beside the one you have, which stays installed and opens
your cases as before. On Linux the download is an archive rather than an
installer: the window offers **Show in Folder**, and you unpack it where you keep
programs.

A test version (an alpha or beta) is offered only to a copy that is itself a test
version, never to a release.

The versions offered are the ones released on or before the maintenance date of
your license. When the only newer version was released after it, the notice says
that version *requires a maintenance renewal*; the version you have keeps working.

**EDC vehicle data.** EDC's licensed vehicle data (`EDCVehicles.hvedb`, with its
meshes and wheel images inside it) is a separate download from the program,
installed once per computer in the EDC vehicle data folder (see
[Vehicle databases](../../getting-started/04-cases-and-files.md#vehicle-databases)).
When an update is available, the **HVE Studio Updates** window names the version, the version installed and the download size. **Install**
downloads it, with a progress bar, then checks and unpacks it; **Later** hides
the notice for this session. When it is done, the window says where it was
installed and how many vehicles the library now holds; **OK** closes it. If any
step fails, the notice says why and the vehicle data already installed is left
exactly as it was.

Updates come with an activated license (see
[ONLINE LICENSING](#online-licensing)); without one, the check says so. A check
asked for from this menu always reports its result, including that there is no
update.

<!-- NAV -->

---

← Previous: [Chapter 6B: Tools Menu](06b-tools-menu.md)  |  [Index](README.md)

<!-- /NAV -->
