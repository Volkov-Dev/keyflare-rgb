<p align="center"><img src="logo.png" alt="Keyflare RGB logo" width="200"></p>

<h1 align="center">Keyflare RGB</h1>

<p align="center"><b>One lightweight app for all your RGB. No bloat, no account, no subscription.</b></p>

<p align="center">
  <a href="https://volkov-dev.github.io/keyflare-rgb/"><b>Website</b></a> ·
  <a href="../../releases/latest"><b>Download for free</b></a> ·
  <a href="https://openrgb.org/devices.html">Is my device supported?</a> ·
  <a href="https://ko-fi.com/keyflare">Support on Ko-fi</a>
</p>

<p align="center"><img src="media/readme-rainbow.gif" alt="Keyflare RGB lighting up a keyboard" width="800"></p>

---

## Tired of a different RGB app for every brand?

Armoury Crate, iCUE, Synapse, G HUB: every brand wants you to install its own heavy suite. That usually means background services, sign-ins and forced updates, all just to turn some lights on.

**Keyflare RGB is the simple alternative.** It is free for your keyboard, and one optional upgrade lights up the rest of your setup.

- 🪶 **Lightweight.** About 60 MB of memory with a keyboard, sitting quietly in your tray.
- 🚫 **No bloatware.** No account, no telemetry, no ads, no extra services.
- 🔀 **One app for many brands.** Works with hundreds of devices from ASUS, Corsair, Razer, Logitech, SteelSeries, HyperX and more, through [OpenRGB](https://openrgb.org) (the free lighting engine Keyflare RGB uses).
- 💸 **Free to use, pay once for more.** No subscription, ever. Pro and ULTIMATE are one-time unlocks.
- ✨ **Actually fun.** 16 free effects, music-reactive lighting, and keys that light up as you type.

## See it live

Pick an effect and your keyboard changes on the spot. Filmed on real keyboards.

| Switch effects live | Lights that follow your game | Keys react as you type (Pro) |
|:---:|:---:|:---:|
| <img src="media/readme-live-fire.gif" width="240" alt="Picking the Fire effect and the keyboard turning red"> | <img src="media/readme-music-gaming.gif" width="240" alt="Music effect reacting to a game"> | <img src="media/readme-key-reactions.gif" width="240" alt="Keys lighting up while typing"> |

**Your whole setup in sync (ULTIMATE).** Keyboard, PC case and LED strip all follow one effect.

<p align="center"><img src="media/readme-ultimate-setup.gif" width="300" alt="A keyboard, a PC case and an LED strip changing color together"></p>

## Pick what fits you

| | **Keyflare RGB**<br>Free, forever | **Pro**<br>US$5, one time | **ULTIMATE**<br>US$10, one time |
|---|:---:|:---:|:---:|
| 16 effects, including Music Pulse | ✅ | ✅ | ✅ |
| Live on-screen keyboard preview | ✅ | ✅ | ✅ |
| Unlimited profiles, import and share | ✅ | ✅ | ✅ |
| Tray app, start at login, hotkeys, idle lights-off | ✅ | ✅ | ✅ |
| **Key Reactions**: Key Fade, Ripple, Cross, Spread, Typing Heatmap | | ✅ | ✅ |
| **Every music effect**: Spectrum, Center Bars, Music Rainbow | | ✅ | ✅ |
| **Auto-switch profiles** when a game or app is in front (Windows only) | | ✅ | ✅ |
| No support reminders | | ✅ | ✅ |
| **Your whole setup**: mouse, headset, mousepad, RAM, motherboard, graphics card, fans, coolers, LED strips | | | ✅ |
| **Lights on your home network**: WLED strips, Philips Hue (beta), Govee (beta) | | | ✅ |
| Every effect in sync across all your devices | | | ✅ |
| Lights up | Keyboard | Keyboard | Everything OpenRGB can see |

- **Everything free stays free.** Pro and ULTIMATE are one-time purchases, not subscriptions. They are how you help keep Keyflare RGB going.
- **ULTIMATE includes everything in Pro.** Already have Pro? Upgrade for just US$5 more.
- **Not sure about your gear?** The free app's Devices page lists exactly which of your devices ULTIMATE can light up, before you pay.
- Prices are in US dollars. You buy on the [website](https://volkov-dev.github.io/keyflare-rgb/#pricing) and unlock with a license key in the app.

## Get started in 2 minutes

1. **Close your old RGB app** (Armoury Crate, iCUE, Synapse, SignalRGB). Only one app can control your lights at a time.
2. **Download** for your system from [Releases](../../releases/latest):
   - **Windows:** `Keyflare-Setup.exe`. It sets up OpenRGB for you.
   - **macOS:** `Keyflare-macOS.zip`. Unzip, move to Applications, then right-click > Open the first time. On macOS 15 or newer, go to System Settings > Privacy & Security and click Open Anyway instead.
   - **Linux:** `Keyflare-Linux.tar.gz`. Extract and run `./Keyflare`.
3. **Pick an effect.** That's it.

> Windows may show "Windows protected your PC" because the app isn't code-signed yet. Click **More info > Run anyway**. You can scan any download on [VirusTotal](https://www.virustotal.com) first.

> The download and program files are still named `Keyflare`. That is on purpose, so updates keep working for everyone who installed it under the old name.

## Compatibility

**Keyboards (free, Pro and ULTIMATE).** Keyflare RGB works with any keyboard that OpenRGB supports: hundreds of models from all major brands.

**Everything else (ULTIMATE).** ULTIMATE lights up the other devices OpenRGB can see on your PC:

- Mice, headsets, headset stands and mousepads
- RAM, motherboards and graphics cards
- Fans, coolers, ARGB controllers and LED strips
- Cases, speakers, microphones and other accessories

**Lights on your home network (ULTIMATE).**

- **WLED** LED strips (WLED is free software many DIY light strips run)
- **Philips Hue** bulbs, through your Hue bridge (beta)
- **Govee** lights with "LAN Control" switched on in the Govee app (beta)

**Good to know, honestly:**

- No app supports every device ever made, and new products come out every week. Please check yours first: [openrgb.org/devices.html](https://openrgb.org/devices.html) is the official, always up-to-date list.
- **Tested by the developer:** ASUS ROG Strix Scope II X keyboard. Other devices rely on OpenRGB's support.
- **RAM or motherboard lights missing on Windows?** They may need [PawnIO](https://pawnio.eu/), a small free driver (a helper that lets Windows talk to those parts).
- **ARGB strips on a motherboard header** often report no lights until you tell the app how many LEDs the strip has. The Devices page asks you.
- **Hue lights change color smoothly, not instantly.** That is how Hue bridges work. Hue and Govee lights follow the overall color of your effect, and they stay off in the app until you switch them on.
- Per-key effects need a per-key RGB keyboard. Zone-lit keyboards show effects by zone.
- **Not listed?** Request it on [OpenRGB's issue tracker](https://codeberg.org/OpenRGB/OpenRGB/issues). Once OpenRGB supports it, Keyflare RGB does too.

| | Windows 10/11 | macOS | Linux |
|---|---|---|---|
| Status | Full support | Beta | Beta |
| OpenRGB | Installed automatically | Install [OpenRGB](https://openrgb.org) to Applications | Install OpenRGB (AppImage or your distro's package) with its udev rules |
| Key Reactions | Yes | Allow Input Monitoring + Accessibility | X11 sessions (Wayland blocks key detection) |
| Auto-switch by app | Yes | Not yet | Not yet |

## Privacy

**Does it record what I type?**
No. Keyflare RGB notices which key was pressed only to light up that key. It never records, stores or sends what you type.

**Do I need an account?**
No. There is no sign-in, no telemetry (usage tracking) and no ads.

**When does it go online?**
- To check a Pro or ULTIMATE license key with Polar, the payment provider.
- Once a day to look for a new version on GitHub. You can turn that off in Settings.

**What about network lights?**
With ULTIMATE, the app talks to the WLED, Hue and Govee lights you add, directly over your own home network. Nothing about them is sent anywhere else.

Full details: [Privacy Policy](https://volkov-dev.github.io/keyflare-rgb/legal.html#privacy) · [Terms](https://volkov-dev.github.io/keyflare-rgb/legal.html#terms) · [Refund Policy](https://volkov-dev.github.io/keyflare-rgb/legal.html#refunds)

## Support

- Email: [keyflarergb.support@gmail.com](mailto:keyflarergb.support@gmail.com)
- Bugs and effect ideas: [Issues](../../issues) (please don't post your license key)
- **14-day refund** if Pro or ULTIMATE doesn't work with your supported device and we can't fix it together. [Details](https://volkov-dev.github.io/keyflare-rgb/legal.html#refunds)

## Help Keyflare RGB grow

- ⭐ **Star this repo.** It helps other people find it.
- 🐛 **Report bugs or ask for effects** in [Issues](../../issues).
- 💜 **Tip on [Ko-fi](https://ko-fi.com/keyflare)** or grab **Pro** or **ULTIMATE** on the [website](https://volkov-dev.github.io/keyflare-rgb/#pricing).

## License

Keyflare RGB is closed source and free to use. © 2026 Volkov-Dev. All rights reserved. See the [license](LICENSE.txt) for the full terms. Keyflare RGB was previously called Keyflare.

Keyflare RGB uses [OpenRGB](https://openrgb.org) (GPLv2) as its lighting engine. OpenRGB is downloaded separately and runs as its own program. Keyflare RGB is not affiliated with OpenRGB, ASUS, Corsair, Razer, Logitech, SteelSeries, HyperX, Philips, Govee, WLED or any other brand mentioned here.
