# Troubleshooting

Common issues on macOS and how to fix them.

## "shotAI can't be opened" on first launch

The current release is ad-hoc signed and not yet notarized, so macOS Gatekeeper blocks it the
first time. Two ways past it:

- **Open Anyway:** double-click shotAI, dismiss the warning, then go to **System Settings →
  Privacy & Security**, scroll to the message that shotAI was blocked, and click **Open
  Anyway**. Confirm once more and it launches.
- **Terminal:** run `xattr -dr com.apple.quarantine /Applications/shotAI.app`, then open the
  app normally.

You only do this once. A signed + notarized build that opens with no warning is on the
roadmap. See [[Installation]].

## Capture stopped working right after I updated shotAI

This is expected, and it isn't a fault in the app. macOS ties each permission to an app's
**code signature**, not its name. shotAI isn't notarized yet, so **macOS treats every update as
a brand-new app and switches Screen Recording, Accessibility and Input Monitoring back off** —
with no warning. Recording then captures nothing.

shotAI detects this: the first launch after an update opens the permissions screen and says
which permissions were reset. Turn them back on and relaunch.

If you dismissed that screen, reopen it from **Settings → Permissions**, re-grant the three
permissions, and click **Relaunch shotAI**.

While you're in System Settings you may see **two "shotAI" rows** in the same pane. The older
one is orphaned and does nothing — select it and click **–** to remove it, so only the working
entry remains.

This stops once shotAI ships signed and notarized.

## A permission won't take effect

shotAI needs three macOS permissions — **Screen Recording**, **Accessibility**, and **Input
Monitoring** — all under **System Settings → Privacy & Security**. If capture isn't working
after you granted one:

- **Relaunch shotAI.** Most grants only apply after a restart. **Settings → Permissions**
  shows live status for all three and has a **Relaunch shotAI** button.
- **Confirm the toggle is actually on** in System Settings (not just present in the list). The
  first-run wizard deep-links you to the correct pane for each one.
- **Still stuck? Reset the grant**, then grant again. In Terminal:

| Permission | Reset command |
| --- | --- |
| Screen Recording | `tccutil reset ScreenCapture com.armadillon44.shotai` |
| Accessibility | `tccutil reset Accessibility com.armadillon44.shotai` |
| Input Monitoring | `tccutil reset ListenEvent com.armadillon44.shotai` |

Then relaunch shotAI and re-grant. See [[Permissions]].

## Nothing was captured / some clicks didn't become steps

- **Watch for the green ring flash on the pill** — it confirms each step was captured. No
  flash means the click didn't become a step; the causes below are the usual reasons.
- **Screen Recording isn't granted** — no permission, no screenshots. Check **Settings →
  Permissions**.
- Make sure you weren't **paused** (the pill shows Pause/Resume).
- **Clicks on shotAI's own windows** (the pill, the report) are ignored on purpose.
- Very **rapid double-clicks** are intentionally collapsed into a single step.
- For a transient surface a click can't be read from (an open menu, a hover state), press
  **⇧⌘S** to grab the current screen as its own step.

See [[Capturing Steps]].

## My API key won't save

- **Keychain unavailable** — shotAI stores the key in the macOS login Keychain. If it can't be
  reached, set the `ANTHROPIC_API_KEY` environment variable instead.
- **A saved key can't be read** — use **Clear key**, then paste and **Save** again.
- Use **Test key** to confirm the key reaches Anthropic.

See [[Generating SOPs with Claude]].

## I signed in, but shotAI says I don't have access

Your sign-in **worked**. This is not a login problem, and nothing you can do in shotAI will
change it — retrying, signing out and back in, or resetting your password will all leave it the
same.

Access to the AI features is granted separately by an administrator. Ask IT to enable shotAI
for your account, then use **Check Again** in **Settings → AI → Account**.

## Sign-in says my session needs renewing

Click **Sign In** again in **Settings → AI → Account**. This happens normally after a password
change, when a security policy requires you to re-authenticate, or after a long period of not
using shotAI. It is not a sign that anything is broken.

## "Generate SOP" is disabled

Check, in order:

- **Settings → AI → Enable AI SOP generation** is **on**.
- A valid **API key** is saved (the status line confirms it) — **Test key** to be sure.
- The project has at least **one screenshot** step.

## "SOP generation failed"

Fixed in **1.4.1**. If you are on 1.4.0 or earlier, generation could fail in two ways:

- **"Claude returned an incomplete SOP"** — the guide came back with no step instructions.
- **Only an Overview appeared**, with the steps untouched and no error at all. This one is
  worse, because it looks like it worked.

Both are fixed. If you see either on **1.4.1 or later**, that is worth reporting — the app now
writes the reason to the log, and the two causes need different fixes, so please attach it via
**Help ▸ Export shotAI Logs…**.

An Overview being *absent* is not a failure. Claude is now told to leave it out rather than
write a filler one, so a project with nothing worth summarising comes back without it.

## Export refused a step

shotAI **refuses to export — or send to Claude — a step whose redaction or crop hasn't been
baked** into the flattened image. This is a safety feature so a raw screenshot can never leak.
Re-open that step in the editor and **Save** to bake it, then export again.

**1.4.1 made this stricter**, so a project that used to export may now refuse. If an annotation
cannot be read — one written by a newer version, or an edited project file — shotAI now treats
it as possibly a redaction rather than assuming it is not. Re-opening the step and saving fixes
it, the same as any other unbaked redaction. Erring this way is deliberate: the alternative is
sending out a screenshot that was supposed to be covered up.

PDF is rendered natively on macOS (CoreText / Core Graphics), so it has no headless-rendering
problem; if a specific format ever misbehaves, try **HTML** or **Markdown**. See
[[Exporting and Sharing]].

## Where are my projects and logs?

- **Projects:** the folder shown in **Settings → General** (default `~/shotAI Projects/`).
  **Reveal in Finder** from there, or from any project's ⋯ menu.
- **Logs:** **Help → Export shotAI Logs…** writes a recent log to `~/Library/Logs/shotAI/` and
  reveals it in Finder — attach that when you report a problem.
- **Settings** live in macOS UserDefaults; the **API key** lives in the Keychain, never in a
  file.

---

Still stuck? Open an issue on the
[repository](https://github.com/Armadillon44/shotAI_MacOS) with your macOS version, the shotAI
version (**shotAI → About shotAI**, or **Settings → General**), an exported log, and what you
were doing.

**Next:** [[FAQ]]
