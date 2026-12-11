# Rollback

## Uninstall and restore macOS sleep

AmphetamineXL v2.3.3 uses an app-owned `caffeinate` process, IOKit sleep assertions, and persistent macOS power settings. It also tries to lock the screen, jiggle the mouse, and keep the network active with the lid closed. A black screen or a menu status of **Sleeping** only describes part of that state.

### Before removal

Record the app bundle version and executable checksum, login registration, the app's active preference, and the power settings from `pmset -g custom`, `pmset -g live`, and `pmset -g assertions`. Check the active session's saved previous values in `~/Library/Application Support/AmphetamineXL/session-state.json`. Preserve those diagnostics through verification.

### Remove the app and restore sleep

1. Remove AmphetamineXL from **System Settings → General → Login Items & Extensions** or turn off **Launch at Login** in the app. Verify the entry is gone and check for any AmphetamineXL-specific startup jobs.
2. Select **Disable Caffeine** and **Quit AmphetamineXL** where the menu is available. Verify the app and its own `caffeinate -s -w <app-pid>` are gone. Prefer a native quit request when the menu is inaccessible. After exit, set `defaults write com.hannojacobs.AmphetamineXL amphetamine_active -bool false`. If a force quit was necessary and the session JSON still records an unclean shutdown, move that file aside after stopping the app. A later launch could replay the stale power settings. Move the app from **Applications** to Trash and verify that the original path is absent.
3. Restore the power keys the app changed. Prefer a verified sleep-capable snapshot for that Mac. The values below are the portable recovery settings used when the captured profile already disabled sleep. `sleep` and `displaysleep` are minutes, and zero means Never. Use separate `-b` and `-c` commands if the battery and charger settings differ.

   ```sh
   sudo /usr/bin/pmset -b standby 1 hibernatemode 3 sleep 10 displaysleep 5
   sudo /usr/bin/pmset -c standby 1 hibernatemode 3 sleep 10 displaysleep 5
   sudo /usr/bin/pmset disablesleep 0
   /usr/bin/pmset -g custom
   /usr/bin/pmset -g live
   /usr/bin/pmset -g assertions
   ```

4. Once the power settings are verified, confirm `/etc/sudoers.d/amphetaminexl` contains the app's `ALL ALL=(ALL) NOPASSWD: /usr/bin/pmset` rule. Remove that drop-in with `sudo /bin/rm /etc/sudoers.d/amphetaminexl` and validate sudoers with `sudo visudo -c`. Verify `sudo -n -k /usr/bin/pmset -g` now requires a password.
5. For a functional check, try **Apple menu → Sleep**, close the lid with external displays disconnected, and let the Mac idle past the configured timer. Verify actual sleep and wake in `pmset -g log`, with the reason for each event. A separate `caffeinate -i` under T3 Code can delay idle sleep while an agent is working. Check its parent process and **Settings → Maintenance → Keep awake while agents work** if idle sleep is still delayed.

### Reactivate later

1. Start with a sleep-capable power profile and confirm `SleepDisabled` is zero or absent. The app saves the settings it sees before enabling caffeine so they can be restored later.
2. Move the bundle back from Trash to Applications if it is still there, or install the `AmphetamineXL.dmg` from [release v2.3.3](https://github.com/HannoJacobs/AmphetamineXL/releases/tag/v2.3.3). Verify the DMG hash against the retirement record below. The tagged source at `5424b3eccab9a42d765413882287d90a87aaeecd` is the build fallback. A rebuild can produce different bytes.
3. The app can request administrator authorization for its `pmset` rule on first launch. This grants the local accounts covered by the rule passwordless access to `pmset`. Enable **Launch at Login** and **Enable Caffeine** if you want the former always-awake operation. Verify the app and helper, its power settings, and the login item. If your goal is mobile T3 access with the lid closed, test that connection separately.
4. Before relying on the toggle again, disable caffeine once and verify the Mac returns to the sleep-capable settings you started with. The app's previous session JSON is diagnostic evidence. Let the new launch capture current settings. If macOS asks for Accessibility permission, grant it only if you want the app to post mouse events.

### Known limitations

- **Disable Caffeine** and **Quit AmphetamineXL** restore captured values. If the captured state has `SleepDisabled=1` and idle timers set to zero, both actions can leave macOS unable to sleep normally. The app can also mark shutdown clean after a failed `pmset` restore, so verify the resulting values.
- A user reported losing the T3 Code mobile connection after closing the lid. AmphetamineXL logs show it did execute with the lid closed during some intervals. Connection loss alone does not identify whether the Mac slept, networking stopped, or T3 disconnected for another reason.

### Mac retirement record · 11 December 2026

| Item | Before | After |
| --- | --- | --- |
| App bundle | v2.3.3 in `/Applications/AmphetamineXL.app` | Moved to Trash. Executable hash matched the original. |
| Startup | Listed under Open at Login and allowed in the background | Removed via System Settings. The login and background entries disappeared. No matching launchd job or plist was found in the user or system startup directories checked. |
| Runtime | App and its `caffeinate -s` helper held sleep assertions | Native graceful quit stopped both. The app recorded a clean shutdown. The saved active preference was then set to false. |
| Battery and charger | `standby=0`, `hibernatemode=0`, `sleep=0`, `displaysleep=0` | `standby=1`, `hibernatemode=3`, `sleep=10`, `displaysleep=5` |
| System sleep | `SleepDisabled=1`, including immediately after graceful quit | Explicitly set to `0`. macOS reported that lid close causes sleep. |
| Admin rule | `/etc/sudoers.d/amphetaminexl` gave passwordless `pmset` access | Removed the app's drop-in with admin authorization. `visudo -c` passed and a fresh noninteractive `sudo pmset` required a password. |

The 10-minute system timer and 5-minute display timer use the portable recovery profile below. No sleep-capable snapshot of the original timers was available. The app's support files and logs were kept for recovery.

The checks verified configuration and absence from startup. No physical lid-close, idle-sleep, or logout test was run during retirement. T3 Code still owns its separate idle assertion during agent work. Once the Mac sleeps, Mac-hosted T3 connections and local agents can pause until it wakes.

The [published DMG](https://github.com/HannoJacobs/AmphetamineXL/releases/expanded_assets/v2.3.3) was downloaded and mounted read-only for verification.

- DMG SHA-256 `af109a2b342c87da9fd5618b71bb97959dc1b96b60a5605424f1842879e3122c`
- Installed and DMG executable SHA-256 `f93967d3e00a56b688d3ace868c22e83a95d12fa71e24c78ecd51350215153ae`

The executable and icon matched. The bundle's Info.plist differed. The Trash copy can restore the exact local bundle while it is retained. Automatic Trash cleanup can remove that copy, so use the verified DMG for later reinstallation.

## Build and release rollback

AmphetamineXL keeps two rollback paths ready at all times:

1. The frozen pre-fix artifact and machine-state evidence bundle in `~/Library/Application Support/AmphetamineXL/Rollback/`
2. The active runtime contract: caffeine ON always uses `legacy-max-awake`, while caffeine OFF or app quit restores the captured machine state

## Baseline Freeze

Before validating a new build, capture and keep:

```bash
cat ~/Library/Application\ Support/AmphetamineXL/Rollback/v2.2-baseline/git-head.txt
shasum -a 256 ~/Library/Application\ Support/AmphetamineXL/Rollback/v2.2-baseline/AmphetamineXL-v2.2-baseline.dmg
pmset -g
pmset -g custom
pmset -g assertions
pmset -g live
pgrep -fal 'AmphetamineXL|caffeinate|ScreenSaverEngine'
```

The fixed build also writes a baseline snapshot to:

```bash
~/Library/Application Support/AmphetamineXL/baseline-snapshot.json
```

## Current Validation Position

- Initial user inspection on 2026-04-02 indicates the current state appears to work well
- This should still be treated as provisional until several weeks of real closed-lid use have passed
- If that longer validation fails, rollback preference is the pre-change "nuclear option" baseline from before the recent cleanup, recovery, and runtime-profile changes

## Tier 1: Artifact Rollback

Reinstall the frozen v2.2 app bundle or DMG if the fixed build proves insufficient.

```bash
pkill -x AmphetamineXL 2>/dev/null || true
open ~/Library/Application\ Support/AmphetamineXL/Rollback/v2.2-baseline/AmphetamineXL-v2.2-baseline.dmg
```

Verify after reinstall:

```bash
pgrep -fal 'AmphetamineXL|caffeinate|ScreenSaverEngine'
pmset -g assertions
```

## Tier 2: Active Runtime Rollback Contract

Active mode now always uses `legacy-max-awake` while preserving the new cleanup and diagnostics.

The active runtime is allowed to apply:

- `standby 0`
- `hibernatemode 0`
- `autopoweroff 0` where supported
- `sleep 0`
- `displaysleep 0`
- `disablesleep 1`

On disable, quit, termination, or recovery, the app restores the exact captured values it replaced, including:

- `standby`
- `hibernatemode`
- `sleep`
- `displaysleep`
- `disablesleep`

## Tier 3: Machine-State Rollback

If the app must be bypassed entirely, reapply the exact baseline state or a known effective emergency state manually.

Known emergency state:

```bash
sudo pmset -a standby 0 hibernatemode 0 sleep 0 displaysleep 0
sudo pmset disablesleep 1
```

Return to a normal portable baseline:

```bash
sudo pmset -a standby 1 hibernatemode 3 sleep 10 displaysleep 5
sudo pmset disablesleep 0
```

Adjust the timer values above if your saved baseline used different `sleep` or `displaysleep` values.

## Runtime Expectations

- Caffeine ON: aggressive max-awake machine state
- Caffeine OFF: captured machine state restored when the power settings update succeeds
- App quit: captured machine state restored when the power settings update succeeds

## Automatic Rollback Triggers

Rollback immediately if any of these happen:

- Closed-lid wakefulness regresses
- The lid-close lock plus display-off path regresses
- `caffeinate` survives app quit or crash
- The app introduces unowned `pmset` drift
- The new diagnostics logs are missing or incomplete during a failure
- Multi-week real-world testing shows the current build is less reliable than the pre-change baseline

## Preferred Fallback Order

If the current build disappoints during the extended validation window, prefer rollback in this order:

1. Pre-change "nuclear option" baseline from `~/Library/Application Support/AmphetamineXL/Rollback/v2.2-baseline/`
2. Manual machine-state rollback to the known emergency state in Tier 3
3. Only after rollback, investigate a new forward fix from logs and captured evidence

## Evidence Checklist

Every rollback decision should capture:

```bash
pgrep -fal 'AmphetamineXL|caffeinate|ScreenSaverEngine'
pmset -g
pmset -g custom
pmset -g assertions
pmset -g live
open ~/Library/Application\ Support/AmphetamineXL/Logs
```
