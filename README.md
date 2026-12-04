<p align="center"><img src="logo.png" alt="Keyflare logo" width="200"></p>

<h1 align="center">Keyflare</h1>

<p align="center"><b>One lightweight RGB app for your keyboard. No bloat, no account, no brand lock-in.</b></p>

<p align="center">
  <a href="https://volkov-dev.github.io/keyflare-rgb/"><b>Website</b></a> ·
  <a href="../../releases/latest"><b>Download for free</b></a> ·
  <a href="https://openrgb.org/devices.html">Is my keyboard supported?</a> ·
  <a href="https://ko-fi.com/keyflare">Support on Ko-fi</a>
</p>

<p align="center"><img src="media/readme-rainbow.gif" alt="Keyflare lighting up a keyboard" width="800"></p>

---

## Tired of your keyboard's RGB software?

Armoury Crate, iCUE, Synapse, G HUB: every brand wants you to install its own heavy suite. That usually means background services, sign-ins and forced updates, all just to light up a keyboard.

**Keyflare is the simple alternative.**

- 🪶 **Lightweight.** About 60 MB of memory, sitting quietly in your tray.
- 🚫 **No bloatware.** No account, no telemetry, no ads, no extra services.
- 🔀 **One app for many brands.** Works with hundreds of keyboards from ASUS, Corsair, Razer, Logitech, SteelSeries, HyperX and more, through [OpenRGB](https://openrgb.org).
- 💸 **Free to use.** No subscription. Pro is a one-time unlock if you want the extras.
- ✨ **Actually fun.** 16 effects, music-reactive lighting, and keys that light up as you type.

## See it live

Pick an effect and your keyboard changes on the spot. Filmed on real keyboards.

| Switch effects live | Lights that follow your game | Keys react as you type (Pro) |
|:---:|:---:|:---:|
| <img src="media/readme-live-fire.gif" width="240" alt="Picking the Fire effect and the keyboard turning red"> | <img src="media/readme-music-gaming.gif" width="240" alt="Music effect reacting to a game"> | <img src="media/readme-key-reactions.gif" width="240" alt="Keys lighting up while typing"> |

## Features

| Free, forever | Keyflare Pro ($5 or more, one-time) |
|---|---|
| 16 effects: Static, Breathing, Spectrum Cycle, Rainbow Wave, Rainbow Spiral, Gradient Wave, Starry Night, Confetti, Rain, Matrix, Fire, Aurora, Plasma, Ocean, Scanner, Music Pulse | **Key Reactions**: Key Fade, Ripple, Cross, Spread and Typing Heatmap on your real keyboard |
| Live on-screen keyboard preview | **Every music effect**: Spectrum, Center Bars, Music Rainbow |
| Unlimited profiles, import and share | **Auto-switch profiles** when a game or app is in front |
| Tray app, start at login, hotkeys, idle lights-off | No reminders, ever |

Everything free stays free. Pro is a one-time purchase, not a subscription, and it's how you help keep Keyflare going.

## Get started in 2 minutes

1. **Close your old RGB app** (Armoury Crate, iCUE, Synapse, SignalRGB). Only one app can control your keyboard at a time.
2. **Download** for your system from [Releases](../../releases/latest):
   - **Windows:** `Keyflare-Setup.exe`. It sets up OpenRGB for you.
   - **macOS:** `Keyflare-macOS.zip`. Unzip, move to Applications, then right-click > Open the first time.
   - **Linux:** `Keyflare-Linux.tar.gz`. Extract and run `./Keyflare`.
3. **Pick an effect.** That's it.

> Windows may show "Windows protected your PC" because the app isn't code-signed yet. Click **More info > Run anyway**. You can scan any download on [VirusTotal](https://www.virustotal.com) first.

## Compatibility

Keyflare works with **any keyboard that OpenRGB supports**.

- **Check your keyboard:** [openrgb.org/devices.html](https://openrgb.org/devices.html) (the official, always up-to-date list)
- **Tested by the developer:** ASUS ROG Strix Scope II X
- **Not listed?** Request it on [OpenRGB's issue tracker](https://codeberg.org/OpenRGB/OpenRGB/issues). Once OpenRGB supports it, Keyflare does too.
- Per-key effects need a per-key RGB keyboard. Zone-lit keyboards show effects by zone.

| | Windows 10/11 | macOS | Linux |
|---|---|---|---|
| Status | Full support | Beta | Beta |
| OpenRGB | Installed automatically | Install [OpenRGB](https://openrgb.org) to Applications | Install OpenRGB (AppImage or your distro's package) with its udev rules |
| Key Reactions | Yes | Allow Input Monitoring + Accessibility | X11 sessions (Wayland blocks key detection) |
| Auto-switch by app | Yes | Not yet | Not yet |

## Privacy

Keyflare listens for key presses only to light up the matching key. It never records, stores or sends what you type. It only goes online to check a Pro license key with Polar, and once a day to look for a new version on GitHub (you can turn that off in Settings).

## Help Keyflare grow

- ⭐ **Star this repo.** It helps other people find it.
- 🐛 **Report bugs or ask for effects** in [Issues](../../issues).
- 💜 **Tip on [Ko-fi](https://ko-fi.com/keyflare)** or grab **Pro** inside the app.

## License

Keyflare is free to use. © 2026 Volkov-Dev. All rights reserved. See the [license](LICENSE.txt) for the full terms.

Keyflare uses [OpenRGB](https://openrgb.org) (GPLv2) as its lighting engine. OpenRGB is downloaded separately and runs as its own program. Keyflare is not affiliated with ASUS, Corsair, Razer, Logitech or any other brand mentioned here.
