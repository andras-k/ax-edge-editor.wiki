**System** holds the settings of the whole instrument – the ones that apply to every program, like tuning, velocity response, MIDI and the master EQ. The screen needs a connection (the real unit or the Virtual AX-Edge).

## How changes are written

System settings work like a program edit, but with their own buttons at the top of the screen:

- Changes stay in the editor until you click **Write to the unit…** and confirm with **Write**.
- Before writing, the current system settings are read and saved to a file next to the slot safety copies (`System 2026-12-01 183000.syx`, see [[Backups]]). Then only the changed blocks are written and verified.
- **Revert** throws unwritten changes away; **Reload** reads the settings from the unit again.
- Live edit doesn't apply here – you hear a system change only after writing it.

If you close the app or switch the connection with unwritten system changes, the editor asks you to discard them or **Stay** (and write them from this screen).

## Tabs

### General

- **TUNING** – **Master tune** (in cents; the label shows the resulting pitch of A4, e.g. 440.00 Hz), **Transpose** (shifts the whole instrument by semitones – handy for playing in another key with the same fingering), **Scale tune** (uses the scale tuning set on the unit; the scale itself is edited on the unit).
- **TEMPO** – **Tempo from**: *Program* (each program plays at its own tempo) or **System tempo** (all programs share one tempo, set here in BPM).
- **KEYBOARD** – **Velocity curve** (*Light*, *Medium*, *Heavy*: how hard you have to play for a loud note), **Curve offset** (fine adjustment – higher responds louder), **Velocity** (*As played*, or a fixed velocity for every note).
- **MIC NOISE SUPPRESSOR** – silences the mic input below the **Threshold**, with a **Release** time. Keeps the vocoder quiet between words.

### Controllers

The controller functions (ribbon, mod bar, knob, pedal, assignable buttons) used by every program whose controller source is **System** (see [[Program editor → Controllers|Program-editor#controllers]]). Set your usual live setup here once, and switch programs to *System* so they all behave the same. Also **Pedal polarity** – flip it if your pedal works the wrong way round.

### MIDI

- **CHANNELS** – **Program control channel** (program changes received on it switch the unit's program), **Basic channel** (part 1's channel; the other parts follow on the next channels), **Remote keyboard** (play the AX-Edge's sounds from an external MIDI keyboard).
- **RECEIVE / TRANSMIT** – whether program change and bank select messages are received and sent.
- **SYSTEM CONTROL 1–4** – the MIDI controllers that tones can use as *System Control 1–4* in their matrix control (and effects as *SYS-CTRL1–4*).

> The editor itself needs **Receive Exclusive** (SysEx) to be on. It's set on the unit (**SYSTEM → MIDI → RX**), not here – see [[Troubleshooting]].

### Master EQ

A 5-band EQ on the whole instrument's output, with an on/off switch and a curve. Use it to adapt the sound to a room or PA, without touching every program.

### Master Comp

A 3-band compressor on the whole output: the bands are split at **Low ↔ Mid** and **Mid ↔ High**, and each band has its own threshold, ratio, attack, release, knee and gain. It evens out the level differences between soft and loud playing.

### Chorus & reverb

The system chorus and reverb, used by programs that take their chorus / reverb from the system instead of their own. Same editor as on the program's **Effects** tab.

Back to **[[First steps|First-steps]]**
