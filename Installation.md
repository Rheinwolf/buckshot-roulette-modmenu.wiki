## Requirements

- Buckshot Roulette, **Steam version, on Windows** (tested with V2.2.0).
- Your own copy of the game. The mod contains no game files.

## Install

1. Download `buckshot-roulette-modmenu-vX.Y.Z.zip` from the
   [latest release](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) and unzip it.
2. Double-click **`install.bat`**. It finds the Steam installation automatically, also in other Steam
   libraries.
3. Start the game. At the bottom left of the main menu, the game's version is now followed by
   `- V1.5.0 MOD MENU LOADED (BY RHEINWOLF)` (with the mod version you installed). Press **F1**.

### The installer can't find the game

Run the installer from PowerShell and pass the folder that contains `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

To find the folder: in Steam, right-click Buckshot Roulette → **Manage** → **Browse local files**.

### "No write access to the game folder"

Steam is often installed under `C:\Program Files (x86)`, which needs administrator rights. Right-click
`install.bat` and choose **Run as administrator**.

## What the installer changes

| Where | File | What it is |
|---|---|---|
| Game folder | `mods\buckshot_modmenu.gd` | The mod itself. |
| Game folder | `override.cfg` | Tells the game to load the mod at startup. |
| Game folder | `override.cfg.bak` | Only if you already had an `override.cfg`: your old file, restored on uninstall. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Your mod settings, created when you change an option. |

No game file is changed.

## Update

Download the new release and run `install.bat` again. It replaces the mod file. Your settings are kept.

## Uninstall

Double-click **`uninstall.bat`**. It removes `override.cfg` (only if it was written by this mod),
restores a backed-up `override.cfg`, and deletes the mod file, your mod settings and the debug log.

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
