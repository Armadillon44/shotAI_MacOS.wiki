# FAQ

**Do I need an Anthropic API key to use shotAI?**
No. Capturing, editing, redaction, and every export work with **no key**. A key is only needed
for the optional Generate SOP feature ([[Generating SOPs with Claude]]), and it's
bring-your-own (billed to you).

**Does shotAI send my screenshots anywhere?**
Only when *you* click **Generate SOP** (and only the redaction-baked screenshots, after a
review + cost estimate you approve). That request goes only to Anthropic (`api.anthropic.com`).
Nothing else is uploaded; there's no telemetry. See [[Editing and Annotating]] for how
redaction is baked in.

**Is my redaction actually safe?**
Yes — blurs are baked into a flattened copy of the image before anything is exported or sent,
and the export/send path is fail-closed (it refuses a step with an unbaked redaction).
Auto-redact suggestions come from on-device Vision OCR, so nothing leaves your Mac to find
them. Treat the blur as permanent for sharing, and always eyeball the result.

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
