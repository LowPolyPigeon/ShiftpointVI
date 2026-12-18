![Shiftpoint VI driving HUD for GTA VI Story Mode](images/cover.jpg)

# Shiftpoint VI

**GTA VI Story Mode** · Windows x64 · By [LowPolyPigeon](https://github.com/LowPolyPigeon)

- **Four drive modes** with adjustable throttle limits for forward and reverse. Braking stays at full strength.
- [**Smooth steering and drive memory**](#drive-and-controls) for keyboard drivers. Both are optional.
- **[Seven dashboard styles](#dashboard-styles)** including Motorcycle, Marine and Minimal. Choose the size, position and units.
- **Vehicle controls** for turn signals, hazard lights and convertible roofs.

[![Download latest version](images/download.svg)](https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest/download/Shiftpoint-VI-Setup.exe) &nbsp; [![Report compatibility](images/compatibility.svg)][compatibility] &nbsp; [![Report an issue](images/issue.svg)][issue]

[compatibility]: https://github.com/LowPolyPigeon/ShiftpointVI/issues/new?title=Compatibility%20report%20%E2%80%94%20&body=%23%23%23%20Setup%0A-%20Launcher%20and%20port%20version%0A-%20Shiftpoint%20VI%20version%0A-%20Graphics%20card%0A-%20Keyboard%20or%20controller%0A%0A%23%23%23%20Results%0A-%20Installation%0A-%20Dashboard%2C%20RPM%20and%20gears%0A-%20Driving%20controls%0A%0A%23%23%23%20Anything%20else%3F%0A
[issue]: https://github.com/LowPolyPigeon/ShiftpointVI/issues/new?title=Issue%20%E2%80%94%20&body=%23%23%23%20What%20happened%3F%0A%0A%23%23%23%20What%20did%20you%20expect%3F%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%20%0A%0A%23%23%23%20Setup%0A-%20Launcher%20and%20port%20version%0A-%20Shiftpoint%20VI%20version%0A-%20Keyboard%20or%20controller%0A%0ARemove%20personal%20details%20from%20any%20screenshots%20or%20log%20excerpts%20before%20posting.

**[Release notes](https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest)** · [SHA-256 checksum](https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest/download/SHA256SUMS.txt) · [Launcher compatibility](#launcher-compatibility) · [Night mode](#night-mode)

## Installation

1. Close GTA VI and run `Shiftpoint-VI-Setup.exe`. The Windows installer is unsigned.
2. Select the launcher or port you use. Check **File details** before confirming. Setup backs up changed files and downloads any missing [required components](#how-shiftpoint-vi-works) from GitHub.
3. Start Story Mode. Press **F2** to open the menu. **F1** shows the vehicle guide **only while you’re in a vehicle**.

Some ports use **Page Up** for the menu and **Page Down** for the guide. Setup shows your menu key when it finishes.

**Updates.** A six-second notice shows your menu key when an update is available. You can also check **Menu → About**. Close GTA VI, reopen the installer and choose **Download & Update**. Review the changes before installing.

**Repair.** Close the game and reopen the installer for the same launcher. If setup detects missing files or damaged settings, choose **Review repair**. Check the proposed changes before confirming. Setup backs up affected files first.

**Existing plugins.** Setup backs up misplaced or duplicate copies of `VehicleShortcuts.asi` and `DriveModes.asi` and keeps one active copy of each. Unrelated `.asi` files in `mods` can stay where they are.

**Uninstall.** Reopen the installer, select the same launcher and choose **Uninstall & restore**. Setup returns the backed-up plugins to their original folders.

## Menu settings

On VODKA, press <kbd>F2</kbd> to open the menu. Use <kbd>Tab</kbd> to switch tabs and the arrow keys to adjust settings. In **Drive**, set how much throttle <kbd>W</kbd> and <kbd>S</kbd> apply in each mode.

**[Controls → Mouse sensitivity](images/tab-controls.jpg)** adjusts the camera both on foot and in vehicles. Use <kbd>←</kbd> and <kbd>→</kbd> to change it instantly. Press <kbd>Enter</kbd> or <kbd>Space</kbd> to use your original Vice KBM value. Live adjustment requires the supported Vice KBM build (2026.12.14).

In **Controls**, set **Vehicle guide** to **Automatic**, **Manual** or **Off**. Automatic shows the controls the first time you enter each vehicle in a session. Choose how long they stay visible, from 3 to 15 seconds.

[![Drive tab showing the Comfort throttle limit at 30% for forward and reverse, with full braking](images/tab-drive.jpg)](images/tab-drive.jpg)

<table>
  <tr>
    <td width="33%" align="center"><a href="images/tab-speedo.jpg"><img src="images/tab-speedo.jpg" alt="Speedo tab with the Motorcycle preview selected by Auto"></a><br><strong>Speedo</strong><br>Styles, size and night mode</td>
    <td width="33%" align="center"><a href="images/tab-dash.jpg"><img src="images/tab-dash.jpg" alt="Dash tab with the amber traction warning preview and separate tire warning switch"></a><br><strong>Dash</strong><br>Lights, pedals and warnings</td>
    <td width="33%" align="center"><a href="images/tab-controls.jpg"><img src="images/tab-controls.jpg" alt="Mouse sensitivity for the in-game camera, with a character on foot"></a><br><strong>Controls</strong><br>Mouse sensitivity and vehicle shortcuts</td>
  </tr>
  <tr>
    <td align="center"><a href="images/tab-alerts.jpg"><img src="images/tab-alerts.jpg" alt="Alerts tab showing a roof notification"></a><br><strong>Alerts</strong><br>Drive mode and roof alerts</td>
    <td align="center"><a href="images/tab-layout.jpg"><img src="images/tab-layout.jpg" alt="Layout tab showing dashboard positioning and shading"></a><br><strong>Layout</strong><br>Position and background</td>
    <td align="center"><a href="images/tab-menu.jpg"><img src="images/tab-menu.jpg" alt="About with live checks for ViceHook, ViCore, Vice KBM bindings and telemetry"></a><br><strong>Menu</strong><br>Shortcuts and diagnostics</td>
  </tr>
</table>

### Drive and Controls

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/smooth-steering.png"><img src="images/smooth-steering.png" alt="Drive tab with Smooth steering at 40%"></a><br><strong>Smooth steering</strong> · Off by default<br>Press <kbd>Enter</kbd> or <kbd>Space</kbd> to start at 40%. Use <kbd>←</kbd> and <kbd>→</kbd> to adjust in 5% steps. With the default Vice KBM <kbd>A</kbd>/<kbd>D</kbd> keys, cars and motorcycles steer and recenter more gradually at low speed. Response gets quicker as you accelerate. Controller input stays unchanged.</td>
    <td width="50%" valign="top"><a href="images/drive-memory.png"><img src="images/drive-memory.png" alt="Drive tab showing the saved mode for a vehicle model"></a><br><strong>Drive memory</strong> · Off by default<br>With throttle limits enabled, Shiftpoint saves the last drive mode for each road vehicle model and restores it when you drive that model again.</td>
  </tr>
  <tr>
    <td valign="top"><a href="images/hazard-lights.png"><img src="images/hazard-lights.png" alt="Controls tab showing the wheel click shortcut for hazards"></a><br><strong>Hazard lights</strong> · On by default<br>Click the mouse wheel to switch hazards on or off. With standard Vice KBM bindings, hold the wheel button to look behind.</td>
    <td valign="top"><a href="images/automatic-hazards.png"><img src="images/automatic-hazards.png" alt="Controls tab showing hazards near a full stop"></a><br><strong>Automatic hazards</strong> · On by default<br>Brake hard from 100 km/h or more with both signals off. If you keep braking down to 10 km/h, the hazards flash for up to five seconds. Accelerating or signaling a turn cancels them.</td>
  </tr>
</table>

The [vehicle guide](images/vehicle-guide.png) shows **Wheel click** and **Hold wheel** when the vehicle and mouse bindings support both actions.

## Night mode

All seven dashboards switch to warmer colors at dusk and back at dawn. Choose **Auto** or **Off** in **Speedo → Night mode**.

[![Sport dashboard at night with a warm yellow speed readout and amber RPM gauge](images/night-sport.jpg)](images/night-sport.jpg)

## Dashboard styles

In **Speedo → Style**, choose a dashboard or leave it on **Auto** to match the vehicle. Switch between km/h and mph on the road, move the HUD to any corner and hide individual indicators.

<table>
  <tr>
    <td width="50%" align="center"><img src="images/modern.jpg" alt="Digital speed readout with a horizontal RPM gauge and circular gear indicator"><br><strong>Modern</strong></td>
    <td width="50%" align="center"><img src="images/sport.jpg" alt="Angled RPM bar with a redline and a large gear indicator"><br><strong>Sport</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="images/classic.jpg" alt="Circular tachometer around a digital speed readout"><br><strong>Classic</strong></td>
    <td width="50%" align="center"><img src="images/utility.jpg" alt="High-contrast amber and white dashboard with a segmented RPM bar"><br><strong>Utility</strong></td>
  </tr>
</table>

### Motorcycle, Marine, Minimal and warning lights

<table>
  <tr>
    <td width="50%" valign="top"><a href="images/motorcycle.jpg"><img src="images/motorcycle.jpg" alt="Motorcycle dashboard with a segmented amber tachometer and gear indicator"></a><br><strong>Motorcycle</strong><br>Auto selects a high-RPM tachometer and shift indicator on supported motorcycles.</td>
    <td width="50%" valign="top"><a href="images/marine.jpg"><img src="images/marine.jpg" alt="Marine dashboard at 26.2 knots with a heading of 063 degrees northeast"></a><br><strong>Marine</strong><br>Boats always show speed in knots. Heading appears when available.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><a href="images/minimal.jpg"><img src="images/minimal.jpg" alt="Minimal dashboard showing speed, gear and road units"></a><br><strong>Minimal</strong><br>Select this style for speed and gear only. Enabled warnings appear when needed.</td>
    <td width="50%" valign="top"><a href="images/warning-lights.jpg"><img src="images/warning-lights.jpg" alt="Sport dashboard with amber traction loss and pink tire warnings between the lights and drive modes"></a><br><strong>Road warnings</strong><br>Amber flashes during a skid or burnout. Pink stays on until the tire is repaired.</td>
  </tr>
</table>

**Speedo → Style** shows each of the seven layouts for two seconds on Auto. Your in-game dashboard stays matched to the vehicle. **Dynamic HUD** dims the display when stopped. **Startup sweep** briefly moves the gauge when you start the engine.

**Dash** previews each indicator as you select it. You can turn the two warnings on or off separately. The traction indicator uses vehicle movement and available telemetry to detect a skid. It never changes grip. The comparison below shows both warnings active on all six compatible styles.

[![Modern, Sport, Classic, Utility, Motorcycle and Minimal dashboards with both warning lights active](images/road-indicators.jpg)](images/road-indicators.jpg)

**[Menu → About](images/tab-menu.jpg)** shows whether ViceHook is running, ViCore is loaded, Vice KBM bindings were found and live RPM and gear data are available.

## Keyboard and mouse controls

![Switching to Sport with Left Alt and opening the convertible roof with T](images/controls.jpg)

| Default shortcut | Action |
| --- | --- |
| <kbd>F2</kbd> | Open the mod menu. |
| <kbd>Caps Lock</kbd> | Toggle Focus on foot. Hold or tap to send a single command. |
| <kbd>F1</kbd> | Toggle the vehicle guide. Only works in a vehicle. Pilots see flight controls. |
| Hold <kbd>W</kbd> or <kbd>S</kbd> | Start moving as you take the driver’s seat. If the engine stays off at a standstill, Shiftpoint retries once. |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Complete Jumpstart with Smooth steering on or off. |
| <kbd>Left Alt</kbd> | Cycle through Slow (10%), Comfort (30%), Normal (50%) and Sport (100%). |
| Tilt the mouse wheel left or right | Signal a turn. |
| Click the mouse wheel | Toggle hazard lights. |
| Hold the mouse wheel | Look behind with standard Vice KBM bindings. |
| <kbd>T</kbd> or <kbd>Mouse 4</kbd> | Open or close the roof on compatible convertibles at 30 km/h or less. |
| <kbd>Shift</kbd> / <kbd>Ctrl</kbd> | Operate the lift on forklifts and telehandlers. Use the regular horn key to honk. |

The dashboard hides when you open the pause menu or map. If you switch windows while the game stays in view, the HUD and open menu stay visible. While aiming or using the weapon or radio wheel, the game takes priority over conflicting vehicle shortcuts.

On VIctory, Bogdy, ReVIctory, ReVive, Foxhound and Darner, the defaults are <kbd>Page Up</kbd> for the menu and <kbd>Page Down</kbd> for the guide. Setup keeps existing key bindings and shows your menu key on the final screen.

**Controller** — Throttle limits apply to the keyboard. Controller triggers keep their analog range. Switching back to the keyboard keeps the selected drive mode.

### Flight controls

| Default controls | Plane | Helicopter |
| --- | --- | --- |
| <kbd>W</kbd> / <kbd>S</kbd> | Increase power / reduce power or brake | Ascend / descend |
| Right click or <kbd>Num 5</kbd> | Nose up | Nose up |
| Left click or <kbd>Num 8</kbd> | Nose down | Nose down |
| <kbd>A</kbd> / <kbd>D</kbd> | Roll left / right | Roll left / right |
| Tilt the mouse wheel or use <kbd>Num 4</kbd> / <kbd>Num 6</kbd> | Yaw left / right | Yaw left / right |
| <kbd>Ctrl</kbd> or <kbd>H</kbd> | Toggle retractable landing gear | — |
| Hold <kbd>Tab</kbd>, select **Spray Chemicals**, then hold <kbd>Shift</kbd> | Use the sprayer on equipped crop dusters | — |

Some Duster and Mallard variants have no sprayer. If **Spray Chemicals** is missing from the wheel, check the aircraft and mission. The vehicle guide reflects custom flight bindings.

## Launcher compatibility

Select the port your launcher runs. If it’s missing from the list, use **Browse files** to select its executable. Check the destination in **File details** before installing.

- **Installer** — Installation and restore passed on simulated folder layouts for all ten ports below.
- **In game** — An earlier build received live RPM and gear data on VODKA through Americas Launcher. The current build still needs in-game testing on all ten ports.

<details>
<summary><strong>Requirements by port</strong></summary>

All ports require native Windows DLL mod support.

| Port | What to check |
| --- | --- |
| VODKA | Choose **Americas Launcher** for its VODKA profile or **VODKA** for a standalone installation. |
| VIctory Bogdy | Use a build with native mods, such as 2.4 or 2.5. Disable competing menus in the launcher first. |
| VODKA RDNA | Select the RDNA build’s own executable. |
| DarlingLucia | Enable native mods in the launcher, then rescan. |
| Larp AMD | Enable native mods and Xbox button prompts for Vice KBM. |
| LarpCity | Enable native mods and Xbox button prompts for Vice KBM. |
| ReVive | Check that mods are enabled for the active installation. |
| GIMZZY | Use a v5 build with native mod support. Setup blocks older builds without a confirmed loader. |
| Kelvaroq | Refresh the Mods page, enable the new DLLs and load ViceStart last. |
| Clancy LARP | Enable native mods and check for duplicate plugins in other mods folders. |

**Other ports** · For VIctory, ReVIctory, Foxhound and Darner, check the selected mods folder. ReVIctory also requires native mods in Launch Overrides. For a custom runner, select its executable and existing `mods` folder.

Shiftpoint checks for game build `1794606036` and the ViceHook functions it needs. If either check fails, the dashboard stays inactive.

</details>

[Report compatibility][compatibility] · [Report an issue][issue]

## How Shiftpoint VI works

The dashboard and driving controls use **C++**. ViceHook loads the mod, and ViCore provides vehicle data through an adapter. The Windows installer uses **C# and WPF**.

The source code is private. Offline tests cover 329 vehicle definitions, dashboard selection, speed units, warning indicators, corrupted downloads and modified backups.

- **Changes to your files.** Open **File details** before confirming. Setup adds the plugins and artwork. It can move conflicting mods to backup. Shared folders can affect more than one launcher.
- **Loader conflicts.** On VODKA and Americas, setup backs up recognized extra copies of ViceHook. It checks the original game file before replacing a supported TrueKeys loader. Unrecognized loaders still require review.
- **Vice KBM bindings.** Shiftpoint handles acceleration, braking, reverse and bike sprint. In the default aircraft profile, setup reassigns the mouse buttons from shooting and aiming to pitch. It preserves custom aircraft bindings.
- **Focus.** With Vice KBM 2026.12.14 and the default Caps Lock binding, setup backs up the bindings and assigns the key to Shiftpoint. This prevents a second command while you hold the key. Custom Focus shortcuts stay unchanged.
- **Smooth steering.** Only supported cars and motorcycles use smoothing. When you enter a parked vehicle with the engine off, Shiftpoint waits for ignition or movement before taking over A/D. If steering stops responding, it returns A/D to Vice KBM.
- **Steering backup.** `SteeringAssist.exe` backs up the default Vice KBM A/D bindings in `%LOCALAPPDATA%\ShiftpointVI\SteeringBackups` before temporarily unbinding them. It restores the keys when you leave the vehicle, turn smoothing off or exit the game. Custom steering keys stay untouched.
- **Controls and settings.** ViceHook passes key presses to the mod for navigation, shortcuts and rebinding. Mouse sensitivity is applied in memory while the game runs. The Vice KBM DLL stays unchanged. Shiftpoint saves your preferences in `ShiftpointVI.ini` next to the plugin.
- **Update checks.** The mod and installer each check [GitHub for the latest release](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) at startup. Neither sends gameplay data, key presses or settings. Only the installer downloads updates, and only when you choose **Download & Update**. It checks the file against GitHub’s SHA-256 digest and verifies the product version before opening it.
- **Removing the mod.** Keep the backup folder at `%LOCALAPPDATA%\ShiftpointVI\Backups`. Reopen setup, select the same launcher and choose **Uninstall & restore**. Setup checks the backups before restoring the original files and controls. It keeps your Shiftpoint preferences.

<details>
<summary><strong>Verify the three third-party downloads (SHA-256)</strong></summary>

Setup reuses matching copies of these components. When it needs a download, it checks both the archive and the main DLL against the expected SHA-256 values. A mismatch stops installation.

The links below point to the authors’ releases. These hashes cover the **downloaded archives** only.

**[ViceHook 0.11.0](https://github.com/0x000NULL/vicehook/releases/tag/v0.11.0)** by 0x000NULL · `ViceHook-0.11.0-windows-x64.zip`

```text
3C7C60E3EBDAA13C096F8056F3A8351565E9C556EBA7C1D7C5C2DB9CBFE806D6
```

**[ViCore 1.2](https://github.com/M4cs/vi-mods/releases/tag/build-3.1)** by M4cs · `Coastline.zip`

```text
3F0BB4FCF6088854938FA68506D378B420D45D8D643E8F6E969B91441FF74697
```

Setup takes only `ViCore.dll` from this archive. ViCore looks for a file named `Coastline.dll`, so Shiftpoint uses that name for its own vehicle data adapter.

**[Vice KBM 2026.12.14](https://github.com/Eckanom/ViceKBM/releases/tag/v2026.12.14)** by Eckanom · `ViceKBM-manual-2026.12.14.zip`

```text
61BDFEB2A94E047BACF2DB1E9B953BB5DF69D8A7207754AE708F9099EB4BF0E9
```

To check an archive yourself, open PowerShell in its download folder and run [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) with the archive’s filename.

```powershell
(Get-FileHash -LiteralPath .\Coastline.zip -Algorithm SHA256).Hash
```

Compare all 64 characters with the value above. A match confirms you have the expected file. It cannot establish that the code is safe or verify the Shiftpoint installer itself.

</details>
