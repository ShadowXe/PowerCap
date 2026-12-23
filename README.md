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

Power Cap starts with whatever your PC already uses and changes nothing until you press **Apply** on a setting. Every setting has its own **Apply** button, which turns into **Reset** once applied (Reset puts back exactly what was there before), and a **Safety check** button that explains what the chosen value will do to performance and power, warns you when it's a bad idea, and tells you when it clashes with another setting and how to fix it. A **Managed** switch next to the GPU and CPU page titles lets you hand a part over to another tool completely: when it's off, Power Cap doesn't touch that part at all.

**Graphics card**
- Pick a power target with a slider, from about half of your card's stock limit (200 W on big cards) up to stock. It can't go above stock, and Reset never sets more than stock either.
- At or above the card's minimum power limit, Power Cap uses the card's own power limit.
- Below that minimum (400 W on a 5090), it caps the core clock and adjusts it every second so the card stays at your target. At a lower clock, the card also picks a lower voltage from its own factory table.

**Processor**
- Turbo Boost on/off, energy performance preference, maximum clock speed and the number of active cores, all in the same spirit as tools like QuickCPU.
- Long-term (PL1-style, averaged over 28 seconds) and short-term (PL2-style) package power targets: Power Cap reads the real package power from Windows' energy meter and adjusts the clock limit to hold them. It never changes the processor's own PL1/PL2 settings.

**In-game overlay**
- A small bar on top of your game that looks like this: `144 | GPU 97% 62° | CPU 35% 55° | RAM 12.4/32`
- Show any combination of FPS, GPU, CPU and RAM. Pick a corner and a size, put it on one display or on all of them, and use the opacity slider to make it as faint as you want. The background fades faster than the text, so the numbers stay readable.
- **Rotate (OLED care)** moves it to the next corner every 5 minutes, and in any position it slides out of the way when your mouse comes close, then comes back.
- Show or hide it anytime with **Alt + T**.

**Shortcuts that work inside games**
- **Alt + T** shows or hides the overlay.
- **Alt + Y** turns your applied limits off and back on. A small "Limits on" or "Limits off" mark appears on screen for a second so you know it worked.
- Both are just the defaults. You can change them, or turn them off, in Settings > Shortcuts.

**Everything else**
- Live gauges and two-minute graphs for temperature, load and power on both chips, ten-minute power history charts, and session totals (energy used, highest temperatures).
- In English, Arabic (fully right-to-left), Chinese, Japanese, Korean, Russian, French and Spanish.
- A System page with your Windows version and build, CPU model and microcode, graphics driver and VBIOS, each memory stick, motherboard and BIOS version, every drive with its firmware, and your displays. *Copy all* puts it on the clipboard, handy when you ask for help somewhere.
- Six themes: Graphite, Midnight, Obsidian, Ember, Emerald and a light one called Daylight.
- Optional start with Windows. It opens with limits **off**; nothing changes until you press *Apply*.
- Lives in the system tray and stays out of the way. The activity log records every change it makes, with a timestamp.
- Keeps itself up to date from this page. When a new version is out, Power Cap tells you; one click downloads it, checks it against GitHub's checksum, installs it and restarts with your settings. You can also choose *Remind me later*, or turn the check off.

<p align="center">
  <img src="docs/gpu.png" width="420" alt="GPU page">
  <img src="docs/settings.png" width="420" alt="Settings page with the overlay options">
</p>
<p align="center">
  <img src="docs/cpu.png" width="420" alt="CPU page">
  <img src="docs/light.png" width="420" alt="The light Daylight theme">
</p>
<p align="center">
  <img src="docs/arabic.png" width="860" alt="Power Cap in Arabic, laid out right to left">
</p>

## Is it safe for my hardware?

This was the whole point, so here's exactly what it touches and what it doesn't.

- **GPU:** it only *lowers* two things: the power limit and the maximum core clock. It goes through NVML, NVIDIA's own driver library (the same one `nvidia-smi` uses). It never touches voltage, clock offsets, memory clocks, fans or the VBIOS, and it can't set a limit above your card's stock value. Running a card under its stock power limit is the opposite of overclocking. It runs cooler and quieter.
- **CPU:** it only uses the documented Windows processor power settings, the same ones you'd find in *Power Options > Advanced settings*. No writes to CPU registers, no voltage changes. The limits go into a temporary copy of your power plan, so your own plan is never edited, and settings you didn't apply keep your plan's own values.
- **CPU temperature:** read with the built-in LibreHardwareMonitor library through PawnIO, a signed, open-source driver. Power Cap uses it only to read sensors, and installs it only if you agree (a box in the installer, or a button on the CPU page).
- **Getting back:** press *Reset*, or exit with "Reset all limits when Power Cap exits" on (the default), and everything goes back to how it was. If the PC crashes or loses power while limits are on, GPU limits clear on reboot, and Power Cap undoes anything left over the next time it starts (or when you uninstall it).

## Requirements

- Windows 11, 64-bit
- .NET Framework 4.x (already included with Windows)
- An NVIDIA graphics card with a current driver for the GPU features. The CPU features work with Intel and AMD processors, though a few options (like energy preference) depend on what your CPU supports.
- Administrator rights. Power limits are system settings, so Windows asks once when the app starts. If you turn on *Start with Windows*, it starts at sign-in without the prompt.
- For CPU temperatures: the PawnIO driver, included (Power Cap offers to install it). No separate LibreHardwareMonitor needed.

## Getting started

1. Download `Power-Cap-3.0-Setup.exe` from the [Releases](../../releases/latest) page and run it. The installer isn't code-signed yet, so Windows SmartScreen may show "Windows protected your PC" the first time. Click *More info*, then *Run anyway*.
2. Install. Power Cap goes into `Program Files`, gets a Start menu shortcut (and a desktop one if you want), and from then on opens without a UAC prompt.
3. Go to the **GPU** page, set your target, press **Safety check** if you want to know what to expect, then **Apply**. Do the same for any setting on the **CPU** page.
4. Press **Reset** on a setting to put back what was there before, or **Alt + Y** to turn all applied limits off and back on.

Prefer no installer? Download `PowerCap.exe`: it's the whole app in one file. Settings and the log are kept in `C:\ProgramData\Power Cap`. *Start with Windows* needs the installed version.

To uninstall, use *Settings > Apps > Installed apps* in Windows, or *Uninstall Power Cap* in the install folder. It puts your GPU and CPU back to how they were first, then removes the app, its shortcuts and its scheduled tasks.

## About the overlay

<p align="center">
  <img src="docs/overlay.png" width="620" alt="The in-game overlay, full and compact">
</p>

The FPS counter reads the frame "present" events that DirectX and the Windows graphics kernel already report, the same technique Intel's PresentMon uses. Nothing gets injected into the game and no game files are touched. That should keep it out of anti-cheat trouble, but I can't promise that for every game.

A few things to know:
- It works in windowed and borderless fullscreen. Exclusive fullscreen can draw over it, so switch the game to borderless if you don't see it.
- FPS works for DirectX 9 through 12 games, and for Vulkan and OpenGL games through the graphics kernel. It keeps following the game when you click a window on another display. `--` means nothing is drawing frames right now. Browsers and apps built like them (Discord, for example) also show `--`, because they draw in a separate process.
- The bar can't be clicked, so it never steals focus from your game.

## FAQ

**Will a lower power target cost me FPS?**
Usually some, but much less than you'd expect. The top of the power curve is where a card burns the most watts for the fewest extra frames. Try your own games and watch the overlay.

**Does the GPU limit stay after I restart?**
No. NVIDIA power limits always reset at reboot. Start Power Cap again and press *Apply* (or Alt + Y), or turn on *Start with Windows* so it's there when you need it.

**Why is the CPU temperature blank?**
Windows doesn't provide it. Install the PawnIO driver from the CPU page (or tick the box in the installer) and the number shows up within a few seconds.

**Can I use it on an AMD or Intel graphics card?**
Not for the GPU limits right now. The CPU page, the overlay and the monitoring still work.

## Feedback

Found a bug or have an idea? Use the **Feedback** button in *Settings*. It sends your message straight to me from the app; no account needed, and system details are only included if you tick the box. You can also [open an issue](../../issues/new). Screenshots and the relevant lines from `PowerCap.log` help a lot.

## License

Power Cap is free to use, but it is closed source: this repository holds the page, the documentation and the releases, not the source code. See [LICENSE](LICENSE) for the full terms. Power Cap includes LibreHardwareMonitorLib (MPL 2.0) and the PawnIO setup (GPL 2.0) unmodified, and an Arabic font based on IBM Plex Sans Arabic (OFL 1.1); see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The PawnIO source is attached to every release that includes its setup.

Made by [ShadowXe](https://github.com/ShadowXe).

© 2026 ShadowXe. All rights reserved.
