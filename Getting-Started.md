# Getting Started

This walkthrough takes you from a fresh install to a finished, exported guide — about five minutes. It assumes shotAI is installed and you've granted its three permissions; if not, start with [[Installation]] and [[Permissions]].

## The home screen

When you open shotAI you land on the **home screen**. Below the brand banner is a **Start a project** area:

- A **name** field (optional — it defaults to a timestamp).
- A **Capture** button (starts recording).
- An **Empty project** button (creates a project with no steps — build it from images and text).
- A **capture mode** picker — **Screen · Auto · Window · Area** — with a **target picker** for choosing which monitor or window.

Below that is your **project list** (empty on first run), with **Projects** and **Archive** tabs.

## 1. Record a process

1. Type a **name** for the guide (e.g. *"Reset the label printer"*).
2. Pick a **capture mode** — start with **Screen** if you're not sure. (See [[Capturing Steps]] for what each mode does.)
3. Click **Capture**.

shotAI hides its own window and shows a small always-on-top floating **pill** with a live step count. Now just **do the task** — click through it normally in whatever app you're documenting.

- **Every click becomes a step**: shotAI captures the screen, the active window (app + title), the name of the button or field you clicked (read via the macOS Accessibility API), and a marker where you clicked. The pill's step count ticks up with each capture, and the pill flashes a green ring to confirm each grab.
- Need to capture something a click can't trigger normally — like an open menu or hover state that vanishes the moment you click away? Press **⇧⌘S** (Shift-Command-S) to grab the current screen on demand.

When you're done, click **■ Stop** on the pill. (Use **❚❚ Pause** to stop capturing temporarily, then **▶ Resume**; or the **✕** to discard the recording.)

## 2. Review and clean up the steps

shotAI opens the project in the **report view** — your steps as a scrollable list, each framed as its own card with its screenshot, a click marker, a caption, and an instruction.

You can:

- **Reorder, retitle, or delete** steps (they renumber automatically).
- **Insert between steps**: a text step, a **section heading** (a phase divider — not a numbered step), a **callout** (note / caution / warning), an image, **+ Capture** (record more steps from that spot), or **+ Screenshot** (a one-shot grab).
- Open a screenshot in the **image editor** to draw **arrows, boxes, and text**, adjust the **crop**, or **redact** (blur or solid box) anything sensitive.

See [[Editing and Annotating]] for the full editor.

> **Redaction is safe by design:** anything you blur, crop, or annotate is baked into a flattened image when you save, before it's ever exported or sent to Claude — the original pixels never leave your machine.

## 3. (Optional) Let Claude write the SOP

Once shotAI can reach Claude — by **signing in with your work account**, or with your own API key (see [[Generating SOPs with Claude]]) — click **Generate SOP**. shotAI shows you exactly which screenshots will be sent and an estimated cost first; you confirm. Claude then writes an overview and per-step instructions **in place**. Don't like it? **Revert AI edits** puts everything back.

No key? No problem — write the instructions yourself and still export.

## 4. Export or share

Click **Export** and choose a format:

- **HTML Document** — one self-contained file with images inlined; best for sharing, and it pastes cleanly into a knowledge-base article.
- **PDF** — rendered natively, reliable.
- **Markdown** — a self-contained `<name>/` folder holding the `.md` and its `images/`.
- **HTML for Word / Google Docs** — semantic HTML with a minimal Arial stylesheet: readable on its own, and it still pastes cleanly into Word or Google Docs for them to format.
- **shotAI Package (.zip)** — a package another shotAI user (Mac or Windows) can import and keep editing.

A **Save** dialog opens (pre-pointed at the project's **export/** folder — click **Save** to keep it there, or pick anywhere else for a Save-As); the finished export is then revealed in **Finder**. Every format keeps the report's per-step card layout, so the exported guide reads the same as what you see on screen. See [[Exporting and Sharing]].

## 5. Find it later

Back on the home screen, your project appears in the list with a **Draft** (amber) or **SOP ready** (green) chip. You can search, sort, group by date, select several at once for bulk actions, or **archive** old projects to save space. See [[Managing Projects]].

---

**Next:** dive into [[Capturing Steps]], or set up [[Generating SOPs with Claude]].
