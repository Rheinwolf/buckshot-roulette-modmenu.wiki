<!-- translation: Translations c3bb4aab067d5ef8 -->
<!-- languages -->
[English](Translations) · [Eesti](Translations-et) · [Русский](Translations-ru) · [Español (Latinoamérica)](Translations-es-419) · [Español (España)](Translations-es) · [Français](Translations-fr) · [Italiano](Translations-it) · [日本語](Translations-ja) · [한국어](Translations-ko) · [Polski](Translations-pl) · [Português](Translations-pt) · [Deutsch](Translations-de) · [Türkçe](Translations-tr) · **Українська** · [简体中文](Translations-zh-Hans) · [繁體中文](Translations-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Цю сторінку перекладено з англійської за допомогою ШІ. Основна версія — [англійська](Translations); якщо вони відрізняються, чинною є англійська. Виправлення дуже вітаються: [як допомогти](Translations-uk#help-with-the-translations).

Мод автоматично стежить за **власним налаштуванням мови гри**, також коли ти змінюєш його, поки
гра запущена. Налаштовувати нічого не треба.

## <a name="supported-languages"></a>Підтримувані мови

| Мова | Код у грі |
|---|---|
| Англійська | `EN` |
| Естонська | `EE` |
| Російська | `RU` |
| Іспанська (Латинська Америка) | `ES LATAM` |
| Іспанська (Іспанія) | `ES` |
| Французька | `FR` |
| Італійська | `IT` |
| Японська | `JA` |
| Корейська | `KO` |
| Польська | `PL` |
| Португальська | `PT` |
| Німецька | `DE` |
| Турецька | `TR` |
| Українська | `UA` |
| Спрощена китайська | `ZHS` |
| Традиційна китайська | `ZHT` |

Якщо гра колись використовуватиме мову, якої мод не знає, мод перемкнеться на англійську.

## <a name="the-setup"></a>Інсталятор

Вікно інсталятора говорить тими самими 16 мовами. Під час відкриття воно вибирає мову так:

1. мова, яку ти задав у грі (читається з файлу налаштувань гри, який інсталятор не змінює),
2. якщо ти ще не запускав гру: мова інтерфейсу Windows,
3. інакше англійська.

Кнопка з глобусом справа вгорі будь-коли перемикає мову, мишею або
клавіатурою (Tab до неї, Enter, стрілки, Enter). `install.bat` і `uninstall.bat` є лише англійською.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-en.png" width="49%" alt="Інсталятор англійською, з відкритим списком із 16 мов">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-languages-ja.png" width="49%" alt="Той самий інсталятор японською">
</p>

Де можливо, переклади використовують слова самої гри, наприклад для бойових і холостих набоїв,
круп'є, інвертора й «Double or Nothing». Назви предметів на сторінках читів і модів узято просто
з перекладів самої гри. Мод використовує шрифт гри, тому всі ці мови відображаються
правильно.

## <a name="this-wiki-and-the-documentation"></a>Ця вікі й документація

Ця вікі й документи репозиторію (README, CONTRIBUTING.md, SECURITY.md, ACCESSIBILITY.md
і CODE_OF_CONDUCT.md) доступні тими самими 16 мовами: використовуй панель мов угорі кожної
сторінки або список на бічній панелі. У репозиторії переклади лежать у теці
[`translations`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/tree/main/translations),
по одній теці на мову. Ці переклади зроблено за допомогою ШІ. Англійська залишається основною
версією: якщо переклад каже щось інше, права англійська сторінка.

## <a name="help-with-the-translations"></a>Допомога з перекладами

Переклади написано для цього мода, і їх ще не перевірили носії мови. Якщо ти говориш
однією з цих мов, твоя допомога дуже бажана:

- **Швидкий відгук:** відповідай у
  [темі з відгуками про переклади](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/3).
- **Конкретне виправлення:** використай форму issue
  [Translation fix](https://github.com/Rheinwolf/buckshot-roulette-modmenu/issues/new?template=translation.yml).
- **Більші зміни:** відкрий pull request. Тексти мода — у таблиці `STRINGS` наприкінці
  `mods/buckshot_modmenu.gd`, тексти інсталятора — у `setup/Strings.cs`. Див.
  [правила перекладу в CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/uk/CONTRIBUTING.md#translations).
- **Вікі й документація:** редагувати вікі можуть лише співавтори, тому для сторінки вікі використай форму Translation fix
  і вкажи сторінку. Для документа репозиторію відкрий pull request, який змінює лише
  цей файл у `translations`. Див.
  [документацію в CONTRIBUTING.md](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/uk/CONTRIBUTING.md#the-documentation).

Issues, обговорення й pull requests можна писати своєю мовою.
