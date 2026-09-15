# Settings

Open Settings from the **shotAI** menu (**shotAI → Settings…**) or press **⌘,**. Settings are
grouped into tabs: **General · AI · Capture · Appearance · Permissions**. **Every change is
saved immediately** — there's no separate Save button (except for the API key, which has its
own Save).

---

## General

- **shotAI for macOS** — the app name and installed **version** (useful when reporting an issue).
- **Updates** — shotAI checks **once a day**, a few seconds after launch, whether a newer
  release exists, and shows a small notice on the Home screen if so. The status line here says
  whether you're up to date and when it last looked.
  - **Check Now** — check immediately instead of waiting for the daily check. Works even if the
    automatic check is switched off.
  - **Check for updates automatically** — turn the daily check off. With it off, shotAI makes
    **no** update-related network request at all.
  - **Show Skipped Version** — appears if you used **Skip This Version** on a notice; brings it back.
  - shotAI **never downloads or installs an update itself.** **Download** opens the release page
    in your browser. See [[Installation]] for why, and for what to expect after updating.
  - The check sends only your IP address and a `shotAI/<version>` user-agent — no account, no
    cookies, no project data. If your Mac is managed, your IT team can switch this off for
    everyone with a configuration profile, and the toggle is replaced with a note saying so.
- **Projects folder** — where shotAI stores every project (screenshots, `project.json`,
  exports). Shown as a path with **Change…** and **Reveal in Finder**. Default:
  `~/shotAI Projects/`. Changing it re-lists projects from the new location; existing projects
  aren't moved.
- **Auto-archive** — automatically archive projects you haven't opened or edited within the
  chosen window: **Never · 30 days · 60 days · 90 days** (default) **· 180 days · 1 year**. On
  launch, stale projects are compressed in place to save disk while staying listed under the
  **Archive** tab; opening one restores it automatically. Manual archive/restore always works
  regardless of this setting. See [[Managing Projects]].

---

## AI

Controls Claude SOP generation. See [[Generating SOPs with Claude]] for the full workflow.

- **Enable AI SOP generation** *(toggle)* — master on/off. When **off**, no Claude features
  appear anywhere and nothing ever leaves your machine. When on, the controls below become
  active.
- **Account** *(only when your organization has configured single sign-on)* — **Sign In**
  authenticates you with your work account; no API key is involved. Once signed in this shows
  **Signed in as …**, plus **Check Again** and **Sign Out**. If it says *this account doesn't
  have access to shotAI's AI features yet*, your **sign-in succeeded** and an administrator
  needs to grant your account access — see [[Generating SOPs with Claude]].
- **Advanced ▸ Anthropic API key** — a write-only password field with **Save**. Once a key is stored, a
  **Status** line tells you whether it's **Saved in Keychain** or **Set via
  `ANTHROPIC_API_KEY`** (the environment variable), and **Test key** and **Clear key** buttons
  appear (Clear is hidden for a key coming from the environment). The key is stored in your
  **macOS login Keychain** — never written to a file, never shown back to you, and sent only to
  `api.anthropic.com`. You can create a key at the Anthropic console. It sits under
  **Advanced** because signing in is the normal route where that's available; it stays
  reachable so it can be used when sign-in itself is broken. **If both are present, the
  signed-in session is used.**
- **Model** — the Claude model used. Default **Sonnet 5**.
- **Tone** — **Professional** (default) **· Friendly · Concise · Detailed**. Each has a
  one-line description of the writing style.
- **Effort** — **Low · Medium** (default) **· High**. Higher effort = more thorough output, but
  slower and pricier.
- **Custom instructions** *(optional)* — free text passed to Claude (house style, systems to
  reference, jargon to avoid, required permissions to note, etc.). Character-limited.

---

## Capture

Controls how screenshots are taken while recording. See [[Capturing Steps]].

- **Screenshot quality** *(slider)* — how much captures are downscaled, from **Smaller** to
  **Sharper**, shown as a percentage. Lower = smaller files and cheaper AI but softer text;
  higher = sharper and larger. A readability floor keeps small captures legible to Claude.
  **Applies to new captures only** — existing screenshots keep the quality they were captured
  at.
- **Keep the shotAI window visible during capture** *(toggle, default off)* — demo /
  screen-share mode. Normally shotAI hides its window while recording so it never appears in the
  screenshots. Turn this on to keep the window visible when presenting shotAI live. (With it on,
  shotAI *will* appear in the shots it takes — leave it off for clean SOPs.) shotAI still
  ignores clicks on its own windows either way.

---

## Appearance

Two **independent** settings. A brand is not a light/dark setting: each brand has its own light
*and* dark palette, so changing one never disturbs the other.

- **Theme** — **System** (default) **· Light · Dark**.
  - **System** follows your macOS light/dark setting and updates live when the OS switches.
  - **Light** / **Dark** force that theme regardless of the OS.
- **Brand** — **shotAI** (default) **· LFI**. *(new in 1.4.0)*
  - **shotAI** is the app's own violet identity.
  - **LFI** is the LaCrosse Footwear corporate look: charcoal and rust, tighter corners, and
    Archivo as the typeface.
  - The brand applies to the app, the report **and every export** — HTML, PDF and HTML for
    Word — so a guide you send out looks like the guide you wrote. Corner rounding and the
    typeface are part of it, not just colour.
  - This is *your* preference. A single project can override it — see
    [[Managing Projects]] — and a project that pins a brand keeps it on any machine.
- **Your name** *(text)* + **Include my name in exported documents** *(toggle, default off)* —
  set a display name to credit yourself on exports. When the toggle is on, exported documents
  read **"Created on \<date\> by \<your name\>"** instead of just **"Created on \<date\>"**. You
  must enter a name for the toggle to be usable. See [[Exporting and Sharing]].

---

## Permissions

This tab is unique to macOS: it shows the live status of the three system permissions shotAI
needs, each with a deep link straight to the right pane in **System Settings → Privacy &
Security**.

- **Screen Recording** — to capture a screenshot of each step.
- **Accessibility** — to read the name of the clicked control.
- **Input Monitoring** — to detect your clicks while recording.

After granting a permission you often must relaunch shotAI for it to take effect — use the
**Relaunch shotAI** button here. For the full walkthrough (including the first-run wizard), see
[[Permissions]].

---

## Where settings are stored

App settings live in **macOS UserDefaults** (your per-user preferences). The **API key** is
stored separately in the **macOS login Keychain** — not in UserDefaults, never in a file, and
never shown back to you. Deleting the app doesn't touch your **projects** folder.

---

**Related:** [[Generating SOPs with Claude]] · [[Capturing Steps]] · [[Permissions]] ·
[[Managing Projects]] · [[Troubleshooting]]
