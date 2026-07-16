# Capturing Steps

Capturing is how shotAI turns a task you perform into a sequence of documented steps.

## What gets captured on each click

While recording, **every left-click** you make (in any app) creates a **step** containing:

- A **screenshot** at the moment of the click — with your **cursor hidden** and shotAI's own windows left out, so shots stay clean.
- The **active window** (app + title), used for context and captions.
- The **name of the UI element** you clicked — e.g. *"Save"* button — read via the macOS **Accessibility API** (AXUIElement), so captions are meaningful without OCR.
- The **click location**, drawn as a marker on the screenshot.

Right-click context menus are handled specially: the menu **selection** is captured as its own step so the open menu is visible. Rapid **double-clicks** are collapsed into a single step.

## Capture modes

Pick a mode before you start recording. They appear on Home in this order:

| Mode | What it captures |
|---|---|
| **Screen** | The whole display the click happened on. Simplest and most reliable — start here. |
| **Auto** | shotAI decides per click, best-effort — usually the app window under your click. A small *"⚠ Auto is best-effort"* note appears; use one of the others when you want predictable framing. |
| **Window** | A specific window you pick, cropped to that window. |
| **Area** | A fixed rectangle you drag out once; every step is cropped to that region. |

For **Screen** with multiple displays you'll pick which display; for **Window** you'll pick the target window from a list; for **Area** you drag the rectangle out a single time.

## The recording pill

When recording starts, shotAI **hides its own window** (so it never appears in your screenshots) and shows a small, always-on-top floating **pill** that never steals focus from the app you're recording. The pill shows a live **step count** — *"Capturing · 3"* — next to a green dot that pulses while capturing. Beneath it sits a persistent hint — *"Click anything to capture a step · ⇧⌘S"* — because the interaction is otherwise taught only in the main window, which is hidden while you record. It has:

- **Pause / Resume** — temporarily stop capturing, then pick up where you left off. While paused the pill turns amber, the hint reads *"Paused — press Resume to keep capturing"*, and the count shows *"Paused · N"*.
- **■ Stop** — finish and open the project.
- **✕ (discard)** — throw this session's steps away.

Each captured step ticks the **step count** up and flashes a **green ring** around the pill so you know it registered — the pill is your only feedback while the app is hidden. If a capture fails, a red **Error** badge appears on the pill (hover it for the full message; click to dismiss) — so a long recording never fails silently.

> shotAI ignores clicks on its **own** windows (the pill and any shotAI UI), so operating the pill never creates junk steps.

## Manual capture: ⇧⌘S

Press **⇧⌘S** (Shift-Command-S) at any time during recording to capture **on demand, without clicking** — it grabs what's on screen right now, with no click marker. Use this for anything a normal click-capture can't see:

- Menus, the menu bar, Spotlight, or Notification Center — anything that closes the moment you click elsewhere.
- Hover states and tooltips.
- A "final result" screen you want to include.

## Adding more steps later

You don't have to get everything in one pass. Open a project, hover between two steps (or below the last step) to reveal the insert control, and choose **+ Capture** to record more steps from that point — pick a mode, click through your task, and the new steps splice in order (use the zone below the last step to append). See [[Editing and Annotating]].

## Capture quality

**Settings → Capture → Screenshot quality** controls how much captures are downscaled. Lower = smaller files and cheaper AI, with softer text; higher = sharper and larger. A built-in readability floor keeps small captures legible. The setting applies to **new** captures only. See [[Settings]].

## Recording shotAI itself (demo mode)

By default the app window is hidden during capture. If you're **presenting shotAI live**, turn on **Settings → Capture → "Keep the shotAI window visible during capture"** so the window stays on screen. (It will then appear in the screenshots it takes, so leave it off for clean SOPs.)

---

## Tips & gotchas

- **Nothing is captured while paused** — watch the pill for the amber *"Paused · N"*.
- **For transient UI, use ⇧⌘S.** Menus, hover states, and tooltips vanish the instant you click elsewhere — grab them with the hotkey instead of a click.
- **Auto is best-effort.** For predictable framing, choose Screen, Window, or Area.

---

**Next:** [[Editing and Annotating]] — polish the captured steps.
