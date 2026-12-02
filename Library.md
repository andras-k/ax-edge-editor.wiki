**Library** has two tabs: **Programs** (rearrange the unit's 320 slots, keep setlists on the PC) and **Tones** (your 256 user tones and where they are used).

## Programs

The screen has two lists side by side:

- **Left – UNIT**: the AX-Edge's slots P001–P320, each with its name and the tones its parts play (coloured by part).
- **Right – a second library**: a **library on the PC** (an `.axlib` file) or a **backup**. Pick one in the column on the far left (*LIBRARIES ON THE PC* / *BACKUPS (READ ONLY)*).

### Plan first, write later

Dragging never changes the unit by itself. Every move goes into a **plan**: the unit list shows what each slot *will* hold, and where it comes from (`← P012`, *from PC · Koncert · 8*). The line at the bottom says how many slots change.

- **Undo all** throws the plan away.
- **Write to the unit…** opens the confirmation (see below). Only then is anything written.

### Drag and drop

A bubble next to the pointer always says what the drop will do. The rules:

| Where you drop | In the unit list | In a PC library |
|---|---|---|
| **Between two rows** | **Insert** – the program goes there and the following slots shift down by one, up to the first empty (*INIT*) slot. If there is no empty slot, the last program drops out (it is still backed up before writing). | Insert at that position. |
| **On a row** | **Replace** that slot; within the unit, **swap** the two programs. | Replace that entry with a copy. |
| **Hold Ctrl** while dropping | Copy instead of move (within the unit). | – |
| **Esc** | Cancel the drag. | |

Moving a program within the unit **shifts** the slots in between, like moving a song in a playlist. Keyboard alternative: select a slot and press **Alt+↑ / Alt+↓** (macOS: **⌥↑ / ⌥↓**); all keys are listed in [[Keyboard shortcuts|Keyboard-shortcuts]].

A **backup** on the right is read only: you can drag programs *from* it into the unit (to bring back an old version), not into it.

### Writing the plan

**Write to the unit…** shows a list of every slot that changes, with **NOW** and **AFTER WRITING**, and an estimate of how long it takes (over Bluetooth about 7 s per slot). Then:

1. Each changing slot is **read and saved as a safety copy** (see [[Backups]]).
2. Only slots whose content really changes are written, and each one is **read back and verified**.

The line *overwritten without a copy* warns about programs that leave the unit in this plan – e.g. the last slot pushed out by an insert. They are not lost: their safety copy is kept, but they won't be anywhere in the unit.

Tick **Save the whole unit as a library first** to keep the complete state before the change in one file (takes minutes over Bluetooth).

If writing stops halfway (e.g. the connection drops), the slots written so far stay written and the safety copies of all affected slots are kept.

### Programs and their user tones

A program refers to user tones only **by slot number** (T001–T256), not by content. That's why a program in a PC library carries copies of the user tones it uses. When you write such a program back, the editor first reads those tone slots on the unit and warns if they differ:

- *T017 …: the unit holds an edited version* – same name, different sound.
- *T017: the unit holds "X", the library expects "Y"* – a different tone is in that slot.

The program will then sound different from when it was saved. Writing programs never writes tones – fix the tone slot in the [[Tone editor|Tone-editor]] (or in Zenology) if you need the original sound.

### Libraries on the PC (`.axlib`)

A PC library is an ordered list of programs of any length – a setlist, a set of variations, or the whole unit. It is stored as one `.axlib` file in `Documents\AX Edge Editor\Libraries` (macOS: `~/Documents/AX Edge Editor/Libraries`), together with the user tones its programs use.

- **+ New empty library** – then drag programs from the unit into it.
- Changes in a PC library (adding, removing ×, reordering) are **saved to its file right away** – no "write" step.
- Click the library name to rename it.
- **Import .axlib file…** / **Export…** – copy a library from / to anywhere, e.g. to share it or keep it in the cloud.
- **Save the whole unit as a library…** – one file with all 320 programs and the user tones they use. Quicker to use than a full backup for rearranging, but it does not contain the system settings or unused tones.

### Typical uses

- **Prepare a setlist:** create a new library, drag the songs' programs into it in concert order, then drag the whole list into the unit at P001 and write.
- **Make room:** move rarely used programs into a PC library, then remove them from the unit by dropping other programs on top.
- **Bring back an old version:** open a backup on the right and drag the program onto its slot.

## Tones

A list of the 256 user tones: slot, name, category and **USED IN** (which programs play it). Filters: **All**, **Unused**, **Duplicate names**, **Empty (INIT)**; search by name.

Click a tone to see **USED IN PROGRAMS** with the parts that play it; **Open in the editor** jumps to that program. **Edit tone** opens the [[Tone editor|Tone-editor]] for the tone.

Before you overwrite a user tone on the unit (e.g. when importing from Zenology), check here which programs will change their sound.

> The library is read from a cache at startup and refreshed from the unit in the background (watch the status bar until *Library up to date*). A program you open is always read fresh.

Next: **[[Backups]]** · Back to **[[Program editor|Program-editor]]**
