<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · **Français** · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](Installation) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

> [!IMPORTANT]
> Utilise toujours la [dernière version](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Toutes les anciennes versions restent sur GitHub pour que l'historique soit complet, mais leurs installateurs ont des
> problèmes de sécurité connus : voir [Problèmes connus des anciennes versions](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/fr/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Configuration requise

- Buckshot Roulette, **version Steam, sous Windows** (testé avec la V2.2.0).
- Ta propre copie du jeu. Le mod ne contient aucun fichier du jeu.

## <a name="install-with-the-setup-easiest"></a>Installer avec l'installateur (le plus simple)

1. Télécharge `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` depuis la
   [dernière version](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) et lance-le.
2. L'installateur trouve le jeu tout seul, même dans d'autres bibliothèques Steam. S'il affiche « Buckshot Roulette n'a
   pas été trouvé automatiquement. », clique sur **Modifier...** et choisis `Buckshot Roulette.exe` dans le dossier du jeu.
   Pour trouver le dossier : dans Steam, clic droit sur Buckshot Roulette → **Gérer** → **Parcourir les fichiers locaux**.
3. Clique sur **Installer**. Quand il affiche « C'est fait ! », clique sur **Lancer le jeu** (ou lance-le depuis Steam) et appuie sur
   **F1**. Tu peux fermer l'installateur tout de suite, il n'a pas besoin de rester ouvert.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="L'installateur a trouvé le jeu et est prêt à installer">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="L'installateur a terminé : lance le jeu et appuie sur F1">
</p>

En bas à gauche du menu principal du jeu, la version du jeu est maintenant suivie de
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (avec la version du mod que tu as installée).

L'installateur s'ouvre dans la langue dans laquelle tu joues (ou dans la langue de Windows, si tu n'as pas encore lancé
le jeu). Le bouton avec le globe en haut à droite permet de passer d'une des 16 langues à l'autre.

L'installateur fonctionne aussi au clavier : **Tab** passe d'un bouton à l'autre, **Entrée** lance l'action
principale et **Échap** ferme la fenêtre.

### <a name="windows-protected-your-pc"></a>« Windows a protégé votre ordinateur »

L'installateur n'est pas signé numériquement, Windows SmartScreen peut donc le bloquer la première fois. Clique sur **Informations complémentaires**,
puis sur **Exécuter quand même**. Ton navigateur peut aussi te demander si tu veux conserver le fichier.

Pour être sûr que le fichier est le bon, compare sa somme de contrôle avec le SHA256 des
[notes de version](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) :

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Le code source de l'installateur est [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
dans le dépôt, avec ses textes dans [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Si tu préfères ne lancer aucun exe, utilise le zip ci-dessous.

### <a name="no-write-access-to-the-game-folder"></a>« Pas d'accès en écriture au dossier du jeu. »

Steam est souvent installé dans `C:\Program Files (x86)`, ce qui demande des droits d'administrateur. L'installateur affiche alors
un bouton **Exécuter en tant qu'administrateur** : clique dessus et confirme la question de Windows.

## <a name="install-with-the-zip-installbat"></a>Installer avec le zip (install.bat)

1. Télécharge `buckshot-roulette-modmenu-vX.Y.Z.zip` depuis la
   [dernière version](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) et décompresse-le.
2. Double-clique sur **`install.bat`**. Il trouve l'installation de Steam automatiquement, même dans d'autres bibliothèques
   Steam.
3. Lance le jeu et appuie sur **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat ne trouve pas le jeu

Lance l'installateur depuis PowerShell et indique le dossier qui contient `Buckshot Roulette.exe` :

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat affiche « No write access to the game folder »

Fais un clic droit sur `install.bat` et choisis **Exécuter en tant qu'administrateur**.

## <a name="what-the-installers-change"></a>Ce que changent les installateurs

L'installateur et `install.bat` font exactement la même chose :

| Où | Fichier | Ce que c'est |
|---|---|---|
| Dossier du jeu | `mods\buckshot_modmenu.gd` | Le mod lui-même. |
| Dossier du jeu | `override.cfg` | Dit au jeu de charger le mod au démarrage. |
| Dossier du jeu | `override.cfg.bak` | Seulement si tu avais déjà un `override.cfg` : ton ancien fichier, restauré à la désinstallation. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Tes réglages du mod, créés dès que tu changes une option. |

Aucun fichier du jeu n'est modifié, rien n'est téléchargé et rien d'autre n'est touché sur ton PC. Par sécurité, les deux
refusent de fonctionner si le dossier du jeu, le dossier `mods` ou l'un de ces fichiers est un lien (lien symbolique,
jonction ou lien physique), et ils gardent les dossiers ouverts pendant qu'ils travaillent, pour qu'on ne puisse jamais les rediriger
vers un autre endroit.

## <a name="update"></a>Mettre à jour

Télécharge le dernier installateur et lance-le : il affiche la version que tu as et propose **Mettre à jour vers X.Y.Z**.
Ou télécharge le nouveau zip et relance `install.bat`. Dans les deux cas, seul le fichier du mod est remplacé et tes
réglages sont conservés.

## <a name="uninstall"></a>Désinstaller

Lance l'installateur et clique sur **Retirer le mod**, puis sur **Oui, le retirer**. Ou double-clique sur **`uninstall.bat`** dans
le zip. Les deux suppriment `override.cfg` (seulement s'il a été écrit par ce mod), restaurent un
`override.cfg` sauvegardé et suppriment le fichier du mod, tes réglages du mod et le journal de débogage.

À la main : ferme le jeu et supprime `override.cfg` et `mods\buckshot_modmenu.gd` dans le dossier du jeu.

## <a name="manual-installation"></a>Installation manuelle

1. Dans le dossier du jeu (là où se trouve `Buckshot Roulette.exe`), crée un dossier `mods` et copie
   `mods/buckshot_modmenu.gd` dedans.
2. À côté de l'exe, crée un fichier `override.cfg` (UTF-8 sans BOM). Le chemin doit être **absolu** et utiliser
   des barres obliques `/` :

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Si tu as déjà un `override.cfg` d'un autre mod, ajoute la ligne `BuckshotModMenu=...` dans sa
section `[autoload]` au lieu de remplacer le fichier.

Toujours bloqué ? Consulte le [Dépannage](Troubleshooting-fr) ou
[pose ta question dans Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
