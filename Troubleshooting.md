### Windows says "Windows protected your PC"
The app isn't code-signed. Click **More info → Run anyway** (only the first time).

### macOS says the app can't be opened / Apple could not verify it
The app isn't notarized. Go to **System Settings → Privacy & Security** and click **Open Anyway**. See [[Installation]].

### The AX-Edge isn't found
- Is it switched on? For USB, try another cable or port (some cables only charge and carry no data).
- Click **Search again** in the *Connection* menu.
- Close other apps that may be using the AX-Edge's MIDI port (Roland's editor, a DAW).

### Bluetooth on Windows connects and then drops ("MIDI Offline")
The AX-Edge was probably paired manually in Windows. You don't need to do anything special: choose **Bluetooth** in the editor and it removes the old pairing and pairs again on its own connection. If it still fails, remove the AX-Edge in *Windows Settings → Bluetooth & devices*, switch Bluetooth on the AX-Edge off and on, and click **Search again**.

### Bluetooth on macOS – the AX-Edge isn't in the list
On a Mac the AX-Edge must first be connected in **Audio MIDI Setup → Window → Show MIDI Studio → Bluetooth** (see [[Connecting]]). Then click **Search again** in the editor.

### "… did not answer the Identity Request"
The unit doesn't accept SysEx messages. On the AX-Edge, check **SYSTEM → MIDI → RX → Receive Exclusive** is on.

### The program list shows old names
At startup the library is shown from the cache and refreshed from the unit in the background (watch the status bar). Wait until it says *Library up to date*. A program you open is always read fresh.

### I saved something by mistake
Every slot is backed up before it's overwritten. Open **Backups → Safety copies of slots**, pick the copy and **Restore** it into the slot.

### Reporting a bug
Click **Report a problem** at the right end of the status bar (on macOS also **Help → Report a Problem**). Your browser opens a new [issue](https://github.com/andras-k/ax-edge-editor/issues) on GitHub with a short form and the editor version, your system and the unit's firmware and connection (USB / Bluetooth) already filled in. You need a free GitHub account to send it.

Describe what you did and what happened, and please attach the log for that day:
`%LOCALAPPDATA%\AxEdgeEditor\logs\editor-yyyyMMdd.log` (macOS: `~/Library/Application Support/AxEdgeEditor/logs/`). The editor never sends the log by itself.
