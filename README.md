<h1 align="center">Dhi Mike - Always-On Windows Hotkey Companion on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Dhi Mike - hotkey utility, background tray app, quick-access settings, daily task companion</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dhi Mike on Windows, reference page banner" width="100%"></p>

<h2 align="center">Start the Installer</h2>

<p align="center">
  <a href="https://hungmukherjee.github.io/dhi-mike/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dhi Mike
​
Dhi Mike is a background utility by its solo developer for Windows users who want a lightweight always-on companion, with quick-access hotkeys and a simple settings panel for daily tasks.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 1.5 GHz | Quad-core 2.0 GHz |
| RAM | 2 GB | 4 GB |
| GPU or network | No GPU required | No GPU required |
| Storage | 150 MB free space | 500 MB free space |
| Tray requirement | System tray access | System tray with hotkey permissions |

## Recipes

### Recipe 1: Bind a global hotkey to launch a program

Set a hotkey that opens your most-used application from anywhere.

1. Open the Dhi Mike settings panel from the tray icon.
2. Go to the Hotkeys tab and click Add Binding.
3. Press your key combination, then pick the target executable with Browse.
4. Click Save Binding and close the panel.

**Gotcha:** A hotkey already claimed by Windows or another app will silently fail, so test the combination before relying on it.

### Recipe 2: Make Dhi Mike start with Windows

Keep the companion running after every reboot without manual launches.
​
1. Right-click the Dhi Mike tray icon and choose Settings.
2. Open the Startup section.
3. Enable Launch at sign-in and pick Start minimized.
4. Click Apply, then restart to confirm.

**Gotcha:** Disabling the app in Task Manager's Startup tab overrides this setting, so re-enable it there if the icon stops appearing.

### Recipe 3: Create a hotkey to open a folder

Jump straight to your project or download folder with one key press.

1. In the Hotkeys tab, click Add Binding.
2. Choose Open Folder as the action type.
3. Browse to the folder path and assign a key combination.
4. Save and press the hotkey to test it.

**Gotcha:** Network paths on a disconnected drive will stall the app for a few seconds, so prefer local folders for instant response.

### Recipe 4: Change the hotkey for the settings panel

Remap the default panel shortcut when it clashes with another tool.

1. Open Settings and select the Hotkeys tab.
2. Find Open Settings Panel in the list.
3. Click the current shortcut field and press the new combination.
4. Confirm with Save, then reopen the panel using the new keys.

**Gotcha:** Some keyboard layouts report shifted characters differently, so avoid bindings that depend on symbols.

### Recipe 5: Export your hotkey profile

Back up your bindings before reinstalling or moving to another machine.

1. Open the Settings panel and switch to the Profiles tab.
2. Select the active profile and click Export.
3. Choose a destination and save the .dhp file.
4. Keep the file with your regular backups.

**Gotcha:** Exported profiles store full executable paths, so bindings may point to missing files on a different PC.

### Recipe 6: Pause Dhi Mike temporarily

Stop hotkeys from firing during games or screen sharing.

1. Right-click the tray icon.
2. Choose Pause Hotkeys from the menu.
3. The icon dims to confirm the paused state.
4. Right-click again and choose Resume Hotkeys when done.

**Gotcha:** Pausing does not close the app, so it still consumes a small amount of memory while idle.

## FAQ

### Can I run multiple hotkey profiles at once?

No, Dhi Mike activates one profile at a time. Switch profiles from the Profiles tab, and export each one if you need to keep several configurations saved.

### Where does Dhi Mike store its settings?

Configuration lives in the user's AppData folder under the Dhi Mike directory. Back up that folder or use the profile export before a reinstall to keep your bindings.
​
### Do hotkeys work when an app runs as administrator?

Bindings from a normal user session do not reach elevated windows. Run Dhi Mike at the same privilege level if you need hotkeys inside administrator apps.

### Can I assign more than one hotkey to the same action?

Yes, add a second binding for the same target in the Hotkeys tab. Each binding is stored separately, so removing one leaves the other active.

## Notes

Dhi Mike is a standalone utility developed and maintained by its solo developer. Windows is a trademark of Microsoft Corporation. All other product names mentioned are the property of their respective owners.

<!-- m:c7b209fa23 -->
