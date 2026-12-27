<div align="center">

<img src="images/icon.png" width="112" alt="LiteOverlay icon">

# LiteOverlay

**A tiny performance overlay for Windows games.**<br>
See your FPS, latency and PC stats on one line, without slowing the game down or getting in the way.

[![Latest release](https://img.shields.io/github/v/release/ServerNoob/LiteOverlay-releases?label=release&color=4F8DFF)](https://github.com/ServerNoob/LiteOverlay-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/ServerNoob/LiteOverlay-releases/total?color=5CD672)](https://github.com/ServerNoob/LiteOverlay-releases/releases)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-46B8FF)

[**Download**](#download) · [What's new](CHANGELOG.md) · [Report a problem](https://github.com/ServerNoob/LiteOverlay-releases/issues)

<img src="images/hero.png" alt="LiteOverlay over a sample 3D scene: GPU 33% and 43°C, VRAM, CPU, RAM, 144 FPS and 17.8 ms render latency on one line">

</div>

## What it does

- **Frame rate.** FPS, frame time and 1% lows, with an optional graph
- **Latency.** How long a frame takes to reach the screen, and how long your input takes to show
- **Your PC.** GPU usage, temperature, clock, power, fan and VRAM, plus CPU and RAM
- **Stays out of the way.** Clicks go straight through it, and **Alt+R** shows or hides it
- **Leaves the game alone.** It never touches the game or hooks your input
- **Follows windows.** It moves with a windowed game while you drag it

### One line or rows

Use one line across the top, or rows in any corner, in your own colors.

<div align="center">
<img src="images/rows.png" width="560" alt="LiteOverlay as rows with orange labels, a frame time graph, and GPU clock and power">
</div>

### Show only what you want

Pick each stat, the colors, how see-through it is, the font and the position. Double-click the tray icon to open Settings.

<div align="center">
<img src="images/settings.png" width="560" alt="The settings window, with a checkbox for each stat and options for look, position and updates">
</div>

## Download

1. Go to the [latest release](https://github.com/ServerNoob/LiteOverlay-releases/releases/latest).
2. Under **Assets**, download `LiteOverlay-<version>.zip`.
3. Right-click the zip, choose **Extract All**, and put the `LiteOverlay` folder somewhere you own, like Documents.
4. Open `LiteOverlay.exe`. It sits in the tray, next to the clock.
5. For FPS and latency, right-click the tray icon and choose **Run as administrator**. Then tick
   **Start with Windows**, so it starts that way every time without asking.

Windows may show a SmartScreen warning the first time, because the app isn't signed. Choose **More info → Run anyway**.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Administrator rights for FPS and latency, because Windows only gives frame timing to apps that have them. The other stats work without.
- An NVIDIA graphics card for GPU temperature, clock, power and fan. On other cards you still get GPU usage and VRAM.

## Good to know

- It works over windowed and borderless games, and over "fullscreen" in most modern games. A few games use true exclusive
  fullscreen, which hides it. Switch those to borderless.
- Your settings stay on your PC. The only thing it goes online for is updates, from GitHub.

## Updating

LiteOverlay checks for a new version once a day and tells you when there is one. Click the notification to see what's new
and update. Your settings are kept. You can turn the daily check off in Settings.

On version 1.0.0? Download the latest zip once and replace the files in your `LiteOverlay` folder. After that it updates itself.

## License

LiteOverlay is free to use. See [LICENSE.txt](LICENSE.txt). It includes Intel PresentMon and other open-source components,
which have their own licenses. See `THIRD-PARTY-NOTICES.txt` in the download.
