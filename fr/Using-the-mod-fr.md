<!-- translation: Using-the-mod f74393963df0efd9 -->
<!-- languages -->
[English](Using-the-mod) · [Eesti](Using-the-mod-et) · [Русский](Using-the-mod-ru) · [Español (Latinoamérica)](Using-the-mod-es-419) · [Español (España)](Using-the-mod-es) · **Français** · [Italiano](Using-the-mod-it) · [日本語](Using-the-mod-ja) · [한국어](Using-the-mod-ko) · [Polski](Using-the-mod-pl) · [Português](Using-the-mod-pt) · [Deutsch](Using-the-mod-de) · [Türkçe](Using-the-mod-tr) · [Українська](Using-the-mod-uk) · [简体中文](Using-the-mod-zh-Hans) · [繁體中文](Using-the-mod-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](Using-the-mod) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

## <a name="opening-the-menu"></a>Ouvrir le menu

Dans le menu principal du jeu, la ligne en bas à gauche indique que le mod est chargé et quelle version tu
as, juste après la version du jeu : `V2.2.0 (STEAM) - VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`.

Appuie sur **F1** pour ouvrir et fermer le menu. La première fois par session de jeu, une courte intro se lance : un clic
affiche tout le texte, le clic suivant ouvre le menu.

**Échap** revient en arrière : d'une page à la page principale, et de la page principale hors du menu. Retour
arrière et les boutons Start et B d'une manette font de même, comme dans le menu du jeu lui-même. Tant que le
menu est ouvert, maintenir Échap ne peut pas te faire quitter la partie par accident.

Tant que le menu est ouvert, le jeu ne reçoit aucune commande. Clique sur une option pour l'activer ou la désactiver.

**F2** utilise pendant ton tour l'objet perso
[*cartouche au fond*](Cheats-and-mods-fr#custom-item-shell-to-the-back), s'il est activé. Sinon, F2 reste au jeu.

![Menu mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/menu.png)

## Options

| Option | Par défaut | Ce qu'elle fait | Classement et succès |
|---|---|---|---|
| **Aide-mémoire** | **oui** | Affiche combien de cartouches réelles et inertes il reste, plus une rangée avec une cartouche par coup. Les cartouches que tu as vues avec le téléphone jetable ou la loupe sont en couleur. | restent ouverts |
| **Grand affichage** | non | Double la taille de l'affichage des cartouches. | aucun effet |
| **Journal de débogage** | non | Écrit ce que fait le mod, les FPS, les saccades et les erreurs dans `mods\buckshot_modmenu.log` dans le dossier du jeu, ligne par ligne au moment où ça se passe (128 Mo au plus). Voir [Dépannage](Troubleshooting-fr#the-debug-log). | aucun effet |
| **Triches** | non | Ouvre la page des triches avec quatre onglets : l'ordre des cartouches, invulnérable, restaurer tes vies, le donneur à 1 vie, choisir l'objet que tu pioches, tes objets par chargement, inverser la cartouche chambrée, dégâts doubles et menottes sans fin. Voir [Triches et mods](Cheats-and-mods-fr). | bloqués |
| **Mods** | original | Ouvre la page des mods avec trois onglets : *le donneur sait tout* (une partie hardcore), les vies, les cartouches et les objets par chargement, la réserve d'objets et l'objet perso *cartouche au fond*. Voir [Triches et mods](Cheats-and-mods-fr#mods). | bloqués |
| **Graphismes** | original | Ouvre la page des graphismes avec trois onglets : résolution 3D jusqu'à 8K, suréchantillonnage, une limite de rendu bêta jusqu'à 16x, MSAA, FXAA, TAA, filtres de textures, qualité des ombres, bloom, le filtre rétro, luminosité, netteté, anti-bandes, VSync, une limite de FPS, et l'emplacement de l'affichage FPS et de l'affichage des cartouches. Voir [Graphismes](Graphics-fr). | aucun effet |

Tes réglages sont enregistrés et restent les mêmes la prochaine fois que tu lances le jeu.

**Triches**, **Mods** et **Graphismes** ouvrent chacun une page avec des onglets. Clique sur un onglet pour y aller ; une étoile (\*)
à côté du nom d'un onglet veut dire qu'un réglage y a été changé. Un clic passe un réglage à la valeur suivante et un
clic droit à la précédente. **[ RÉINITIALISER ]** remet toute la page à l'original, **[ RETOUR ]**
ramène à la page principale. Tous les détails sont sur les pages [Triches et mods](Cheats-and-mods-fr) et
[Graphismes](Graphics-fr).

## <a name="the-shell-display"></a>L'affichage des cartouches

Pendant une partie en solo, l'affichage des cartouches montre les informations du mod. Il se trouve en haut à gauche ;
tu peux le déplacer dans un autre coin ou au centre en haut ou en bas avec **Affichage des cartouches** dans l'onglet ÉCRAN
de la page [Graphismes](Graphics-fr#screen).

![Affichage des cartouches](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/hud.png)

- **`RÉELLES 2 INERTES 3`** : les cartouches qui restent (aide-mémoire). Les chiffres restent à l'écran pendant toute
  la partie ; entre deux chargements, ils affichent `RÉELLES 0 INERTES 0`.
- **La rangée de cartouches** : une cartouche par coup, la première est dans la chambre (marque jaune).
  - **Contour gris** : une cartouche que tu n'as pas vue.
  - **Rouge / bleu** : réelle / inerte. Sans *ordre des cartouches*, seules les cartouches que **tu** as vues avec le téléphone jetable ou
    la loupe sont en couleur. Elles avancent quand des cartouches sont tirées ou éjectées, et un inverseur les
    inverse. Les cartouches que regarde le donneur restent grises. Après le chargement suivant, tout redevient gris.
  - Avec la triche **ordre des cartouches**, chaque cartouche est en couleur : l'ordre exact.
- Quand l'option daltonien du jeu est activée, les cartouches utilisent ses couleurs pour daltoniens (blanc = réelle, gris foncé
  = inerte).
- **`HARDCORE`** : le mod *le donneur sait tout* est activé : le donneur connaît chaque cartouche.
- **`DUEL`** : *le donneur sait tout* et *ordre des cartouches* sont activés tous les deux : un duel à armes égales.
- **`TRICHES`** / **`MODS`** : d'autres triches ou mods sont activés.
- **`F2 = CARTOUCHE AU FOND (ENCORE 2)`** : l'objet perso
  [*cartouche au fond*](Cheats-and-mods-fr#custom-item-shell-to-the-back) est activé, avec ce nombre
  d'utilisations restantes dans le chargement en cours.
- **`CHAMBRE : INVERSÉE, INCONNUE`** : un inverseur a inversé la cartouche dans la chambre. L'aide-mémoire ne
  révèle pas ce qu'elle est devenue et garde les chiffres d'avant.
- **`TRICHES OFF : PAS DE PROTECTION DU CLASSEMENT`** : des triches ou des mods sont activés, mais le mod ne peut pas bloquer
  l'envoi ou les succès de façon sûre pour le moment, donc ils restent inactifs (voir plus bas).
- **`CLASSEMENT : OUI / NON`** : si cette partie pourrait encore être envoyée au classement. Cette ligne est
  toujours affichée pendant une partie.

## <a name="leaderboard-and-achievements"></a>Classement et succès

- Le jeu n'envoie les scores qu'en **Double or Nothing**, à la fin d'une partie.
- L'**aide-mémoire** ne montre que ce que tu pourrais retenir toi-même (les chiffres que le jeu annonce,
  moins les cartouches que tu as vues tirées ou éjectées, plus les cartouches que le téléphone jetable ou la loupe t'ont montrées).
  Le classement reste ouvert avec lui.
- Dès qu'**une triche ou un mod** a été activé pendant une partie, même brièvement, ou qu'un bouton de triche a été utilisé, cette partie
  est marquée : le mod bloque son envoi et empêche les **succès Steam** du jeu de se débloquer jusqu'à
  la fin de la partie. Le désactiver ensuite n'enlève pas la marque. La partie suivante repart à zéro.
- *Le donneur sait tout* rend le jeu plus difficile, mais il change les règles, donc il compte comme un mod comme les autres.
- Pour activer la première triche ou le premier mod au milieu d'une partie propre, tu dois **cliquer une deuxième fois
  dans les 4 secondes**, pour ne pas perdre une partie par accident.
- Si le mod ne peut pas bloquer l'envoi ou les succès de façon sûre (par exemple après une mise à jour du jeu), les triches
  et les mods restent inactifs dans cette partie. Le menu affiche alors
  `CETTE PARTIE : TRICHES INACTIVES (PAS DE PROTECTION)`.
- En **multijoueur**, le menu et toutes les fonctions de jeu sont désactivés. Seuls les réglages graphiques que tu as choisis restent
  actifs, parce qu'ils changent seulement la façon dont le jeu est dessiné sur ton propre écran.
- Les réglages graphiques n'ont jamais d'effet sur le classement ni sur les succès.

Le bas du menu t'indique toujours où tu en es, par exemple `CETTE PARTIE : CLASSEMENT POSSIBLE` ou
`CETTE PARTIE : PAS DE CLASSEMENT - UNE TRICHE ÉTAIT ACTIVE`. En dehors d'une partie, il montre ce qui se passera
dans la **prochaine** partie.

## <a name="language"></a>Langue

Le mod suit automatiquement le réglage de langue du jeu. Voir [Traductions](Translations-fr).
