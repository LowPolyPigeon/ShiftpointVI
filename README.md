![Shiftpoint VI driving HUD for GTA VI Story Mode](images/cover.jpg)

<!--
portwatch-verify-e4zngckxesip
-->

<p align="center">
  <strong>7 dashboards · 4 drive modes · Custom&nbsp;shortcuts</strong>
</p>

<p align="center">
  <a href="https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest/download/Shiftpoint-VI-Setup.exe"><img src="images/download.svg" alt="Download latest version" width="260"></a> &nbsp;
  <a href="https://buymeacoffee.com/lowpolypigeon"><img src="images/coffee.svg" alt="Buy me a coffee" width="202"></a><br>
  <sub>Windows x64 &nbsp; · &nbsp; <a href="https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest">Release notes</a> &nbsp; · &nbsp; <a href="https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest/download/SHA256SUMS.txt">SHA-256</a></sub>
</p>

## Quick start

1. Close GTA VI. Run the unsigned installer and select your launcher.
2. Choose **TrueKeys** (recommended) or **Vice KBM**. Review **File details** and confirm the installation.
3. Start Story Mode. By default, <kbd>F2</kbd> opens the menu and <kbd>F1</kbd> shows the guide **only in a vehicle**.

**Updating from Vice KBM?** Setup preselects **TrueKeys** when supported. TrueKeys affects every launcher using the same game folder. Select **Vice KBM** before confirming if you prefer your current controls.

<details>
<summary><strong>Launcher compatibility and alternate keys</strong></summary>

Choose the port you launch. If it’s missing, select **Browse files** and choose its executable. Check the destination in **File details**. Both options use ViceHook and ViCore. For TrueKeys, setup needs the original game loader and a supported runner. Select `game_scarlett_master.exe` if prompted.

Shiftpoint checks for game build `1794606036` and the ViceHook functions it needs. Each port needs native Windows DLL support. TrueKeys gameplay was tested on VODKA. For other ports, installer checks cover file layouts and backups. Test the controls on your build.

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

VIctory Bogdy uses <kbd>K</kbd> and <kbd>Page Down</kbd>. Other ports may use <kbd>Page Up</kbd> for the menu and <kbd>Page Down</kbd> for the guide. Setup shows your menu key when it finishes.

</details>

[![Drive tab showing the Comfort throttle limit at 30% for forward and reverse, with full braking](images/tab-drive.jpg)](images/tab-drive.jpg)

## Features and controls

<details open>
<summary><strong>Dashboard styles and night mode</strong></summary>

Choose **Speedo → Style → Auto** to match your vehicle, or select a style. Set the size, position and road speed units in the menu.

<p align="center">
  <a href="images/modern.jpg"><img width="49%" src="images/modern.jpg" alt="Modern dashboard"></a>
  <a href="images/sport.jpg"><img width="49%" src="images/sport.jpg" alt="Sport dashboard"></a>
  <br><sub>Modern &nbsp; / &nbsp; Sport</sub>
</p>

<p align="center">
  <a href="images/classic.jpg"><img width="49%" src="images/classic.jpg" alt="Classic dashboard"></a>
  <a href="images/utility.jpg"><img width="49%" src="images/utility.jpg" alt="Utility dashboard"></a>
  <br><sub>Classic &nbsp; / &nbsp; Utility</sub>
</p>

<p align="center">
  <a href="images/motorcycle.jpg"><img width="49%" src="images/motorcycle.jpg" alt="Motorcycle dashboard"></a>
  <a href="images/marine.jpg"><img width="49%" src="images/marine.jpg" alt="Marine dashboard"></a>
  <br><sub>Motorcycle &nbsp; / &nbsp; Marine</sub>
</p>

<p align="center">
  <a href="images/minimal.jpg"><img width="49%" src="images/minimal.jpg" alt="Minimal dashboard"></a>
  <a href="images/warning-lights.jpg"><img width="49%" src="images/warning-lights.jpg" alt="Tire and traction warnings"></a>
  <br><sub>Minimal &nbsp; / &nbsp; Traction and tire warnings</sub>
</p>

- **Motorcycle** adds a shift indicator. Boats use **Marine** with knots and a heading when available.
- **Minimal** shows speed and gear. Enabled warnings still appear when needed.
- **Dynamic HUD** dims the dashboard at a stop. **Startup sweep** animates the gauge at ignition.
- In **Dash**, turn traction and tire warnings on or off separately. Amber indicates a skid, pink a damaged tire. [Compare the indicators](images/road-indicators.jpg)

**Night mode** switches all seven dashboards to warmer colors at dusk. Select **Auto** or **Off** in Speedo.

[![Sport dashboard at night with a warm yellow speed readout and amber RPM gauge](images/night-sport.jpg)](images/night-sport.jpg)

</details>

<details open>
<summary><strong>Drive modes, steering and hazards</strong></summary>

Use <kbd>Left Alt</kbd> to cycle through **Slow**, **Comfort**, **Normal** and **Sport**. Adjust forward and reverse throttle in the Drive tab. Braking stays at full strength.

- [Smooth steering](images/smooth-steering.png) eases A/D input on cars and motorcycles at low speed. Press Enter to enable it at 40%. Custom steering keys and controller input stay unchanged.
- [Drive memory](images/drive-memory.png) remembers the last mode for each vehicle model when throttle limits are on.

Both options start off. In Controls, you can also turn off [manual hazards](images/hazard-lights.png) or [automatic hazards](images/automatic-hazards.png) separately. Brake hard from at least 100 km/h to 10 km/h with both signals off to trigger a five-second flash. Accelerating or indicating cancels it.

</details>

<details open>
<summary><strong>Menu settings and diagnostics</strong></summary>

Use <kbd>Tab</kbd> to switch tabs and the arrow keys to select and adjust settings. Press <kbd>Enter</kbd> to change a shortcut.

<p align="center">
  <a href="images/tab-speedo.jpg"><img width="32%" src="images/tab-speedo.jpg" alt="Speedo tab"></a>
  <a href="images/tab-dash.jpg"><img width="32%" src="images/tab-dash.jpg" alt="Dash tab"></a>
  <a href="images/tab-controls.jpg"><img width="32%" src="images/tab-controls.jpg" alt="Controls tab"></a>
  <br><sub>Speedo &nbsp; / &nbsp; Dash &nbsp; / &nbsp; Controls</sub>
</p>

<p align="center">
  <a href="images/tab-alerts.jpg"><img width="32%" src="images/tab-alerts.jpg" alt="Alerts tab"></a>
  <a href="images/tab-layout.jpg"><img width="32%" src="images/tab-layout.jpg" alt="Layout tab"></a>
  <a href="images/tab-menu.jpg"><img width="32%" src="images/tab-menu.jpg" alt="Menu tab"></a>
  <br><sub>Alerts &nbsp; / &nbsp; Layout &nbsp; / &nbsp; Menu</sub>
</p>

- **Mouse sensitivity** adjusts the camera on foot and in vehicles. Press Enter to return to 1.0× with the Shiftpoint TrueKeys profile or the original sensitivity with Vice KBM 2026.12.14.
- **Menu → About** checks ViceHook, ViCore, the active input plugin and vehicle telemetry. Open **Controls** in the panel header to see your shortcuts and resolve conflicts.

</details>

<details open>
<summary><strong>Keyboard, mouse and flight controls</strong></summary>

In **Controls**, press <kbd>Enter</kbd> on **Drive mode key**, **Hazard key** or **Horn / nitro key**, then press the new key. Check **Menu → About → Controls** if a shortcut stops working.

![Switching to Sport with Left Alt and opening the convertible roof with T](images/controls.jpg)

| Default shortcut | Action |
| --- | --- |
| <kbd>F2</kbd> | Open the mod menu. |
| <kbd>Caps Lock</kbd> | Focus on foot. |
| <kbd>F1</kbd> | Toggle the vehicle guide. Only works in a vehicle. Pilots see flight controls. |
| Hold <kbd>W</kbd> or <kbd>S</kbd> | Start moving as you take the driver’s seat. If the engine stays off at a standstill, Shiftpoint retries once. |
| <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> | Complete Jumpstart with Smooth steering on or off. |
| <kbd>Left Alt</kbd> | Switch drive mode. Default limits are 10%, 30%, 50% and 100%. |
| <kbd>Shift</kbd> | Tap for the horn. Hold for nitro on supported vehicles. |
| <kbd>←</kbd> / <kbd>→</kbd> or <kbd>[</kbd> / <kbd>]</kbd> | Signal a turn. |
| Click the mouse wheel | Toggle hazard lights. |
| Hold the mouse wheel | Look behind. |
| <kbd>T</kbd> or <kbd>Mouse 4</kbd> | Open or close the roof on compatible convertibles at 30 km/h or less. |
| <kbd>Shift</kbd> / <kbd>Ctrl</kbd> | With TrueKeys, lean on motorcycles or operate the lift, arm or blade on supported machines. |
| Hold <kbd>Space</kbd> + <kbd>A</kbd> / <kbd>D</kbd> | Turn more tightly on supported boats with TrueKeys. |

On **VIctory Bogdy**, press <kbd>K</kbd> for the menu and <kbd>Page Down</kbd> for the guide. Follow the first-launch hint if K is in use. VIctory, ReVIctory, ReVive, Foxhound and Darner default to <kbd>Page Up</kbd> and <kbd>Page Down</kbd>.

**Vehicle guide** reads supported bindings for your vehicle. The game draws its own prompts separately, so they can show different keys. Select **Automatic** to show it for 3–15 seconds the first time you enter each vehicle in a session. Choose **Manual** to use the guide key only, or **Off** to hide it. [View the guide](images/vehicle-guide.png)

**Controller** — Throttle limits apply to the keyboard. Controller triggers keep their analog range. Switching back to the keyboard keeps the selected drive mode.

### Flight controls

| Default controls | Plane | Helicopter |
| --- | --- | --- |
| <kbd>W</kbd> / <kbd>S</kbd> | Increase power / reduce power or brake | Ascend / descend |
| Right click | Nose up | Nose up |
| Left click | Nose down | Nose down |
| <kbd>A</kbd> / <kbd>D</kbd> | Roll left / right | Roll left / right |
| <kbd>Q</kbd> / <kbd>E</kbd> | Yaw left / right | Yaw left / right |
| <kbd>Ctrl</kbd> or <kbd>H</kbd> | Toggle retractable landing gear | — |

With TrueKeys, <kbd>G</kbd> also toggles landing gear on equipped planes. Check the guide for custom flight bindings.

</details>

## Support

<details>
<summary><strong>Update, repair or uninstall</strong></summary>

**Update** · Press the menu key shown on the update banner, or check **Menu → About** later. Close GTA VI, reopen setup and choose **Download & Update**.

**Change controls** · With the game closed, reopen setup for the same launcher and select **Switch controls to Vice KBM** or **Switch controls to TrueKeys**. Review the backup and confirm **Change controls**.

**Repair** · Select the same launcher. If setup finds damaged settings or missing files, choose **Review repair** to check the proposed changes.

**Uninstall** · Select the same launcher and choose **Uninstall & restore**. Setup restores the original files and keeps your preferences. Keep the backups in `%LOCALAPPDATA%\ShiftpointVI\Backups`.

</details>

<details>
<summary><strong>How it works, backups and file verification</strong></summary>

The dashboard and driving controls use **C++**. ViceHook loads the mod, and ViCore provides vehicle data through an adapter. The Windows installer uses **C# and WPF**.

The source code is private. Offline tests cover 329 vehicle definitions, dashboard selection, speed units, warning indicators, corrupted downloads and modified backups.

- **Changes to your files.** Open **File details** before confirming. Setup adds the plugins and artwork. It can move conflicting mods to backup. Shared folders can affect more than one launcher.
- **TrueKeys profile.** Setup uses the official 0.6.2 DLL and adapts `truekeys.ini` for driving, Jumpstart, aircraft and equipment. It backs up Vice KBM and its prompts and keeps your Vice bindings. If setup cannot merge an existing TrueKeys profile, it asks before backing it up and replacing it.
- **Loader conflicts.** On VODKA and Americas, setup backs up recognized extra copies of ViceHook. It verifies the original game loader before enabling TrueKeys or switching back to Vice KBM. Either change affects all launchers sharing the game folder. Unrecognized loaders still require review.
- **Vice KBM bindings.** Shiftpoint handles acceleration, braking, reverse and bike sprint. In the default aircraft profile, setup reassigns the mouse buttons from shooting and aiming to pitch. It preserves custom aircraft bindings.
- **Focus.** With Vice KBM 2026.12.14 and the default Caps Lock binding, setup backs up the bindings and assigns the key to Shiftpoint. This prevents a second command while you hold the key. Custom Focus shortcuts stay unchanged.
- **Smooth steering.** Only supported cars and motorcycles use smoothing. When you enter a parked vehicle with the engine off, Shiftpoint waits for ignition or movement before taking over A/D. The TrueKeys profile lets Shiftpoint handle road steering directly.
- **Vice KBM steering backup.** `SteeringAssist.exe` backs up the default Vice KBM A/D bindings in `%LOCALAPPDATA%\ShiftpointVI\SteeringBackups` before temporarily unbinding them. It restores the keys when you leave the vehicle, turn smoothing off or exit the game. Custom steering keys stay untouched.
- **Controls and settings.** ViceHook passes key presses to the mod for navigation, shortcuts and rebinding. Camera changes are saved in `truekeys.ini` for TrueKeys or applied in memory for Vice KBM. Each keeps its own sensitivity. Shiftpoint saves your preferences in `ShiftpointVI.ini` next to the plugin.
- **Update checks.** The mod and installer each check [GitHub for the latest release](https://docs.github.com/en/rest/releases/releases#get-the-latest-release) at startup. Neither sends gameplay data, key presses or settings. Only the installer downloads updates, and only when you choose **Download & Update**. It checks the file against GitHub’s SHA-256 digest and verifies the product version before opening it.

**Existing plugins.** Setup backs up misplaced or duplicate copies of `VehicleShortcuts.asi` and `DriveModes.asi` and keeps one active copy of each. Unrelated `.asi` files in `mods` can stay where they are.

<details>
<summary><strong>Verify third-party downloads (SHA-256)</strong></summary>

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

**[TrueKeys 0.6.2](https://github.com/FiveNine/truekeys/releases/tag/v0.6.2)** by FiveNine · `truekeys-0.6.2-windows.zip` (recommended)

```text
825A7727980AAEE9FAEB8F1825960881A99916BBBBA2D527D284FF4F1134C4FC
```

**[Vice KBM 2026.12.14](https://github.com/Eckanom/ViceKBM/releases/tag/v2026.12.14)** by Eckanom · `ViceKBM-manual-2026.12.14.zip` (alternative)

```text
61BDFEB2A94E047BACF2DB1E9B953BB5DF69D8A7207754AE708F9099EB4BF0E9
```

To check an archive yourself, open PowerShell in its download folder and run [Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) with the archive’s filename.

```powershell
(Get-FileHash -LiteralPath .\Coastline.zip -Algorithm SHA256).Hash
```

Compare all 64 characters with the value above. A match confirms you have the expected file. It cannot establish that the code is safe or verify the Shiftpoint installer itself.

</details>

</details>

[<img src="images/compatibility.svg" width="180" alt="Report compatibility">][compatibility] &nbsp; [<img src="images/issue.svg" width="148" alt="Report an issue">][issue]

[compatibility]: https://github.com/LowPolyPigeon/ShiftpointVI/issues/new?title=Compatibility%20report%20%E2%80%94%20&body=%23%23%23%20Setup%0A-%20Launcher%20and%20port%20version%0A-%20Shiftpoint%20VI%20version%0A-%20TrueKeys%20or%20Vice%20KBM%0A-%20Graphics%20card%0A-%20Keyboard%20or%20controller%0A%0A%23%23%23%20Results%0A-%20Installation%0A-%20Dashboard%2C%20RPM%20and%20gears%0A-%20Driving%20controls%0A%0A%23%23%23%20Anything%20else%3F%0A
[issue]: https://github.com/LowPolyPigeon/ShiftpointVI/issues/new?title=Issue%20%E2%80%94%20&body=%23%23%23%20What%20happened%3F%0A%0A%23%23%23%20What%20did%20you%20expect%3F%0A%0A%23%23%23%20Steps%20to%20reproduce%0A1.%20%0A%0A%23%23%23%20Setup%0A-%20Launcher%20and%20port%20version%0A-%20Shiftpoint%20VI%20version%0A-%20TrueKeys%20or%20Vice%20KBM%0A-%20Keyboard%20or%20controller%0A%0ARemove%20personal%20details%20from%20any%20screenshots%20or%20log%20excerpts%20before%20posting.
