The **Program** screen edits one program: its parts and zones, controllers, effects, EQ, arpeggio and vocoder. This page goes through it tab by tab.

## How a program is built

A program on the AX-Edge has **four parts**. Each part plays one **tone** – one of your 256 user tones, a built-in preset or a tone of an installed expansion (EXZ) – over its own key range and velocity range, with its own level, pan, tuning and effect sends. A **fifth part** is the vocoder's **carrier** (see [Vocoder](#vocoder)).

Parts have the same colour everywhere in the app (part cards, zone bars, the effects diagram, the controller matrix, the library), so you can follow one part across tabs.

## The top bar

| Control | What it does |
|---|---|
| **‹ ›** | Previous / next program. |
| Program name | Click to rename. Max. 16 characters, no accents (the unit can't show them). |
| **BPM** | The program's tempo – used by the arpeggio and tempo-synced effects. |
| **Live** | Sends every edit to the unit right away so you hear it (see below). |
| **A/B** | With **Live** on: switches between hearing your edits and the saved version (see below). |
| *Unsaved · n changes* | How many settings differ from what's stored in the slot. Click it for the list of changes (see below). |
| **Revert** | Throws all unsaved edits away. |
| **Save to P…** | Writes the program back to its own slot (the button shows the slot number). |

You can also open a program from **MY PROGRAMS** in the sidebar or from **Library → Programs**.

**↶ / ↷** next to **Revert** undo and redo the last edits. Undo, redo, saving and switching programs also have keyboard shortcuts – see [[Keyboard shortcuts|Keyboard-shortcuts]].

### What did I change? – the change list

Click the orange *Unsaved · n changes* badge in the top bar. A list opens with every setting that differs from the version stored in the slot, grouped like the tabs (**Program**, each part, **Part 1 MFX** …, **Carrier MFX**, **Chorus**, **Reverb**, **Part 1 EQ** …, **Arpeggio**, **Vocoder**, **Carrier**). Each line shows the **saved value → your edit**, read the way the editor shows it: notes (*C-1 → C2*), dB, Hz, tone names, effect types and their parameter names.

- The list counts settings, and so does the badge – a renamed program is one change, however many letters you typed.
- *Other data: n B* means bytes changed that the editor has no name for (for example parameters the editor doesn't show). They are still saved and reverted with the rest.
- While **A/B** plays the saved version, the list still shows your edits.
- To undo a single change, use **↶** (Ctrl+Z / ⌘Z); **Revert** throws all of them away.

### Live, Save and Revert in detail

- **Live off** (default): edits stay in the editor only. The unit keeps playing whatever it played.
- **Live on**: the unit switches to this program and every edit is sent to its **temporary memory** (Roland calls it the *Temporary Program*). You hear it while you play, but nothing is stored – switch programs on the unit and the edit is gone from the unit (not from the editor).
- **A/B** (appears next to **Live** while it is on): click it to hear and see the **saved version** of the program instead of your edits – the unit plays it and every tab shows its values – click again to get your edits back. The top bar shows *Playing the saved version* meanwhile. Use it to tell whether an edit really sounds better. Only the values that differ are sent, so the switch is instant – play a chord, press **Ctrl+B** (macOS: **⌘B**), play it again.
  - It needs unsaved edits – with none, both versions are the same.
  - While the saved version is shown, editing is paused (the editor greys out); the *Unsaved* count still counts your edits. Switch back to change anything.
  - **Save**, **Revert** and turning **Live** off end the comparison. Turning **Live** off while the saved version plays brings your edits back into the editor, but the unit keeps playing the saved version until you turn **Live** on again.
- **Save to P…** stores it for good. The editor first reads the slot's current contents and keeps a **safety copy** (see [[Backups]]), then writes the program and reads it back to check that the unit holds exactly what was sent.
- To keep the original and have the edited version in another slot, first copy the program to a free slot in **[[Library]] → Programs** (drag with **Ctrl**), then open and edit the copy.

If you switch to another program or close the window with unsaved edits, the editor asks **Save**, **Discard** or **Stay**.

> When a program is opened it is shown from the cache at once and then checked against the unit. If someone changed it on the unit in the meantime, the editor says so and shows the current version.

## Copy from another program

**Copy from…** (right of the tabs) takes settings over from another program into the one you are editing – for example "the MFX of part 2 from P012 into part 1", or "the reverb and arpeggio of P003". It opens a panel:

1. Pick the **source program** in the list at the top.
2. **FROM A PART** – choose the part to take from and the part *of this program* to put it into (they can differ), then tick what to copy:
   - **Sound & mix** – tone, level, pan, tuning, mono/poly and effect sends,
   - **Zones** – key and velocity ranges, on/off, the arpeggio and controller switches,
   - **EQ** and **MFX** – that part's EQ and its effect.
3. **FROM THE WHOLE PROGRAM** – tick **IFX**, **Chorus**, **Reverb**, **Arpeggio**, **Vocoder** (the vocoder settings together with the carrier's tone, zone and EQ) or **Controllers** (the functions and sources of the ribbon, mod bar, knob, pedal and buttons – not the name, level or tempo).
4. Click **Copy in**.

Things to know:

- The source is **read fresh from the unit**, so you get what is really stored there. Without a connection you can only copy from programs the editor already knows whole (from a backup or the cache); otherwise it asks you to connect.
- The copied settings are **ordinary unsaved edits**: you hear them with **Live** on, **Undo** (⌘Z on macOS, Ctrl+Z on Windows) takes the whole copy back in one step, **Revert** throws them away, and nothing is stored on the unit until you **Save**.
- The source program itself is never changed.

## Parts & zones

### Part cards

The four cards at the top show each part's tone, key range, level, pan and octave. A dimmed card is a part that is **off**. Click a card to select the part – its settings appear in the **inspector** on the right.

### Key range

One coloured bar per part above a keyboard.

- Drag an **end** of a bar to change the lowest / highest key.
- Drag the **middle** of a bar to move the whole range (keeps its width).
- Click anywhere in a lane to select that part; clicking outside the bar moves the nearer end there.
- The keyboard covers the **whole range C-1 to G9** – everything the AX-Edge can play with **Octave** −3 … +3.
- If the window is too narrow for all of it, the keyboard **scrolls sideways**: swipe sideways on the trackpad, hold **Shift** and turn the mouse wheel, or drag a bar's end against the left / right edge and hold it there.
- The strip **above the bars** then shows the whole range in small: every part's range as a thin line, the notes you are playing, and a frame around the part you see. Drag the frame, or click anywhere in the strip to jump there.
- When you play notes outside the visible part (for example with Octave +3), the keyboard scrolls to show them.
- An arrow (⟵ / ⟶) means the range goes on past the visible part; a short stub at the edge means the whole range is out of view on that side.
- A vertical line marks a **split point**: where one part's range ends and another's starts on the next key.

Typical uses: a **split** (bass on the left, lead on the right – ranges next to each other) or a **layer** (two parts over the same range).

### Velocity

The same bars for velocity 1–127: a part only sounds when you play within its velocity range. Example: part 1 at 1–90 (soft playing = pad) and part 2 at 91–127 (hard playing = lead).

### The inspector (right panel)

| Section | Settings |
|---|---|
| **ON / OFF** | Whether the part plays at all. |
| **TONE** | A button with the part's tone (number and name). Click it to open the [tone browser](#choosing-a-tone--the-tone-browser). Below it: whether it's a user tone, a preset (with its category) or an expansion tone (with the expansion's name). For a user tone, **Edit tone** opens it in the [[tone editor\|Tone-editor]] – saving it there changes every program that uses that tone. Preset and expansion tones can't be edited; choose a user tone instead. |
| **KEYBOARD** | **From** / **To** as note names (type e.g. `C2` or `F#3`), **Fade low** / **Fade high** (the part fades in/out over that many keys at the ends of its range – for smooth crossfades), **Velocity from / to**, **Arpeggio in this zone**. |
| **MIX & TUNING** | Level, Pan, Octave (±3), Coarse (±48 semitones), Fine (±50 cents), Chorus send, Reverb send. |
| **PLAYING** | Mono / Poly, Legato, Portamento, Unison, Bend range. *Tone* means "use the setting stored in the tone". |

> User tones are referred to **by slot number** (T001–T256). If you later overwrite that user tone slot on the unit, every program that uses it will sound different. **Library → Tones** shows which programs use which tone.

### Choosing a tone – the tone browser

Click the tone button under **TONE** in the inspector (the carrier's tone on the **Vocoder** tab works the same way). The window **Tone for Part n** opens with three columns, like the browser in Roland's Zenology:

1. **TONE LIBRARIES** – **User tones** (T001–T256, your own slots on the unit), **Preset tones** (P0001–P1296, built into the unit) and one library for every expansion installed on your AX-Edge (for example *Symphonique Str*, marked *EXZ009 · expansion*). Expansion tones are numbered in the order the unit lists them (E001, E002 …).
2. **CATEGORIES** – **All**, then the 50 tone categories (*Ac.Piano*, *Synth Lead*, *Synth Pad/Strings* …), each with the number of tones it holds. Greyed-out categories are empty in that library.
3. **The tones** – number, name and category.

Type in **Search name, number or category…** to narrow the list: `lead`, `pad warm`, `T012`, `P0040` or just `12` all work, and every word must match. **↑ / ↓** in the search box move through the list.

**Double-click** a tone, or select it and click **Use tone** (or press **Enter**), to give it to the part. **Cancel** (or **Esc**) leaves the part as it was.

Things to know:

- The browser opens on the part's current tone, already selected. While the app runs it remembers the library and category you used last.
- Choosing a tone is an ordinary edit: with **Live** on you hear it at once, **Undo** (⌘Z on macOS, Ctrl+Z on Windows) takes it back, and nothing is stored on the unit until you **Save**.
- Expansion tones are read from the AX-Edge after you connect – a couple of seconds the first time, shown in the status bar – and then remembered on your computer (Windows: `%LOCALAPPDATA%\AxEdgeEditor\expansion-tones.json`, macOS: `~/Library/Application Support/AxEdgeEditor/expansion-tones.json`). When you install or remove an expansion, the editor notices on the next connection and reads them again. Without a connection the editor shows the expansion tones it remembers; a part that plays an expansion tone it doesn't know shows its bank and program number, e.g. *Bank 93/0 PC 2*.
- User tone names and categories come from the unit (or the backup you opened); the preset names come with the editor. If **Preset tones** shows 0, the file `preset-tones.json` is missing from the editor's folder – a part keeps its preset, shown by number (e.g. *P0040*).

## Controllers

**Controllers on the unit** lists the ribbon (position and pressure), mod bar, knob, pedal and the seven assignable buttons, each with its function (a CC number, or a special function like *OCTAVE UP*, *ARP SW*, *VOCODER SW*, *PART FADE1*…). Buttons also show **Latch** or **Momentary**.

The button on the right of each row is the **source**:

- **Program** – the function is stored in this program.
- **System** – the program uses the function set in **System → Controllers**, which is shared by every program set to *System*. Handy when you want the same buttons everywhere.

If the program takes its controllers from the system, a note says so; switch the source to **Program** to give this program its own assignments.

**Which parts a controller affects** is a matrix: rows are controllers (ribbon position/pressure, mod bar, pedal, knob, aftertouch, volume knob), columns are parts P1–P4. A checked box means that part reacts to that controller. Example: let the mod bar add vibrato only to the lead part, not to the pad.

## Effects

The **Signal path** shows, for each part:

**part → MFX → DRY or IFX → chorus / reverb sends**

- **MFX** – each part has its own multi-effect (Program MFX 1–4).
- **Carrier** – the last row is the vocoder's carrier (the fifth part, see [Vocoder](#vocoder)). It has its own **Carrier MFX**, **MFX from tone** and **→ DRY / → IFX**, which work like those of the parts; you hear them only while the vocoder is on.
- **MFX from tone** – the part uses the effect stored in its tone instead of the program's MFX. Tones often come with a carefully set effect; tick this to keep it.
- **→ DRY / → IFX** – click to switch. *DRY* goes straight to the output, *IFX* sends the part through the one **shared insert effect**. Use IFX for an effect that should treat several parts together.
- **Cho / Rev** – the part's chorus and reverb sends (set in the inspector).
- **CHORUS** and **REVERB** are the program's own chorus and reverb. A program can also take them from the system settings (**System → Chorus & reverb**).

Click any effect box to edit it below: the **type**, then its **PARAMETERS** (they change with the type; names and units follow Roland's parameter guide). **EFFECT CONTROL (MFX CTRL)** lets up to four controllers change an effect parameter live: pick a **source** (a CC, bend, aftertouch or *SYS-CTRL1–4* from the system settings), a **sensitivity** (−63…+63) and the **target** parameter.

## EQ

Each part has a 3-band EQ: **Input** gain, **Low**, **Mid** and **High** gain, with the low/high frequencies and the mid frequency and Q. The curve shows the approximate frequency response (20 Hz – 20 kHz). **EQ on / off** bypasses it per part.

## Arpeggio

The arpeggio plays the notes you hold one after another. Its settings are saved with the program; the tempo is the program's tempo.

- **On / Off** for the whole program, and **Hold** (keeps playing after you release the keys).
- **PATTERN** – **Motif** (*Up*, *Down*, *Up & down*, *Random*, *Note order* = in the order you pressed the keys), **Grid** (note value), **Octave range** (each pass through the chord goes one octave further, up to this many), **Note length** (short = staccato, 100 % = held).
- **FEEL** – **Shuffle** (50 % = straight, more = swing) on 1/16 or 1/8 notes, and **Velocity** (*As played*, or a fixed velocity for every note).
- **PARTS** – which parts the arpeggio plays (the same switch as *Arpeggio in this zone* in the inspector). Typical: arpeggiate a synth part, but not the pad layered under it.

**PREVIEW** draws two bars of a C–E–G chord (pressed E, C, G) as a small piano roll, so you can see what the pattern does. It's an approximation – listen on the unit (with **Live** on).

## Vocoder

The vocoder makes an instrument "talk": your voice on the **MIC** input shapes the sound of the **carrier** – the program's fifth part. The carrier is selected in the inspector like any other part (tone, keyboard, tuning, playing), shown as *vocoder*.

- **VOCODER** – **On / Off**, **Character** (*Sharp* = emphasises the voice, *Soft* = emphasises the instrument, *Long* = vintage sound with a long decay), **Level** (output), **Carrier level** (how loud the instrument goes into the vocoder).
- **MIC** – **Sensitivity**, **Mic mix** (adds the plain mic sound – makes consonants clearer), **Mic high-pass** (only the mic's frequencies above this are mixed in, i.e. the *s* and *t* sounds; *BYPASS* = no filter).
- **CARRIER KEYBOARD** – which keys and velocities play the carrier; drag the bar like on the *Parts & zones* tab.

The carrier's effect is on the **Effects** tab (row **Carrier**, box **Carrier MFX**).

The tab warns you when the vocoder can't be heard: the vocoder is off, the carrier part is off, or a level is 0. Between words, the **mic noise suppressor** in **System → General** keeps it quiet.

Next: **[[Library]]** · **[[Backups]]** · **[[System settings|System-settings]]**
