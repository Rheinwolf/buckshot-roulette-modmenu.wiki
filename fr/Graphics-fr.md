<!-- translation: Graphics 4d5b37f3c7899d2f -->
<!-- languages -->
[English](Graphics) · [Eesti](Graphics-et) · [Русский](Graphics-ru) · [Español (Latinoamérica)](Graphics-es-419) · [Español (España)](Graphics-es) · **Français** · [Italiano](Graphics-it) · [日本語](Graphics-ja) · [한국어](Graphics-ko) · [Polski](Graphics-pl) · [Português](Graphics-pt) · [Deutsch](Graphics-de) · [Türkçe](Graphics-tr) · [Українська](Graphics-uk) · [简体中文](Graphics-zh-Hans) · [繁體中文](Graphics-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](Graphics) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

La ligne **Graphismes** du menu mod (F1) ouvre une page à part. Elle peut rendre le jeu beaucoup plus net,
jusqu'à une image 8K et plus, ou garder son look d'origine. Disponible depuis la version **v1.1.0** du mod,
1440p, 2160p et le réglage de suréchantillonnage séparé depuis la **v1.2.0**, 2880p (5K), 3240p (6K), 4320p (8K)
et la limite de rendu depuis la **v1.3.0**, les trois onglets avec les ombres, le bloom, la luminosité, la netteté,
l'anti-bandes, la VSync et la limite de FPS depuis la **v1.4.0**, la résolution des ombres de 32 à 262144, les affichages FPS et cartouches déplaçables et le journal de débogage depuis la **v1.5.0**.
Depuis la **v1.6.0**, les triches et les mods ont leurs propres pages ([Triches et mods](Cheats-and-mods-fr)) ; la page des
graphismes n'a pas changé.

![Page des graphismes, onglet QUALITÉ](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics.png)

<details>
<summary>Les onglets DÉTAILS et ÉCRAN</summary>

![Page des graphismes, onglet DÉTAILS](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-details.png)

![Page des graphismes, onglet ÉCRAN](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/graphics-screen.png)
</details>

*Valeurs d'exemple. Les images montrent le menu en anglais ; dans ton jeu, il est dans ta langue.*

## <a name="what-the-engine-can-do"></a>Ce que le moteur sait faire

Le moteur du jeu avec ces réglages poussés au maximum, rendu en **15360×8640 (16K)**. Pas une
seule nouvelle texture ni un seul nouveau modèle : uniquement ce que contient le jeu installé.

[![La table du donneur, rendue en 15360x8640 et réduite en 3840x2160](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-table-4k.jpg)

![À gauche : l'image 960x540 du jeu. À droite : la même vue, rendue en 15360x8640](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare.jpg)

![Le visage du donneur : 192x108 pixels dans l'original, 3072x1728 pixels avec le mod](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-zoom.jpg)

<details>
<summary>Plus de rendus</summary>

![La vue du joueur sur la table](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-player-view.jpg)

![La vue du joueur : original et mod côte à côte](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-compare-player-view.jpg)

![Le donneur de près](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-dealer.jpg)

![Les toilettes](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-restroom.jpg)

![Le défibrillateur et la radiocassette](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-defibrillator.jpg)

![Le club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-club.jpg)

![Un client du club](https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/render-smoker.jpg)
</details>

Comment ils ont été faits :

- Chaque image est **une seule image de 15360×8640**, rendue sur une GeForce RTX 3050 (6 Go, low profile) à environ
  1 image par seconde, puis réduite en 4K ou en 1080p, si bien que chaque pixel que tu vois est la moyenne de 16 ou 64
  pixels rendus.
- Réglages : filtre de textures anisotrope 16x, résolution des ombres 16384, filtre des ombres Ultra, FXAA, anti-bandes,
  filtre rétro désactivé, bloom désactivé (le bloom n'aurait pas tenu dans 6 Go à cette taille). MSAA et TAA étaient désactivés, comme
  le demande la [bêta](#beta-render-limit).
- Mémoire graphique : jusqu'à environ 4,6 Go pour le rendu, en plus de ce que Windows et les autres programmes utilisaient
  déjà : 5,6 des 6 Go de la carte au maximum.
- La caméra est placée aux positions de caméra du jeu. Pour ces images, la scène tournait sans les scripts du jeu,
  donc rien n'est posé sur la table et les repères de clic `[ ]` sont toujours visibles.
- Le côté « original » est l'image 960×540 du jeu avec son filtre rétro, agrandie sans lissage.
- Dans le jeu, la même taille correspond à la résolution 3D **4320p** avec le suréchantillonnage **200 %** et la limite de rendu
  **8x** sur un écran 1080p ou 1440p (4x sur un écran 4K). Compte environ 1 FPS sur une carte comme celle-ci.

## <a name="how-to-use-it"></a>Comment l'utiliser

- La page a trois onglets : **QUALITÉ**, **DÉTAILS** et **ÉCRAN**. Clique sur un onglet pour y aller. Une étoile
  (\*) à côté du nom d'un onglet veut dire qu'au moins un réglage de cet onglet diffère de l'original.
- **Clique** sur un réglage pour passer à la valeur suivante, **clic droit** pour revenir à la précédente. Les
  valeurs tournent en boucle, donc le bouton gauche seul atteint toutes les valeurs.
- Chaque changement s'applique tout de suite, sans redémarrage.
- **[ RÉINITIALISER ]** remet tout, sur les trois onglets, au look d'origine du jeu. **[ RETOUR ]** ramène
  à la page principale.
- Le bas de la page affiche toujours la fréquence d'images actuelle et la résolution 3D.
- Les réglages sont enregistrés et réappliqués au prochain lancement.

## <a name="settings"></a>Réglages

**Gras** = le look d'origine du jeu et la valeur par défaut.

### <a name="quality"></a>QUALITÉ

| Réglage | Valeurs | Ce qu'il fait |
|---|---|---|
| **Résolution 3D** | **Original**, 720p, 1080p, 1440p, 2160p (4K), 2880p (5K), 3240p (6K), 4320p (8K), Native | La résolution à laquelle la scène 3D est rendue. *Original* correspond aux 960×540 du jeu. *Native* est ton écran. Les valeurs au-dessus de ton écran fonctionnent aussi : la scène est rendue plus grande puis réduite. Dès que ce n'est pas *Original*, les textes et les menus sont aussi dessinés nets à la résolution de la fenêtre. |
| **Suréchantillonnage** | **Non**, 125 %, 150 %, 200 % | Multiplie la résolution 3D choisie, rend le résultat et le réduit, pour les bords les plus propres. Très exigeant. Marche aussi avec *Original* : 200 % rend en 1920×1080 et garde le look pixelisé. |
| **Limite de rendu** | **2x**, 4x (bêta), 8x (bêta), 16x (bêta) | Jusqu'où la résolution 3D peut dépasser ton écran, par côté. 2x est la limite propre du moteur. 4x, 8x et 16x sont une bêta qui va au-delà, voir [Limite de rendu : 2x ou 4x-16x ?](#render-limit-2x-or-4x-16x). **Désactive d'abord MSAA et TAA**, sinon le jeu peut se figer. N'a d'effet que si la résolution 3D n'est pas *Original*. |
| **Mise à l'échelle** | **Bilinéaire**, FSR 1.0 | Comment l'image 3D est agrandie quand elle est plus petite que la fenêtre (par exemple 720p sur un écran 1440p). FSR 1.0 est plus net. Aucun effet à la résolution native ou au-dessus. |
| **MSAA** | **Non**, 2x, 4x, 8x | Lisse les bords des objets 3D. Coûte beaucoup de performances et de mémoire graphique. |
| **FXAA** | **Non**, Oui | Lisse les bords en post-traitement. Ne coûte presque rien, l'image devient un peu plus douce. |
| **TAA** | **Non**, Oui | Lisse les bords et le scintillement sur plusieurs images. Peut baver en mouvement. |

### <a name="details"></a>DÉTAILS

| Réglage | Valeurs | Ce qu'il fait |
|---|---|---|
| **Filtre de textures** | **Original**, Bilinéaire, Trilinéaire, Anisotrope 2x, 4x, 8x, 16x | *Original* garde le mélange du jeu entre textures nettes au pixel près et textures lissées. Les autres valeurs appliquent un seul filtre à toutes les textures 3D. Le filtrage anisotrope garde les textures nettes sous des angles rasants, par exemple la table. |
| **Résolution des ombres** | 32, 64, 128, 256, 512, 1024, 2048, **4096**, 8192, 16384, 32768, 65536, 131072, 262144 px | La taille de la shadow map des lumières. Des valeurs plus hautes donnent des bords d'ombre plus nets, mais demandent plus de mémoire graphique et coûtent des images par seconde. À 2048, les bords deviennent visiblement crénelés ; en dessous, la plupart des ombres s'effacent. Le mod vérifie la plus grande texture que ta carte graphique autorise (16384 ou 32768 sur les cartes actuelles) : au-dessus, il utilise cette limite et ajoute « (MAX) » à la valeur. Voir [La résolution des ombres en détail](#shadow-resolution-in-detail). |
| **Filtre des ombres** | Dur, Très bas, **Bas**, Moyen, Haut, Ultra | À quel point les bords des ombres sont doux. *Dur* n'adoucit rien du tout. Haut et Ultra coûtent beaucoup d'images par seconde. |
| **Bloom** | **Non**, Bas, Haut | Une douce lueur autour des lumières et des surfaces claires. Ne fait pas partie du look d'origine. |

### <a name="screen"></a>ÉCRAN

| Réglage | Valeurs | Ce qu'il fait |
|---|---|---|
| **Luminosité** | 50 %, 70 %, 85 %, **100 %**, 115 %, 130 %, 150 %, 175 %, 200 % | Rend la scène 3D plus claire ou plus sombre. Les menus, les textes et l'affichage du mod restent tels quels. Les fondus du jeu s'appliquent toujours par-dessus. |
| **Netteté** | **Non**, 25 %, 50 %, 75 %, 100 % | Un filtre d'accentuation sur l'image 3D, pour des bords et des textures plus nets, même après FXAA ou TAA. Les menus et les textes ne sont pas accentués. Ne coûte presque rien. |
| **Filtre rétro** | **Oui**, Non | La réduction de couleurs du jeu. Il est activé par défaut, comme dans l'original. Désactive-le pour des dégradés de couleurs lisses. Il est placé juste au-dessus de l'anti-bandes, qui marche le mieux quand il est désactivé. |
| **Anti-bandes** | **Non**, Oui | Lisse les paliers de couleur visibles dans les dégradés sombres. Idéal avec le filtre rétro désactivé, car le filtre rétro ajoute volontairement ses propres paliers de couleur. |
| **VSync** | **Oui**, Non, Adaptatif, Rapide | *Oui* se synchronise avec ton écran, sans déchirement. *Non* permet plus de FPS, mais l'image peut se déchirer. *Adaptatif* ne déchire que quand la fréquence d'images passe sous celle de l'écran. *Rapide* (mailbox) n'a pas de déchirement et moins de latence ; tous les pilotes graphiques ne le prennent pas en charge. |
| **Limite FPS** | **Non**, 30, 60, 90, 120, 144, 165, 240 | Plafonne la fréquence d'images. Moins de chaleur et de bruit de ventilateur, surtout avec la VSync désactivée. |
| **Affichage FPS** | **Non**, En haut à droite, En bas à droite, En bas au centre, En bas à gauche, En haut à gauche, En haut au centre | Affiche la fréquence d'images et la résolution 3D actuelle à l'endroit choisi, même pendant que tu joues, par exemple `60 FPS - 1920X1080`. |
| **Affichage des cartouches** | **En haut à gauche**, En haut au centre, En haut à droite, En bas à droite, En bas au centre, En bas à gauche | L'endroit où se trouve l'[affichage des cartouches](Using-the-mod-fr#the-shell-display) (chiffres, rangée de cartouches et ligne du classement) pendant une partie. À droite ou au centre, son texte s'aligne sur ce côté. Si l'affichage FPS utilise le même endroit, il se place juste au-dessus de l'affichage des cartouches au lieu de le cacher. |

## <a name="shadow-resolution-in-detail"></a>La résolution des ombres en détail

Chaque lampe du jeu dessine son ombre dans une texture commune, la **shadow map** (Godot l'appelle le
shadow atlas). La valeur que tu choisis est la longueur de son côté en pixels. Le jeu divise cette map en quatre
quarts, et les quarts en emplacements : une grande lumière proche reçoit un grand emplacement, les lumières petites et lointaines
se partagent un quart en jusqu'à 8 × 8 emplacements. Avec la valeur d'origine 4096, un tel petit emplacement fait 64 × 64 pixels ; à
16384, il fait 256 × 256.

Ce que tu vois (testé sur la table du jeu, filtre des ombres *Dur*) :

| Valeur | Ce qui se passe |
|---|---|
| 32 - 1024 | La plupart des ombres s'effacent. À 64 et 128, des motifs en anneaux (« shadow acne ») apparaissent sur la table. |
| 2048 | Les ombres reviennent, avec des bords nettement crénelés et en blocs. |
| **4096** | L'original. |
| 8192, 16384 | Des bords d'ombre plus nets et plus propres. |
| 32768 et plus | Plus net seulement sur une carte graphique qui autorise une texture aussi grande (voir plus bas). Sinon, c'est exactement comme la limite de la carte. |

Les valeurs sous 32 ne sont pas proposées : un emplacement aurait moins de 2 pixels, le moteur échoue alors à chaque
image et l'image devient noire.

### <a name="the-automatic-check-max"></a>La vérification automatique : « (MAX) »

Une carte graphique ne peut créer des textures que jusqu'à une certaine taille par côté. À chaque lancement, le mod demande
cette limite à la carte :

| Cartes graphiques (en 2026) | Plus grande texture |
|---|---|
| Intel (intégrées et Arc), AMD Radeon | 16384 |
| NVIDIA GeForce, jusqu'à la RTX 5090 | 32768 |

Aucune carte graphique pour PC n'autorise plus de 32768 aujourd'hui (source :
[Vulkan Hardware Database](https://vulkan.gpuinfo.org/displaydevicelimit.php?name=maxImageDimension2D&platform=windows)).
Si tu choisis plus que ce que ta carte autorise, le mod utilise la limite de la carte et ajoute **(MAX)** à la valeur,
par exemple `65536 PX (MAX)`. Rien ne casse. Et si un jour sort une carte qui autorise des textures plus grandes,
les valeurs plus grandes fonctionneront simplement dessus, sans mise à jour du mod.

### <a name="graphics-memory"></a>Mémoire graphique

La shadow map demande 2 octets par pixel. Le mod donne la même taille à la map des lumières de type soleil (directionnelles) ;
si une scène l'utilise, la mémoire double :

| Valeur | Une shadow map | Les deux maps |
|---|---|---|
| 4096 | 32 Mo | 64 Mo |
| 8192 | 128 Mo | 256 Mo |
| 16384 | 512 Mo | 1 Go |
| 32768 | 2 Go | 4 Go |
| 65536 | 8 Go | 16 Go |
| 131072 | 32 Go | 64 Go |
| 262144 | 128 Go | 256 Go |

Donc 131072 demanderait déjà une carte graphique de serveur avec beaucoup de mémoire, et 262144 plus de mémoire qu'aucune
carte graphique n'en a aujourd'hui. Si une carte autorise une taille mais manque de mémoire, les ombres peuvent se casser ou le
jeu peut se bloquer, comme avec la [limite de rendu bêta](#beta-render-limit). Remets alors une valeur plus basse.

## <a name="what-the-3d-resolution-means-on-your-monitor"></a>Ce que la résolution 3D donne sur ton écran

| Écran | 2160p | 4320p | Le plus haut avec la limite de rendu 2x | Le plus haut dans la bêta |
|---|---|---|---|---|
| 1920×1080 | 3840×2160 (4K) | 3840×2160 (MAX) avec 2x, 7680×4320 avec 4x | 3840×2160 (4K) | 15360×8640 (16K) avec 8x |
| 2560×1440 | 3840×2160 (4K) | 5120×2880 (MAX) avec 2x, 7680×4320 avec 4x | 5120×2880 (5K) | 15360×8640 (16K) avec 8x |
| 3840×2160 | 3840×2160 (= Native) | 7680×4320 (8K) | 7680×4320 (8K) | 15360×8640 (16K) avec 4x |

Le jeu tourne sous Godot 4.1, qui rend la scène 3D au maximum au **double de la résolution de ton écran par
côté** (quatre fois plus de pixels). Avec la limite de rendu 2x, c'est le maximum que tu obtiens, atteint par exemple avec
*Native* et le suréchantillonnage 200 %. Si la résolution et le suréchantillonnage ensemble demandent plus que ce que la limite de rendu
permet, le mod rend autant qu'elle le permet et l'affichage FPS ajoute **(MAX)**, par exemple avec
2160p et le suréchantillonnage 150 % sur un écran 1440p. La colonne *Le plus haut dans la bêta* correspond à 4320p avec
le suréchantillonnage 200 % et la limite de rendu nécessaire. Godot 4.1 n'a pas de SMAA ; pour des bords encore plus lisses, ajoute
MSAA, FXAA ou TAA.

## <a name="render-limit-2x-or-4x-16x"></a>Limite de rendu : 2x ou 4x-16x ?

La limite de rendu décide de combien l'image 3D peut dépasser ton écran, **par côté**. Elle ne compte
que quand la résolution 3D et le suréchantillonnage ensemble demandent plus du double de ton écran. La page affiche
la même explication sous le réglage.

- **2x** (par défaut) est ce que le moteur du jeu sait faire tout seul : jusqu'à deux fois la largeur et deux fois la hauteur
  de ton écran, donc quatre fois plus de pixels. Sûr et stable sur tous les PC.
- **4x, 8x et 16x** sont une **bêta** du mod : jusqu'à 4, 8 ou 16 fois par côté. Le mod rend la scène
  dans une image cachée, beaucoup plus grande, et la réduit dans la fenêtre. Les bords et les détails fins deviennent encore plus
  propres, mais c'est **extrêmement exigeant** et prévu pour des cartes graphiques puissantes. Désactive d'abord MSAA et TAA.

Exemple sur un **écran 1080p** (1920×1080) :

| Limite de rendu | Plus grande image 3D | Nécessaire pour |
|---|---|---|
| **2x** | 3840×2160 (4K) | jusqu'à 2160p, ou 1080p avec 200 % de suréchantillonnage |
| 4x (bêta) | 7680×4320 (8K) | 4320p, ou 2160p avec 200 % de suréchantillonnage |
| 8x (bêta) | 15360×8640 (16K) | 4320p avec 200 % de suréchantillonnage, le maximum que propose le mod |
| 16x (bêta) | comme 8x ici | seulement sur les écrans plus petits que 1080p, par exemple 1366×768 |

La limite de rendu est donc un plafond de sécurité : laisse-la à 2x sauf si tu veux vraiment aller plus haut.

## <a name="beta-render-limit"></a>Limite de rendu bêta

Les limites de rendu **4x**, **8x** et **16x** dépassent les 2x du moteur. La fenêtre ne dessine alors plus la 3D elle-même.
Une image cachée, 2, 4 ou 8 fois plus grande que l'image de ton écran, rend la scène à nouveau jusqu'à 2x, et
un filtre en fait la moyenne pour la ramener dans la fenêtre. Les effets d'écran du jeu, comme le filtre rétro,
s'appliquent toujours par-dessus. Les clics fonctionnent normalement. Les ombres, la luminosité, le bloom, la netteté et l'anti-bandes marchent aussi dans la
bêta.

- **C'est une bêta, et c'est extrêmement exigeant.** Prévue pour tester ce qu'une carte graphique puissante sait faire. Un
  GPU Intel intégré a atteint environ 1 FPS en 10240×5760, une GeForce RTX 3050 (6 Go) environ 1 FPS en
  15360×8640 (voir [Ce que le moteur sait faire](#what-the-engine-can-do)).
- **L'image la plus grande est 15360×8640 (16K) :** 4320p avec 200 % de suréchantillonnage. La limite de rendu nécessaire
  dépend de ton écran : 4x sur un écran 4K, 8x en 1080p et 1440p, 16x sur les écrans plus petits comme
  1366×768. Si la limite de rendu est plus basse, le mod rend autant qu'elle le permet et l'affichage FPS ajoute
  **(MAX)**. Godot 4.1 limite aussi chaque image 3D à 16384 pixels par côté, sur toutes les cartes graphiques.
- **Désactive MSAA et TAA avant de dépasser 2x.** La page te le rappelle elle-même. Ils fonctionnent aussi dans la bêta,
  mais multiplient la mémoire graphique. Mesuré sur un GPU Intel intégré :

  | Par pixel de l'image 3D | Mémoire graphique |
  |---|---|
  | Sans MSAA ni TAA | environ 26 octets |
  | MSAA 8x | environ 102 octets de plus |
  | TAA | environ 53 octets de plus |

  En 15360×8640, cela fait environ 3,5 Go sans MSAA et environ 17 Go avec MSAA 8x. Les autres cartes diffèrent : une
  GeForce RTX 3050 a eu besoin d'environ 4,6 Go au plus en 15360×8640 avec FXAA et la résolution des ombres 16384, sans MSAA,
  TAA ni bloom.
- **Quand la mémoire graphique est épuisée, le jeu se fige.** Godot ne peut pas l'intercepter. Appuie sur Ctrl+Alt+Suppr,
  ouvre le Gestionnaire des tâches et termine le jeu depuis là.
- **Protection contre les plantages :** si le jeu ne se termine pas proprement pendant que la bêta est activée, le lancement suivant revient à
  la limite de rendu 2x et affiche `LIMITE DE RENDU REMISE À 2X : LA DERNIÈRE PARTIE NE S'EST PAS BIEN TERMINÉE`. Tous les autres
  réglages restent comme ils étaient.

## <a name="other-aspect-ratios"></a>Autres formats d'image

Sur les écrans 16:10, 21:9 ou autres, le jeu affiche toujours une image 16:9 et remplit le reste de l'écran avec des bandes noires. Les valeurs
de résolution se rapportent à la hauteur de cette image 16:9. Sur un écran 1920×1200, par exemple, l'image fait
1920×1080, donc tout fonctionne comme sur un écran 1080p.

## Suggestions

| Tu veux | Essaie |
|---|---|
| Le look d'origine | **[ RÉINITIALISER ]** |
| Le look pixelisé d'origine, mais avec des bords propres | Original, suréchantillonnage 200 % |
| Plus net, mais proche de l'original | Native, filtre rétro activé, filtre de textures original |
| Très net sur une carte graphique puissante | Native, suréchantillonnage 200 %, MSAA 4x, anisotrope 16x, netteté 25 % |
| Aussi net que le jeu le permet (bêta, cartes haut de gamme seulement) | 4320p, suréchantillonnage 200 %, limite de rendu 8x (4x sur un écran 4K), MSAA désactivé, TAA désactivé, FXAA activé |
| Plus net sur une carte faible ou intégrée | 720p ou 1080p, FSR 1.0, FXAA activé, netteté 50 % |
| Des ombres plus nettes | Résolution des ombres 8192, filtre des ombres moyen ou haut |
| Des ombres rétro en blocs | Résolution des ombres 2048, filtre des ombres dur |
| Un peu plus de FPS sur un PC faible | Résolution des ombres 2048 (en dessous, la plupart des ombres disparaissent) |
| Les affichages hors du chemin | Affichage des cartouches et affichage FPS en bas, par exemple en bas à gauche et en bas à droite |
| Des couleurs lisses sans le look rétro | Filtre rétro désactivé, anti-bandes activé |
| Mieux voir dans les pièces sombres | Luminosité 130 % ou 150 % |
| Un PC plus silencieux et plus frais | Limite FPS 60 (ou la fréquence de ton écran) |

## <a name="performance"></a>Performances

Des réglages plus hauts coûtent des performances, et le jeu lui-même est déjà exigeant dans certaines pièces. Sur une carte faible ou
intégrée, *Native* ou plus peut diviser la fréquence d'images par deux. Active l'**affichage FPS** pour voir
ce qu'un réglage coûte sur ton PC. Si le jeu saccade, remets d'abord la limite de rendu à 2x, puis désactive
le suréchantillonnage, puis baisse la résolution 3D, puis le MSAA, puis la résolution et le filtre des ombres.
La luminosité, la netteté, l'anti-bandes, la VSync et la limite de FPS ne coûtent presque rien.

## <a name="good-to-know"></a>Bon à savoir

- Les réglages graphiques changent seulement la façon dont le jeu est dessiné sur ton propre écran. Ils **n'ont jamais d'effet sur le
  classement ni sur les succès Steam**.
- Ils restent aussi actifs en **multijoueur**, où le menu lui-même est désactivé. Pour les changer, retourne en
  solo.
- Le mod utilise les réglages de rendu propres à Godot (échelle de rendu, anticrénelage, filtres de textures, taille et filtre de la
  shadow map, exposition et lueur de la scène, anti-bandes, VSync, plafond de fréquence d'images) et affiche ou masque le
  filtre de réduction de couleurs du jeu. La netteté est un petit shader d'écran du mod qui ne se place que sur l'image
  3D. Pour la limite de rendu bêta, il ajoute sa propre image cachée. Il ne modifie ni le
  fichier de réglages du jeu ni aucun fichier du jeu.
- **Pas proposés :** l'occlusion ambiante (SSAO, SSIL), les réflexions en espace écran et une lueur sans bloom ont été
  testées sur les scènes du jeu et n'y changent rien de visible. Le champ de vision ne peut pas être modifié,
  parce que le jeu le règle lui-même à chaque image.
- Les réglages des anciennes versions sont conservés ; les nouveaux réglages démarrent à l'original. Un affichage FPS qui était « activé » avant la v1.5.0 reste en haut à droite.
- Réglages de la v1.1.0 : les anciennes valeurs de résolution **150 %** et **200 %** deviennent **Native** avec
  le suréchantillonnage 150 % ou 200 %.
- Réglages de la v0.9.9 à la v1.0.5 : si tu avais activé les **graphismes nets**, le mod reprend cela en
  résolution 3D **Native**.
