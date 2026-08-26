# FAQ

**The screenshots are too small (or too large). Can I change that?**
Yes — **document size**, the slider in the report toolbar, scales the whole guide from 65% to
125%. Drag it, type a percentage, or nudge it with the ↑ / ↓ arrows. It's saved per project,
so a dense procedure can run larger without affecting anything else, and it applies to the
report and every export alike. See [[Editing and Annotating]].

Don't confuse it with the **+ / −** zoom on an individual step — that only changes how you're
viewing that one image and never affects an export.

**My exported HTML looks a different size from the report. Why?**
It shouldn't, as of **1.3.0** — the report and every export now render at exactly the same
width at every document size. Earlier versions drew the report slightly wider than the export,
and the gap grew the larger you set the document. If you still see a difference, re-export:
an export file made by an older version keeps the width it had when it was written.

**PDF is the deliberate exception** — it scales down but not up, because the page width is
fixed. A project at 125% exports a PDF at 100%.

**Do I need an Anthropic API key to use shotAI?**
No. Capturing, editing, redaction, and every export work with **no key at all**.

A credential is only needed for the optional Generate SOP feature
([[Generating SOPs with Claude]]), and there are two ways to get one. If your organization has
set up **single sign-on**, you just sign in with your work account — nothing to obtain and
nothing to pay personally. Otherwise it's bring-your-own-key, billed to you.

**I signed in but shotAI says I don't have access. Did my login fail?**
No — your sign-in worked. Access to the AI features is granted separately by an administrator,
so this needs IT rather than another attempt. Retrying, signing out and back in, or changing
your password will all leave it the same. Ask IT to enable shotAI for your account, then click
**Check Again** in **Settings → AI → Account**.

**Where is my sign-in stored, and what happens if I don't use shotAI for a while?**
Only a renewal token is kept, in your macOS Keychain. The working tokens live in memory and
last minutes. You stay signed in across restarts; after a long gap, a password change, or a new
security policy, shotAI may ask you to sign in again. That's normal.

**Does shotAI send my screenshots anywhere?**
Only when *you* click **Generate SOP** (and only the redaction-baked screenshots, after a
review + cost estimate you approve). That request goes only to Anthropic (`api.anthropic.com`).
No screenshot or project data is ever uploaded otherwise, and there's no telemetry. See
[[Editing and Annotating]] for how redaction is baked in.

**Does shotAI make any other network requests?**
One, and you can turn it off: **once a day it asks GitHub whether a newer version exists**, so
it can show you an update notice. It sends nothing but your IP address and a `shotAI/<version>`
user-agent — no account, no cookies, no project data, no identifier. It never downloads or
installs anything; the Download button opens the release page in your browser. Switch it off in
**Settings → General → Check for updates automatically**, and shotAI makes no such request at
all. Managed Macs can have it disabled centrally by IT.

**Why does capture stop working after I update shotAI?**
Because macOS ties each permission to an app's code signature rather than its name. These builds
aren't notarized yet, so macOS treats every update as a brand-new app and switches Screen
Recording, Accessibility and Input Monitoring back off — silently. shotAI now notices and
explains this on the first launch after an update, and walks you through turning them back on.
You may also find a leftover duplicate "shotAI" row in System Settings; the old one is dead and
can be removed with the **–** button. A notarized build will end this. See [[Installation]].

**Is my redaction actually safe?**
Yes — blurs are baked into a flattened copy of the image before anything is exported or sent,
and the export/send path is fail-closed (it refuses a step with an unbaked redaction).
Treat the blur as permanent for sharing, and always eyeball the result.

**What does it cost?**
shotAI is free. Claude SOP generation costs whatever Anthropic charges for the tokens each
run uses; shotAI shows an estimate before sending. Lower **effort** and **screenshot quality**
reduce cost.

**Which platforms are supported?**
This is the native **macOS** app: **macOS 14 (Sonoma) or later** on **Apple Silicon**. A
**Windows** version exists too, and projects and shareable packages round-trip between the two.

**What permissions does shotAI need, and why?**
Three, all under **System Settings → Privacy & Security**: **Screen Recording** (to capture
the screen), **Accessibility** (to read the clicked control), and **Input Monitoring** (to
detect clicks while recording). A first-run wizard walks you through each with deep links;
after granting one you often need to **relaunch** shotAI. Re-check status anytime in
**Settings → Permissions**. See [[Permissions]].

**Why is the app "unsigned," and how do I open it?**
The current release is ad-hoc signed and **not notarized yet**, so macOS Gatekeeper blocks it
on first launch. Get past it once: try to open it, dismiss the warning, then **System Settings →
Privacy & Security → Open Anyway** — or run `xattr -dr com.apple.quarantine /Applications/shotAI.app`
in Terminal and open the app. A signed + notarized build that opens with no warning is on the
roadmap. See [[Installation]].

**Will uninstalling delete my guides?**
No. Your projects live in a separate folder (**Settings → General → Projects folder**) that
dragging shotAI to the Trash doesn't touch.

**Can someone else edit a guide I made?**
Yes — export a **shareable package** (`.zip`); another shotAI user on **Mac or Windows**
imports it and keeps editing. See [[Exporting and Sharing]].

**Can I change where projects are stored?**
Yes — **Settings → General → Projects folder → Change…**.

**Is there dark mode?**
Yes — **Settings → Appearance → Theme** (System / Light / Dark). **System** follows macOS and
updates live.
