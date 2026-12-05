<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · **Русский** · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Эта страница переведена с английского с помощью ИИ. Основная версия — [английская](Installation); если они расходятся, верна английская. Исправления очень приветствуются: [как помочь](Translations-ru#help-with-the-translations).

> [!IMPORTANT]
> Всегда используй [последний выпуск](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Все старые версии остаются на GitHub, чтобы история была полной, но у их установщиков есть
> известные проблемы с безопасностью: см. [Известные проблемы старых версий](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/ru/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Требования

- Buckshot Roulette, **версия Steam, на Windows** (проверено с V2.2.0).
- Твоя собственная копия игры. Мод не содержит файлов игры.

## <a name="install-with-the-setup-easiest"></a>Установка через установщик (проще всего)

1. Скачай `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` из
   [последнего выпуска](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) и запусти его.
2. Установщик сам находит игру, также в других библиотеках Steam. Если он пишет «Buckshot Roulette не удалось
   найти автоматически.», нажми **Изменить...** и выбери `Buckshot Roulette.exe` в папке игры.
   Как найти папку: в Steam щёлкни правой кнопкой по Buckshot Roulette → **Управление** → **Просмотреть локальные файлы**.
3. Нажми **Установить**. Когда появится «Готово!», нажми **Запустить игру** (или запусти её из Steam) и нажми
   **F1**. Установщик можно сразу закрыть, ему не нужно оставаться открытым.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="Установщик нашёл игру и готов к установке">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="Установщик закончил: запусти игру и нажми F1">
</p>

Слева внизу в главном меню игры после версии игры теперь стоит
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (с версией мода, которую ты установил).

Установщик открывается на языке, на котором ты играешь (или на языке Windows, если ты ещё не запускал
игру). Кнопка с глобусом справа вверху переключает между всеми 16 языками.

Установщиком можно пользоваться и с клавиатуры: **Tab** переходит между кнопками, **Enter** запускает
главное действие, а **Esc** закрывает окно.

### <a name="windows-protected-your-pc"></a>«Система Windows защитила ваш компьютер»

У установщика нет цифровой подписи, поэтому Windows SmartScreen может остановить его в первый раз. Нажми **Подробнее**,
затем **Выполнить в любом случае**. Браузер тоже может спросить, сохранить ли файл.

Чтобы убедиться, что файл настоящий, сравни его контрольную сумму с SHA256 в
[заметках к выпуску](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

Исходный код установщика — [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
в репозитории, а его тексты — в [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Если не хочешь запускать exe, используй zip-файл, описанный ниже.

### <a name="no-write-access-to-the-game-folder"></a>«Нет прав на запись в папку игры.»

Steam часто установлен в `C:\Program Files (x86)`, а для этого нужны права администратора. Тогда установщик показывает
кнопку **Запуск от имени администратора**: нажми её и подтверди запрос Windows.

## <a name="install-with-the-zip-installbat"></a>Установка из zip-файла (install.bat)

1. Скачай `buckshot-roulette-modmenu-vX.Y.Z.zip` из
   [последнего выпуска](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) и распакуй его.
2. Дважды щёлкни **`install.bat`**. Он сам находит установку Steam, также в других библиотеках
   Steam.
3. Запусти игру и нажми **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat не находит игру

Запусти установщик из PowerShell и укажи папку, в которой лежит `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat пишет «No write access to the game folder»

Щёлкни правой кнопкой по `install.bat` и выбери **Запуск от имени администратора**.

## <a name="what-the-installers-change"></a>Что меняют установщики

Установщик и `install.bat` делают одно и то же:

| Где | Файл | Что это |
|---|---|---|
| Папка игры | `mods\buckshot_modmenu.gd` | Сам мод. |
| Папка игры | `override.cfg` | Говорит игре загрузить мод при запуске. |
| Папка игры | `override.cfg.bak` | Только если у тебя уже был `override.cfg`: твой старый файл, восстанавливается при удалении. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Твои настройки мода, создаются, когда ты меняешь опцию. |

Ни один файл игры не меняется, ничего не скачивается и ничего другого на твоём ПК не трогается. Из соображений безопасности оба
отказываются работать, если папка игры, папка `mods` или один из этих файлов является ссылкой (символьной ссылкой,
точкой соединения или жёсткой ссылкой), и держат папки открытыми во время работы, так что их никогда нельзя перенаправить,
чтобы запись ушла в другое место.

## <a name="update"></a>Обновление

Скачай последний установщик и запусти его: он покажет установленную версию и предложит **Обновить до X.Y.Z**.
Или скачай новый zip-файл и снова запусти `install.bat`. В обоих случаях заменяется только файл мода, а твои
настройки остаются.

## <a name="uninstall"></a>Удаление

Запусти установщик и нажми **Удалить мод**, затем **Да, удалить**. Или дважды щёлкни **`uninstall.bat`** из
zip-файла. Оба удаляют `override.cfg` (только если его записал этот мод), восстанавливают сохранённый
`override.cfg` и удаляют файл мода, твои настройки мода и журнал отладки.

Вручную: закрой игру и удали `override.cfg` и `mods\buckshot_modmenu.gd` в папке игры.

## <a name="manual-installation"></a>Ручная установка

1. В папке игры (там, где лежит `Buckshot Roulette.exe`) создай папку `mods` и скопируй в неё
   `mods/buckshot_modmenu.gd`.
2. Рядом с exe создай файл `override.cfg` (UTF-8 без BOM). Путь должен быть **абсолютным** и использовать
   прямые слэши `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Если у тебя уже есть `override.cfg` от другого мода, добавь строку `BuckshotModMenu=...` в его
раздел `[autoload]`, а не заменяй файл.

Всё ещё не работает? Загляни в [Решение проблем](Troubleshooting-ru) или
[спроси в Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
