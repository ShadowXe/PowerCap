<p align="center">
  <img src="docs/icon.png" width="96" alt="Power Cap icon">
</p>

<h1 align="center">Power Cap</h1>

<p align="center">
  Run your NVIDIA graphics card and your CPU at the wattage <i>you</i> pick, with an in-game overlay to watch it happen.<br>
  Made by <a href="https://github.com/ShadowXe">ShadowXe</a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the latest release</b></a> &nbsp;·&nbsp;
  <a href="../../issues/new">Report a bug or suggest something</a>
</p>

<p align="center">
  <img src="docs/overview.png" width="860" alt="Power Cap overview page">
</p>

---

## Why I made this

My RTX 5090 is rated for 575 W. In most of the games I play, it doesn't need anything close to that. The last few frames come at a huge cost in heat, fan noise and electricity, and I'd rather keep those watts. I wanted the card to sit at around 200 W and stay there, without overclocking tools, voltage curves or anything that could hurt the hardware.

NVIDIA's own settings won't let you set a power limit that low on a 5090 (the floor is 400 W), and the Windows CPU options are buried three menus deep. So I built a small app that handles both in one place and puts everything back the way it was when you're done. I've tested it on my own PC with an RTX 5090, and every change it makes is recorded in its activity log so you can see exactly what it did.

## What it does

**Graphics card**
- Pick a power target with a slider, anywhere from 200 W up to your card's stock limit. It physically can't go above stock.
- At or above the card's minimum power limit, Power Cap uses the card's own power limit.
- Below that minimum (400 W on a 5090), it caps the core clock and adjusts it every second so the card stays at your target. At a lower clock, the card also picks a lower voltage from its own factory table.

**Processor**
- Turbo Boost on/off, energy performance preference, maximum clock speed and the number of active cores, all in the same spirit as tools like QuickCPU.
- An optional package power target (similar to a long-term PL1 limit): Power Cap reads the real package power from Windows' energy meter and adjusts the clock limit to hold it.

**In-game overlay**
- A small bar on top of your game that looks like this: `144 | GPU 97% 62° | CPU 35% 55° | RAM 12.4/32`
- Show any combination of FPS, GPU, CPU and RAM. Pick a corner, a size and which display, and use the opacity slider to make it as faint as you want. The background fades faster than the text, so the numbers stay readable.
- Show or hide it anytime with **Alt + T**.

**Everything else**
- Live gauges and two-minute graphs for temperature, load and power on both chips.
- Six themes: Graphite, Midnight, Obsidian, Ember, Emerald and a light one called Daylight.
- Optional start with Windows. It opens with limits **off**; nothing changes until you press *Apply limits*.
- Lives in the system tray and stays out of the way. The activity log records every change it makes, with a timestamp.

<p align="center">
  <img src="docs/gpu.png" width="420" alt="GPU page">
  <img src="docs/settings.png" width="420" alt="Settings page with the overlay options">
</p>
<p align="center">
  <img src="docs/cpu.png" width="420" alt="CPU page">
  <img src="docs/light.png" width="420" alt="The light Daylight theme">
</p>

## Is it safe for my hardware?

This was the whole point, so here's exactly what it touches and what it doesn't.

- **GPU:** it only *lowers* two things: the power limit and the maximum core clock. It goes through NVML, NVIDIA's own driver library (the same one `nvidia-smi` uses). It never touches voltage, clock offsets, memory clocks, fans or the VBIOS, and it can't set a limit above your card's stock value. Running a card under its stock power limit is the opposite of overclocking. It runs cooler and quieter.
- **CPU:** it only uses the documented Windows processor power settings, the same ones you'd find in *Power Options > Advanced settings*. No kernel driver, no writes to CPU registers, no voltage changes. The limits go into a temporary copy of your power plan, so your own plan is never edited.
- **Getting back to stock:** press *Remove limits* or close the app, and everything goes back to how it was. If the PC crashes or loses power while limits are on, GPU limits clear on reboot, and Power Cap switches your power plan back the next time it starts.

## Requirements

- Windows 11, 64-bit
- .NET Framework 4.x (already included with Windows)
- An NVIDIA graphics card with a current driver for the GPU features. The CPU features work with Intel and AMD processors, though a few options (like energy preference) depend on what your CPU supports.
- Administrator rights. Power limits are system settings, so Windows asks once when the app starts. If you turn on *Start with Windows*, it starts at sign-in without the prompt.
- Optional: [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) running in the background if you want CPU temperatures. Windows doesn't expose them on its own, and I didn't want to ship a kernel driver just for one number.

## Getting started

1. Download `Power-Cap-3.0.zip` from the [Releases](../../releases/latest) page and extract it anywhere, for example `C:\Tools\Power Cap`.
2. Run `PowerCap.exe`. The app isn't code-signed yet, so Windows SmartScreen may warn you the first time. Click *More info*, then *Run anyway*.
3. Go to the **GPU** page, turn it on and set your target. Do the same on the **CPU** page if you want.
4. Press **Apply limits**. Press **Remove limits** whenever you want stock behaviour back.

Settings and the log are saved next to the exe, so the whole folder is portable. To uninstall, untick *Start with Windows*, exit from the tray icon and delete the folder.

## About the overlay

<p align="center">
  <img src="docs/overlay.png" width="620" alt="The in-game overlay, full and compact">
</p>

The FPS counter reads the frame "present" events that DirectX already reports to Windows, the same technique Intel's PresentMon uses. Nothing gets injected into the game and no game files are touched. That should keep it out of anti-cheat trouble, but I can't promise that for every game.

A few things to know:
- It works in windowed and borderless fullscreen. Exclusive fullscreen can draw over it, so switch the game to borderless if you don't see it.
- FPS works for DirectX 9 through 12 games. Some Vulkan and OpenGL games don't report through the same path, and you'll see `--` instead of a number.
- The bar can't be clicked, so it never steals focus from your game.

## FAQ

**Will a lower power target cost me FPS?**
Usually some, but much less than you'd expect. The top of the power curve is where a card burns the most watts for the fewest extra frames. Try your own games and watch the overlay.

**Does the GPU limit stay after I restart?**
No. NVIDIA power limits always reset at reboot. Start Power Cap again and press *Apply limits*, or turn on *Start with Windows* so it's there when you need it.

**Why is the CPU temperature blank?**
Windows doesn't provide it. Start LibreHardwareMonitor and the number shows up within a few seconds.

**Can I use it on an AMD or Intel graphics card?**
Not for the GPU limits right now. The CPU page, the overlay and the monitoring still work.

## Feedback

Found a bug or have an idea? Use the **Feedback** button in *Settings*. It opens a pre-filled issue here on GitHub that you can check before posting. You can also [open an issue](../../issues/new) directly. Screenshots and the relevant lines from `PowerCap.log` help a lot.

## License

The source code is not public. See [LICENSE](LICENSE) for the full terms.

Made by [ShadowXe](https://github.com/ShadowXe).

© 2026 ShadowXe. All rights reserved.
