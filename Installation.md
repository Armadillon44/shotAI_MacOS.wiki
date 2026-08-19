# Installation

shotAI ships as a `.dmg` you drag to your Applications folder — no installer. The build isn't notarized yet, so macOS Gatekeeper blocks it the first time; this page walks you through getting past that.

> **Requirements:** macOS 14 (Sonoma) or later, on an Apple Silicon Mac.

## 1. Download

1. Go to the [**Releases** page](https://github.com/Armadillon44/shotAI_MacOS/releases).
2. Under the latest release, download the disk image asset named:

   ```
   shotAI-<version>.dmg
   ```

   (for example, `shotAI-1.2.0.dmg`).

## 2. Install

1. Double-click the downloaded `.dmg` to open it.
2. In the window that appears, drag **shotAI.app** onto the **Applications** folder shortcut.
3. Eject the disk image (click the ⏏ next to it in Finder), then launch shotAI from your Applications folder, Launchpad, or Spotlight.

### "shotAI can't be opened" (Gatekeeper)

shotAI is **ad-hoc signed but not yet notarized**, so macOS Gatekeeper blocks it the first time you open it — a dialog warns that macOS *can't verify shotAI is free of malware* (or that it's from an unidentified developer). This is expected for a not-yet-notarized app — it is **not** a virus warning.

Use **either** of these once per install:

**Option A — Open Anyway (no Terminal)**

1. In your Applications folder, double-click **shotAI**. When the warning appears, click **Done** to dismiss it.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the **Security** section. You'll see *"shotAI was blocked to protect your Mac."* Click **Open Anyway**.
4. Confirm, and authenticate with Touch ID or your password.

shotAI launches, and you won't be asked again.

**Option B — Terminal (one command)**

Strip the quarantine flag, then open the app normally:

```sh
xattr -dr com.apple.quarantine /Applications/shotAI.app
```

> A signed and notarized build that opens with no warnings is on the roadmap.

## 3. Where things go

| What | Location |
|---|---|
| **The app** | `/Applications/shotAI.app` |
| **Your projects** | `~/shotAI Projects/` by default — **configurable** in Settings → General |
| **Your API key** (if set) | The macOS **login Keychain** — never written to a file, never shown back |

Your **projects are stored separately from the app**, so updating or uninstalling shotAI never deletes your work.

## Updating

### shotAI tells you when there's a new version

A few seconds after launch, once a day, shotAI checks whether a newer release exists. If there is one, a small **Update to …** notice appears in the Home header. Click it to see the release notes and the download size.

- **Download** opens the release page in your browser. You install it yourself, exactly as below.
- **Later** hides the notice until the next launch. **Skip This Version** stops it mentioning that particular version again (undo it with **Show Skipped Version** in **Settings → General**).
- To switch the check off entirely, turn off **Check for updates automatically** in **Settings → General**. With it off, shotAI makes no update-related network request at all. You can still use **Check Now** or **shotAI ▸ Check for Updates…** whenever you like.

**shotAI never downloads or installs an update on its own.** That's deliberate: an app-downloaded file skips the macOS security check a browser download gets, and self-installing would reset your permissions every single time (see below). Both change once shotAI is notarized.

### Installing the update

Download the newer `shotAI-<version>.dmg`, open it, and drag the new **shotAI.app** onto **Applications**, choosing **Replace** when Finder asks. Your projects and settings are preserved.

### ⚠️ Expect to re-grant permissions after updating

macOS ties each permission to an app's **code signature**, not its name. These builds aren't notarized yet, so **macOS treats every update as a brand-new app and switches Screen Recording, Accessibility and Input Monitoring back off.** It does this silently — nothing warns you, and recording simply stops working.

shotAI detects this. The first time you launch an updated copy, it opens the permissions screen and explains what macOS did and which permissions were reset, so you're not left guessing. Turn them back on and relaunch.

You may also see **two "shotAI" entries** in each System Settings pane. The older one no longer does anything — select it and click the **–** button to remove it.

This stops happening once shotAI ships signed and notarized. See [[Permissions]] for the full walkthrough.

## Uninstalling

Drag **shotAI.app** from Applications to the Trash. This removes the app only; your projects folder is left untouched. To remove your projects too, delete the projects folder shown in **Settings → General**. If you set an API key, you can also delete its entry from **Keychain Access**.

---

## Building from source (developers)

shotAI is a native **Swift / SwiftUI** app — no Electron, and **zero third-party dependencies**.

**Prerequisites**
- **macOS 14 (Sonoma) or later**, Apple Silicon
- **Xcode 26** (Swift 6.3)
- Git

**Steps**

```sh
git clone https://github.com/Armadillon44/shotAI_MacOS.git
cd shotAI_MacOS
```

Open `shotAI.xcodeproj` in Xcode and build/run the **shotAI** scheme, or build from the command line:

```sh
xcodebuild -project shotAI.xcodeproj -scheme shotAI -configuration Debug build
```

The SwiftPM packages (`ShotModel`, `CaptureKit`, `EditorKit`, `ExportKit`, `SOPKit`) resolve automatically.

**Build a distributable DMG**

```sh
./Scripts/dist.sh     # → build/dist/shotAI-<version>.dmg (signed, notarized, stapled)
```

This needs a Developer ID certificate plus an Apple notarization credential — see [`docs/DISTRIBUTION.md`](https://github.com/Armadillon44/shotAI_MacOS/blob/main/docs/DISTRIBUTION.md) for the one-time setup. (`./Scripts/dist.sh pkg` builds a signed `.pkg` for MDM instead.)

Other useful commands: the per-package test suites, e.g. `swift test --package-path Packages/ShotModel` (and `CaptureKit`, `ExportKit`).

---

**Next:** [[Permissions]] — grant the three macOS permissions shotAI needs before your first capture.
