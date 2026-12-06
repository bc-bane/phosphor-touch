# Phosphor Touch Releases

Official host desktop companion app for **Phosphor** — turning your iPad into a wired or wireless second display with touch, trackpad and keyboard control.

[![Releases](https://img.shields.io/github/v/release/bc-bane/phosphor-touch?color=brightgreen&label=Latest%20Release)](https://github.com/bc-bane/phosphor-touch/releases/latest)
[![Platforms](https://img.shields.io/badge/Platforms-macOS%20%7C%20Windows-blue)](https://github.com/bc-bane/phosphor-touch/releases)

---

## 🚀 Overview

**Phosphor Touch** is a lightweight menu bar / system tray utility that runs silently on your computer. When connected to the **Phosphor** tablet app over local Wi-Fi, it seamlessly translates touch gestures, taps, trackpad navigation, and keyboard input into native operating system events.

* 🖥️ **Display host** — extend or mirror your Mac/PC to the iPad at up to 60 fps with audio, over Wi-Fi or wired USB-C
* ⚡ **Low-latency touch** over a local WebSocket event stream
* 📡 **Easy pairing** — Bonjour discovery, QR code, or short pairing code
* 🖥️ **Multi-Display & Resolution Aware** (Dynamic geometry synchronization)
* 🪟 **macOS & Windows Support**

---

## 📥 Downloads & Installation

Get the latest release for your operating system from the **[Releases Page](https://github.com/bc-bane/phosphor-touch/releases/latest)**.

| Platform | Download Asset | Notes |
| :--- | :--- | :--- |
| **macOS** | `.dmg` or `.zip` (Universal) | Apple Silicon & Intel support. Requires Accessibility permission. |
| **Windows** | `.exe` (Installer or Portable) | Windows 10/11 (x64) |

---

## ⚙️ Platform Setup & Permissions

### macOS
1. Open the downloaded `.dmg` and drag **Phosphor Touch** to your **Applications** folder.
2. Launch the app. It will appear as an icon in your macOS menu bar.
3. Grant **Accessibility** permissions when prompted:
   * Go to **System Settings → Privacy & Security → Accessibility**.
   * Toggle **Phosphor Touch** on.

### Windows
1. Download and run the `.exe` installer or standalone portable executable.
2. The app will launch into your system tray (notification area).
3. If Windows SmartScreen displays a warning on first run, click **More info** → **Run anyway**.

---

## 📱 How It Works

1. Launch **Phosphor Touch** on your computer.
2. Ensure your tablet and computer are connected to the same local Wi-Fi network.
3. Open the **Phosphor** app on your iPad or Android device — it will automatically discover your host and connect.
4. Interact with your computer using touch, pencil/stylus, or on-screen gestures!

---

## 📄 License

Phosphor Touch is proprietary software, all rights reserved. It is free to install and use with the Phosphor app; it may not be copied, modified or redistributed. See [`LICENSE.txt`](LICENSE.txt). The Windows installer shows this agreement.

### Open-source acknowledgements

The Windows build uses libraries from the [FFmpeg](https://ffmpeg.org) project under the GNU Lesser General Public License v3. FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project; Phosphor Touch is not affiliated with or endorsed by FFmpeg. The libraries are unmodified and dynamically linked, so you can replace them with your own compatible build. FFmpeg source and build information are listed in [`licenses/THIRD_PARTY_NOTICES.txt`](licenses/THIRD_PARTY_NOTICES.txt).

Phosphor Touch also bundles Opus (BSD), nlohmann/json (MIT), the Virtual Display Driver (MIT), nefcon (MIT), Electron and other open-source packages. All notices and licence texts are in the [`licenses/`](licenses) folder and in the app via the tray's **About & Licenses…**.

---

## 🔗 Related Repositories

* **Phosphor Desktop (Source Code)**: [github.com/bc-bane/phosphor_desktop](https://github.com/bc-bane/phosphor_desktop)
