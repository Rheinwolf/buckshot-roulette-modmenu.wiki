<!-- translation: FAQ cc1aa26038a1724e -->
<!-- languages -->
[English](FAQ) · [Eesti](FAQ-et) · [Русский](FAQ-ru) · [Español (Latinoamérica)](FAQ-es-419) · [Español (España)](FAQ-es) · **Français** · [Italiano](FAQ-it) · [日本語](FAQ-ja) · [한국어](FAQ-ko) · [Polski](FAQ-pl) · [Português](FAQ-pt) · [Deutsch](FAQ-de) · [Türkçe](FAQ-tr) · [Українська](FAQ-uk) · [简体中文](FAQ-zh-Hans) · [繁體中文](FAQ-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](FAQ) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

### <a name="is-this-an-official-mod"></a>Est-ce un mod officiel ?

Non. C'est un mod de fan créé par un moddeur amateur. Il n'est ni affilié à Mike Klubnika ou à
CRITICAL REFLEX, ni approuvé par eux.

### <a name="does-it-change-game-files"></a>Est-ce qu'il modifie les fichiers du jeu ?

Non. L'installateur (ou `install.bat`) ajoute seulement `override.cfg` et `mods\buckshot_modmenu.gd` au dossier
du jeu. Le jeu lit `override.cfg` au démarrage et charge aussi le mod. Voir
[Installation](Installation-fr#what-the-installers-change).

### <a name="is-the-setup-exe-safe-windows-warns-about-it"></a>L'exe de l'installateur est-il sûr ? Windows affiche un avertissement.

L'avertissement (« Windows a protégé votre ordinateur ») vient du fait que l'exe n'est pas signé numériquement : un certificat de signature
coûte de l'argent chaque année, ce qu'un mod amateur gratuit n'a pas. Clique sur **Informations complémentaires**, puis sur
**Exécuter quand même**. L'installateur écrit seulement les deux fichiers ci-dessus, ne télécharge rien et ne change rien d'autre.
Son code source est [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs),
et les notes de version donnent la somme de contrôle SHA256 de chaque téléchargement, pour que tu puisses vérifier le tien avec
`Get-FileHash`. Si tu préfères ne pas lancer d'exe, prends le zip : `install.bat` lance `install.ps1`, un simple
script PowerShell que tu peux lire avant de le lancer.

### <a name="is-the-memory-aid-cheating"></a>L'aide-mémoire, c'est de la triche ?

Il montre seulement ce que tu pourrais retenir toi-même : les chiffres que le jeu annonce quand il charge le
fusil, moins les cartouches qui ont été tirées ou éjectées devant toi, et les cartouches que le téléphone jetable ou
la loupe t'ont montrées. C'est pour ça que le classement reste ouvert avec lui. Savoir si c'est juste, c'est finalement au développeur et à la communauté d'en décider. Si tu
veux en être sûr, désactive-le.

### <a name="can-a-run-with-cheats-or-mods-get-onto-the-leaderboard-or-unlock-achievements"></a>Une partie avec des triches ou des mods peut-elle entrer au classement ou débloquer des succès ?

Non. Dès qu'une triche ou un mod a été activé pendant une partie, le mod bloque l'envoi du score de cette partie et
empêche les succès Steam du jeu de se débloquer jusqu'à la fin de la partie. S'il ne peut pas bloquer les deux de façon sûre,
les triches et les mods restent inactifs dans cette partie. Voir
[Classement et succès](Using-the-mod-fr#leaderboard-and-achievements).

### <a name="whats-the-difference-between-cheats-and-mods"></a>Quelle est la différence entre les triches et les mods ?

Les **triches** t'aident : l'ordre des cartouches, les vies, les objets, le fusil. Les **mods** changent les règles pour les deux camps :
les vies, les cartouches et les objets par chargement, la réserve d'objets, un objet perso qui envoie la
cartouche chambrée au fond, et *le donneur sait tout*, qui rend même le jeu beaucoup plus difficile. Les deux
coûtent à la partie son entrée au classement et ses succès. Voir [Triches et mods](Cheats-and-mods-fr).

### <a name="where-did-cheat-mode-and-duel-mode-go"></a>Où sont passés le mode triche et le mode duel ?

Depuis la v1.6.0, le *mode triche* est la triche **ordre des cartouches** (page des triches, onglet SAVOIR) et le *mode duel* est le
mod **le donneur sait tout** (page des mods, onglet RÈGLES). Tes anciens réglages sont repris.

### <a name="why-dont-i-get-the-magnifying-glass-or-the-burner-phone-anymore"></a>Pourquoi je n'ai plus la loupe ni le téléphone jetable ?

Avec la triche *ordre des cartouches*, tu connais déjà chaque cartouche, donc ces deux objets seraient inutiles : tu ne les
pioches plus, et tes autres objets sortent plus souvent à la place. Le donneur les reçoit toujours. C'est pareil
dans l'autre sens pour le donneur avec *le donneur sait tout*. Pour les garder quand même, mets-les sur **Oui** dans la
réserve d'objets. Voir [Loupe et téléphone jetable](Cheats-and-mods-fr#magnifying-glass-and-burner-phone).

### <a name="does-it-work-in-multiplayer"></a>Est-ce qu'il marche en multijoueur ?

Non. En multijoueur, le menu et toutes les fonctions de jeu sont désactivés, et F1 affiche
`LE MENU MOD EST DÉSACTIVÉ EN MULTIJOUEUR`. Le mod n'aura pas de triches multijoueur ou en ligne. Seuls les réglages graphiques
que tu as choisis en solo restent actifs, parce qu'ils changent seulement la façon dont le jeu est dessiné sur ton
propre écran.

### <a name="can-it-make-the-game-look-sharper-in-4k-or-8k"></a>Peut-il rendre le jeu plus net, en 4K ou en 8K ?

Oui. La page [Graphismes](Graphics-fr) du menu règle la résolution 3D (de 720p à 4320p (8K), ou ta
résolution native) et un suréchantillonnage en plus. Le moteur lui-même va jusqu'au double de la résolution de ton écran par
côté : 4K sur un écran 1080p, 5K sur un écran 1440p, 8K sur un écran 4K. Il a aussi MSAA, FXAA, TAA, des filtres de textures
jusqu'à l'anisotrope 16x, des ombres plus nettes, de la netteté et un interrupteur pour le filtre rétro du jeu.
Tout démarre au look d'origine du jeu. Des images de ce qu'il sait faire, rendues en 16K :
[Ce que le moteur sait faire](Graphics-fr#what-the-engine-can-do).

### <a name="what-do-render-limit-2x-and-4x-16x-mean"></a>Que veulent dire limite de rendu 2x et 4x-16x ?

La limite de rendu, c'est de combien l'image 3D peut dépasser ton écran, par côté. **2x** est ce que le
moteur sait faire tout seul et c'est sûr sur tous les PC. **4x, 8x et 16x** sont une bêta du mod qui va plus
loin : beaucoup plus net, mais extrêmement exigeant. Ça ne compte que quand la résolution 3D et le suréchantillonnage
demandent plus du double de ton écran. Voir [Limite de rendu : 2x ou 4x-16x ?](Graphics-fr#render-limit-2x-or-4x-16x).

### <a name="can-it-go-even-higher-like-16k"></a>Peut-on aller encore plus haut, comme en 16K ?

Oui, en bêta : la limite de rendu 4x, 8x ou 16x sur la page [Graphismes](Graphics-fr#beta-render-limit) dépasse
les 2x du moteur, jusqu'à 15360×8640 (16K). C'est prévu pour tester les cartes graphiques haut de gamme et extrêmement
exigeant. Désactive d'abord MSAA et TAA : ils fonctionnent là aussi, mais demandent beaucoup de mémoire graphique, et si elle
s'épuise, le jeu se fige. Si le jeu ne se termine pas proprement pendant que la bêta est activée, le lancement suivant revient tout seul
à 2x.

### <a name="why-can-i-pick-shadow-sizes-up-to-262144-when-my-graphics-card-cant-do-them"></a>Pourquoi je peux choisir des tailles d'ombre jusqu'à 262144 si ma carte graphique ne sait pas le faire ?

Le mod vérifie à chaque lancement la taille de texture que ta carte autorise (16384 ou 32768 sur les cartes actuelles). Si
tu choisis plus, il utilise cette limite et affiche « (MAX) » à côté de la valeur, donc rien ne casse. Les valeurs plus
grandes sont là pour les cartes graphiques qui autoriseront plus un jour : elles fonctionneront alors sans mise à jour du mod. Voir
[La résolution des ombres en détail](Graphics-fr#shadow-resolution-in-detail), aussi pour savoir combien de mémoire graphique
chaque taille demande.
### <a name="can-i-make-the-game-brighter"></a>Puis-je rendre le jeu plus lumineux ?

Oui. La **luminosité** dans l'onglet ÉCRAN de la page [Graphismes](Graphics-fr#screen) rend la scène 3D plus claire
(jusqu'à 200 %) ou plus sombre (jusqu'à 50 %). Les menus et les textes restent tels quels.

### <a name="can-i-limit-the-frame-rate-or-turn-off-vsync"></a>Puis-je limiter la fréquence d'images ou désactiver la VSync ?

Oui, dans l'onglet ÉCRAN de la page [Graphismes](Graphics-fr#screen) : **VSync** (oui, non, adaptatif, rapide) et
une **limite FPS** de 30 à 240.

### <a name="can-i-move-the-shell-display-or-the-fps-display"></a>Puis-je déplacer l'affichage des cartouches ou l'affichage FPS ?

Oui. Dans l'onglet ÉCRAN de la page [Graphismes](Graphics-fr#screen), l'**affichage des cartouches** et l'**affichage FPS** peuvent chacun aller
dans n'importe quel coin ou au centre en haut ou en bas, indépendamment l'un de l'autre. S'ils utilisent le même endroit,
l'affichage FPS se place juste au-dessus de l'affichage des cartouches. Le **grand affichage** du menu principal double toujours l'affichage des cartouches.

### <a name="why-is-there-no-ambient-occlusion-or-field-of-view-setting"></a>Pourquoi n'y a-t-il pas de réglage d'occlusion ambiante ou de champ de vision ?

L'occlusion ambiante (SSAO, SSIL) et les réflexions en espace écran ont été testées sur les scènes du jeu et n'y changent
rien de visible. Le champ de vision est réglé par le jeu lui-même à chaque image, donc un réglage du mod serait
écrasé tout de suite.

### <a name="does-it-work-on-a-1610-or-ultrawide-screen"></a>Est-ce qu'il marche sur un écran 16:10 ou ultralarge ?

Oui. Le jeu affiche toujours une image 16:9 avec des bandes noires sur les autres formats, et les valeurs de résolution
du mod se rapportent à la hauteur de cette image. Voir [Graphismes](Graphics-fr#other-aspect-ratios).

### <a name="why-do-the-colors-look-stepped-color-banding"></a>Pourquoi les couleurs ont-elles l'air en paliers (color banding) ?

C'est le filtre rétro du jeu, une réduction de couleurs qui fait partie de son look. Tu peux le désactiver sur la
page [Graphismes](Graphics-fr#screen) (onglet ÉCRAN, filtre rétro : non). Pour des dégradés sombres encore plus lisses, active
aussi l'**anti-bandes** juste en dessous.

### <a name="do-the-graphics-settings-affect-the-leaderboard"></a>Les réglages graphiques ont-ils un effet sur le classement ?

Non, ni sur les succès. Ils changent seulement la façon dont le jeu est dessiné sur ton écran.

### <a name="which-game-versions-are-supported"></a>Quelles versions du jeu sont prises en charge ?

Il a été testé avec **Buckshot Roulette V2.2.0 (Steam) sous Windows**. Une mise à jour du jeu peut le casser. Si ça
arrive, retire le mod (installateur → **Retirer le mod**, ou `uninstall.bat`) ou attends une mise à jour du mod, et
[signale-le](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new/choose), s'il te plaît.

### <a name="the-game-crashed-or-froze-how-can-i-find-out-why"></a>Le jeu a planté ou s'est figé. Comment savoir pourquoi ?

Active le **journal de débogage** dans le menu mod et continue à jouer. Le mod écrit tout ce qu'il fait, les FPS, les saccades
et les lignes d'erreur du jeu dans `mods\buckshot_modmenu.log` dans le dossier du jeu, enregistré ligne par ligne, donc
rien n'est perdu en cas de plantage. Il garde jusqu'à 128 Mo sur de nombreuses sessions. Voir
[Le journal de débogage](Troubleshooting-fr#the-debug-log).

### <a name="how-do-i-know-the-mod-is-running-and-which-version-i-have"></a>Comment savoir si le mod fonctionne, et quelle version j'ai ?

Regarde en bas à gauche du menu principal du jeu. Depuis la v1.5.0, le mod ajoute sa ligne juste après la
version du jeu : `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`. Le deuxième numéro est la version du
mod. L'installateur affiche aussi quelle version est installée quand tu le lances. La ligne change seulement le texte sur ton écran ; rejoindre des salons multijoueur n'est pas affecté.

### <a name="does-it-work-on-linux-steam-deck-or-mac"></a>Est-ce qu'il marche sous Linux, sur Steam Deck ou sur Mac ?

Pas testé. L'installateur et `install.bat` ont besoin de Windows. Si tu essaies une installation manuelle sous Proton, raconte
comment ça s'est passé dans [Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).

### <a name="how-do-i-change-the-language"></a>Comment changer la langue ?

Change-la dans les réglages du jeu. Le mod suit automatiquement, même pendant que le jeu tourne.
Ce wiki existe dans les mêmes 16 langues : utilise la barre des langues en haut de la page. Voir
[Traductions](Translations-fr).

### <a name="can-i-use-another-key-than-f1"></a>Puis-je utiliser une autre touche que F1 ?

Pas encore depuis le menu. Si tu es à l'aise pour modifier le script, change `const MENU_KEY := KEY_F1` vers
le début de `mods\buckshot_modmenu.gd` dans le dossier du jeu (par exemple en `KEY_F3` ; F2 est la touche de
l'objet perso *cartouche au fond*). Réinstaller, mettre à jour ou réparer le mod écrase la modification.

### <a name="where-are-my-settings-and-how-do-i-reset-them"></a>Où sont mes réglages, et comment les réinitialiser ?

Dans `%APPDATA%\Godot\app_userdata\Buckshot Roulette\buckshot_modmenu.cfg`. Ferme le jeu et supprime le
fichier pour revenir aux valeurs par défaut (seul l'aide-mémoire activé, graphismes comme l'original). Pour les graphismes
seuls, clique sur **[ RÉINITIALISER ]** sur la page des graphismes ; ça réinitialise les trois onglets.

### <a name="does-it-work-together-with-other-mods"></a>Est-ce qu'il marche avec d'autres mods ?

Si un autre mod utilise aussi `override.cfg`, les deux doivent être dans le même fichier. L'installateur et `install.bat` sauvegardent
un `override.cfg` existant en `override.cfg.bak`. Remets à la main les lignes `[autoload]` de l'autre mod, voir
[Installation manuelle](Installation-fr#manual-installation).

### <a name="what-does-it-cost"></a>Combien ça coûte ?

Rien. Le mod est gratuit et open source sous la
[licence MIT](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/LICENSE).

---

Ta question n'est pas là ? [Pose-la dans Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
