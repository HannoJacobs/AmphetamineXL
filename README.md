# AmphetamineXL

AmphetamineXL is a macOS menu bar utility designed to keep a MacBook awake with the lid closed. The app's power assertions, mouse movement, and network probes do not guarantee a persistent remote connection.

## Why does this exist?

On Apple Silicon Macs, closing the lid triggers a hardware-level "clamshell sleep" controlled by the SMC chip. This ignores IOKit assertions, `caffeinate`, `pmset` — every software-only approach.

AmphetamineXL posts synthetic mouse events via `CGEventCreateMouseEvent` every second in its lid-closed mode. The technique was adapted from Amphetamine's "Drive Alive" feature.

## What it does

| Layer | Purpose |
|-------|---------|
| 🖱️ Mouse jiggle (1s) | Simulates activity with the lid closed |
| 🔒 Auto-lock on lid close | Locks screen + kills display backlight |
| 🌐 Network keepalive (3s) | 5 DNS targets, keeps hotspot/Wi-Fi alive |
| ☕ caffeinate + IOKit | Kernel + OS level sleep prevention |
| 🧠 Smart lid detection | Only activates defense when lid is actually closed |

## Install (DMG)

Download from [Releases](https://github.com/HannoJacobs/AmphetamineXL/releases/latest), drag to Applications, then run:

```bash
xattr -cr /Applications/AmphetamineXL.app && open /Applications/AmphetamineXL.app
```

On first launch, AmphetamineXL will prompt once for your password to set up passwordless pmset access. This is a one-time setup.

The ⚡ icon appears in the menu bar. On first launch, caffeine is on by default.

## Install (build from source)

```bash
git clone https://github.com/HannoJacobs/AmphetamineXL && cd AmphetamineXL && xcodebuild -scheme AmphetamineXL -configuration Release -destination 'platform=macOS' build && BINARY=$(find ~/Library/Developer/Xcode/DerivedData -path "*/Release/AmphetamineXL" -type f 2>/dev/null | head -1) && mkdir -p /Applications/AmphetamineXL.app/Contents/MacOS && cp "$BINARY" /Applications/AmphetamineXL.app/Contents/MacOS/AmphetamineXL && xattr -cr /Applications/AmphetamineXL.app && open /Applications/AmphetamineXL.app
```

## Verify

```bash
pgrep -x AmphetamineXL && pmset -g assertions | grep -E "AmphetamineXL|caffeinate|UserIsActive" && pmset -g live | grep -E "SleepDisabled|standby|hibernatemode|sleep|displaysleep"
```

## Debug

```bash
# App logs in macOS unified logging
log show --predicate 'subsystem == "com.hannojacobs.AmphetamineXL"' --last 10m

# Persistent rotating log files
open ~/Library/Application\\ Support/AmphetamineXL/Logs

# Sleep/wake history
pmset -g log | grep -E "Sleep|Wake|Clamshell" | tail -20

# Lid state
/usr/sbin/ioreg -r -k AppleClamshellState | grep AppleClamshellState
```

## Usage

- **Caffeine ON** = aggressive max-awake machine state while the app is active
- **Caffeine OFF** stops the app's keep-awake activity and reapplies its saved power settings. If the saved settings already disabled sleep, macOS still needs a separate reset.
- Click to toggle. Optional: enable "Launch at Login"

**Lid closed:** the app requests a screen lock and display sleep, then starts the mouse jiggle.
**Lid open:** no jiggle interference, but the active max-awake `pmset` profile is still held until you disable caffeine or quit the app

## Recovery + Rollback

To remove the app from a Mac and regain normal sleep, follow the [uninstall and reactivation procedure](docs/ROLLBACK.md#uninstall-and-restore-macos-sleep).

- Baseline rollback artifacts live in `~/Library/Application Support/AmphetamineXL/Rollback/`
- Session diagnostics live in `~/Library/Application Support/AmphetamineXL/Logs/`
- Runtime contract:

- Caffeine ON: `legacy-max-awake`
- Caffeine OFF or app quit: restore the captured machine state
- Full rollback details: [docs/ROLLBACK.md](docs/ROLLBACK.md)

## License

MIT
