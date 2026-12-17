![Shiftpoint VI driving HUD for GTA VI Story Mode](images/cover.jpg)

# Shiftpoint VI

**GTA VI Story Mode** · Windows x64 · By [LowPolyPigeon](https://github.com/LowPolyPigeon)

Back out of a tight spot at 10% throttle. Switch to Sport for the open road. Shiftpoint VI gives keyboard drivers four adjustable drive modes and a dashboard that changes with the vehicle.

[![Download latest version](images/download.svg)](https://github.com/LowPolyPigeon/ShiftpointVI/releases/latest)

**Preview only** · The first build hasn’t been released yet. The button opens GitHub Releases. Choose [Watch → Custom → Releases](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications#configuring-your-watch-settings-for-an-individual-repository) to get notified.

## Inside the menu

Press <kbd>F2</kbd> to open the menu on VODKA. In **Drive**, adjust a throttle limit and watch the pedal move in the preview. Each limit applies in forward and reverse. Braking stays at full strength.

[![Drive tab with the throttle and reverse limits, a pedal preview and the Sport dashboard](images/tab-drive.jpg)](images/tab-drive.jpg)

Use <kbd>Tab</kbd> to switch sections and the arrow keys to change settings. Select any screenshot below to see it full size.

<table>
  <tr>
    <td width="33%" align="center"><a href="images/tab-speedo.jpg"><img src="images/tab-speedo.jpg" alt="Speedo tab showing automatic dashboard selection"></a><br><strong>Speedo</strong><br>Style, units and size</td>
    <td width="33%" align="center"><a href="images/tab-dash.jpg"><img src="images/tab-dash.jpg" alt="Dash tab showing the pedal bars in the dashboard preview"></a><br><strong>Dash</strong><br>Lights, signals and pedals</td>
    <td width="33%" align="center"><a href="images/tab-controls.jpg"><img src="images/tab-controls.jpg" alt="Controls tab showing the convertible roof shortcuts"></a><br><strong>Controls</strong><br>Vehicle guide and roof keys</td>
  </tr>
  <tr>
    <td align="center"><a href="images/tab-alerts.jpg"><img src="images/tab-alerts.jpg" alt="Alerts tab showing a roof notification"></a><br><strong>Alerts</strong><br>Drive mode and roof alerts</td>
    <td align="center"><a href="images/tab-layout.jpg"><img src="images/tab-layout.jpg" alt="Layout tab showing dashboard positioning and shading"></a><br><strong>Layout</strong><br>Position and background</td>
    <td align="center"><a href="images/tab-menu.jpg"><img src="images/tab-menu.jpg" alt="Menu settings tab showing the shortcut for opening the menu"></a><br><strong>Menu</strong><br>Shortcut, size and opacity</td>
  </tr>
</table>

## Pick your dashboard

Leave **Speedo** on **Auto** to match the vehicle, or use one style for every drive. Choose km/h or mph, move the HUD to any corner and hide individual indicators.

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

## Behind the wheel

![Switching to Sport with Left Alt and opening the convertible roof with T](images/controls.jpg)

| Default shortcut | Action |
| --- | --- |
| <kbd>F2</kbd> | Open the mod menu. |
| <kbd>F1</kbd> | Show the vehicle guide and your current turn signal bindings. |
| <kbd>Left Alt</kbd> | Cycle through Slow (10%), Comfort (30%), Normal (50%) and Sport (100%). |
| <kbd>T</kbd> or <kbd>Mouse 4</kbd> | Open or close the roof on compatible convertibles. |

**If your runner reserves function keys**, check the shortcuts on the installer’s last screen. New VIctory, Bogdy, ReVIctory, ReVive, Foxhound and Darner profiles start with <kbd>Page Up</kbd> for the menu and <kbd>Page Down</kbd> for the guide. Existing preferences take priority.

## Will it work with my launcher?

Check which **runner** your launcher starts. That’s the program that runs the game and loads mods. For example, Americas Launcher can start VODKA or LarpCity. Choose the one you actually play with.

**VODKA** is the reference setup. Use **Americas Launcher** for its VODKA profile or **VODKA** for a standalone installation. For other launchers, **Browse files** lets you select the runner directly. Check the destination in **File details** before you confirm.

<details>
<summary><strong>Other runners and their requirements</strong></summary>

These profiles are **experimental**. The installer has been tested with local copies of the folder layouts. Each runner still needs an in-game check for live RPM, gears and controls.

| Runner | What to check |
| --- | --- |
| VIctory Bogdy | Use a build with native mods, such as 2.4 or 2.5. Disable competing menus in the launcher first. |
| VODKA RDNA | Select the RDNA build’s own executable. |
| DarlingLucia | Enable native mods in the launcher, then rescan. |
| Larp AMD and LarpCity | Use a build with native DLL support and Xbox button prompts for Vice KBM. |
| ReVive | Check that mods are enabled for the active installation. |
| GIMZZY | Use a v5 build with native mod support. Setup blocks older builds without a confirmed loader. |
| Kelvaroq | Refresh the Mods page, enable the new DLLs and load ViceStart last. |
| Clancy LARP | Enable native mods and check for duplicate plugins in other mods folders. |
| VIctory, ReVIctory, Foxhound and Darner | Check the selected mods folder. ReVIctory requires native mods to be enabled in Launch Overrides. |
| Custom runner | Select the executable and its existing `mods` folder. The runner must load native Windows DLLs. |

Shiftpoint checks for game build `1794606036` and the ViceHook functions it needs. If either check fails, the dashboard stays inactive. A successful file check alone can’t confirm that the game loaded every plugin.

</details>

## How Shiftpoint VI works

I built the dashboard and driving controls in **C++** and the Windows installer in **C# with WPF**. ViceHook loads the mod inside the game. A small adapter reads vehicle data through ViCore, so the tachometer, gear indicator and pedals follow what the car is doing.

**Build status** · The test installer is unsigned. The source and installer are still private. My offline tests cover 329 vehicle definitions, four dashboard styles plus Auto, and installation and recovery with damaged downloads or modified backups.

- **Changes to your files.** Open **File details** before confirming. Setup adds the plugins and artwork, changes three Vice KBM bindings (accelerate, brake/reverse and bike sprint) and flags known conflicting mods. It can move those mods to backup. Shared folders can affect more than one launcher.
- **Controls and settings.** ViceHook passes key presses to the mod for navigation, shortcuts and rebinding. Shiftpoint saves your preferences in `ShiftpointVI.ini` next to the plugin.
- **Update checks.** Once per game launch, Shiftpoint asks [GitHub for the latest release](https://docs.github.com/en/rest/releases/releases#get-the-latest-release). The request sends no gameplay data, key presses or settings. A newer release triggers an **Update available** notice. Open **Menu → About** for details. You decide when to download and install it.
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
