# AmphetamineXL — Handoff Document

**Date** 2026-12-11

**Status** AmphetamineXL was removed from the Mac and its login registration was cleared. See the [retirement record and reactivation procedure](docs/ROLLBACK.md#mac-retirement-record--11-december-2026). v2.3.3 is the published release.

---

## What It Is

AmphetamineXL is a macOS menu bar app designed to keep the Mac awake with the lid closed.
- Repo: `/Users/hannojacobs/Documents/Code/AmphetamineXL`
- GitHub: https://github.com/HannoJacobs/AmphetamineXL
- Install location for reactivation is `/Applications/AmphetamineXL.app`.
- Current release: v2.3.3
- Current repo state: v2.3.3 `main`

## The Problem

MacBook (Apple Silicon) goes to Clamshell Sleep when lid closes, dropping iPhone hotspot. Need "backpack mode" — close lid, put in bag, everything stays connected.

## The Solution

**CGEvent mouse jiggle** simulates user activity without an external display.

Every second, the app posts `CGEventCreateMouseEvent(.mouseMoved)` to move the cursor 1px right then back. WindowServer can record this as `UserIsActive`.

**Discovery:** Reverse-engineered from Amphetamine's binary using `nm`, `strings`, and `otool`. Key symbols found:
- `CGEventCreateMouseEvent` / `CGEventPost` (imports)
- `pSess_MoveMouse` / `MoveMouseInterval` (properties)
- "Drive Alive" (their feature name)

## Full Defense Stack (all active simultaneously)

1. **CGEvent mouse jiggle** — 1px move every 1s (THE fix)
2. **IOKit assertions** — PreventUserIdleSystemSleep + PreventSystemSleep + PreventUserIdleDisplaySleep
3. **caffeinate -s subprocess** — kernel-level sleep prevention
4. **Network keepalive** — rotates 5 DNS servers (Cloudflare, Google, Quad9, OpenDNS, Cloudflare secondary), UDP DNS lookup + TCP SYN probe every 3s
5. **pmset max-awake profile** — while active, force `standby 0`, `hibernatemode 0`, `sleep 0`, `displaysleep 0`, `disablesleep 1` and restore the exact prior values when inactive

## Logging

Full `os.log` logging added. Subsystem: `com.hannojacobs.AmphetamineXL`, category: `SleepPrevention`.

```bash
# View all app logs
log show --predicate 'subsystem == "com.hannojacobs.AmphetamineXL"' --last 10m

# Check assertions
pmset -g assertions | grep -E "AmphetamineXL|caffeinate|UserIsActive"

# Check sleep/wake history
pmset -g log | grep -E "Sleep|Wake|Clamshell" | tail -20
```

Logs include:
- App init and assertion creation (with success/failure)
- Sleep/wake/display notifications
- Jiggle count every 60 ticks (~1 min)
- Keepalive count every 100 ticks (~5 min)
- caffeinate subprocess status

## What We Tried That Didn't Work (for posterity)

1. **IOKit assertions only** → SMC ignores them for clamshell sleep
2. **caffeinate -s** → SMC overrides it
3. **pmset standby 0** → Still enters Clamshell Sleep for ~15s then self-wakes
4. **Network pings only** → Doesn't prevent sleep, just helps hotspot stay connected after wake
5. **All of the above combined** → Still slept. Only the CGEvent mouse jiggle fixed it.

## Root Cause (documented)

On Apple Silicon with no external display, lid-close is a hardware event handled by the SMC. The SMC ignores all software sleep assertions. The ONLY thing it respects is HID (Human Interface Device) activity — which is what CGEventCreateMouseEvent provides.

This is fundamentally different from Intel Macs where `caffeinate -s` was sufficient.

## Lid-Aware Behavior (current `main`)

**Lid open:** No mouse jiggle. Assertions, `caffeinate`, keepalive, and the aggressive max-awake `pmset` profile remain active.

**Lid closed:**
1. Screen locks via ScreenSaverEngine
2. Display forced off via `pmset displaysleepnow` (no backlight burning)
3. Mouse jiggle starts (prevents clamshell sleep)
4. Display assertion held

Detection: `AppleClamshellState` polled every 2s via IOKit `IOPMrootDomain`.

## Current Runtime Contract

- Caffeine ON: always `legacy-max-awake`
- Caffeine OFF reapplies the power settings captured on enable. The captured values can already disable sleep.
- App quit or crash recovery: restore previously owned `pmset` values before continuing

## Validation Status

- Initial user inspection on 2026-04-02: current behavior appears to be working well
- December 2026: the user reported losing mobile T3 access with the lid closed. The cause was unverified. The retirement record captures the verified macOS changes and the steps to reactivate later.
