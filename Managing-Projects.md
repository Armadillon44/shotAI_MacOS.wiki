# Managing Projects

The Home screen is your project workspace. This page covers finding, organizing, and
bulk-managing your guides. (Creating a new one is covered in [[Getting Started]].)

## The project list

Each project appears as a card with a selection **checkbox**, its **title**, a **status chip**,
and metadata (**step count · last-modified date**), plus an **Open** button and a **⋯** overflow
menu.

### Status chips

- **SOP ready** (green) — Claude has written the guide (it has an overview or AI-written steps).
- **Draft** (amber) — captured but no SOP generated yet.

### Per-project actions (⋯ menu)

- **Rename** — edit the title inline.
- **Reveal in Finder** — open the project folder.
- **Export →** — export this project to any format, or build a shareable package. See
  [[Exporting and Sharing]].
- **Archive** / **Restore** — see below.
- **Delete** — removes the project folder and its screenshots (confirmed first; can't be undone).

Right-click a card for these same actions, plus **Open** and **Select**.

## Search

The **search box** in the list header filters projects as you type. It matches both the
project **title** and the **text inside** the project — step captions, instructions, and the
SOP overview — so you can find a guide by something written in one of its steps, not just its
name. Search is scoped to the current tab (Projects or Archive), and the header shows a running
**"N of M"** count while it narrows the list. Press **⌘F** to jump to the box; clear it with the
**✕** button or by pressing **Esc**.

## Sorting and grouping

- **Sort** by **Name**, **Created**, or **Modified** (the default), with an
  **ascending/descending** toggle.
- When sorted by a **date** (Created or Modified), the list is **grouped by time span**:
  **This Week · Last Week · This Month · Last Month · Older**. Sorting by **Name** shows a flat
  list.

## Tabs: Projects vs Archive

Two tabs sit above the list, each with a count:

- **Projects** — your active guides.
- **Archive** — projects that have been archived (see below).

## Multi-select and bulk actions

Tick the **checkbox** on any card and a **bulk-action bar** appears with:

- **Select all** / **Clear** (or press **Esc** to clear).
- **Archive** (or **Restore**, in the Archive tab).
- **Export** — pick one format, then choose where they land: **each project's own
  `export/` folder** or **one folder you pick**. A progress indicator counts
  **"Exporting N of M…"** and Finder opens the destination when it's done.
- **Delete** — removes all selected projects (confirmed first).

## Archiving (save space without losing projects)

Archiving **compresses a project in place** — its screenshots and exports are packed into a
single `archive.zip` inside the project folder and the loose copies removed, so it takes far
less disk. The project **stays listed** (under the **Archive** tab) with its title, dates, and
step count intact.

- **Open an archived project** and shotAI **automatically restores it** first, then opens it —
  no manual unzip step.
- Archiving is **safe**: the `archive.zip` is fully written and verified **before** any original
  file is deleted.
- Archive or restore manually anytime via the **⋯** menu or the bulk bar. (Archiving is paused
  while a recording is in progress.)

### Auto-archive by age

**Settings → General → Auto-archive** archives projects you haven't opened or edited within a
chosen window, automatically at launch:

- **Never** (off) · **30 days** · **60 days** · **90 days** (default) · **180 days** ·
  **1 year**.

Manual archive and restore always work regardless of this setting.

## Giving one project its own look *(new in 1.4.0)*

A shared procedure shouldn't change appearance depending on who opens it. With a project open,
**View ▸ Brand** pins it:

| | |
|---|---|
| **App Default** | follow your own Appearance setting, and keep following it if you change it |
| **shotAI** | pin this project to the shotAI brand |
| **LFI** | pin this project to the LFI brand |

A project you create locally follows your app theme. Once you pin one, it stays pinned: the
brand is stored in the project, travels inside a shared `.zip` package, and round-trips with
the Windows app — so the exports reproduce identically on any machine.

**App Default is a real third choice, not a synonym for whichever brand you're using now.**
Picking it removes the pin so the project follows your preference from then on. Picking a brand
by name keeps it there even if you switch your own.

Pinning changes the **document**, not the application: the report and its exports follow the
pin, while the toolbar, Home and Settings stay on your own preference. A project you open
shouldn't repaint the whole app.

Projects that never pick a brand are untouched — nothing is written to the project file unless
you actually choose one.

---

## Importing a shared project

Use the **Import Package…** button on Home, or **File → Import shotAI Package…**, to bring in a
shared `.zip` package as a new project — packages round-trip between the Mac and Windows apps.
See [[Exporting and Sharing]].

## Where projects live

All projects are stored under the folder shown in **Settings → General → Projects folder**
(default: `~/shotAI Projects/`). You can change this location there. Each project is a
self-contained folder (a `project.json` manifest + screenshots + exports).

---

**Next:** [[Settings]].
