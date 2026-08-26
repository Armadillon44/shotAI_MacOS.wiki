# Editing and Annotating

After you capture, the project opens in the **report view** — your steps as a scrollable list, each framed as its own card. This page covers editing the steps themselves and the per-screenshot **image editor**, including **redaction**.

## The report view

Each captured step shows its screenshot with a **click marker**, a **caption**, and an **instruction** — shot steps have a caption and an instruction only; there's no separate per-step note field. From here you can:

- **Rename the guide** — the project title in the report header is editable in place; click it and type. (Leaving it blank snaps back to the previous title.)
- **Edit text inline** — click a caption or instruction and type. **Reorder** steps by dragging the grip on the left rail, or use **Move up** / **Move down** in a step's **⋯** ("Step actions") menu.
- **Delete** a step from its **⋯** menu, and **zoom and pan** a step's image right in the report with the floating controls — drag to pan, use the **+ / −** buttons to zoom (this is just for viewing; it doesn't change the exported image).
- **Set the document size** — scale the whole guide between 65% and 125% with the toolbar slider (see below). Unlike per-step zoom, this *does* change what you export.
- **Merge** a step into the next one from the **⋯** menu — handy when a right-click opened a menu and the following step captured the selection. shotAI even suggests it when it spots that pattern.
- **Add content between steps** using the hover **＋** ("Insert a step here"):
  - a **Text block**, a **Section heading** (a phase divider — see below), or an **Image…** (insert a PNG or JPEG as a step),
  - a **callout** — **Note**, **Caution**, or **Warning**,
  - **Capture steps…** — record more steps starting at that spot: pick a capture mode, click through the steps as usual, and they're spliced into the report in order (see [[Capturing Steps]]),
  - a one-shot **Screenshot** inserted with **no click** — **Capture the screen…**, **Capture a window…**, or **Capture area…** (shotAI hides its own windows for the grab).

  New steps renumber automatically.
- **Edit the overview** — the SOP's lead-in paragraph. Write your own or edit the one Claude generates (see [[Generating SOPs with Claude]]).
- **Open a screenshot in the image editor** — click **Edit** next to a caption to annotate, crop, or redact.

### Document size

Screenshots in a step card render at a fixed width. That width is right for most captures,
but a dense screen full of small text comes out cramped, and a narrow dialog leaves the
space around it empty.

**Document size** — the slider in the report toolbar — scales the whole guide between **65%
and 125%**, in 5% steps. Three ways to set it:

- **Drag the slider.** The report re-renders as you drag and the size is saved when you let go.
- **Type a percentage** in the box beside it, then press **Return**. Values are snapped to
  the nearest 5% (type `83` and you get 85%) and clamped to the 65–125% range. **Escape**
  abandons what you typed. The box takes 2 or 3 digits; select or delete the value first,
  the same as any text field.
- **Nudge it** with the **↑ / ↓** arrow buttons, or the ↑ / ↓ keys while the box has focus.
  These apply immediately.

The size is **per project**, not a global preference — a procedure that needs the extra room
keeps it, and everything else stays at 100%. It's stored in the project itself, so it travels
with a `.zip` package and round-trips with the Windows app.

The report and **every export use the same width**, so what you see on screen is what you
send. The one exception is **PDF**, which scales down but not up: its page width is fixed, so
there's nothing above 100% to grow into.

Only the document width scales — text size and card chrome stay put, which is what keeps a
scaled-up guide readable rather than merely bigger.

### Callouts

A **callout** is a highlighted box for something that isn't a numbered step — a **note**, **caution**, or **warning**. Callouts render **un-numbered** (they're annotations, not steps) and carry through to every export. To convert an existing text step, open its **⋯** menu: **Convert to callout** → Note / Caution / Warning, or **Convert to plain text**. Because callouts aren't counted, converting renumbers the remaining steps automatically — in the report and every export.

### Section dividers

A **section** marks where a procedure shifts to a new phase — a bold heading (with an optional line of description) shown as a divider rather than a colored box, and **not** a numbered step, so it doesn't consume a step number. Insert one from the hover **＋** menu (**Section heading**) or convert an existing text step from its **⋯** menu (**Convert to section**); convert it back with **Convert to plain text**. Like callouts, a section is un-numbered, so the remaining steps renumber automatically. Sections carry through to every export as a heading. Claude also adds sections on its own to group a long procedure into phases (see [[Generating SOPs with Claude]]).

## The image editor

Click **Edit** on a step to open its screenshot. The tools, on a vertical rail down the left:

| Tool | What it does |
| --- | --- |
| **Select** | Pick, move, resize, or delete an existing annotation. |
| **Box** | Outline a region. |
| **Arrow** | Point at what matters. |
| **Redact** | Hide a sensitive region — as a blur or a solid box (see below). |
| **Step Number** | Drop a numbered badge on the image. |
| **Marker** | Emphasize where to click — the captured click marker is itself editable or removable. |
| **Text** | Type directly on the image. |
| **Crop** | Trim the screenshot to the relevant area. |

Set **color** and **size** for the active tool in the edit bar. A canvas **Zoom** control at the base of the tool rail scales only the view — it doesn't change the exported image. When you **Save**, shotAI writes a **flattened** copy of the image with your annotations, redactions, and crop **baked in** — that flattened copy is what the report, every export, and any Claude request use.

Reopen a step later and your crop, annotations, and redactions are preserved for further editing.

## Redaction (hiding sensitive information)

Redaction is a first-class, **safe-by-design** feature.

### How to redact

1. Click **Edit** to open the screenshot.
2. Choose **Redact** and draw over each sensitive region (names, emails, tokens, account numbers, etc.). Pick **Blur** or **Black box** for the style in the edit bar.
3. **Save** the step.

### Why it's safe

- Redactions are **baked into the flattened image** the moment you save. The report, every export, and any Claude request use that baked copy — **the original pixels never leave your Mac**.
- The export/send path is **fail-closed**: if a step has a redaction (or crop) that hasn't been baked yet, shotAI **refuses** to export or send that step rather than risk emitting the raw screenshot. If an export ever reports a refused step, re-open it and **Save** to bake it (see [[Exporting and Sharing]]).

> Redaction is baked into the flattened image as permanent pixels. Treat it like a permanent black bar for sharing — always confirm the redacted copy looks right before you distribute it.

---

**Next:** [[Generating SOPs with Claude]] or [[Exporting and Sharing]].
