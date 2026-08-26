# shotAI for macOS — Wiki

**shotAI** is a local-first SOP (Standard Operating Procedure) builder for macOS. You
record a process on screen; shotAI captures a screenshot and the clicked UI element for
each step, then turns them into an editable, annotated step-by-step guide. Optionally,
**Claude** rewrites the captured steps into a polished SOP — overview, per-step
instructions, and callouts.

It's a native **Swift/SwiftUI** app, and projects round-trip with the
[Windows version](https://github.com/Armadillon44/shotAI). Everything is stored and
processed **on your Mac**. Your projects are never uploaded: the only time your content
leaves your computer is when you ask Claude to write the SOP, and that request goes only
to Anthropic. (shotAI also asks GitHub once a day whether a newer version exists — that
sends no data about you or your projects, and you can switch it off in **Settings**.)

---

## New here? Start with these

1. **[[Installation]]** — download the DMG and move shotAI to Applications.
2. **[[Permissions]]** — grant Screen Recording, Accessibility, and Input Monitoring (macOS requires these to capture).
3. **[[Getting Started]]** — record and export your first guide, start to finish.

## Using shotAI

- **[[Capturing Steps]]** — capture modes, what gets recorded, the ⇧⌘S manual-capture hotkey, and tips for tricky surfaces.
- **[[Editing and Annotating]]** — insert steps (text, image, +Capture, +Screenshot), callouts, arrows, boxes, text, cropping, **document size**, and **redacting** sensitive info.
- **[[Generating SOPs with Claude]]** — sign in (or add an API key) and have Claude write the guide.
- **[[Exporting and Sharing]]** — HTML, PDF, Markdown, HTML for Word/Docs, and shareable packages.
- **[[Managing Projects]]** — the home screen: **search**, sort, group, multi-select, and archive.

## Reference

- **[[Settings]]** — every setting and option, tab by tab.
- **[[Troubleshooting]]** — Gatekeeper, permissions, sign-in, the API key, and more.
- **[[FAQ]]**

---

## How it works, in one picture

```
 Record  ──►  Review & annotate  ──►  Generate SOP (optional)  ──►  Export / Share
 click through   edit steps, draw       Claude writes the guide      HTML · PDF · Markdown
 your process    arrows, redact         from your screenshots        Word-paste · package
```

Each click you make while recording becomes a **step**: a screenshot, the window you were
in, the name of the thing you clicked, and a marker showing where. You then clean up the
steps, optionally let Claude write the instructions, and export.

## At a glance

| | |
|---|---|
| **Platform** | macOS 14.0 (Sonoma) or later · Apple Silicon |
| **Cost** | Free. Claude SOP generation runs either on your organization's account (sign in with your work account — nothing to pay personally) or on **your own** Anthropic API key, billed per use. Everything else works without either. |
| **Privacy** | Local-first. No telemetry. Screenshots never leave your Mac except in an SOP-generation request you approve. |
| **Latest release** | See the [Releases page](https://github.com/Armadillon44/shotAI_MacOS/releases). |
