The editor keeps two kinds of backups: **full backups** of the whole unit, which you start yourself, and **safety copies** of single slots, which it makes automatically before it overwrites anything. Both are on the **Backups** screen.

## Full backup

**Back up the unit** reads everything: all 320 programs, all 256 user tones and the system settings. Over Bluetooth it takes about 11 minutes, over USB much less. Editing waits while it runs; **Cancel** stops it and removes the unfinished folder.

Make one before your first big change, and then from time to time – e.g. before a gig or before importing new tones.

Each backup is a folder in `Documents\AX Edge Editor\Backups` (macOS: `~/Documents/AX Edge Editor/Backups`) named by date and time:

```
AX-Edge 2026-12-01 183000/
  system.syx
  programs/P001 Name.syx … P320 Name.syx
  tones/T0001 Name.syx … T0256 Name.syx
  manifest.json
```

The `.syx` files are standard SysEx files, so other MIDI tools can read them too. **Open folder** shows the folder; the list shows when each backup was made, how many programs and tones it holds, and whether any blocks failed to read.

The newest full backup is also what the editor uses when the unit isn't connected – as the offline library and as the memory of the **Virtual AX-Edge** (see [[Connecting]]).

## Safety copies of slots

Whenever the editor overwrites a program slot – **Save** in the program editor, **Write to the unit…** in the [[Library]], or a restore – or a user tone (**Save** in the [[Tone editor|Tone-editor]], file `T012 Name … .syx`), it first reads the slot's current content and stores it as a safety copy (e.g. `P012 Name 2026-12-01 183000.syx`). You don't have to do anything for it. The status bar and the message after saving name the file.

Safety copies are stored in `%LOCALAPPDATA%\AxEdgeEditor\slot-backups` (macOS: `~/Library/Application Support/AxEdgeEditor/slot-backups`). Writing the **system settings** saves the previous settings there too (`System 2026-12-01 183000.syx`).

In the list on the left they appear together as **Safety copies of slots**.

## Restoring a program

1. Pick a full backup or **Safety copies of slots** on the left.
2. Find the program on the **Programs** tab (use **Search…**).
3. Choose **Restore into slot** – it can be the original slot or any other one.
4. Click **Restore to P…** and confirm with **Write**.

The target slot is itself backed up first, and the written program is read back and verified. So a restore can always be undone the same way.

> Restoring brings back the **program**, not the user tones it plays. If a tone slot has changed since then, the program will sound different – see [[Library#programs-and-their-user-tones|Programs and their user tones]].

You can also drag programs from a backup into the unit in **Library → Programs** – handy when you want to restore several at once.

## Restoring a user tone

The **Tones** tab next to **Programs** lists the user tones of the selected backup: all 256 of a full backup, or the safety copies taken before the [[Tone editor|Tone-editor]] saved a tone (the tab opens by itself when there are only tone copies). Restoring works like for a program: pick the tone, choose **Restore into slot** (T001–T256, the original slot or any other) and click **Restore to T…**, then **Write**. The tone slot is backed up first and read back after writing.

> A restored tone changes the sound of **every program that uses it** – check **USED IN** in [[Library]] → Tones first. If that tone is open in a tone editor window, close it without saving, or its **Save** would overwrite the restored tone.

## What isn't restored from here (yet)

- **System settings** can't be restored from this screen yet. The files are complete, though, so nothing is lost.

### Backups made by older versions

Older versions of the editor didn't read the vocoder carrier's effect (**Carrier MFX**). Backups, safety copies and library files made by them don't contain it. When you restore or write such a program, the slot keeps the carrier MFX it already has; everything else is restored. New backups contain it.

Next: **[[System settings|System-settings]]** · Problems? **[[Troubleshooting]]**
