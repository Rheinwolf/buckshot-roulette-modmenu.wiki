<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · **Русский** · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · [Українська](Translations-uk) · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Эта страница переведена с английского с помощью ИИ. Основная версия — [английская](Translations); если они расходятся, верна английская. Исправления очень приветствуются: [как помочь](Translations-ru#help-with-the-translations).

Мод автоматически следует **собственной настройке языка игры**, также когда ты меняешь её, пока
игра запущена. Настраивать ничего не нужно.

## <a name="supported-languages"></a>Поддерживаемые языки

| Язык | Код в игре |
|---|---|
| Английский | `EN` |
| Эстонский | `EE` |
| Русский | `RU` |
| Испанский (Латинская Америка) | `ES LATAM` |
| Испанский (Испания) | `ES` |
| Французский | `FR` |
| Итальянский | `IT` |
| Японский | `JA` |
| Корейский | `KO` |
| Польский | `PL` |
| Португальский | `PT` |
| Немецкий | `DE` |
| Турецкий | `TR` |
| Украинский | `UA` |
| Упрощённый китайский | `ZHS` |
| Традиционный китайский | `ZHT` |

Если игра когда-нибудь будет использовать язык, которого мод не знает, мод переключится на английский.

## <a name="the-setup"></a>Установщик

Окно установщика говорит на тех же 16 языках. При открытии он выбирает язык так:

1. язык, который ты задал в игре (читается из файла настроек игры, который установщик не меняет),
2. если ты ещё не запускал игру: язык интерфейса Windows,
3. иначе английский.

Кнопка с глобусом справа вверху в любой момент переключает язык, мышью или
клавиатурой (Tab до неё, Enter, стрелки, Enter). `install.bat` и `uninstall.bat` есть только на английском.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="Установщик на английском, с открытым списком из 16 языков">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Тот же установщик на японском">
</p>

Где возможно, переводы используют слова самой игры, например для боевых и холостых патронов,
дилера, инвертора и «Double or Nothing». Названия предметов на страницах читов и модов взяты прямо
из переводов самой игры. Мод использует шрифт игры, поэтому все эти языки отображаются
правильно.

## <a name="this-wiki-and-the-documentation"></a>Эта вики и документация

Эта вики и документы репозитория (README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
и CODE_OF_CONDUCT.md) доступны на тех же 16 языках: используй панель языков вверху каждой
страницы или список на боковой панели. В репозитории переводы лежат в папке
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations),
по одной папке на язык. Эти переводы сделаны с помощью ИИ. Английский остаётся основной
версией: если перевод говорит что-то другое, права английская страница.

## <a name="help-with-the-translations"></a>Помощь с переводами

Переводы написаны для этого мода и ещё не проверены носителями языка. Если ты говоришь
на одном из этих языков, твоя помощь очень приветствуется:

- **Быстрый отзыв:** ответь в
  [теме с отзывами о переводах](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **Конкретное исправление:** используй форму issue
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml).
- **Большие изменения:** открой pull request. Тексты мода — в таблице `STRINGS` в конце
  `mods/buckshot_modmenu.gd`, тексты установщика — в `setup/Strings.cs`. См.
  [правила перевода в CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ru/CONTRIBUTING.md#translations).
- **Вики и документация:** редактировать вики могут только соавторы, поэтому для страницы вики используй форму Translation fix
  и укажи страницу. Для документа репозитория открой pull request, который меняет только
  этот файл в `translations`. См.
  [документацию в CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ru/CONTRIBUTING.md#the-documentation).

Issues, обсуждения и pull requests можно писать на своём языке.
