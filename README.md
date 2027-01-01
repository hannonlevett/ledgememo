# LedgeMemo · 边笺

**Paper-textured notes that live at the edge of your Windows screen.**

LedgeMemo is a small, quiet sticky-note app for instant capture on Windows. When you need to jot down a link, the key points of a call, or a quick to-do, you should not have to go back to the desktop and create a text file. LedgeMemo keeps a note collapsed into a slim strip at the screen edge; hover or press a hotkey and it is there, ready to type.

> **Beta status:** LedgeMemo is currently in beta (release candidate RC4). This repository hosts downloads, release notes and beta feedback. The source code is not public.

![LedgeMemo demo — capture, tuck to the edge, hover to preview](assets/LedgeMemo-Demo.gif)

| Capture with a reminder | Tucked at the edge | Paper & appearance |
|---|---|---|
| ![A note with an inline reminder](assets/LedgeMemo-Screenshot-01.png) | ![Notes collapsed into edge preview strips](assets/LedgeMemo-Screenshot-02.png) | ![Appearance settings with six paper presets](assets/LedgeMemo-Screenshot-03.png) |

## What it does

- **Edge strip** — drag a note to the screen edge and it collapses into a low-key preview strip; hover to peek.
- **Instant hotkeys** — `Ctrl+Alt+Space` recalls the most recent note, `Ctrl+Alt+N` creates a new one, `Ctrl+Alt+V` captures clipboard text into a note.
- **Inline reminders** — type `@` on the last line and pick a time, e.g. `@in 30 minutes` / `@30分钟后`.
- **Paper textures** — six quiet paper presets with a warm handwriting-style font. No loud colors, no clutter.
- **Local only** — no account, notes are stored locally on your PC. Please note they are stored as plain text during the beta, so don't keep passwords or secrets in them.
- **Lightweight** — portable build, no installer, Windows 10 (2004+) and Windows 11, x64.

## Beta download

The current beta, RC4, is published on the [Releases](../../releases/tag/v1.0.0-rc.4-beta) page of this repository, with a SHA-256 checksum file for verification.

The beta build is **unsigned**, so Windows SmartScreen will show an "unknown publisher" prompt. Choose **More info → Run anyway** if you are comfortable, after verifying the checksum.

## Join the beta

We are looking for a small number of Windows users to test three things:

1. **Trigger speed and false triggers** — does the edge strip appear when you want it, and only then?
2. **Preview strip privacy** — does the collapsed strip reveal too much, or block anything?
3. **Reminder parsing** — does `@` ever misread a code, phone number or amount as a time?

The ask: about 10 minutes of guided tasks on day one, three days of real use, and a five-minute feedback form at the end. See the [beta test guide](docs/beta-test-guide.md).

Feedback goes to [Issues](../../issues) — there are templates for beta feedback and bug reports. Testers who complete the beta receive the premium version free at Microsoft Store launch via a promo code.
