# LidWiFi — Lid Off. Wi‑Fi Off. More Battery.

Tiny native macOS menu bar utility that turns Wi‑Fi **off** the instant you close your MacBook lid—and turns it back **on** when you open it.

## Download & 1‑Click Install

👉 **[Download Latest LidWiFi.dmg (v1.1.0)](https://github.com/sajornad/lidwifi/releases/latest/download/LidWiFi.dmg)**

1. Open `LidWiFi.dmg` and **double-click `LidWiFi.app`**.
2. If macOS Gatekeeper warns that the app is not notarized (ad-hoc signed), go to **System Settings → Privacy & Security → Open Anyway**.
3. It automatically installs itself into `/Applications/LidWiFi.app` and launches in your macOS menu bar (look for the small laptop icon).

## Key Features

- **True Sleep in Your Bag (`IOKit`)**: Intercepts `kIOMessageSystemWillSleep`, `kIOPMMessageClamshellStateChange`, and DarkWake events to disable Wi‑Fi *before* macOS enters sleep—preventing network wakeups and battery drain in your backpack.
- **Smart State Memory**: If you manually turned Wi‑Fi off before closing the lid, LidWiFi remembers and keeps it off when you open the lid.
- **macOS 13–27 (Golden Gate) Auto-Repair**: Automatically re-registers the `SMAppService` Login Item if a macOS system upgrade resets Background Task Management (`BackgroundItems`).
- **100% Native Swift**: Universal binary (`arm64` + `x86_64`) for macOS 13.0 through macOS 27 (tested on macOS 27.2.1 Golden Gate), zero background CPU usage.

## Build from Source

```zsh
./build.sh
```

Produces `build/LidWiFi.app` and `LidWiFi.dmg`.

