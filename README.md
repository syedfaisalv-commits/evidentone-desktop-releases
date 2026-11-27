# evidentONE desktop: downloads

Installers and update files for the **evidentONE desktop app** (Windows and Mac). This repository holds only released
installers and updater metadata: no code, no secrets. The app itself opens evidentONE; you sign in through evidentGATE.

## Download (latest release)
- Mac (Apple silicon and Intel): [latest release](https://github.com/syedfaisalv-commits/evidentone-desktop-releases/releases/latest), file `evidentONE_<version>_universal.dmg`
- Windows: same page, `evidentONE_<version>_x64-setup.exe` (or the `.msi` for managed rollouts)

## Install notes (unsigned test builds)
**Mac:** open the dmg, drag evidentONE to Applications. The first time, right-click the app, choose Open, then Open
again (or System Settings > Privacy & Security > Open Anyway). If macOS says the app is damaged, run
`xattr -dr com.apple.quarantine /Applications/evidentONE.app` once in Terminal.

**Windows:** run the installer. When SmartScreen shows "Windows protected your PC", click More info, then Run anyway.
The setup installs for the current user (no administrator needed).

## Updates
From version 0.1.1 the app updates itself from this repository's latest release. Version 0.1.0 cannot: install 0.1.1 once.

## Sign-in
The app opens evidentONE; sign-in is through evidentGATE.

An EVIDENTCORE product.
