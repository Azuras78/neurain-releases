<div align="center">

# Neurain

**Think, plan, connect — three spaces in one desktop app.**

Everything stays on your machine, in an encrypted database.
No account. No server. No network requests.

macOS · Windows · Linux — available in English, French, German and Spanish.

### [⬇︎ Download the latest version](https://github.com/Azuras78/neurain-releases/releases/latest)

</div>

---

## Download

These links always point to the newest release — they never change.

| System | |
|---|---|
| **macOS** — Intel and Apple Silicon | [Neurain.dmg](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-macOS.dmg) |
| **Windows** — 64-bit | [Neurain-setup.exe](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Windows-x64-setup.exe) |
| **Linux** — universal | [Neurain.AppImage](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-x86_64.AppImage) |
| **Linux** — Debian, Ubuntu | [Neurain.deb](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-amd64.deb) |
| **Linux** — Fedora, RHEL | [Neurain.rpm](https://github.com/Azuras78/neurain-releases/releases/latest/download/Neurain-Linux-x86_64.rpm) |

Every version, with release notes: [all releases](https://github.com/Azuras78/neurain-releases/releases).

## First launch — read this first

**Your system will show a warning the first time. This is expected.**

Neurain is an independent app. It hasn't paid for Apple's notarisation or a
Windows code-signing certificate — both are annual fees. That's the only reason
for the warning. It appears once, never again.

**macOS** — Open the `.dmg`, drag Neurain into Applications. Then
**right-click the app → "Open"**, and confirm. A plain double-click will be
refused; right-click is how macOS lets you decide for yourself.

**Windows** — Run the `.exe`. If SmartScreen appears:
**"More info" → "Run anyway"**.

**Linux** — Make the AppImage executable, then run it:

```bash
chmod +x Neurain-Linux-x86_64.AppImage
./Neurain-Linux-x86_64.AppImage
```

Or install your distribution's package:

```bash
sudo dpkg -i Neurain-Linux-amd64.deb      # Debian, Ubuntu
sudo rpm -i Neurain-Linux-x86_64.rpm      # Fedora, RHEL
```

## Three spaces

**Think** — write. Markdown notes that format themselves as you type: `# ` for a
heading, `- ` for a list, `[] ` for a checkbox. Tags, pins, archive, trash,
full-text search.

Already have notes elsewhere? **Drop your `.md` files onto the window** — one
note per file, tags recognised on arrival.

**Plan** — organise. Week, today, list and done views; priorities, due dates,
recurrence, subtasks, reminders, a Pomodoro timer. Quick add understands what
you write: `call Lea tomorrow !p1` lands on the right day with the right
priority.

**Connect** — relate. A free canvas and mind maps: `Tab` creates a child,
`Enter` a sibling, each branch takes its own ink. Nine automatic layouts,
thirteen templates, and nodes that point at your real notes and real tasks.
Export to PDF or SVG.

## Your data

It never leaves your computer. No account, no server, no telemetry, and
**no network requests** — the app contains no HTTP client at all, and its
security policy forbids adding one, even by accident.

Storage is a **SQLCipher** database in `~/.neurain/`. The encryption key is
generated at random on your machine at first launch and kept in your system
keychain. It exists neither in the source code, nor in the binary, nor in the
file you just downloaded — so reading the source would give access to nothing.

If no keychain is available (Linux without an agent, a service session), the key
falls back to `~/.neurain/neurain.key`, readable only by your account. The app
**tells you which of the two** under Settings → Database. It doesn't claim to be
better protected than it is.

What this protects: a database copied to a USB stick, read from another session
on the computer, or recovered from a backup.
What it does not protect — and no local app can: the unlocked session of the
person using it.

A backup runs automatically at every start, into `~/.neurain/NeurainBackups/`,
and only when something has changed. The last fifteen are kept.

## What Neurain does not do

Saying this up front saves you a download.

- **No mobile app**, and none planned.
- **No sync between machines.** That's the direct consequence of "nothing leaves
  your computer".
- **No collaboration** — Neurain is a personal tool, with no sharing or comments.
- **No AI features.** There aren't any, and adding them would mean a server.

## What it costs

Nothing, today. No end date is announced.

If future versions ever become paid, it will be a **one-time purchase**, never a
subscription — and it will take nothing away from what you already have. A copy
obtained for free keeps working indefinitely, with no key and no connection.
Nothing in the software watches a date.

## Something wrong?

[Open an issue](https://github.com/Azuras78/neurain-releases/issues) — tell us
your system and what you were doing.

Windows and Linux reports are especially welcome: development happens on macOS,
so those two builds have had far fewer eyes on them. If something looks off,
it probably is — please say so.

---

This repository holds the downloadable packages and their instructions, nothing
else. Neurain's source code is not public. See [LICENSE](LICENSE).
