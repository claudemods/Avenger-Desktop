<p align="center"><img src="images/avenger-logo.gif" alt="Avenger" width="468"></p>

# Avenger Desktop

## 🌐 Website: [claudemods.co.uk](https://claudemods.co.uk) · 💬 [Discord](https://discord.gg/ScWVkBkGcX)

**A Windows 11-style Linux desktop for gamers and power users on Arch Linux, CachyOS and Fedora. The compositor, taskbar, login screen, lock screen and every app are built in house.**

> ## 🚧 Work in progress, not released
> There is **no release yet**. Things change daily, some features are unfinished, and parts have only been tried in a headless test window, not on every kind of hardware. Do not rely on it on a machine you care about. Current version: **0.1.0 (development build)**.

![Avenger Desktop with the Avenger wallpaper and taskbar](images/desktop.png)

## Contents
[What it is](#what-it-is) · [Install](#install) · [Keyboard shortcuts](#keyboard-shortcuts) · [Avenger Console](#avenger-console-full-screen-mode-for-controllers-and-touch) · [The taskbar](#the-taskbar) · [Sound, Mixer and Sound Studio](#sound-mixer-and-the-sound-studio) · [Voice typing](#voice-typing) · [Clipboard](#clipboard) · [Updates](#updates) · [Sounds and notifications](#sounds-and-notifications) · [The Avenger kernel](#the-avenger-kernel-avenger-linux) · [Boot](#boot) · [Login and lock](#login-and-lock) · [Apps](#apps) · [Where things are stored](#where-things-are-stored) · [Troubleshooting](#troubleshooting) · [Building](#building-from-source) · [Web demo](#web-demo) · [Status](#status)

## What it is

Avenger is a complete desktop, not a theme. It replaces the pieces you normally get from a desktop environment, and it ships its own kernel:

| Part | Program | What it does |
|---|---|---|
| Kernel | `avenger-linux` | Its own kernel build, written entirely in C++26 with contracts and built with PGO and LTO profiles. The boot menu starts it as **Avenger Linux** ([details](#the-avenger-kernel-avenger-linux)). |
| Compositor | `avenger-comp` | Its own Wayland compositor written in C++26 (no wlroots): DRM/KMS, layer-shell, XWayland for X11 apps, screen capture, idle and lock protocols. Hyprland also still works. |
| Shell | `avenger-desktop-suite` | The taskbar, Start menu, Overview, pop-ups, notifications and desktop, in Qt Quick (QML) with a C++ back end. |
| Apps | the same binary | Every app is an entry point inside that one executable (`avenger-files`, `avenger-settings` and so on are links to it): one set of libraries, one resource bundle. |
| Login | `avenger-login` | Its own greeter and login daemon. **No SDDM or other display manager.** |
| Lock | `avenger-lock` | The lock screen. |
| Control | `avenger-ctl` | A small command that talks to the running shell (`avenger-ctl toggle start`). The keyboard shortcuts use it. |

You get a floating gradient taskbar on any edge, a Start menu, Overview, Quick Settings, about 60 apps, animated wallpapers and colour schemes, voice typing in every app, a live-effects Sound Studio, Game Mode, a performance overlay, several monitors, power profiles and a charge limit.

## Install

Avenger targets **Arch Linux, CachyOS and Fedora**. Arch and CachyOS use the `PKGBUILD` (pacman); Fedora (44 or newer, because C++26 contracts need GCC 16) uses the RPM spec `avenger-desktop-src/avenger-desktop-suite.spec`:

```bash
rpmbuild -ba avenger-desktop-src/avenger-desktop-suite.spec
sudo dnf install ~/rpmbuild/RPMS/x86_64/avenger-desktop-suite-*.rpm
```

The package-manager parts follow the distro: the Updates pop-up and the Store use **pacman** (and the AUR) on Arch and CachyOS, and **dnf** on Fedora. The Fedora package is not tested on a real Fedora install yet.

**Arch Linux and CachyOS:** build and install the package from `avenger-desktop-src/pkg/PKGBUILD`:

```bash
cd avenger-desktop-src/pkg
makepkg -si
sudo systemctl restart avenger-login
```

Runtime dependencies include `qt6-base qt6-declarative qt6-svg qt6-webengine layer-shell-qt qt6-multimedia ffmpeg fish libvterm libssh2 wireplumber pipewire pipewire-pulse pacman-contrib polkit networkmanager brightnessctl whisper-cpp wl-clipboard`, plus `incus qemu-base edk2-ovmf` for Machines, and `limine` and `efibootmgr` for the Avenger boot menu. The package installs the services (`avenger-bootd`, the update service and its polkit rule) and replaces the old `claude-*` package names. Log out and in after installing.

Optional: `chromium-widevine` (Spotify in Avenger Music), `swtpm` (TPM for virtual machines), `proton-cachyos` (found by Avenger Emulator), `hyprsunset` (Night Light on Hyprland).

## Keyboard shortcuts

| Keys | Does |
|---|---|
| **Super**, **Super+S** or **Alt+Space** | Start menu |
| **Super+Tab** | Overview (all windows, virtual desktops, search) |
| **Super+D** | Show desktop |
| **Super+G** | Avenger Console (full-screen mode for controllers and touch) on / off |
| **Super+H** | Voice typing on / off |
| **Super+T** or **Super+Enter** | Terminal |
| **Super+E** | Files |
| **Super+B** | Default browser |
| **Super+I** | Settings |
| **Super+C** | Calculator |
| **Super+M** | System Monitor |
| **Super+P** | Link (Android phone) |
| **Super+Ctrl+S** | Store |
| **Super+F1** | Wiki |
| **Super+Q** or **Alt+F4** | Close window |
| **Super+F** | Full screen |
| **Super+W** | Floating on / off |
| **Alt+Tab** | Next window |
| **Super+arrows** | Move focus. **Super+Shift+arrows** move the window, **Super+Ctrl+arrows** resize it |
| **Super+1…9** | Go to virtual desktop. **Super+Shift+1…9** move the window there |

In the Start menu: type to search, use the **arrow keys** to move over the apps and press **Enter** to open the highlighted one (the first result by default).

## Avenger Console (full-screen mode for controllers and touch)

Avenger Console is a second way to use the same desktop: a full-screen, big-tile interface for a game controller or a finger, made for handhelds and the couch. It uses your wallpaper (a GIF keeps playing), your colours and your sounds. Press **Super+G** to open it; press it again to go back. Opening it and going back to the desktop both play your sign-in animation and sign-in sound.

- **Home**: jump back in (your last app, the Library, what is running, Switch to Desktop), your pinned apps, and quick tiles for Wi-Fi & Bluetooth (one page, like the taskbar's one widget), controllers, sound, brightness, battery, Do not disturb, Night light, Game mode, updates, notifications, the clipboard and controllers.
- **Library**: every app, with search (an on-screen keyboard opens for it). **Running**: the open windows, switch or close them. **Media**: what is playing, with previous / play / next, and the media apps.
- **Settings**: Wi-Fi & Bluetooth (join networks with the password typed on the on-screen keyboard, speed test, search, pair, connect and forget devices), sound (volume, output, microphone, per-app volume), display (brightness, Night light, Game mode), power (profile, keep awake, lock, sleep, sign out, restart, shut down), notifications, updates, clipboard, controllers (pair one, battery, swap A and B, stick firmness, scroll speed, vibration strength, a button test) and Console mode.
- **Guide panel** (Menu / F1 / tap the logo): volume and brightness, the quick switches, Switch to Desktop and the power menu.
- **Controls**: D-pad or left stick moves, **A** chooses, **B** goes back, **X** is the second action, **LB / RB** change tab, **View** searches, **Menu** opens the Guide, the right stick scrolls. Everything is also a big touch target, and a keyboard and mouse work. A light vibration confirms moves on controllers that have it.
- **Start in Console after sign-in**: Settings → Gaming → Console Mode. When it is on, the Console opens over the desktop at sign-in; Switch to Desktop leaves it.
- **Controllers on the desktop too**: with a controller connected, the Guide or Menu button opens the Start menu, View opens the Overview, the d-pad or left stick moves through the taskbar pop-ups (Wi-Fi & Bluetooth, sound, brightness, battery, calendar, notifications, clipboard, updates), A presses, B closes, and left / right change a slider.
- Apps you start from the Console open normally, and the Console comes back when you close them (or press the Guide button / Super+G).

## The taskbar

![The floating taskbar with its cyan icons and edge](images/taskbar.png)

From left to right: **Start**, **Files**, **Overview**, **System Monitor**, **Updates**, **Music**, **Clipboard**, **Volume**, **Brightness**, **Wi-Fi and Bluetooth**, **Battery**, **Clock and calendar**, **Notifications**, **Show desktop**. Right-click it to change the edge, size and what is shown. The pop-ups use real data: updates from `checkupdates`, music through MPRIS, the clipboard through Wayland data-control, sound through a built-in PulseAudio client, networks through NetworkManager.

![The Start menu with Avenger's apps](images/start-menu.png)

The Start menu has search, pinned apps you drag into any order, an all-apps list, and lock and power buttons. Flatpak, AppImage and other installed apps appear too.

## Sound, Mixer and Sound Studio

**Volume pop-up** (taskbar speaker), two tabs:

- **Speakers:** one volume slider (up to 150%), the output device and per-app volume. Effects are not in the pop-up: open **Avenger Sound Studio** from it.
- **Microphone:** input device, mute, volume and a **live level bar** like the audio meters in OBS: a −60 to 0 dB scale in green, yellow and red, a peak marker that holds and then falls, a clip warning and a dB readout. The microphone is only read while this tab is open.

**Avenger Mixer** (`avenger-mixer`) is one window with no tabs. The left panel is the mixer: the overall volume, a volume slider and Mute for every app that is playing, the outputs (**Avenger** first, which switches the Sound Studio chain on) and the microphone. The rest of the window is the **Sound Studio**, laid out like FxSound: a preset drop-down and the output device across the top, a red visualiser, five effect sliders (Clarity, Ambience, Surround Sound, Dynamic Boost, Bass Boost) on the left and the equaliser on the right, with a Power button. Master gain, balance and filter Q are under *More*.

![Avenger Sound Studio](images/soundstudio.png)

The chain behind it follows the order FxSound's engine uses. The chain order is the one FxSound's engine uses:

> 10 EQ bands → Master Gain and Balance → Clarity → Ambience → Surround → Bass Boost → Dynamic Boost

| Control | Range | What it does here |
|---|---|---|
| Equaliser | 10 bands, ±12 dB at 62.5, 116, 214, 397, 735, 1360, 2520, 4670, 8640 and 16000 Hz | Peaking filters. Filter Q ×1 to ×3 narrows every band. |
| Master Gain | ±20 dB | Overall level |
| Balance | ±20 dB | Turns one side down, as FxSound does |
| Clarity | 0 to 10 | A treble shelf (FxSound uses an exciter) |
| Ambience | 0 to 10 | A small room made of two short cross-fed echoes (FxSound uses a plate reverb) |
| Surround | 0 to 10 | Mid/side widening with FxSound's gains: side up to ×3.1, mid down to ×0.79 |
| Bass Boost | 0 to 12 dB | A 90 Hz peaking filter, Q 2.5 |
| Dynamic Boost | 0 to 10 | Gain of +1.6, +3.1, +4.7, +6.6, +10, then +11.6 dB, with a clip at −0.3 dBFS (FxSound uses a look-ahead limiter) |

**Limits, honestly:** PipeWire's built-in filters have no exciter, reverb or look-ahead limiter, so Clarity, Ambience and Dynamic Boost are close in spirit but not identical to FxSound. FxSound's Volume Leveling is not included. The EQ, balance, gain, surround and bass maths follow the FxSound documentation.

**How it works.** **Power on** loads a PipeWire filter chain named **Avenger Effects** and makes it your output automatically. **Power off** puts your real speakers back. Moving a slider only changes numbers inside the running chain, so **music does not stop** when you change an effect (the first change after an update loads the chain once). Settings are saved in `~/.config/avenger-desktop/sound-fx.json`.

## Voice typing

Press **Super+H**, or click the microphone button, and just talk. A local Whisper model (whisper.cpp) turns each sentence into text and types it into the window that has the keyboard focus. Nothing leaves your computer. Spoken commands such as "new line", "full stop" and "scratch that" work in any language Whisper knows. A small pill above the taskbar shows that it is listening. Choose and download the model in Settings (Small English is the recommended default).

A small **microphone icon sits at the right end of text fields** (Start menu search, Settings search, Files, Store, Browser, Chat and most other inputs). Click it to start or stop voice typing. Password and PIN fields do not have it on purpose.

## Clipboard

Everything you copy is kept in the Clipboard pop-up, in any app: **text, copied file lists and real pictures**. Pictures show as large previews (copy an image in the browser, a screenshot, or from Paint, and the picture appears rather than its address). Click an entry to copy it again, ✕ to remove it. Entries that password managers mark as secret are never stored. The history is kept in a folder only you can read.

## Updates

The **Updates** pop-up checks for system updates (pacman on Arch and CachyOS, dnf on Fedora) and installs them through a root service (`avenger-update.service`) with a polkit rule, so it does **not** ask for a password each time. It has an output log showing the real command output, and an information panel when nothing is running. A failed update is also stored in the notification centre.

## Sounds and notifications

Event sounds can be chosen, previewed and switched on or off one by one in Settings → Sounds: login, logout, notification, error, success, warning, **volume change**, **charger plugged in**, **charger unplugged**, device connected and removed, trash and screenshot. Click sounds are off by default. Music is turned down while a sound plays. You can add your own `.ogg`, `.wav` or `.mp3` files. The charger sounds also play on the login screen.

Notifications come from a real `org.freedesktop.Notifications` server, with pop-ups, history in the notification centre and Do Not Disturb. The boot time notification comes from `avenger-bootd`.

## The Avenger kernel (avenger-linux)

Avenger runs on its own kernel, **avenger-linux**: a custom kernel build written entirely in **C++26**, using **contracts**, and built with **PGO** and **LTO** profiles. It is the kernel the boot menu starts as **Avenger Linux**.

- The Limine setup (the Limine setup tool) lists any kernel whose file is `vmlinuz-avenger-linux` (with `initramfs-avenger-linux.img`) as **Avenger Linux**, and a `fallback initramfs` entry when one exists. Other kernels keep their real names, so the menu never names a kernel that is not the one booting.
- This repository holds the desktop; the kernel build itself is separate.

## Boot

The boot menu comes first, then the Plymouth animation, then the login screen.

### The boot menu (Limine theme)
![The picture the Avenger Limine theme draws behind the boot menu](images/boot-picture.jpg)
*The picture the theme draws behind the menu (the file the theme installs). Limine draws the menu text over it, centred and twice the normal size.*

The menu starts **Avenger Linux** (the avenger-linux kernel) and Windows when it is installed. The picture and colours are in `data/limine/`. the Limine theme tool themes an existing Limine setup (backs up `limine.conf` first; `restore` undoes it). the Limine setup tool sets Limine up next to GRUB and Windows: it copies the kernels to the EFI partition, writes `limine.conf`, adds a firmware boot entry and a pacman hook that updates the menu after every kernel update. `--dry-run` shows the plan, `--undo` removes it, and it asks you to type YES before changing anything. The package offers it when Limine is not set up yet. The web demo opens with the same menu.

### The Plymouth splash
![The Avenger Plymouth splash](images/plymouth.png)

A custom Plymouth theme (`data/plymouth/avenger`) plays the Avenger logo animation with a glowing slider in the taskbar colours on a black background. The login screen continues with the same frames.

## Login and lock

- **Login:** `avenger-login` is the greeter and session starter, with password, PIN, fingerprint and Bluetooth sign-in, and the music clip chosen in Settings.
- **Lock:** `avenger-lock`, with the same look.
- **First boot:** the Avenger Setup app (its own wizard with the Avenger lettering: Colours, Wallpaper, Taskbar, Sound, Power, Apps & updates, Finish), then the Welcome app (the tour, with a *What's new* page). **Colours** lists *Avenger (default)*, the taskbar gradient, first, so you can try other schemes and come back to it. **Wallpaper** is its own page with large pictures to click.

## Wallpapers and colours

![The wallpaper page in Settings](images/wallpapers.png)

The animated **Avenger** wallpaper and collection, CachyOS wallpapers (with `cachyos-wallpapers`), your own pictures and GIFs, Fill / Fit / Stretch / Centre / Tile with zoom, several colour schemes or your own background, text and accent colours.

## Desktop features

- **Overview** with window previews, search, virtual desktops and ✕ to force close.
- **Several monitors**, each with its own taskbar. Full-screen apps cover the taskbar.
- **Desktop icons** and a right-click menu.
- **Performance overlay:** CPU, GPU, RAM, temperatures and frame rate over games.
- **Game Mode:** effects off and tearing allowed, no auto-lock.
- **Power:** profiles, sleep blocking, charge limit and a low-battery warning.
- **Mouse pointer** size and colour.
- **HDR** (experimental).

## Apps

### Files and storage
| App | What it does |
|---|---|
| Files | Opens in a big icon grid (View ▾ switches to Details or Compact, and it remembers your choice). Tabs, split view, search and trash. Select with a box dragged on empty space, Ctrl or Shift click, or **Ctrl+A**; **Ctrl+C / Ctrl+X / Ctrl+V** copy, cut and paste, the files you copied get an outline and the bottom right shows *Copied N items*. Reads ext4, NTFS, exFAT and FAT32. Disk usage, duplicate finder, cleaner, SFTP/FTP/WebDAV, file hashes |
| Archive | Create, open and extract archives |
| Viewer | Pictures: zoom, rotate, slideshow, adjustments |
| Shot | Screenshots with mark-up |
| Image Writer | Write ISO images to USB drives |
| Partitions | Plan and apply partition changes |
| Downloads and Torrent | Downloads and torrents in one list |

### Internet and people
| App | What it does |
|---|---|
| Browser | Tabs, bookmarks, history, downloads, private windows, tracker blocking |
| Mail | Own IMAP/SMTP client: folders, search, threads, attachments, drafts |
| Chat | IRC client |
| Remote and VNC | VNC viewer and SSH |
| Link | Connect an Android phone |
| Tube | Search, play and download online video and music |
| DNS and Firewall | Encrypted DNS (16 providers, benchmark) and firewall rules |

### Media and creativity
| App | What it does |
|---|---|
| Player | Music and video with its own FFmpeg-based engine |
| Music | Spotify and YouTube Music in one widget, with MPRIS controls |
| Mixer | Per-app volume, devices and the Sound Studio |
| Recorder | Record your voice or screen |
| Camera | Photos and video from a webcam |
| Scan | Scan to images or multi-page PDF |
| Burner | Make and burn discs |
| Paint | Layers, brushes, shapes and filters |

### Everyday tools
| App | What it does |
|---|---|
| Editor, Source and Write | Code and text editing, project search, Git, PDF tabs |
| Calculator | Simple, science, statistics and number bases |
| Clock, Stopwatch and Alarm | World clocks, timers and alarms |
| Notes and Sticky Notes | Notes on the desktop |
| Hub | Calendar, contacts, tasks and notes |
| Keys and Keyring | Two-factor codes, QR codes, OpenPGP |
| Ruler, Magnifier and Mouse | Screen and pointer tools |

### System
| App | What it does |
|---|---|
| Settings | Every setting in one searchable place |
| Store | pacman, AUR, Flatpak and AppImage |
| Terminal | Tabs, split panes, find, profiles |
| System Monitor | CPU, memory, disk, network, processes |
| Logs | The system journal |
| Boot | Boot time and history |
| Machines | Virtual machines and containers on Incus (QEMU/KVM) |
| Emulator | Windows programs and games with Proton |
| Android | Android apps |
| Mirrors and Kernels | Fastest mirrors, kernels and schedulers |
| Recovery | System recovery tools |
| Wiki | Help for every app and feature |

## Where things are stored

| What | Where |
|---|---|
| Settings and sound effects | `~/.config/avenger-desktop/` |
| Clipboard history | `~/.local/share/avenger-desktop/clipboard/` |
| Your own sounds | `~/.local/share/avenger-desktop/sounds/` |
| Effects chain | `~/.config/pipewire/filter-chain.conf.d/avenger-effects.conf` |
| Installed data | `/usr/share/avenger-desktop/` |

## Troubleshooting

- **Apps do not open, or several taskbars appear:** caused by an old name-matching bug, fixed in the current source. Update the package and log in again.
- **A device called "Claude Effects" shows up:** left over from the old name. The Sound Studio now removes it, or delete `~/.config/pipewire/filter-chain.conf.d/claude-effects.conf` and restart `filter-chain`.
- **No sound after turning effects on:** choose your speakers in the Volume pop-up, or turn Power off in the Sound Studio.
- **Voice typing does nothing:** run `avenger-ctl toggle voice` in a terminal, make sure `whisper-cpp` is installed and a model is downloaded.
- **Updates ask for a password:** reinstall the package so the update service and its polkit rule are installed.
- **"Boot not recorded":** `sudo systemctl enable --now avenger-bootd`.

## Building from source

For developers. Needs Arch, CachyOS or Fedora 44+, Qt 6.8 or newer and GCC 16 (GCC 14 and 15 still build it).

```bash
cd avenger-desktop-src
# install the build dependencies listed in pkg/PKGBUILD (Arch, CachyOS) or avenger-desktop-suite.spec (Fedora)
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

To try the shell in an ordinary window:

```bash
./build/avenger-desktop-suite --app shell --demo
```

`avenger-desktop-src/README.md` describes the source layout and `APPS.md` how complete each app is.

## Web demo

A browser version of the desktop, with nothing to install, is at [claudemods.co.uk](https://claudemods.co.uk). It is a demo: some things in it are simulated. See its own README.

## Status

Built and checked so far: the build, headless screenshots of the shell and apps, and the logic of the update, boot and sound features. **Not yet checked on real hardware:** the Sound Studio chain on live audio, the update service end to end, multi-monitor layouts and HDR.

## Get involved

- Discord: <https://discord.gg/ScWVkBkGcX>
- GitHub: <https://github.com/claudemods>
- Website: <https://claudemods.co.uk>

---

*Avenger Desktop is a work in progress and has not been released.*
