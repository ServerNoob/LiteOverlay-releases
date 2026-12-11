# LiteOverlay

A tiny performance overlay for Windows games. It shows your FPS, latency and PC stats on one line,
stays out of the way, and costs next to nothing.

```
GPU 97% 65°C | VRAM 8.1/24GB | CPU 23% | RAM 15.7/64GB | FPS 144 6.9ms 1% 118 | LAT render 19.4ms input 24.0ms
```

- FPS, frame time and 1% lows, with an optional frame time graph
- Render latency and input latency (or NVIDIA Reflex PC latency in games that support it)
- GPU usage, temperature, clock, power, fan and VRAM; CPU usage, busiest thread and clock; RAM
- Choose every stat, the colors, background and text opacity, font and corner. One line or rows
- Clicks go straight through it, and it never touches the game or your input, so anti-cheat isn't a concern

## Download

1. Go to the [latest release](https://github.com/ServerNoob/LiteOverlay-releases/releases/latest).
2. Under **Assets**, download `LiteOverlay-<version>.zip`.
3. Right-click the zip, choose **Extract All**, and put the `LiteOverlay` folder somewhere you own, like Documents.
4. Open `LiteOverlay.exe`. It sits in the tray: double-click the icon for settings.
5. For FPS and latency, right-click the tray icon and choose **Run as administrator**. Then tick
   **Start with Windows**, so it starts that way every time without asking.

**Alt+R** shows or hides the overlay.

## Requirements

- Windows 10 or Windows 11, 64-bit
- Administrator rights for FPS and latency. Windows only gives frame timing to elevated apps.
  GPU, CPU and RAM stats work without it.
- GPU temperature, clock, power and fan need an NVIDIA graphics card. On other cards, LiteOverlay shows GPU usage and VRAM.

## Good to know

- Works over borderless and windowed games, and over "fullscreen" in modern games. True exclusive fullscreen
  (rare today) hides every overlay that doesn't inject into the game. Switch the game to borderless there.
- Turn on **Present mode** in settings to check that the overlay adds no latency. `HW Independent Flip`
  or another `HW` mode means it doesn't.

## Updating

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the
[releases page](https://github.com/ServerNoob/LiteOverlay-releases/releases).

LiteOverlay checks for new versions once a day and shows a notification when one is out. Click it, or
**Update to...** in the tray menu, then **Yes**, and it restarts on the new version with your settings kept.
You can also use **Check for updates...** in the tray menu, turn daily checks off in **Settings → Updates**, or
use **Install from file...** there with a zip downloaded from this page.

On version 1.0.0, which can't update itself yet, download the new zip once and replace the files in your
`LiteOverlay` folder. Your settings are kept in `LiteOverlay.ini`.

## License

LiteOverlay is free to use. See [LICENSE.txt](LICENSE.txt). It includes Intel PresentMon, which is licensed
under the MIT License; see `THIRD-PARTY-NOTICES.txt` in the download.

Found a problem? [Open an issue](https://github.com/ServerNoob/LiteOverlay-releases/issues).
