## Download

Go to the **[latest release](https://github.com/andras-k/ax-edge-editor/releases/latest)** and under *Assets* download the zip for your computer:

| Computer | File |
|---|---|
| Windows 10/11 (64-bit) | `AX-Edge-Editor-<version>-win-x64.zip` |
| Mac with Apple Silicon (M1, M2, M3, …) | `AX-Edge-Editor-<version>-osx-arm64.zip` |
| Mac with an Intel processor | `AX-Edge-Editor-<version>-osx-x64.zip` |

Not sure which Mac you have? Apple menu  → *About This Mac*: "Chip Apple M…" means Apple Silicon, "Processor Intel…" means Intel.

Nothing else needs to be installed.

## Windows

1. Unzip the file (right-click → *Extract All…*) into a folder of your choice, e.g. `Documents\AX Edge Editor`.
   Don't run the app from inside the zip.
2. Run **`AX Edge Editor.exe`**.
3. The app is not code-signed, so the first time Windows SmartScreen may show *"Windows protected your PC"*.
   Click **More info → Run anyway**. This is needed only once.

## macOS

1. Unzip the file (double-click it) and move **AX Edge Editor** into **Applications**.
2. Open it. The app is not notarized by Apple, so macOS blocks the first start
   (*"AX Edge Editor" cannot be opened…* / *Apple could not verify…*). Click **Done** / **OK**.
3. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the message about AX Edge Editor, then confirm with your password.
   From then on it starts normally.

If you're comfortable with Terminal, this does the same:

```bash
xattr -dr com.apple.quarantine "/Applications/AX Edge Editor.app"
```

## Updating

When a new version is out, the app tells you at startup (*A new version is available*) and the sidebar shows a *Version x.y.z is out* button. Click **Download the new version**, download the new zip and replace the old app with it (Windows: unzip over the old folder or into a new one; macOS: replace the app in Applications).

Your settings, library cache, PC libraries and backups are stored outside the app folder, so they are kept. (The update check only asks GitHub for the newest version number; nothing about you is sent.)

## Trying it without the instrument

Without an AX-Edge connected you can pick **Virtual AX-Edge** in the *Connection* menu. It works on top of the newest backup, and all writes go to memory only – handy for looking around.

Next: **[[Connecting the AX-Edge|Connecting]]**
