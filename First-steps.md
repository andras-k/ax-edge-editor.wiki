## 1. Back up the unit first

Open **Backups** in the sidebar and click **Back up the unit**. It saves all 320 programs, 256 user tones and the system settings (over Bluetooth about 11 minutes, over USB much less). It's worth doing once before you start changing things.

Backups are saved to `Documents\AX Edge Editor\Backups` (macOS: `~/Documents/AX Edge Editor/Backups`). From the same screen you can restore any program from any backup into any slot – see **[[Backups]]**.

## 2. Open and edit a program

Pick a program in **Library → Programs** and open it, or go to **Program**. The program screen has tabs:

- **Parts & zones** – the five parts, their tones, keyboard and velocity zones (drag them with the mouse)
- **Controllers** – what the ribbon, mod bar, knob, pedal and buttons do for each part
- **Effects** – MFX 1–4, IFX, Chorus, Reverb
- **EQ** – 3-band EQ per part
- **Arpeggio** and **Vocoder**

Every tab is described in detail in **[[Program editor|Program-editor]]**.

## 3. Hear your edits – Live

Turn on **Live** in the top bar. The unit switches to the program and every change is sent to its temporary memory right away, so you hear it while playing. Nothing is stored yet.

## 4. Save or revert

The top bar shows how many unsaved changes you have.

- **Save to P…** writes the program back to its slot. The editor first backs up the slot's current contents, then writes and reads it back to verify. (To keep the original, copy the program to a free slot in the Library first and edit the copy.)
- **Revert** throws your changes away.

If you switch to another program or close the window with unsaved changes, the editor asks: **Save**, **Discard** or **Stay**.

## 5. Rearrange programs (setlists)

**Library → Programs** shows the unit's slots next to a second list – a library on the PC (`.axlib` files in `Documents\AX Edge Editor\Libraries`) or a backup.

- Drag programs between the lists and within the unit. Dropping **between** rows inserts; dropping **onto** a row replaces (or swaps within the unit). Hold **Ctrl** to copy. **Alt+↑/↓** moves the selected slot.
- Nothing changes on the unit until you click **Write to the unit**. The confirmation lists every slot that will change; each one is backed up and verified.

**Library → Tones** lists your user tones and which programs use them, with filters for unused and duplicate tones.

More – drop rules, setlists, PC libraries and why tones can differ: **[[Library]]**.

## 6. System settings

**System** holds the instrument's own settings (tuning, velocity, controller functions, MIDI, Master EQ/Comp, system effects). Changes are sent with **Write to the unit…**; the current system settings are backed up first. Details: **[[System settings|System-settings]]**.

## Language

The language button in the sidebar switches between English and Czech.

## Where your data lives

| What | Windows | macOS |
|---|---|---|
| Full backups | `Documents\AX Edge Editor\Backups` | `~/Documents/AX Edge Editor/Backups` |
| PC libraries (`.axlib`) | `Documents\AX Edge Editor\Libraries` | `~/Documents/AX Edge Editor/Libraries` |
| Safety copies of overwritten slots | `%LOCALAPPDATA%\AxEdgeEditor\slot-backups` | `~/Library/Application Support/AxEdgeEditor/slot-backups` |
| Logs | `%LOCALAPPDATA%\AxEdgeEditor\logs` | `~/Library/Application Support/AxEdgeEditor/logs` |
| Settings | `%APPDATA%\AxEdgeEditor\settings.json` | `~/Library/Application Support/AxEdgeEditor/settings.json` |

Tip: paste `%LOCALAPPDATA%\AxEdgeEditor` into the Explorer address bar; on a Mac use Finder → *Go → Go to Folder…* (⇧⌘G).
