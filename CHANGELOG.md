# Changelog

## 1.2.0

Fixes, most of them to make sure LiteOverlay does nothing in the background when it's hidden or closed. It looks the same and keeps your settings.

- PresentMon's background event tracing now stops when you exit or hide the overlay or switch to the desktop. Before, it could keep running and collecting events until you restarted your PC. If an older version left it running, it's stopped when you start this one as administrator
- Hiding the overlay now also stops its own frame tracking, so a hidden overlay does nothing
- Without administrator rights, latency says **needs admin** instead of a piece of an error message
- **Start with Windows** is only ticked if it starts this copy. If you've moved the folder, tick it again as administrator and it's corrected
- Single line layout: fixed a crash when nothing you'd picked was available, a missing space when only one stat is on, and the graph not showing on its own
- The settings window resizes properly when moved to a screen with different scaling, and a refresh rate you set by hand in the ini file is kept
- After switching apps, latency from the previous app is no longer shown for the new one
- Updates are only installed if GitHub provides a fingerprint to check the download against

## 1.1.0

LiteOverlay now keeps itself up to date.

- Once a day it checks for a new version and lets you know with a notification. Click it, or **Update to...** in the tray menu, to see what's new and update. LiteOverlay restarts on the new version, and your settings are kept
- Check any time with **Check for updates...** in the tray menu or **Check now** in Settings, or turn daily checks off there
- **Install from file...** in Settings installs a LiteOverlay zip you downloaded yourself
- Downloads are checked against GitHub's fingerprint of the file before anything is installed, and if an update can't be installed your current version is left as it was

## 1.0.0

The first release: a tiny, click-through performance overlay for whatever app or game is focused.

**What it shows**
- FPS, frame time and 1% lows, with an optional frame time graph
- Render latency (frame start to on screen) and input latency (input to photon, or NVIDIA Reflex PC latency in games that support it)
- GPU busy time, whether the game is CPU-bound or GPU-bound, and its present mode
- GPU usage, temperature, clock, power, fan speed and VRAM
- CPU usage, the busiest CPU thread and CPU clock, plus RAM
- The focused app's own CPU and RAM use, its name, and the time

**Look and placement**
- One line, NVIDIA-overlay style, or rows
- Pick each stat, the value, label and background colors, text and background opacity, font, size, bold and text shadow
- Pin it to any corner of the focused window or its monitor. It follows windowed apps smoothly while you drag them
- Alt+R shows or hides it, and it can hide itself from screenshots and recordings or when the focused app isn't rendering

**Light on your PC**
- Clicks go straight through it, it never takes focus, and it doesn't hook your input or touch the game, so anti-cheat isn't a concern
- It only measures what you've turned on, runs at low priority in Windows' efficiency mode, and redraws only when a number changes
