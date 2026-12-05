<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · **Français** · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Cette page a été traduite de l'anglais avec l'aide de l'IA. La version de référence est la [version anglaise](Translations) : en cas de différence, c'est elle qui fait foi. Les corrections sont les bienvenues : [comment aider](Translations-fr#help-with-the-translations).

Le mod suit automatiquement le **réglage de langue du jeu**, même quand tu le changes pendant que le
jeu tourne. Il n'y a rien à configurer.

## <a name="supported-languages"></a>Langues prises en charge

| Langue | Code dans le jeu |
|---|---|
| Anglais | `EN` |
| Estonien | `EE` |
| Russe | `RU` |
| Espagnol (Amérique latine) | `ES LATAM` |
| Espagnol (Espagne) | `ES` |
| Français | `FR` |
| Italien | `IT` |
| Japonais | `JA` |
| Coréen | `KO` |
| Polonais | `PL` |
| Portugais | `PT` |
| Allemand | `DE` |
| Turc | `TR` |
| Ukrainien | `UA` |
| Chinois simplifié | `ZHS` |
| Chinois traditionnel | `ZHT` |

Si un jour le jeu utilise une langue que le mod ne connaît pas, le mod passe à l'anglais.

## <a name="the-setup"></a>L'installateur

La fenêtre de l'installateur parle les mêmes 16 langues. À l'ouverture, elle choisit la langue comme ceci :

1. la langue que tu as réglée dans le jeu (lue dans le fichier d'options du jeu, que l'installateur ne modifie pas),
2. si tu n'as pas encore lancé le jeu : la langue d'affichage de Windows,
3. sinon l'anglais.

Le bouton avec le globe en haut à droite change la langue à tout moment, à la souris ou au
clavier (Tab jusqu'à lui, Entrée, flèches, Entrée). `install.bat` et `uninstall.bat` sont seulement en anglais.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="L'installateur en anglais, avec sa liste des 16 langues ouverte">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Le même installateur en japonais">
</p>

Quand c'est possible, les traductions utilisent les mots du jeu, par exemple pour les cartouches réelles et inertes, le
donneur, l'inverseur et « Double or Nothing ». Les noms des objets sur les pages des triches et des mods viennent directement
des traductions du jeu. Le mod utilise la police du jeu, donc toutes ces langues s'affichent
correctement.

## <a name="this-wiki-and-the-documentation"></a>Ce wiki et la documentation

Ce wiki et les documents du dépôt (le README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
et CODE_OF_CONDUCT.md) existent dans les mêmes 16 langues : utilise la barre des langues en haut de chaque
page ou la liste dans la barre latérale. Dans le dépôt, les traductions se trouvent dans le dossier
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations),
un dossier par langue. Ces traductions ont été faites avec l'aide de l'IA. L'anglais reste la version
principale : si une traduction dit autre chose, c'est la page anglaise qui a raison.

## <a name="help-with-the-translations"></a>Aider aux traductions

Les traductions ont été écrites pour ce mod et n'ont pas encore été vérifiées par des locuteurs natifs. Si tu parles
l'une de ces langues, ton aide est la bienvenue :

- **Un retour rapide :** réponds dans le
  [fil de discussion sur les traductions](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **Une correction précise :** utilise le formulaire de ticket
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml).
- **Des changements plus importants :** ouvre une pull request. Les textes du mod sont dans la table `STRINGS` à la fin de
  `mods/buckshot_modmenu.gd`, ceux de l'installateur dans `setup/Strings.cs`. Voir les
  [règles de traduction dans CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/fr/CONTRIBUTING.md#translations).
- **Le wiki et la documentation :** seuls les collaborateurs peuvent modifier le wiki, donc utilise le formulaire Translation fix
  pour une page du wiki et indique la page. Pour un document du dépôt, ouvre une pull request qui ne modifie
  que ce fichier dans `translations`. Voir
  [la documentation dans CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/fr/CONTRIBUTING.md#the-documentation).

Les tickets, les discussions et les pull requests peuvent être écrits dans ta propre langue.
