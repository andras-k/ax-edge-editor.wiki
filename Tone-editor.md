The tone editor changes one of your **user tones** (T001–T256) – the sound itself, not how a program uses it. It shows every parameter that Roland's ZENOLOGY shows on its **PRO EDIT** tone screen, with the same names and in the same order, plus a few that only the AX-Edge has.

## Opening it

Go to **Library** → **Tones**, click a tone and press **Edit tone**. The editor opens in its own window, so you can keep the main window (and other tones) open next to it. Pressing **Edit tone** for a tone that is already open brings its window to the front.

You need a connection to the AX-Edge (or the virtual unit) – the tone is read from the unit when the window opens.

## The window

- **Top bar**: the tone's slot and **name** (16 characters), its **category**, **Play on the AX-Edge**, **Revert** and **Save**.
- **Left**: the sections in ZENOLOGY's order – **COMMON**, **STRUCTURE**, **KEYBOARD**, **OSC**, **PITCH**, **PITCH ENV**, **FILTER**, **FILTER ENV**, **AMP**, **AMP ENV**, **LFO**, **STEP LFO**, **EQ**, **OUTPUT**, **CONTROL**, **MATRIX CONTROL**, then **MFX** and **AX-EDGE ONLY**.
- **Right**: one row per parameter. Parameters that each partial has get four columns, **PARTIAL 1–4**; a grey dot in the header means that partial is switched off (**PARTIAL n SW** in **COMMON**).

Lists are drop-downs. Numbers have a slider and a field showing the value the way ZENOLOGY shows it (`+12`, `-6.5 dB`, `L20`, `C4` …). You can type into the field and press Enter; a value outside the parameter's range is ignored. Hover over a value to see its range.

**MFX** is the tone's own multi-effect: type, on/off, chorus and reverb send, the type's parameters and the four **MFX CTRL** rows (the same panel as in the program editor's effects). **AX-EDGE ONLY** collects parameters that ZENOLOGY doesn't show (portamento curve, pitch drift, partial chorus send …).

## Choosing a wave

When a partial's **OSC TYPE** is **PCM**, it plays a recorded wave. **WAVE L** and **WAVE R** in **OSC** show the wave's name; click one to open the wave browser:

- **Left**: the wave banks of your AX-Edge – **INT-A**, **INT-B**, **INT-C** and every expansion installed on the unit (for example **EXZ009** *SymphStr*).
- **Middle**: categories with the number of waves in each. The AX-Edge only sends names, so the editor guesses the category from the name – a few waves may sit in an odd place or under **Other**.
- **Right**: the waves, with a search box above them (name or number). Double-click a wave or press **Use wave**.

Picking **WAVE L** also sets the bank (**WAVE GROUP** and **WAVE GROUP ID**) and puts the matching right-channel wave into **WAVE R** (*Piano 1 L* → *Piano 1 R*); a wave without a pair sets **WAVE R** to **OFF** (mono). **WAVE R** can only come from the same bank as **WAVE L**.

The names are read from the AX-Edge the first time you open a tone editor – about half a minute over Bluetooth, shown in the status bar – and then remembered on your computer (Windows: `%LOCALAPPDATA%\AxEdgeEditor\wave-list.json`, macOS: `~/Library/Application Support/AxEdgeEditor/wave-list.json`). When you install or remove an expansion, the editor notices and reads them again; **Read again from the AX-Edge** in the browser does it by hand. A tone that uses an expansion that isn't on the unit shows the wave as a number, e.g. *EXZ007 #12*.

## Hearing your edits

Switch on **Play on the AX-Edge**: part 1 of the program currently selected on the unit then plays this tone, and every change is heard right away. Nothing is stored. When you switch it off or close the window, part 1 gets its own tone back and the unit forgets the unsaved edits.

## Saving

**Save** writes the tone into its slot on the unit. Like every write, the editor first keeps a **safety copy** of the old tone (`T012 Name 2026-12-02 183000.syx`, see [[Backups]]), then reads the slot back to check it. Every program that uses this tone sounds different from now on – check **USED IN** in [[Library]] first. **Revert** throws away the unsaved edits.

Closing the window with unsaved edits asks whether to save them.

> Not yet: graphs (envelopes, filter, LFO – the *Visual Edit* view), restoring tone safety copies from the **Backups** screen, and importing ZENOLOGY tones.

Back to **[[Library]]**
