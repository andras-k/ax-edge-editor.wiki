The connection is chosen in the **top bar**: click the button that shows the connection state to open the **Connection** menu. It lists the devices found; **Search again** looks for them once more.

At startup the editor connects by itself: a connected AX-Edge wins, otherwise it uses your last choice (it remembers USB / Bluetooth / virtual).

The status bar at the bottom shows each step (searching, connecting, pairing, opening MIDI, checking the unit). When it says **Connected: AX-Edge …**, you're ready.

## USB (Windows and macOS)

1. Connect the AX-Edge to the computer with a USB cable and switch it on.
2. Start the editor (or click **Search again** in the *Connection* menu) and choose the AX-Edge.

That's all – no driver installation is needed. USB is also the fastest way for big jobs like a full backup.

## Bluetooth on Windows

1. Switch on **Bluetooth on the AX-Edge**.
2. In the editor, open the *Connection* menu, click **Search again** and choose **Bluetooth** (*Bluetooth LE MIDI · pairs when connecting*).
3. Wait about 5–6 seconds. The editor pairs the unit and connects by itself.

> ⚠️ **Don't pair the AX-Edge manually in Windows Bluetooth settings.**
> The AX-Edge talks MIDI only on the connection it was paired on, and after Windows' own pairing the connection is dropped within seconds ("MIDI Offline"). The editor therefore removes any old pairing, connects, pairs on that same connection and starts MIDI right away.
> If you already paired it in Windows, that's fine – the editor removes that pairing when connecting.

## Bluetooth on macOS

On a Mac the editor uses the system's MIDI (CoreMIDI), so the AX-Edge is connected in macOS first:

1. Switch on **Bluetooth on the AX-Edge**.
2. Open **Audio MIDI Setup** (Applications → Utilities).
3. Choose **Window → Show MIDI Studio**, then click the **Bluetooth** button in the toolbar (*Configure Bluetooth*).
4. Find the AX-Edge in the list and click **Connect**.
5. In the editor, open the *Connection* menu, click **Search again** and choose the AX-Edge (shown as **MIDI**).

On a Mac both USB and Bluetooth appear as *MIDI* in the menu.

## Virtual AX-Edge (offline)

**Virtual AX-Edge** works without the instrument, on top of the newest full backup. Everything you write goes to memory only; backup files are never changed. Useful for trying the app or preparing a setlist away from the instrument.

## How long things take

| | Bluetooth | USB |
|---|---|---|
| Connecting | ~6 s | faster |
| Opening a program | ~1 s | faster |
| Refreshing the library names and parts in the background | ~1 min | faster |
| Full backup of the unit | ~11 min | much less |

The first start reads the whole library; after that it is cached, so the editor starts at once and refreshes in the background.

Next: **[[First steps|First-steps]]** · Problems? **[[Troubleshooting]]**
