<!-- translation: Troubleshooting 9dc1dd0ead2aa181 -->
<!-- languages -->
[English](Troubleshooting) · [Eesti](Troubleshooting-et) · [Русский](Troubleshooting-ru) · [Español (Latinoamérica)](Troubleshooting-es-419) · [Español (España)](Troubleshooting-es) · **Français** · [Italiano](Troubleshooting-it) · [日本語](Troubleshooting-ja) · [한국어](Troubleshooting-ko) · [Polski](Troubleshooting-pl) · [Português](Troubleshooting-pt) · [Deutsch](Troubleshooting-de) · [Türkçe](Troubleshooting-tr) · [Українська](Troubleshooting-uk) · [简体中文](Troubleshooting-zh-Hans) · [繁體中文](Troubleshooting-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](Troubleshooting) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

## <a name="is-the-mod-loaded"></a>Le mod est-il chargé ?

Regarde en bas à gauche du menu principal du jeu. Quand le mod est chargé, la version du jeu y est
suivie de la ligne du mod, par exemple `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (depuis la
v1.5.0). Elle t'indique aussi quelle version du mod tu as. Si la ligne manque, le jeu n'a pas chargé le
mod : voir [F1 ne fait rien](#f1-does-nothing).

## <a name="checking-the-game-log"></a>Consulter le journal du jeu

Beaucoup de problèmes peuvent être cernés grâce au journal du jeu :

1. **Ferme le jeu.** Le journal n'est écrit complètement qu'à la fermeture du jeu.
2. Ouvre `%APPDATA%\Godot\app_userdata\Buckshot Roulette\logs\godot.log` (colle le chemin dans la
   barre d'adresse de l'Explorateur).
3. Cherche `[ModMenu]`.

Si tu vois une ligne comme `[ModMenu] vX.Y.Z loaded - F1 = mod menu (language: FR)`, le mod fonctionne.
S'il n'y a aucune ligne `[ModMenu]`, le jeu n'a pas chargé le mod. Si tu as changé des réglages graphiques,
une deuxième ligne comme `[ModMenu] graphics: res=native ss=off limit=2x upscale=bilinear msaa=2 ...` les liste.
Tant que la limite de rendu bêta est activée, `[ModMenu] graphics: beta render on` apparaît aussi.

> [!WARNING]
> Le journal peut contenir ton **nom Steam et ton identifiant Steam**. Si tu le publies quelque part, copie seulement les
> lignes `[ModMenu]` et les lignes d'erreur, et retire tout ce qui est personnel.

## <a name="the-debug-log"></a>Le journal de débogage

Pour les problèmes difficiles à attraper (plantages, gels, saccades, quelque chose qui n'arrive que de temps en temps),
active le **journal de débogage** dans le menu mod. À partir de là, le mod écrit dans
`mods\buckshot_modmenu.log` dans le dossier du jeu, aussi lors des sessions suivantes, jusqu'à ce que tu le désactives.
Chaque ligne a un horodatage et est enregistrée tout de suite, donc rien n'est perdu quand le jeu plante ou se fige.

Il contient :

- des lignes `=== start` et `=== end` autour de chaque session. Un début sans fin veut dire que le jeu a planté,
  s'est figé ou a été fermé de force. La session suivante le dit alors dans ses premières lignes.
- Ton système : version de Windows, processeur, carte graphique, la version du pilote (lue seulement au lancement du jeu,
  parce que Windows met quelques secondes à la donner), la plus grande texture que ta carte autorise, la taille de l'écran
  et de la fenêtre, et tous les réglages du mod et des graphismes.
- Tout ce que fait le mod (`[mod]`), le menu et la fenêtre (`[ui]`), et ce que tout le monde à la table voit
  de toute façon (`[game]` : chaque nouveau chargement avec ses chiffres, chaque cartouche tirée ou éjectée). L'ordre caché n'apparaît
  que quand *ordre des cartouches* ou *le donneur sait tout* est activé, quand la partie ne compte de toute façon plus.
- Les FPS, la résolution 3D, la mémoire vidéo et les saccades toutes les 10 secondes (`[perf]`), et chaque moment où le jeu
  est resté immobile une seconde ou plus.
- Les lignes d'erreur du journal du jeu de ta dernière session de jeu (`[engine]`), avec les répétitions comptées.
  Les autres lancements de l'exe du jeu entre-temps (par exemple des tests du mod ou des outils) sont ignorés, donc leurs erreurs
  n'apparaissent jamais comme les tiennes.

Le journal garde jusqu'à 128 Mo : à 64 Mo, `buckshot_modmenu.log` devient `buckshot_modmenu.old.log`
(en remplaçant l'ancien) et un nouveau fichier commence. Les identifiants Steam et ton nom d'utilisateur Windows sont masqués, donc tu
peux en publier des parties dans un ticket. Le nom devient `<user>` partout où c'est un nom de dossier dans un chemin, même
en dehors de `C:\Users` (par exemple `D:\<user>\SteamLibrary`). Si le dossier du jeu n'est pas accessible en écriture, le journal va à côté des réglages
(`%APPDATA%\Godot\app_userdata\Buckshot Roulette`) et le mod te le dit.

## <a name="f1-does-nothing"></a>F1 ne fait rien

- Si le menu principal n'affiche pas `MOD MENU LOADED` à côté de la version du jeu, le mod n'a pas été chargé du tout.
  Les points ci-dessous t'aident.
- **Redémarre le jeu** s'il tournait pendant que tu installais le mod.
- Vérifie que le dossier du jeu contient `override.cfg` et `mods\buckshot_modmenu.gd`. Sinon, relance
  l'installateur (il propose alors **Réparer**) ou `install.bat` et lis ses messages.
- **Tu as déplacé le jeu** sur un autre disque ou dans une autre bibliothèque Steam ? `override.cfg` contient
  le chemin complet du fichier du mod et indique encore l'ancien dossier. Relance l'installateur (depuis la
  v1.8.0, il le remarque et propose **Réparer**) ou `install.bat`.
- Si `override.cfg` existe mais ne mentionne pas `BuckshotModMenu`, un autre mod ou un outil l'a remplacé. Relance
  l'installateur ou `install.bat`, ou ajoute la ligne à la main ([Installation manuelle](Installation-fr#manual-installation)).
- Cherche des lignes `[ModMenu]` dans le [journal du jeu](#checking-the-game-log).
- En multijoueur, le menu est désactivé exprès. F1 affiche alors seulement `LE MENU MOD EST DÉSACTIVÉ EN MULTIJOUEUR`.

## <a name="windows-says-windows-protected-your-pc"></a>Windows dit « Windows a protégé votre ordinateur »

L'installateur n'est pas signé numériquement, donc SmartScreen le bloque la première fois. Clique sur **Informations complémentaires**, puis sur
**Exécuter quand même**. Pour vérifier que le fichier est le bon, compare sa somme de contrôle SHA256 avec les notes de
version, voir [Installation](Installation-fr#windows-protected-your-pc). Ou utilise plutôt le zip avec `install.bat`.

## <a name="the-setup-says-buckshot-roulette-was-not-found-automatically"></a>L'installateur dit « Buckshot Roulette n'a pas été trouvé automatiquement. »

Clique sur **Modifier...** et choisis `Buckshot Roulette.exe` dans le dossier du jeu. Dans Steam : clic droit sur le jeu,
puis **Gérer** → **Parcourir les fichiers locaux**. Avec `install.bat`, indique le dossier à la main, voir
[Installation](Installation-fr#installbat-cant-find-the-game).

## <a name="no-write-access-to-the-game-folder"></a>« Pas d'accès en écriture au dossier du jeu. »

Steam dans `C:\Program Files (x86)` demande des droits d'administrateur. Dans l'installateur, clique sur
**Exécuter en tant qu'administrateur**. Avec le zip, fais un clic droit sur `install.bat` et choisis **Exécuter en tant qu'administrateur**.

## <a name="the-installer-says--is-a-link"></a>L'installateur dit « ... est un lien »

Le dossier du jeu, son dossier `mods`, `override.cfg` ou un autre fichier que l'installateur toucherait est un lien
symbolique, une jonction ou un lien physique (par exemple créé par un outil qui déplace les jeux vers un autre disque). Par sécurité,
l'installateur et `install.bat` n'écrivent jamais à travers des liens, parce qu'un lien pourrait pointer n'importe où sur ton PC.
Remplace le lien par le vrai dossier ou le vrai fichier (ou indique à l'installateur le vrai dossier du jeu) et réessaie.

Un lien dans un dossier *au-dessus* du dossier du jeu ne pose pas de problème : les installateurs écrivent alors le vrai
chemin du dossier du jeu dans `override.cfg`.

## <a name="the-setup-says-version--is-installed-newer-than-this-setup"></a>L'installateur dit « La version ... est installée, plus récente que cet installateur »

Tu as lancé un installateur plus ancien. Télécharge le plus récent depuis la
[dernière version](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest). Si tu veux vraiment
l'ancienne version, clique sur **Installer ... quand même** ; tes réglages restent.

## <a name="the-setup-is-in-the-wrong-language"></a>L'installateur est dans la mauvaise langue

L'installateur s'ouvre dans la langue réglée dans le jeu, ou dans la langue de Windows si tu n'as pas encore lancé le
jeu. Clique sur le bouton avec le globe en haut à droite de la fenêtre pour en choisir une autre. L'installateur
ne retient pas ce choix et ne change rien dans le jeu.

## <a name="the-shell-display-doesnt-show-up"></a>L'affichage des cartouches n'apparaît pas

L'affichage n'apparaît que pendant une **partie en solo**. La ligne du classement est toujours là. Les
chiffres des cartouches et la rangée de cartouches n'apparaissent que si l'aide-mémoire ou *ordre des cartouches* est activé ; ils restent alors
pendant toute la partie (`RÉELLES 0 INERTES 0` entre deux chargements). Ouvre le menu avec F1 et vérifie les options.

Il se trouve en haut à gauche, sauf si tu l'as déplacé : vérifie **Affichage des cartouches** dans l'onglet ÉCRAN de la page
[Graphismes](Graphics-fr#screen).

## <a name="a-shell-i-saw-with-the-burner-phone-or-magnifier-stays-gray"></a>Une cartouche vue avec le téléphone jetable ou la loupe reste grise

Le mod reconnaît le téléphone au texte que le jeu affiche, et la loupe à l'animation du joueur. Une
mise à jour du jeu peut changer les deux. Consulte le [journal du jeu](#checking-the-game-log) : la ligne
`[ModMenu] single-player detected (... phone/magnifier tracking: true)` veut dire que le mod a trouvé les deux, et
chaque révélation ajoute une ligne comme `[ModMenu] burner phone showed shell 4` ou
`[ModMenu] magnifier showed shell 1`. S'il est écrit `false` ou que les lignes de révélation manquent,
[signale-le](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) avec ta
version du jeu et ta langue, s'il te plaît.

## <a name="the-leaderboard-line-says-no-but-i-turned-the-cheats-off"></a>La ligne du classement dit NON, mais j'ai désactivé les triches

C'est voulu. Dès qu'une triche ou un mod a été activé pendant une partie, cette partie reste marquée, même si tu le désactives
ensuite : pas de classement, pas de succès. Ta partie suivante repart à zéro.

## <a name="i-dont-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Je n'ai plus la loupe ni le téléphone jetable

C'est voulu tant que la triche *ordre des cartouches* est activée : tu connais de toute façon chaque cartouche. Voir
[Loupe et téléphone jetable](Cheats-and-mods-fr#magnifying-glass-and-burner-phone).

## <a name="a--use--button-says-only-on-your-turn-or-not-possible-now"></a>Un bouton [ UTILISER ] dit « SEULEMENT À TON TOUR » ou « IMPOSSIBLE MAINTENANT »

**Restaurer les vies**, **donneur à 1 vie** et **inverser la cartouche chambrée** ne marchent que dans une partie en solo, à
ton tour, quand il y a quelque chose à faire (par exemple pas avec toutes tes vies, ni quand le donneur n'a plus qu'une
vie).

## <a name="cheats-inactive-no-leaderboard-protection"></a>« TRICHES INACTIVES (PAS DE PROTECTION) »

Dans l'affichage des cartouches, cela apparaît comme `TRICHES OFF : PAS DE PROTECTION DU CLASSEMENT`. Le mod n'a pas trouvé de moyen
sûr de bloquer l'envoi du score ou les succès Steam, par exemple parce qu'une mise à jour du jeu a changé
quelque chose. Pour protéger les deux, les triches et les mods restent inactifs dans cette partie. L'aide-mémoire fonctionne toujours. [Signale-le](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose)
avec ta version du jeu, s'il te plaît.

## <a name="the-game-looks-different"></a>Le jeu a un aspect différent

Quelque chose a été changé sur la page [Graphismes](Graphics-fr). Ouvre le menu avec F1 : la ligne **Graphismes** affiche alors
`PERSONNALISÉ` au lieu de `ORIGINAL`. Ouvre-la : une étoile (\*) à côté du nom d'un onglet montre quels onglets ont des réglages
changés. Clique sur **[ RÉINITIALISER ]** pour revenir au look d'origine du jeu sur tous les onglets.

Trop sombre ou trop clair ? Vérifie la **luminosité** dans l'onglet ÉCRAN ; 100 % est l'original.

Si tu utilisais les **graphismes nets** dans les versions v0.9.9 à v1.0.5, le mod les a repris en résolution 3D **Native**.

## <a name="the-game-runs-slowly-or-stutters"></a>Le jeu est lent ou saccade

Des réglages graphiques plus hauts coûtent des performances, et le jeu lui-même est déjà exigeant dans certaines pièces.

1. Active l'**affichage FPS** sur la page des graphismes pour voir la fréquence d'images.
2. Si la **limite de rendu** est au-dessus de 2x, remets-la d'abord à 2x. La bêta est extrêmement exigeante.
3. Puis baisse la **résolution 3D** (par exemple 720p ou 1080p avec FSR 1.0), puis le **MSAA**.
4. Dans l'onglet DÉTAILS, remets la **résolution des ombres** à 4096 et le **filtre des ombres** sur bas.
5. Le FXAA et la netteté ne coûtent presque rien et rendent quand même les bords plus propres.
6. Vérifie que la **limite FPS** de l'onglet ÉCRAN est désactivée ou au-dessus de la fréquence d'images que tu veux.
7. **[ RÉINITIALISER ]** te rend les performances d'origine du jeu.

## <a name="the-picture-tears-or-the-frame-rate-stays-at-60"></a>L'image se déchire, ou la fréquence d'images reste à 60

Les deux viennent des réglages **VSync** et **limite FPS** dans l'onglet ÉCRAN de la page [Graphismes](Graphics-fr#screen).

- **Déchirement** (une coupure horizontale dans l'image quand la caméra bouge) : mets la VSync sur **Oui**, ou sur
  **Rapide** si ton pilote graphique le prend en charge.
- **Fréquence d'images bloquée à celle de ton écran** (par exemple 60) : c'est la VSync sur **Oui**, comme dans l'original.
  Mets-la sur **Non** ou **Rapide** pour plus de FPS. Si la fréquence d'images reste à une valeur plus basse, vérifie la **limite FPS**.
- **Rapide** se comporte comme **Oui** quand le pilote graphique ne le prend pas en charge.

## <a name="the-game-froze-after-i-changed-a-graphics-setting"></a>Le jeu s'est figé après que j'ai changé un réglage graphique

Le plus probable, c'est que la mémoire graphique s'est épuisée, en général avec la [limite de rendu bêta](Graphics-fr#beta-render-limit)
(4x, 8x ou 16x) avec MSAA ou TAA. Le jeu ne peut pas l'intercepter et ne répond plus.

1. Appuie sur **Ctrl+Alt+Suppr**, ouvre le **Gestionnaire des tâches** et termine Buckshot Roulette depuis là.
2. Relance le jeu. Si la bêta était activée, le mod revient tout seul à la limite de rendu 2x et affiche
   `LIMITE DE RENDU REMISE À 2X : LA DERNIÈRE PARTIE NE S'EST PAS BIEN TERMINÉE`. Tous les autres réglages restent.
3. Avant de réessayer la bêta, **désactive MSAA et TAA**, et essaie d'abord une résolution 3D plus basse ou 4x.

## <a name="render-limit-back-to-2x-the-last-game-did-not-end-cleanly"></a>« LIMITE DE RENDU REMISE À 2X : LA DERNIÈRE PARTIE NE S'EST PAS BIEN TERMINÉE »

Le jeu a été fermé ou a planté pendant que la limite de rendu bêta était activée, donc le mod l'a remise à 2x par
sécurité. Tout le reste reste comme tu l'as réglé. Tu peux réactiver la bêta sur la page [Graphismes](Graphics-fr).
Si ça arrive souvent, voir [la section ci-dessus](#the-game-froze-after-i-changed-a-graphics-setting).

## <a name="the-mod-shows-the-wrong-language"></a>Le mod affiche la mauvaise langue

Le mod utilise la langue réglée dans les réglages du jeu. Change-la là et le mod suit tout de suite.
Si un texte dans ta langue sonne faux, voir [Traductions](Translations-fr).

## <a name="the-mod-stopped-working-after-a-game-update"></a>Le mod ne marche plus après une mise à jour du jeu

Retire le mod pour jouer sans lui (installateur → **Retirer le mod**, ou `uninstall.bat`), et
[ouvre un ticket](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose) avec la nouvelle
version du jeu, s'il te plaît.

---

Toujours bloqué ? [Pose ta question dans Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)
en indiquant ta version du mod, ta version du jeu et les lignes `[ModMenu]` du journal.
