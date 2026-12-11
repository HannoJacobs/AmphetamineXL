---
name: amphetamine-xl
description: >
  Build, deploy, and manage the AmphetamineXL macOS menu bar app.
  Use when: making changes to the app, doing a full send deployment,
  checking build status, updating the changelog, or managing the GitHub release.
---

# AmphetamineXL Skill

Repo: `/Users/hannojacobs/Documents/Code/AmphetamineXL`
GitHub: `HannoJacobs/AmphetamineXL`
Landing page: `https://hannojacobs.github.io/AmphetamineXL/`

AmphetamineXL was retired from Hanno's Mac on 11 December 2026. Keep it uninstalled and out of Login Items. Follow the [reactivation procedure](../../docs/ROLLBACK.md#reactivate-later) when Hanno explicitly requests it.

## Key Facts
- Swift Package Manager, macOS 14+, NO Xcode project file
- Menu bar caffeine toggle — holds both IOKit sleep assertions (including clamshell)
- Bundle ID: `com.hannojacobs.AmphetamineXL`
- Version lives in `create-dmg.sh` (CFBundleVersion + CFBundleShortVersionString)

## Build
```bash
cd /Users/hannojacobs/Documents/Code/AmphetamineXL
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild \
  -scheme AmphetamineXL -configuration Release -destination 'platform=macOS' build
```

## Full Send
Follow the [release and verification sequence](../../AGENTS.md#full-send-for-an-app-release). Build and package in the disposable release workspace.

## Verify the Mac is retired
```bash
test ! -e /Applications/AmphetamineXL.app && ! pgrep -x AmphetamineXL
```

Confirm AmphetamineXL is absent from Login Items and its power assertions are gone.

## Source files
- `Sources/AmphetamineXL/AppState.swift` — IOKit assertions, toggle logic, duration timer
- `Sources/AmphetamineXL/MenuBarView.swift` — SwiftUI menu bar popup
- `Sources/AmphetamineXL/AmphetamineXLApp.swift` — app entry point
- `create-dmg.sh` — packaging + version source of truth
- `docs/index.html` — landing page (GitHub Pages, auto-fetches release version)

## SwiftUI gotcha
Use `onTapGesture` not `Button` for menu rows in `MenuBarExtra(.window)` views —
Button can dismiss the popup before the action fires.
