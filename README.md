# Mac-Style VSCode & Ubuntu Shortcuts for AutoKey

This repository contains AutoKey scripts to replicate macOS-style keyboard shortcuts on Ubuntu, including VSCode-specific and general text editing shortcuts.

---

## Installation

1. Install AutoKey on Ubuntu:
```bash
sudo apt install autokey-gtk
# or for KDE
sudo apt install autokey-qt
```
2. Copy the scripts into your AutoKey data folder:
```
~/.config/autokey/data/
```
3. Disable the GNOME keybinding that conflicts with the mapped hotkeys. See the table below.
   

## Mapped Shortcuts
| Name                   | Ubuntu Shortcut | Mapped Hotkey  |
| ---------------------- | --------------- | -------------- |
| Copy                   | Ctrl+C          | Super+C        |
| Paste                  | Ctrl+V          | Super+V        |
| Cut                    | Ctrl+X          | Super+X        |
| Undo                   | Ctrl+Z          | Super+Z        |
| Redo                   | Ctrl+Shift+Z    | Super+Shift+Z  |
| Select All             | Ctrl+A          | Super+A        |
| Find                   | Ctrl+F          | Super+F        |
| Replace                | Ctrl+H          | Super+Alt+F    |
| Comment Line           | Ctrl+/          | Super+/        |
| Format Document        | Ctrl+Shift+I    | Super+Shift+F  |
| Rename Symbol          | F2              | F2             |
| Go to Line             | Ctrl+G          | Super+G        |
| Move Line Up           | Alt+Up          | Alt+Up         |
| Move Line Down         | Alt+Down        | Alt+Down       |
| Duplicate Line         | Shift+Alt+Down  | Shift+Alt+Down |
| Select Next Occurrence | Ctrl+D          | Super+D\*      |
| Open Terminal          | Ctrl+\`         | Super+\`       |
| New Tab                | Ctrl+T          | Super+T        |
| Close Tab              | Ctrl+W          | Super+W        |
| New Window             | Ctrl+N          | Super+N        |
| Select Next Word       | Ctrl+Right      | Alt+Right      |
| Select Previous Word   | Ctrl+Left       | Alt+Left       |
| Move After Right Word  | Ctrl+Alt+Right  | Alt+Ctrl+Right |
| Move Before Left Word  | Ctrl+Alt+Left   | Alt+Ctrl+Left  |
| Search Files VSCode    | Ctrl+P          | Super+P        |
