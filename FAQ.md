### Is this an official mod?

No. It's a fan mod made by a hobby modder. It is not affiliated with or endorsed by Mike Klubnika or
CRITICAL REFLEX.

### Does it change game files?

No. The installer only adds `override.cfg` and `mods\buckshot_modmenu.gd` to the game folder. The game
reads `override.cfg` at startup and loads the mod as well. See [Installation](Installation#what-the-installer-changes).

### Is the memory aid cheating?

It only shows what you could keep track of yourself: the numbers the game announces when it loads the
shotgun, minus the shells that were fired or ejected in front of you. That's why the leaderboard stays
open with it. Whether that counts as fair is ultimately up to the developer and the community. If you
want to be sure, turn it off.

### Can cheat mode get onto the leaderboard?

No. As soon as cheat mode or duel mode was on during a run, the mod blocks the score upload for that run.
If it can't block the upload safely, the two modes stay inactive in Double or Nothing.

### Does it work in multiplayer?

No. In multiplayer the mod is completely off and shows `MOD MENU IS OFF IN MULTIPLAYER`. It will not get
multiplayer or online cheats.

### Which game versions are supported?

It was tested with **Buckshot Roulette V2.2.0 (Steam) on Windows**. A game update can break it. If that
happens, run `uninstall.bat` or wait for a mod update, and please
[report it](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose).

### Does it work on Linux, Steam Deck or Mac?

Not tested. The installer needs Windows. If you try a manual installation under Proton, please share how
it went in [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### How do I change the language?

Change it in the game's own settings. The mod follows automatically, also while the game is running.
See [Translations](Translations).

### Can I use another key than F1?

Not from the menu yet. If you're comfortable editing the script, change `const MENU_KEY := KEY_F1` near
the top of `mods\buckshot_modmenu.gd` in the game folder (for example to `KEY_F2`). Running `install.bat`
again overwrites the change.

### Where are my settings, and how do I reset them?

In `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Close the game and delete the
file to go back to the defaults (only the memory aid on).

### Does it work together with other mods?

If another mod also uses `override.cfg`, both need to be in the same file. The installer backs up an
existing `override.cfg` as `override.cfg.bak`. Add the other mod's `[autoload]` lines back by hand, see
[Manual installation](Installation#manual-installation).

### What does it cost?

Nothing. The mod is free and open source under the
[MIT License](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

Your question isn't here? [Ask in Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
