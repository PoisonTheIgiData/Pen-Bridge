<p align="center">
  <img src="docs/images/banner.png" alt="PenBridge: turn your Galaxy Tab and S Pen into a drawing tablet, mouse and touchpad" width="100%">
</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-X11%20%7C%20Wayland-FCC624?logo=linux&logoColor=black">
  <img alt="Kotlin" src="https://img.shields.io/badge/app-Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/PC-Python%20%2B%20Qt-3776AB?logo=python&logoColor=white">
</p>

<p align="center">
  <b>PenBridge</b> turns a Samsung Galaxy Tab and its S Pen into a <b>pressure-sensitive drawing tablet</b>,
  a <b>mouse</b> or a <b>giant touchpad</b> for your Windows or Linux PC, over <b>Wi-Fi</b> or a <b>USB cable</b>.
</p>

<p align="center">
  <a href="#-download">Download</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-the-four-modes">Modes</a> ·
  <a href="#-screenshots">Screenshots</a> ·
  <a href="#-setup">Setup</a> ·
  <a href="#-building-from-source">Build</a> ·
  <a href="#-troubleshooting">Troubleshooting</a>
</p>

---

## ✨ Features

| | |
|---|---|
| 🖊️ **Real pen input with pressure** | On Windows the S Pen shows up as a **Windows Ink** pen, and on Linux as a **drawing tablet**. Krita, Photoshop, Clip Studio Paint, GIMP, OneNote and others get pressure. |
| 🖱️ **Four ways to control the PC** | Pen or fingers, edge-to-edge (absolute) or mouse-like (relative). See [the four modes](#-the-four-modes). |
| 👆 **Full touchpad gestures** | Tap to click, double tap, tap-and-drag, two-finger right click, two-finger scrolling. |
| 🔘 **S Pen side button = right click** | Either *hold the button and tap*, or *just press the button* while hovering. |
| 📐 **Stretch or keep proportions** | Tablet edges match screen edges exactly, or circles stay perfectly round. |
| 🖥️ **Multi-monitor** | Map the tablet to one monitor or to all of them, picked from a live monitor map. |
| 📶 **Wi-Fi with auto-discovery** | The tablet finds the PC by itself and reconnects automatically next time. |
| 🔌 **USB cable** | The lowest lag. The PC app downloads the USB tools for you in one click. |
| ⚫ **OLED friendly** | Pure black background, optional orientation dots and burn-in protection. |
| 🌙 **Runs quietly** | Tray icon, start at sign-in, start hidden. |

## 🧭 The four modes

<p align="center"><img src="docs/images/modes.png" alt="The four PenBridge modes" width="100%"></p>

| Mode | Controlled by | Behaves like | Best for |
|---|---|---|---|
| **1 · Pen · Edge to edge** | S Pen | A Wacom-style drawing tablet: each tablet position is a screen position | Drawing, painting, handwriting |
| **2 · Pen · Follow pen** | S Pen | A mouse: lift the pen and put it down anywhere, and the cursor carries on from where it was | Large or multiple screens, precise work |
| **3 · Fingers · Edge to edge** | Finger | A touchscreen for your PC monitor | Quick pointing |
| **4 · Fingers · Touchpad** | Finger | A (very big) laptop touchpad | Everyday mouse use, browsing |

The pen keeps working in Modes 3 and 4. You can switch modes at any time from the ⚙ menu on the tablet.

## 🎮 Controls

### S Pen (every mode)

| Action | Result on the PC |
|---|---|
| Hover over the screen | Moves the mouse |
| Touch the screen | Left click, or draw **with pressure** |
| Side button: **Right click 1** | Hold the button and tap the screen to right-click |
| Side button: **Right click 2** | Just press the button while hovering to right-click. Hold it and move to right-drag. The pen ring turns orange while it's held. |

<p align="center">
  <img src="docs/images/tablet-right-click.png" alt="Right click 2: orange ring while the side button is held" width="60%"><br>
  <sub>Right click 2: the ring turns orange while the side button holds the right mouse button (preview)</sub>
</p>

### Fingers

| Gesture | Modes 1 & 2 (pen modes) | Modes 3 & 4 (finger modes) |
|---|---|---|
| One finger | Nothing (your hand can rest on the screen) | Moves the mouse |
| Tap | Nothing | Left click |
| Double tap | Nothing | Double click |
| Tap, then touch again and move | Nothing | Drag (left button held) |
| Two-finger tap | Nothing | Right click |
| Two-finger swipe | Scroll (vertical and horizontal) | Scroll (vertical and horizontal) |

- **Ignore fingers (read & interact mode):** in Modes 1 and 2, only the pen does anything.
- **Palm rejection:** while the pen is near the screen, fingers and palms are always ignored.

## 🖼️ Screenshots

### PC app (Windows and Linux)

<p align="center">
  <img src="docs/images/pc-connected.png" alt="PenBridge PC app connected to a Galaxy Tab" width="49%">
  <img src="docs/images/pc-touchpad-all-monitors.png" alt="PenBridge PC app using all monitors in Mode 4, with the log open" width="49%">
</p>
<p align="center">
  <sub><b>Left:</b> connected in Mode 1 and mapped to the main 4K monitor. The blue dot shows where the pen is.
  <b>Right:</b> Mode 4 touchpad across both monitors, with USB ready and the activity log open.</sub>
</p>

<p align="center">
  <img src="docs/images/pc-waiting.png" alt="PenBridge PC app waiting for the tablet" width="60%"><br>
  <sub>Waiting for the tablet: the window shows this PC's Wi-Fi address and the USB status.</sub>
</p>

**What the PC app does**
- Shows whether the tablet is connected, **how** it's connected (Wi-Fi or USB) and its current mode and settings.
- Shows a **live monitor map**. Click a monitor to use it, or press **Use all monitors**.
- **Install USB support** downloads Google's `adb` tool with one click (the USB cable needs it).
- **Use plain mouse instead of a pen** (Windows), for apps that don't like pen input.
- **Startup:** start at sign-in, start hidden in the tray, and keep running in the tray when the window closes.
- **Activity log**, for when something doesn't work.

### Tablet app

<p align="center">
  <img src="docs/images/tablet-dots.png" alt="Tablet: black screen with orientation dots" width="49%">
  <img src="docs/images/tablet-keep-proportions.png" alt="Tablet: keep proportions frame" width="49%">
</p>
<p align="center">
  <sub><b>Left:</b> pure black screen with dark gray orientation dots. The ring follows the hovering pen.
  <b>Right:</b> <i>Keep proportions</i>, where a dashed frame shows the part of the tablet that maps to a 16:9 monitor (previews).</sub>
</p>

## ⚙️ Tablet settings

Open the menu by tapping **⚙** in the top-left corner **with a finger**. The pen ignores the button, so it can still reach that corner of your screen.

| Setting | Options |
|---|---|
| **Connection** | PCs found on Wi-Fi · **Use USB cable** · type an IP address · Disconnect |
| **Movement** | Mode 1 / 2 / 3 / 4, and a speed slider for Modes 2 and 4 (0.25×–4×) |
| **Screen shape** (Modes 1 & 3) | **Stretch to fit** (edges always match) · **Keep proportions** (circles stay round) |
| **Fingers** | Ignore fingers (read & interact mode) · two-finger scroll speed |
| **Orientation dots** | Show dots on/off · density (a dot every 2.5–19 mm) |
| **Screen care** | **OLED burn-in protection** |
| **Pen** | Right click 1 (hold + tap) · Right click 2 (just press) |

<details>
<summary><b>What does OLED burn-in protection do?</b></summary>

The Galaxy Tab S10+ and S10 Ultra have AMOLED screens, where pixels that stay lit for a long time can wear unevenly. With protection on, PenBridge:

1. **Moves everything** (dots, labels, frame) by a few pixels every minute.
2. **Hides the ⚙ button and labels** 8 seconds after your last finger touch. Tapping the top-left corner still opens the menu.
3. **Dims the screen** after 2 minutes without input.
4. **Lets the screen turn off** after 10 minutes without input.

Any pen or finger input wakes it instantly. The background is always pure black, so unused pixels are switched off.
</details>

## 📥 Download

| Platform | File | How |
|---|---|---|
| **Windows 10/11** | `PenBridge-Setup-<version>.exe` | Run the installer. It adds Start-menu and desktop shortcuts, an optional *start at sign-in*, and a firewall rule so the tablet can connect. |
| **Linux** (x86_64) | `PenBridge-<version>-linux.sh` | Run `bash PenBridge-<version>-linux.sh` (without sudo). It installs PenBridge with an app-menu entry and asks for your password once, for the virtual-pen permission. The same program is also available as a `.tar.gz`: unpack it and run `./install.sh`. |
| **Android** (tablet) | `PenBridge-<version>.apk` | Install it on the tablet. |

Get them from the [**Releases**](../../releases) page, or from the [**Actions**](../../actions) tab: every push builds all three automatically.

## 🚀 Setup

1. **Install the PC app** (above) and start it.
2. **Install the tablet app** and open it.
3. **Connect** in one of two ways:
   - **Wi-Fi:** have both devices on the same network. The tablet finds the PC by itself. If it doesn't, type the address shown in the PC app.
   - **USB:**
     1. In the PC app, click **Install USB support** (only needed once).
     2. On the tablet, turn on **Developer options → USB debugging**, plug in the cable and tap **Allow**.
     3. In the tablet app, tap **Use USB cable**.
4. Pick a mode in the tablet's ⚙ menu and start drawing.

### Recommended Samsung settings
- **Settings → Advanced features → S Pen → Air actions: Off** and **Air command: Off.** Otherwise Samsung takes the side button for its own menus.
- **S Pen → Show pointer when hovering: Off.** Optional; it hides Samsung's own hover dot.
- If pen swipes from the left or right edge trigger *Back*, set **Navigation bar → Buttons**.

## 🛠️ Building from source

<details>
<summary><b>Tablet app (Android Studio)</b></summary>

1. Open the **`android`** folder (not the repository root) in Android Studio.
2. Let Gradle sync. If **Run** is grayed out, use *File → Sync Project with Gradle Files*.
3. Plug in the tablet with USB debugging on and press **▶ Run**.

Command line: `cd android && ./gradlew assembleRelease` → `app/build/outputs/apk/release/PenBridge-<version>.apk`
</details>

<details>
<summary><b>Windows installer</b></summary>

Install [Python 3.10+](https://www.python.org/downloads/), then double-click **`pc\build_windows.bat`**.
It sets up a build environment, builds the program with PyInstaller and installs [Inno Setup](https://jrsoftware.org/isinfo.php) if needed.
The result is `pc\dist\PenBridge-Setup-<version>.exe`.
</details>

<details>
<summary><b>Linux package</b></summary>

```bash
cd pc
./build_linux.sh          # → dist/PenBridge-<version>-linux.sh  (single-file installer)
                          #   dist/PenBridge-<version>-linux-x86_64.tar.gz
```
</details>

<details>
<summary><b>Run the PC app straight from source</b></summary>

```bash
cd pc
pip install -r requirements.txt
python run_penbridge.py              # window
python run_penbridge.py --no-gui     # headless
```
Options: `--monitor N` (0 = all monitors) · `--mouse` · `--minimized` · `--port 47801` · `--list-monitors`
</details>

<details>
<summary><b>GitHub Actions</b></summary>

`.github/workflows/build.yml` builds the **APK**, the **Windows installer** and the **Linux package** on every push.
The Linux package is built on Ubuntu 22.04, so it runs on most current distributions.
</details>

## 🧩 How it works

```mermaid
flowchart LR
  subgraph Tablet["Galaxy Tab (Android app)"]
    A[S Pen<br/>hover · touch · pressure · button] --> C[PadView]
    B[Fingers<br/>gestures] --> C
    C --> D[Connection<br/>TCP, low latency]
    E[Wi-Fi discovery<br/>UDP broadcast]
  end
  D -- "Wi-Fi or USB (adb reverse)" --> F
  E -. finds .-> G
  subgraph PC["PC app (Python + Qt)"]
    F[Server] --> H[Controller<br/>Modes 1-4 · stretch/keep · state machine]
    G[Discovery responder]
    H --> I{OS}
    I -- Windows --> J[Windows Ink pen<br/>+ mouse]
    I -- Linux --> K[uinput tablet<br/>+ absolute mouse]
  end
```

- The tablet sends small binary messages: pen position, pressure, tilt, buttons and finger gestures (see `pc/penbridge/protocol.py`).
- The PC maps them onto the chosen monitor and injects **real pen input**. That's Windows' synthetic pointer API on Windows, and `/dev/uinput` on Linux.
- **Ports:** TCP `47801` (connection) and UDP `47800`/`47802` (discovery).

## ❓ Troubleshooting

| Problem | Fix |
|---|---|
| The tablet doesn't find the PC | Both devices must be on the same network, and not a guest network. Allow PenBridge through the firewall, or type the PC's IP in the tablet app. |
| No pressure on Windows | In Krita: *Settings → Configure Krita → Tablet settings → **Windows 8+ Pointer Input***. |
| The side button doesn't right-click | Turn off **Air actions** and **Air command** in the S Pen settings. |
| Linux: "no permission for the virtual pen" | Run `./install.sh` again, then log out and back in once. |
| Linux: the window doesn't open on X11 | Install `libxcb-cursor0` (Debian/Ubuntu) or `xcb-util-cursor` (Fedora/Arch). |
| The pen covers the wrong monitor (Wayland) | In your desktop's *Drawing Tablet* settings, map "PenBridge Pen" to all screens. |
| The cursor moves too fast or too slow in Mode 2/4 | Use the speed slider in the ⚙ menu. |

## 📁 Project structure

```
android/                     Tablet app (Kotlin, no extra libraries)
  └─ app/src/main/java/com/penbridge/app/
       PadView.kt            pen + finger input, dots, OLED protection
       FingerGestures.kt     tap / drag / two-finger gestures
       Connection.kt         TCP link with auto-reconnect
       Discovery.kt          finds PCs on Wi-Fi
       MainActivity.kt       settings menu
pc/                          PC app (Python + Qt)
  ├─ penbridge/
  │    gui.py                the window
  │    engine.py             ties everything together
  │    controller.py         modes, mapping, pen/finger state machine
  │    inject_windows.py     Windows Ink pen + mouse
  │    inject_linux.py       uinput tablet + mouse
  │    server.py             network, discovery, USB
  ├─ windows/PenBridge.iss   Windows installer
  ├─ linux/                  Linux install / uninstall
  ├─ tests/                  python -m pytest tests
  └─ tools/                  icon and README image generators
docs/images/                 README images
```
