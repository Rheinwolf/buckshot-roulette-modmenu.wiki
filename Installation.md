<!-- languages -->
**English** · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!IMPORTANT]
> Always use the [latest release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> All older versions stay on GitHub so the history is complete, but their installers have known security
> problems: see [Known problems in older versions](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/SECURITY.md#known-problems-in-older-versions).

## Requirements

- Buckshot Roulette, **Steam version, on Windows** (tested with V2.2.0).
- Your own copy of the game. The mod contains no game files.

## Install with the setup (easiest)

1. Download `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` from the
   [latest release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) and run it.
2. The setup finds the game by itself, also in other Steam libraries. If it shows "Buckshot Roulette was
   not found automatically", click **Change...** and choose `Buckshot Roulette.exe` in the game folder.
   To find the folder: in Steam, right-click Buckshot Roulette → **Manage** → **Browse local files**.
3. Click **Install**. When it says "Done!", click **Start the game** (or start it from Steam) and press
   **F1**. The setup can be closed right away, it does not need to stay open.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="The setup found the game and is ready to install">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="The setup is done: start the game and press F1">
</p>

At the bottom left of the game's main menu, the game's version is now followed by
`- V1.8.0 MOD MENU LOADED (BY RHEINWOLF)` (with the mod version you installed).

The setup opens in the language you play the game in (or in your Windows language, if you haven't started
the game yet). The button with the globe at the top right switches between all 16 languages.

The setup works with the keyboard too: **Tab** moves between the buttons, **Enter** starts the main
action and **Esc** closes the window.

### "Windows protected your PC"

The setup is not code-signed, so Windows SmartScreen may stop it the first time. Click **More info**, then
**Run anyway**. Your browser may also ask whether you want to keep the file.

To make sure the file is the real one, compare its checksum with the SHA256 in the
[release notes](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

The setup's source code is [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
in the repository, with its texts in [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). If you'd rather not run an exe at all, use the zip below.

### "No write access to the game folder"

Steam is often installed under `C:\Program Files (x86)`, which needs administrator rights. The setup then
shows a **Run as administrator** button: click it and confirm the Windows question.

## Install with the zip (install.bat)

1. Download `buckshot-roulette-modmenu-vX.Y.Z.zip` from the
   [latest release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) and unzip it.
2. Double-click **`install.bat`**. It finds the Steam installation automatically, also in other Steam
   libraries.
3. Start the game and press **F1**.

### install.bat can't find the game

Run the installer from PowerShell and pass the folder that contains `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### install.bat says "No write access to the game folder"

Right-click `install.bat` and choose **Run as administrator**.

## What the installers change

The setup and `install.bat` do exactly the same:

| Where | File | What it is |
|---|---|---|
| Game folder | `mods\buckshot_modmenu.gd` | The mod itself. |
| Game folder | `override.cfg` | Tells the game to load the mod at startup. |
| Game folder | `override.cfg.bak` | Only if you already had an `override.cfg`: your old file, restored on uninstall. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Your mod settings, created when you change an option. |

No game file is changed, nothing is downloaded and nothing else on your PC is touched. For safety, both
refuse to work if the game folder, the `mods` folder or one of these files is a link (a symbolic link,
junction or hard link), and they hold the folders open while they work, so they can never be redirected
to write somewhere else.

## Update

Download the newest setup and run it: it shows the version you have and offers **Update to X.Y.Z**.
Or download the new zip and run `install.bat` again. Either way, only the mod file is replaced and your
settings are kept.

## Uninstall

Run the setup and click **Remove mod**, then **Yes, remove it**. Or double-click **`uninstall.bat`** from
the zip. Both remove `override.cfg` (only if it was written by this mod), restore a backed-up
`override.cfg`, and delete the mod file, your mod settings and the debug log.

By hand: close the game and delete `override.cfg` and `mods\buckshot_modmenu.gd` in the game folder.

## Manual installation

1. In the game folder (where `Buckshot Roulette.exe` is), create a folder `mods` and copy
   `mods/buckshot_modmenu.gd` into it.
2. Next to the exe, create a file `override.cfg` (UTF-8 without BOM). The path must be **absolute** and use
   forward slashes `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

If you already have an `override.cfg` from another mod, add the `BuckshotModMenu=...` line to its
`[autoload]` section instead of replacing the file.

Still stuck? See [Troubleshooting](Troubleshooting) or
[ask in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
