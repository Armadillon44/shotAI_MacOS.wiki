# Permissions

shotAI records your screen and your clicks to build a step guide, so macOS asks for your permission first. These grants are handled entirely by macOS in **System Settings > Privacy & Security** — shotAI can only request them, never flip them for you — and everything they enable stays on your Mac.

## The three permissions

shotAI uses three macOS permissions. Only the first is essential; the other two make your steps better or act as a fallback.

| Permission | What it's for | Do you need it? |
| --- | --- | --- |
| **Screen Recording** | Captures the screenshot for each step and reads the active window's title. | **Required** — without it, shotAI can't record. |
| **Accessibility** | Reads the name of the button, menu, or field you clicked, so each step gets an accurate caption. | **Recommended** — capture still works without it, but steps won't be labeled with the control name. |
| **Input Monitoring** | Detects your clicks while a recording is running. | **Usually automatic** — grant it only if clicks aren't being detected while recording. |

While shotAI is capturing, macOS shows a purple indicator in the menu bar. That's macOS telling you the screen is being read — it's expected, and it goes away when you stop.

## The first-run wizard

The first time you open shotAI, a **Permissions for recording** panel walks you through each one. It shows live status for all three permissions and updates on its own as you make changes — no need to reopen it.

For any permission that isn't granted yet, you get two buttons:

- **Request…** — asks macOS to show its consent prompt for that permission.
- **Open Settings** — jumps straight to the exact Privacy & Security pane.

Screen Recording is the one the wizard waits on. Once it's granted you can click **Done**; you can also **Continue anyway** and grant later. Because Screen Recording usually only takes effect after a restart, the wizard includes a **Relaunch shotAI** button.

## Granting a permission in System Settings

If you'd rather do it by hand, or the app isn't showing in the list yet:

1. Open the **Apple menu > System Settings**, then click **Privacy & Security** in the sidebar.
2. Choose the permission you need: **Screen Recording**, **Accessibility**, or **Input Monitoring**.
3. Find **shotAI** in the list and turn its toggle on. If shotAI isn't listed, use the wizard's **Request…** button (or just start a capture) so macOS adds it, then come back and enable it.
4. If macOS asks, enter your login password or use Touch ID to confirm the change.

## Relaunch after granting

macOS often doesn't apply a new grant until the app restarts — this is true for **Screen Recording** and **Input Monitoring**. Accessibility usually takes effect right away. If you granted a permission and shotAI still won't record, quit and reopen it, or use the **Relaunch shotAI** button in the wizard or in Settings.

## Re-checking anytime

You don't need the wizard to check your status. Open **Settings > Permissions** (the shotAI menu > Settings…, or **Cmd+,**) for the same live-updating list, plus a **Relaunch shotAI** button. It reflects changes you make in System Settings within a second, so you can keep both windows open and watch a toggle turn green.

## Fixing a stuck permission

Occasionally a grant gets into a confused state — the toggle looks on but shotAI still can't record. The fix is to reset that permission for shotAI and grant it fresh. In **Terminal**, run the line for the affected permission:

```
tccutil reset ScreenCapture com.armadillon44.shotai
tccutil reset Accessibility com.armadillon44.shotai
tccutil reset ListenEvent com.armadillon44.shotai
```

(`ListenEvent` is macOS's internal name for Input Monitoring.) Then relaunch shotAI and grant the permission again from the wizard or System Settings.

## Everything stays on your Mac

These permissions let shotAI see your screen and your clicks **locally**, only to assemble your step guide — nothing is uploaded and there's no telemetry. Screenshots leave your Mac only if you explicitly approve a [[Generating SOPs with Claude]] request. Capturing, editing, redacting, and exporting all work with no network access at all.

**Next:** [[Getting Started]]
