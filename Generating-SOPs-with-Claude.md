# Generating SOPs with Claude

shotAI can hand your captured screenshots and captions to **Claude** (Anthropic) and get back a polished Standard Operating Procedure — an overview, a refined caption and instruction for each step, and optional **section dividers** that group the procedure into phases (un-numbered — they don't become extra numbered steps) — applied **in place** to your steps.

This feature is **optional**. Capture, editing, redaction, and export all work without it.

## 1. Get access to Claude

There are two ways, and shotAI uses whichever is available on your Mac. Open **Settings → AI**
(the **shotAI** menu → **Settings…**, or **Cmd+,**) and turn on **Enable AI SOP generation**.

### Sign in with your work account

If your organization has set this up, an **Account** section appears at the top of
**Settings → AI**. Click **Sign In**, authenticate in the browser window that opens, and
you're done. There is **no API key** to obtain, paste, or pay for.

shotAI receives a short-lived token that renews itself in the background and expires on its
own. Only a renewal token is kept, in your macOS Keychain; nothing long-lived is stored, and
nothing is written to a file.

You stay signed in across restarts. **Sign Out** ends it, and **Check Again** re-checks your
access after IT changes something.

> **"This account doesn't have access to shotAI's AI features yet"**
>
> Your sign-in **worked** — that message is not a login failure. It means your account hasn't
> been granted access to the AI features, which only an administrator can do. Ask IT to enable
> shotAI for your account, then click **Check Again**. Signing out and back in will not change
> it, and neither will retrying.

### Use your own API key

The path for anyone whose organization hasn't set up sign-in. In **Settings → AI**, expand
**Advanced** and paste your key (it looks like `sk-ant-…`) into the **Anthropic API key**
field, then click **Save**.

Where do keys come from?

- Your **organization may provide** one — paste the key you're given.
- Otherwise create your own at
  [console.anthropic.com/settings/keys](https://console.anthropic.com/settings/keys). Usage is
  billed to that key.

The key is stored in your **macOS login Keychain** — never written to a file, never shown back,
and never logged. Click **Test key** to confirm it works, or **Clear key** to remove it.

Prefer not to save it in-app? Set the **`ANTHROPIC_API_KEY`** environment variable instead.
When shotAI reads the key from there, the status shows *Set via ANTHROPIC_API_KEY* and there's
no **Clear key** button — you manage the variable yourself.

> The key lives under **Advanced** because signing in is the normal route where it's available,
> not because keys are going away. It's deliberately kept reachable so it can be used when
> sign-in itself is the thing that's broken. **If you have both, the signed-in session is used.**

## 2. Tune the output (optional)

In **Settings → AI**:

- **Model** — Claude **Sonnet 5** (the current default, and the only model offered).
- **Tone** — **Professional** (default), **Friendly**, **Concise**, or **Detailed**.
- **Effort** — **Low**, **Medium** (default), or **High**. Higher = more thorough, slower, and pricier.
- **Custom instructions** (optional) — house style, systems to reference, terms to avoid, etc. (up to 2,000 characters).

## 3. Generate

In an open project, find the **AI SOP** panel at the top of the report and click **Generate SOP**.

1. shotAI flattens your steps (baking in any redactions and crops) and shows a **confirmation**: exactly what will be sent — the redaction-baked screenshots plus their text — with the input-token count and an **estimated cost** for this one generation.
2. Click **Generate** to proceed, or **Cancel**.
3. Claude writes the overview and per-step text; shotAI applies it to your steps in place, renumbering as needed.

Once you've generated, the button reads **Regenerate**.

**Generate SOP** stays disabled until AI is on, a valid key is present, and the project has at least one screenshot step.

## 4. Revert if needed

Not happy with the result? Click **Revert AI edits** to restore the project as it was before generation. shotAI keeps a pre-generation snapshot, so revert stays available — even after a **Regenerate**, it restores your original pre-AI text, title, and overview. Any steps you added by hand after generating are left exactly where you put them.

## What is (and isn't) sent

- **Sent:** the **redaction-baked** screenshots you're generating from, plus their captions and window/element metadata — only when you click **Generate** in the confirmation.
- **Not sent:** raw (un-baked) screenshots, anything you redacted or cropped out, and any step the **fail-closed** gate can't confirm is baked (it's refused rather than risk sending raw pixels). Nothing else on your machine is transmitted.
- The request goes **only to Anthropic** — the endpoint is pinned to `api.anthropic.com` — and is billed to your key.

## Costs

You pay Anthropic directly for the tokens each generation uses. shotAI shows an **estimate before sending** so there are no surprises. Lower **Effort** and lower **Screenshot quality** (**Settings → Capture**) reduce cost.

---

**Next:** [[Exporting and Sharing]].
