<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · **Українська** · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Цю сторінку перекладено з англійської за допомогою ШІ. Основна версія — [англійська](Installation); якщо вони відрізняються, чинною є англійська. Виправлення дуже вітаються: [як допомогти](Translations-uk#help-with-the-translations).

> [!IMPORTANT]
> Завжди використовуй [останній випуск](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Усі старі версії залишаються на GitHub, щоб історія була повною, але їхні інсталятори мають
> відомі проблеми з безпекою: див. [Відомі проблеми старих версій](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/uk/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Вимоги

- Buckshot Roulette, **версія Steam, на Windows** (перевірено з V2.2.0).
- Твоя власна копія гри. Мод не містить файлів гри.

## <a name="install-with-the-setup-easiest"></a>Встановлення через інсталятор (найпростіше)

1. Завантаж `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` з
   [останнього випуску](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) і запусти його.
2. Інсталятор сам знаходить гру, також в інших бібліотеках Steam. Якщо він пише «Buckshot Roulette не вдалося
   знайти автоматично.», натисни **Змінити...** і вибери `Buckshot Roulette.exe` у теці гри.
   Як знайти теку: у Steam клацни правою кнопкою по Buckshot Roulette → **Керувати** → **Переглянути локальні файли**.
3. Натисни **Встановити**. Коли з'явиться «Готово!», натисни **Запустити гру** (або запусти її зі Steam) і натисни
   **F1**. Інсталятор можна одразу закрити, йому не треба залишатися відкритим.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Інсталятор знайшов гру й готовий до встановлення">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Інсталятор завершив роботу: запусти гру й натисни F1">
</p>

Зліва внизу в головному меню гри після версії гри тепер стоїть
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (з версією мода, яку ти встановив).

Інсталятор відкривається мовою, якою ти граєш (або мовою Windows, якщо ти ще не запускав
гру). Кнопка з глобусом справа вгорі перемикає між усіма 16 мовами.

Інсталятором можна користуватися й з клавіатури: **Tab** переходить між кнопками, **Enter** запускає
головну дію, а **Esc** закриває вікно.

### <a name="windows-protected-your-pc"></a>«Windows захистила ваш ПК»

Інсталятор не має цифрового підпису, тому Windows SmartScreen може зупинити його першого разу. Натисни **Докладніше**,
потім **Усе одно запустити**. Браузер теж може запитати, чи зберегти файл.

Щоб переконатися, що файл справжній, порівняй його контрольну суму з SHA256 у
[примітках до випуску](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Вихідний код інсталятора — [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
у репозиторії, а його тексти — у [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Якщо не хочеш запускати exe, використай zip-файл, описаний нижче.

### <a name="no-write-access-to-the-game-folder"></a>«Немає прав на запис у теку гри.»

Steam часто встановлено в `C:\Program Files (x86)`, а для цього потрібні права адміністратора. Тоді інсталятор показує
кнопку **Запуск від імені адміністратора**: натисни її й підтвердь запит Windows.

## <a name="install-with-the-zip-installbat"></a>Встановлення з zip-файлу (install.bat)

1. Завантаж `buckshot-roulette-modmenu-vX.Y.Z.zip` з
   [останнього випуску](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) і розпакуй його.
2. Двічі клацни **`install.bat`**. Він сам знаходить встановлення Steam, також в інших бібліотеках
   Steam.
3. Запусти гру й натисни **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat не знаходить гру

Запусти інсталятор із PowerShell і вкажи теку, у якій лежить `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat пише «No write access to the game folder»

Клацни правою кнопкою по `install.bat` і вибери **Запуск від імені адміністратора**.

## <a name="what-the-installers-change"></a>Що змінюють інсталятори

Інсталятор і `install.bat` роблять одне й те саме:

| Де | Файл | Що це |
|---|---|---|
| Тека гри | `mods\buckshot_modmenu.gd` | Сам мод. |
| Тека гри | `override.cfg` | Каже грі завантажити мод під час запуску. |
| Тека гри | `override.cfg.bak` | Лише якщо в тебе вже був `override.cfg`: твій старий файл, відновлюється під час видалення. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Твої налаштування мода, створюються, коли ти змінюєш опцію. |

Жоден файл гри не змінюється, нічого не завантажується й нічого іншого на твоєму ПК не чіпається. З міркувань безпеки обидва
відмовляються працювати, якщо тека гри, тека `mods` або один із цих файлів є посиланням (символічним посиланням,
точкою з'єднання або жорстким посиланням), і тримають теки відкритими під час роботи, тож їх ніколи не можна перенаправити,
щоб запис пішов в інше місце.

## <a name="update"></a>Оновлення

Завантаж останній інсталятор і запусти його: він покаже встановлену версію й запропонує **Оновити до X.Y.Z**.
Або завантаж новий zip-файл і знову запусти `install.bat`. В обох випадках замінюється лише файл мода, а твої
налаштування залишаються.

## <a name="uninstall"></a>Видалення

Запусти інсталятор і натисни **Видалити мод**, потім **Так, видалити**. Або двічі клацни **`uninstall.bat`** із
zip-файлу. Обидва видаляють `override.cfg` (лише якщо його записав цей мод), відновлюють збережений
`override.cfg` і видаляють файл мода, твої налаштування мода й журнал налагодження.

Вручну: закрий гру й видали `override.cfg` і `mods\buckshot_modmenu.gd` у теці гри.

## <a name="manual-installation"></a>Ручне встановлення

1. У теці гри (там, де лежить `Buckshot Roulette.exe`) створи теку `mods` і скопіюй у неї
   `mods/buckshot_modmenu.gd`.
2. Поруч з exe створи файл `override.cfg` (UTF-8 без BOM). Шлях має бути **абсолютним** і використовувати
   прямі скісні риски `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Якщо в тебе вже є `override.cfg` від іншого мода, додай рядок `BuckshotModMenu=...` до його
розділу `[autoload]`, а не замінюй файл.

Усе ще не працює? Зазирни до [Розв'язання проблем](Troubleshooting-uk) або
[запитай у Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
