The tone editor changes one of your **user tones** (T001–T256) – the sound itself, not how a program uses it. It shows every parameter that Roland's ZENOLOGY shows on its **PRO EDIT** tone screen, with the same names and in the same order, plus a few that only the AX-Edge has.

## Opening it

Go to **Library** → **Tones**, click a tone and press **Edit tone**. Or, while editing a program, select a part that plays a user tone and press **Edit tone** under **TONE** in the inspector (see [[Program editor|Program-editor]]). The editor opens in its own window, so you can keep the main window (and other tones) open next to it. Pressing **Edit tone** for a tone that is already open brings its window to the front.

You need a connection to the AX-Edge (or the virtual unit) – the tone is read from the unit when the window opens.

## The window

- **Top bar**: the tone's slot and **name** (16 characters), its **category**, the switch between **Visual** and **Detail**, **Play on the AX-Edge**, **Tools…** (import from ZENOLOGY, copy or swap partials, save a copy into another slot), **↶ / ↷** (undo, redo), **Revert** and **Save**.

### Visual

**Visual** (like ZENOLOGY's **VISUAL EDIT**) shows one partial at a time – pick it with **PARTIAL 1–4** above the panels (a grey dot means the partial is switched off). The fifth tab, **STRUCTURE**, shows all four partials together:

- **STRUCTURE** – the four partials as blocks (**OSC → FILTER → AMP → EQ**) and how they are paired. Click a partial's row to open its tab; click its dot to switch the partial on or off. **STRUCTURE 1-2** and **STRUCTURE 3-4** pair partial 2 with 1 and 4 with 3: the second one changes the first – **SYNC** restarts its oscillator, **RING** multiplies the two, **XMOD** and **XMOD2** bend its pitch with the second partial's sound. With **XMOD**/**XMOD2** the second partial's filter, amp and EQ aren't heard (dashed). Only the settings of the chosen structure are shown (e.g. **RING 1-2 LEVEL** with **RING**).
- **RANGE** – the **KEY** and **VELOCITY** range of every partial: full height where it plays, a slope where it fades. Drag an edge sideways to change **KEY RANGE LOWER** / **UPPER** (or **VEL RANGE**), drag the small dot at the end of a slope to change the fade. A partial that is the second one of a pair plays in its partner's range (shown as *= P1*), so its own range isn't used.
- **ROUTING** – where each partial's sound goes. Drag a partial's **LEVEL**, **CHORUS** or **REVERB** bar sideways to set its **LEVEL** (AMP), **CHORUS SEND** (AX-EDGE) or **REVERB SEND** (OUTPUT). Click the **DRY** / **MFX** chip to switch its **OUTPUT ASSIGN**: **DRY** goes past the tone's effect and uses the partial's own chorus and reverb sends, **MFX** goes through the tone's effect and uses the MFX's **CHORUS SEND** and **REVERB SEND** instead – the partial's own sends are then dimmed here and greyed out in **Detail**. Both paths meet at the tone's **LEVEL**. The chorus and reverb themselves belong to the program, not the tone.

A partial's tab has eight panels:

- **OSC** – oscillator type, **WAVE L** / **WAVE R** (click to choose a wave, see below) and the settings of the chosen oscillator. For **VA**, **SuperSAW** and **Noise** a picture of the wave.
- **PITCH** – the pitch envelope, tuning and how much the envelope and the LFOs move the pitch.
- **LFO 1** and **LFO 2** – the LFO's waveform over time, rate, offset, delay and fade; with the **STEP** waveform also its steps.
- **FILTER** – a curve of the filter, its type, cutoff, resonance and their key and velocity response.
- **FILTER ENV** – the filter envelope, its depth and velocity sensitivity, and the LFO depths on the filter.
- **AMP** – the amp envelope, level, pan, velocity sensitivity and the LFO depths on the volume.
- **EQ** – a curve of the partial's 3-band EQ and its settings. The curve is dashed while **SW** is **OFF**.

Drag a point of an envelope: **sideways** changes its time (**T1–T4**), **up and down** its level (**L0–L4**). The values of the point under the mouse are shown in the graph's top-left corner. Each time has its own slot of the graph, so a point only moves within its slot; the times are drawn by their value, not in seconds (Roland doesn't publish how a value turns into milliseconds). The amp envelope always starts and ends at silence; the pitch envelope goes up and down from the middle line.

The **FILTER** curve has one point at the cutoff: drag it **sideways** for **CUTOFF**, **up** for more **RESONANCE** (on the 0 dB line it is 0). The curve follows the filter type (**LPF**, **BPF**, **HPF**, **PKG**, **LPF2**, **LPF3**, or a **VCF** model with its **FILTER SLOPE** and **HPF CUTOFF**). It is an approximation: the shape is right, but the frequencies on the axis are a guess, because Roland doesn't publish how a cutoff value turns into Hz.

The **OSC** picture shows two cycles of the wave. For **VA** it follows **VA WAVEFORM**, **VA INVERT SW** and **PULSE WIDTH** (64 = both halves equal; it changes the shape of every waveform, not only **SQR**): drag the point in the middle of the first cycle **sideways** to change the pulse width. With **PWM DEPTH** set, two dashed waves show how far LFO 2 moves it. **TRI2**, **TRI3** and **SIN2** are drawn like **TRI** and **SIN** – Roland only calls them "variations". **SuperSAW** shows its detuned saws and their sum; the more **SUPER SAW DETUNE**, the faster they drift apart. A **PCM** wave is a recording, so there is no picture for it.

The **LFO** graph shows the waveform as it plays after you press a key: the dashed outline is how much of it you get, so you see **DELAY TIME** and **FADE TIME** with **FADE MODE** (for **OFF-IN** and **OFF-OUT** the line marks where the key is released). Drag the point at the end of the delay or of the fade **sideways** to change them. **RATE** sets how many waves fit the graph; with **TEMPO SYNC SW** on, the graph is two beats long. Like the envelopes, this is a picture of the settings, not a timing in seconds.

With **WAVEFORM** set to **STEP**, the step editor appears under the graph:

- drag a step **up or down** for its value (−72…+72); drag across several steps to draw them in one go;
- click the strip above the steps to set **STEP LENGTH** (how many steps loop);
- click a step's **number** to choose its **curve**: flat, square variations, saws, exponential and charging curves, S-curves, triangle and bumps, the same 37 shapes as in ZENOLOGY. The step's value scales the curve.

A panel only shows the settings that do something with the partial's current choices – for example **WAVE L** only with a **PCM** oscillator, **PULSE WIDTH** only with **VA**, **FAT** and **CLICK TYPE** only with **VA**, **VCF TYPE** only with the **VCF** filter, no cutoff settings while the filter is **OFF**, **RATE NOTE** instead of **RATE** with **TEMPO SYNC SW**, and **STEP LENGTH** only with the **STEP** waveform. Change the type and the right settings appear. Their values are kept, so switching back brings them back unchanged.

Everything you change here is an ordinary edit: you hear it with **Play on the AX-Edge**, and **Revert** / **Save** work as usual. The editor opens in the mode you used last.

### Detail

**Detail** (like **PRO EDIT**) shows every parameter of all four partials:

- **Left**: the sections in ZENOLOGY's order – **COMMON**, **STRUCTURE**, **KEYBOARD**, **OSC**, **PITCH**, **PITCH ENV**, **FILTER**, **FILTER ENV**, **AMP**, **AMP ENV**, **LFO**, **STEP LFO**, **EQ**, **OUTPUT**, **CONTROL**, **MATRIX CONTROL**, then **MFX** and **AX-EDGE ONLY**.
- **Right**: one row per parameter. Parameters that each partial has get four columns, **PARTIAL 1–4**; a grey dot in the header means that partial is switched off (**PARTIAL n SW** in **COMMON**). A value that does nothing with that partial's current settings (e.g. **VCF TYPE** with the **TVF** filter) is faded; you can still change it.

Lists are drop-downs. Numbers have a slider and a field showing the value the way ZENOLOGY shows it (`+12`, `-6.5 dB`, `L20`, `C4` …). You can type into the field and press Enter; a value outside the parameter's range is ignored. Hover over a value to see its range.

**MFX** is the tone's own multi-effect: type, on/off, chorus and reverb send, the type's parameters and the four **MFX CTRL** rows (the same panel as in the program editor's effects). **AX-EDGE ONLY** collects parameters that ZENOLOGY doesn't show (portamento curve, pitch drift, partial chorus send …).

## Choosing a wave

When a partial's **OSC TYPE** is **PCM**, it plays a recorded wave. **WAVE L** and **WAVE R** in **OSC** show the wave's name; click one to open the wave browser:

- **Left**: the wave banks of your AX-Edge – **INT-A**, **INT-B**, **INT-C** and every expansion installed on the unit (for example **EXZ009** *SymphStr*).
- **Middle**: categories with the number of waves in each. The AX-Edge only sends names, so the editor guesses the category from the name – a few waves may sit in an odd place or under **Other**.
- **Right**: the waves, with a search box above them (name or number). Double-click a wave or press **Use wave**.

Picking **WAVE L** also sets the bank (**WAVE GROUP** and **WAVE GROUP ID**) and puts the matching right-channel wave into **WAVE R** (*Piano 1 L* → *Piano 1 R*); a wave without a pair sets **WAVE R** to **OFF** (mono). **WAVE R** can only come from the same bank as **WAVE L**.

The names are read from the AX-Edge the first time you open a tone editor – about half a minute over Bluetooth, shown in the status bar – and then remembered on your computer (Windows: `%LOCALAPPDATA%\AxEdgeEditor\wave-list.json`, macOS: `~/Library/Application Support/AxEdgeEditor/wave-list.json`). When you install or remove an expansion, the editor notices and reads them again; **Read again from the AX-Edge** in the browser does it by hand. A tone that uses an expansion that isn't on the unit shows the wave as a number, e.g. *EXZ007 #12*.

## Undo, copying and swapping partials

**↶ / ↷** in the top bar (**Ctrl+Z** / **Ctrl+Y** on Windows, **⌘Z** / **⇧⌘Z** on macOS) undo and redo the edits in this window, one step per action – a dragged envelope point, a copied partial or an imported tone is one step each. Undone values are sent to the unit too when **Play on the AX-Edge** is on. **Revert** clears the undo list.

**Tools…** → **COPY / SWAP PARTIALS** works on whole partials, like ZENOLOGY's partial **COPY** and **EXCHANGE**. Pick two partials (the first one starts at the partial you are looking at), then:

- **Copy** – every setting of the first partial (OSC, filter, amp, envelopes, LFOs, EQ, key and velocity range) replaces the second one. The second partial keeps its on/off switch, so switch it on with its dot if you want to hear the copy.
- **Swap** – the two partials change places, switches included; the tone sounds the same, only the numbering changes. With a **STRUCTURE** pair (1-2, 3-4) swapping changes which partial modulates which.

Both are one undo step.

### Starting from scratch

**Tools…** → **INITIALIZE** puts things back to the initial values – the same ones ZENOLOGY uses for an empty slot (its *INITIAL TONE*):

- **Init partial** – the partial picked next to it (it starts at the partial you are looking at) gets the initial settings: OSC with INT-B wave 1, an open filter, plain envelopes, LFOs, EQ, full key and velocity range. Its on/off switch and everything the partials share (structure, MFX, tone level) stay as they are.
- **Init whole tone** – the whole tone starts again from the initial tone: named *INIT TONE*, category *No Assign*, partial 1 on and partials 2–4 off (identical to partial 1, ready to switch on).

Both are one undo step, and nothing is stored on the unit until you **Save**. Catch: the AX-Edge's own empty slots are also called *INIT TONE*, but they hold a different sound (a synth tone), so initializing here won't make a tone match those slots.

## Importing a ZENOLOGY tone

**Tools…** → **Import from ZENOLOGY…** in the top bar loads a tone you made in ZENOLOGY into the tone you are editing, without a USB stick:

1. Pick a ZENOLOGY user bank (`.bin`) or a tone export (`.svz`). The dialog starts in ZENOLOGY's own folder when it finds it – on macOS `~/Library/Application Support/Roland Cloud/ZENOLOGY`, on Windows it looks in `%APPDATA%\Roland Cloud\ZENOLOGY`; otherwise browse to the folder ZENOLOGY shows for its user banks.
2. A file with one tone loads at once. A bank shows its tones (empty **INITIAL TONE** slots are left out); search by name or category, then **Use tone** or double-click.
3. The tone, with its name and category, replaces everything in the editor. Nothing is written to the AX-Edge yet: listen with **Play on the AX-Edge**, then **Save** it into the slot (with the usual safety copy) or **Revert**.

Catches: ZENOLOGY saves a bank to disk only every few minutes, so a tone you just wrote in ZENOLOGY may not be in the `.bin` yet – wait a moment or use a tone export. A tone that uses waves of an expansion your AX-Edge doesn't have won't sound the same. A greyed-out tone in the list can't be read (a value out of range) and can't be used.

## Hearing your edits

Switch on **Play on the AX-Edge**: part 1 of the program currently selected on the unit then plays this tone, and every change is heard right away. Nothing is stored. When you switch it off or close the window, part 1 gets its own tone back and the unit forgets the unsaved edits.

## Saving

**Save** writes the tone into its slot on the unit. Like every write, the editor first keeps a **safety copy** of the old tone (`T012 Name 2026-12-02 183000.syx`, see [[Backups]]), then reads the slot back to check it. Every program that uses this tone sounds different from now on – check **USED IN** in [[Library]] first. To go back, restore the safety copy on the **Tones** tab of [[Backups]].

**Tools…** → **SAVE A COPY INTO SLOT** writes the tone as it is now into **another** user tone slot – to keep the original and try a variation, or to make a second version of a tone. Pick the slot (its current name is shown), click **Save copy to T…** and confirm with **Write**. That slot gets a safety copy first, like every write. The window stays on its own tone, and its edits stay unsaved until you **Save** them too. If the target slot is open in another tone editor window, close that window without saving first. **Revert** throws away the unsaved edits.

Closing the window with unsaved edits asks whether to save them.


Back to **[[Library]]**
