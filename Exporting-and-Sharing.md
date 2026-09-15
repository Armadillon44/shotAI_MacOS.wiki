# Exporting and Sharing

shotAI exports your finished guide to several formats, and can produce a shareable package another shotAI user — on Mac or Windows — can import and keep editing.

## Exporting a single project

Open the project and click **Export** in the report toolbar, then pick a format:

| Format | File | Best for |
|---|---|---|
| **HTML Document** | `.html` | One self-contained file (images embedded) — easiest to share, open anywhere, or paste into a knowledge base. |
| **PDF** | `.pdf` | Print-ready, fixed layout — rendered natively, so it's reliable. |
| **Markdown** | a `<name>/` folder (`.md` + `images/`) | Wikis, repos, docs-as-code. |
| **HTML for Word / Google Docs** | `.html` | Readable on its own (minimal Arial styling) and pastes cleanly into Word or Google Docs. |

There's no native Word (`.docx`) or PowerPoint (`.pptx`) export on macOS. To land your guide in Word or Google Docs, choose **HTML for Word / Google Docs** and paste the result in — it's semantic HTML with a minimal Arial stylesheet, so it reads well opened on its own and still pastes cleanly.

Every format lays each step out the way you see it in the report — a numbered rail, the screenshot, and its instructions in a step card, with tinted **Note / Caution / Warning** callouts. **Section headings** carry through as phase dividers (un-numbered), aligned with the step column. A capture narrower than the column is **centered** so every step reads at a uniform width. The HTML and PDF exports carry those step cards directly; Markdown separates each step with a rule so the structure survives there too.

**HTML for Word / Google Docs** sizes its screenshots to match the styled HTML export, so images come in at the right size when you paste them into Word or Docs rather than at full native resolution.

### Document size

Every export honors the project's **document size** (65–125%, set with the slider in the report toolbar — see [[Editing and Annotating]]). The report and the exports render at the *same* width, so the guide you send matches the one you were looking at.

**PDF is the exception:** it scales down but not up. Its page width is fixed, so there's nothing above 100% for it to grow into — a project set to 125% exports a PDF at 100%.

Because the size lives in the project rather than in your settings, it also travels inside a `.zip` package and round-trips with the Windows app.

### Pasting into a knowledge base

The **HTML Document** export is built to survive a copy-paste into a knowledge-base article (tested against Freshservice). Open it in a browser, select all, copy, and paste into the article editor.

Two things make that work, both automatic:

- **Screenshots are resampled to the size they're displayed at and encoded as AVIF**, so a long SOP stays small. A real 9-step guide comes to roughly 0.17 MB instead of 1.4 MB. That matters because KB editors quietly drop images once a pasted document gets too large.
- **Each step carries its own column width**, so the layout keeps the document's proportions instead of stretching across the full width of the editor.

If you're pasting into **Word or Google Docs** instead, use **HTML for Word / Google Docs** — it stays on PNG, because Word can't display AVIF.

### Choosing where to save

Each export opens a **Save** dialog pre-pointed at the project's own **`export/`** folder with a suggested filename — so you decide per export:

- Click **Save** to drop it in that default `export/` folder (re-exporting the same format there creates a new, numbered file rather than overwriting).
- Or navigate anywhere else to **Save As** — your Desktop, a shared drive, wherever you like.

shotAI reveals the result in **Finder** when it's done.

**Markdown** always lands as a single self-contained **`<name>/` folder** holding `<name>.md` and its `images/` subfolder — wherever you save it, so the destination stays tidy (one item, not two loose ones) and the folder can be moved or zipped as a unit. In the default `export/` folder, re-exporting creates a new numbered folder (`<name> (1)`) rather than overwriting; when you Save As over an existing export folder, shotAI asks before replacing it. This matches the Windows app.

### The document footer

Every exported document is footed with **"Created on \<date\>"**. If you set **Your name** in **Settings → Appearance** and enable **"Include my name in exported documents"**, it reads **"Created on \<date\> by \<your name\>"** instead.

### Redaction & exports

Exports always use the **redaction-baked** copy of each screenshot. If a step has an unbaked redaction or crop, shotAI refuses to export it rather than risk leaking the original — re-open that step and **Save** to bake it. See [[Editing and Annotating]].

## What the exports look like *(new in 1.4.0)*

Every styled export renders in the **brand** you're using — HTML, PDF and HTML for Word alike.
Set it in **Settings ▸ Appearance ▸ Brand**, or pin one project to its own brand with
**View ▸ Brand** (see [[Managing Projects]]).

Two things worth knowing:

- **Exports are always light.** A dark-background document is unreadable printed and ruinous on
  toner, so a document takes the brand's light colours whatever appearance the app is in. An
  export is not a screenshot of the window.
- **The brand typeface is named, never embedded.** A recipient who has the font sees it;
  everyone else falls back to a close match. Embedding it would consume most of the size budget
  a knowledge-base article allows, and the images would silently drop. The **PDF** is the
  exception: it embeds what it draws with, so it carries the typeface everywhere.

---

## Bulk export (several projects at once)

On the Home screen you can select multiple projects and export them together — see [[Managing Projects]]. You pick one format, then choose where everything lands: **each project's own `export/` folder**, or **one folder you pick** (a Save dialog lets you choose or create it). A progress indicator counts **"Exporting N of M…"** as it works, and shotAI opens the destination in **Finder** when it's done.

## Shareable packages (round-trip)

A **package** is a `.zip` that bundles a whole project so **someone else with shotAI can import it and keep editing** — unlike the document exports above, which are final output. Packages round-trip between the Mac and Windows apps.

### Export a package

From the report toolbar's **Export** menu (or **File → Export**), open **shotAI Package (.zip)** and choose how screenshots are included:

- **Safe (default, safest):** each screenshot is collapsed to its redaction-baked render, and annotations/crops are cleared. Originals **never leave your machine**; redactions are permanent in the shared copy.
- **Full (opt-in):** ships the original screenshots plus baked renders so the recipient can fully re-edit — which means **redactions are recoverable**. Only use this with people you trust with the raw captures. shotAI warns you before choosing it.

### Import a package

Two ways:

- Home screen → **Import Package…**.
- Menu bar → **File → Import shotAI Package…**.

The imported package becomes a **new project** (with a fresh identity, so it never collides with the sender's). shotAI validates the package as untrusted input on the way in.

---

**Next:** [[Managing Projects]].
