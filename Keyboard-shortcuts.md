The editor can be used without the mouse for the most common steps. On **macOS** the shortcuts use **⌘ Command**, on **Windows** **Ctrl** – the tooltips of the buttons always show the keys of your system.

## The menu bar on macOS

On a Mac the app has its own menus at the top of the screen, and they list the same shortcuts as the tables below:

- **AX Edge Editor** → **About AX Edge Editor** shows the version you are running, with links to this guide and to the project on GitHub. **Hide**, **Quit** and the rest are the usual macOS items.
- **Program** – **Save**, **Compare A/B**, **Previous program**, **Next program**.
- **Edit** – **Undo**, **Redo**. With the cursor in a text field (program name, tempo) they undo your typing there.
- **View** – **Program**, **Library**, **Backups**, **System** (⌘1–⌘4).
- **Window** – **Minimize** (⌘M) and **Zoom**.
- **Help** – opens this guide, or **Report a Problem** on GitHub.

The menu names follow the app language (**English** or **Čeština**). The macOS items **Services**, **Hide**, **Hide Others**, **Show All** and **Quit** stay in English.

## Anywhere in the app

| Windows | macOS | What it does |
|---|---|---|
| **Ctrl+1** | **⌘1** | Opens **Program** (the program editor). |
| **Ctrl+2** | **⌘2** | Opens **Library**. |
| **Ctrl+3** | **⌘3** | Opens **Backups**. |
| **Ctrl+4** | **⌘4** | Opens **System**. |
| **Ctrl+S** | **⌘S** | Saves what you are editing: on the **Program** screen the same as **Save to P…**, on the **System** screen the same as **Write to the unit…** (you still confirm with **Write**). Does nothing when there is nothing unsaved. |

## In the program editor

These only work while the **Program** screen is shown.

| Windows | macOS | What it does |
|---|---|---|
| **Ctrl+Z** | **⌘Z** | **Undo** – takes the last edit back. |
| **Ctrl+Y** or **Ctrl+Shift+Z** | **⇧⌘Z** | **Redo** – puts an undone edit back. |
| **Ctrl+B** | **⌘B** | **A/B** – with **Live** on, switches between the saved version of the program (played by the unit and shown in the editor) and your edits. Does nothing without unsaved edits. |
| **PgUp** (or **Ctrl+PgUp**) | **PgUp** (or **⌘PgUp**) | Previous program – the same as **‹** in the top bar. |
| **PgDn** (or **Ctrl+PgDn**) | **PgDn** (or **⌘PgDn**) | Next program – the same as **›**. |

How undo counts steps:

- One action is one step – for example a whole slider drag or a dragged zone bar.
- Undo and redo are edits like any other: they change the *unsaved* count and, with **Live** on, are sent to the unit right away.
- **Revert** and opening another program start the history afresh. After **Save** you can still undo – the result is then unsaved again.

> On a Mac keyboard without **PgUp** / **PgDn** keys, press **fn+↑** / **fn+↓**.

## In the Library

| Windows | macOS | What it does |
|---|---|---|
| **Alt+↑** / **Alt+↓** | **⌥↑** / **⌥↓** | Moves the selected program one slot up / down on the unit – the keyboard alternative to dragging. |
| hold **Ctrl** while dropping | hold **⌃ Control** while dropping | Copies the program instead of moving it (within the unit). |
| **Esc** | **Esc** | Cancels a drag in progress. |
| **Delete** | **Delete** (fn+⌫) | Removes the selected program from an open PC library (right list). |

See [[Library]] for dragging and rearranging programs.

## With the mouse or trackpad

- **Key zones** (Program → **Parts & zones**): when the keyboard is wider than the window, swipe sideways on the trackpad or hold **Shift** and turn the mouse wheel to scroll it. A plain wheel scrolls the page. See [[Program editor|Program-editor]].

## When a shortcut seems not to work

- A **text field** that has the cursor keeps its own keys: **⌘Z / Ctrl+Z** in the program name undoes your typing there, not an edit of the program. Click outside the field first.
- In a **list** or on a **slider** that has focus, **PgUp / PgDn** and the arrow keys move within it. Click an empty spot of the window to take the focus away.
- In a [[tone editor|Tone-editor]] window, **Undo** and **Redo** act on that tone's edits. In the main window, undo, redo and the program shortcuts only act on the **Program** screen; **Ctrl+S / ⌘S** only when something is unsaved.
