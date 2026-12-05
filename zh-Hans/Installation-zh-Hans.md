<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · [Español (España)](Installation-es) · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · **简体中文** · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> 本页面借助 AI 从英文翻译而来，[英文版](Installation)为主版本，如有出入以英文版为准。非常欢迎指正：[如何参与](Translations-zh-Hans#help-with-the-translations)。

> [!IMPORTANT]
> 请始终使用 [最新发布](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest)。为了让历史记录完整，所有旧版本仍保留在 GitHub 上，但它们的安装程序存在已知的安全问题：参见 [旧版本的已知问题](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/zh-Hans/SECURITY.md#known-problems-in-older-versions)。

## <a name="requirements"></a>你需要

- Buckshot Roulette，**Windows 上的 Steam 版**（已在 V2.2.0 上测试）。
- 你自己拥有这款游戏。模组不包含任何游戏文件。

## <a name="install-with-the-setup-easiest"></a>用安装程序安装（最简单）

1. 从 [最新发布](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下载 `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` 并运行。
2. 安装程序会自己找到游戏，即使它在其他 Steam 库中。如果显示“未能自动找到 Buckshot Roulette。”，请点击 **更改...**，然后选择游戏文件夹中的 `Buckshot Roulette.exe`。找到文件夹的方法：在 Steam 中右键点击 Buckshot Roulette → **管理** → **浏览本地文件**。
3. 点击 **安装**。显示“完成！”后，点击 **启动游戏**（或从 Steam 启动）并按 **F1**。安装程序可以直接关闭，不需要一直开着。

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="安装程序已找到游戏，可以安装">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="安装完成后的安装程序：启动游戏并按 F1">
</p>

现在游戏主菜单的左下角、游戏版本后面会显示 `- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)`（带有你安装的模组版本）。

安装程序会以你在游戏中使用的语言打开（如果还没启动过游戏，则用 Windows 的语言）。右上角的地球按钮可以在全部 16 种语言之间切换。

安装程序也可以用键盘操作：**Tab** 在按钮之间移动，**Enter** 执行主要操作，**Esc** 关闭窗口。

### <a name="windows-protected-your-pc"></a>“Windows 已保护你的电脑”

安装程序没有代码签名，所以 Windows SmartScreen 第一次可能会阻止它。请点击 **更多信息**，然后点击 **仍要运行**。你的浏览器也可能会询问是否保留该文件。

要确认文件是真的，请把校验和与 [发布说明](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 中的 SHA256 进行比较：

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

安装程序的源代码是仓库中的 [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)，文本在 [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs) 中。如果你不想运行 exe，请使用下面的 zip。

### <a name="no-write-access-to-the-game-folder"></a>“没有游戏文件夹的写入权限。”

Steam 常常安装在 `C:\Program Files (x86)`，那里需要管理员权限。这时安装程序会显示 **以管理员身份运行** 按钮：点击它，并在 Windows 的确认窗口中同意。

## <a name="install-with-the-zip-installbat"></a>用 zip 安装（install.bat）

1. 从 [最新发布](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) 下载 `buckshot-roulette-modmenu-vX.Y.Z.zip` 并解压。
2. 双击 **`install.bat`**。它会自己找到 Steam 的安装位置，即使游戏在其他 Steam 库中。
3. 启动游戏并按 **F1**。

### <a name="installbat-cant-find-the-game"></a>install.bat 找不到游戏

在 PowerShell 中运行安装脚本，并指定 `Buckshot Roulette.exe` 所在的文件夹：

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat 显示“No write access to the game folder”

右键点击 `install.bat` 并选择 **以管理员身份运行**。

## <a name="what-the-installers-change"></a>安装程序会改动什么

安装程序和 `install.bat` 做的事情完全相同：

| 位置 | 文件 | 说明 |
|---|---|---|
| 游戏文件夹 | `mods\buckshot_modmenu.gd` | 模组本身。 |
| 游戏文件夹 | `override.cfg` | 告诉游戏在启动时加载模组。 |
| 游戏文件夹 | `override.cfg.bak` | 仅当原来已经有 `override.cfg` 时：原始文件，卸载时会恢复。 |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | 模组设置。更改选项时创建。 |

不会改动任何游戏文件，不会下载任何东西，也不会动电脑上的其他东西。为了安全，如果游戏文件夹、`mods` 文件夹或其中某个文件是链接（符号链接、联接或硬链接），两者都会拒绝操作，并且在操作期间保持文件夹打开，因此无法把写入重定向到别处。

## <a name="update"></a>更新

下载并运行最新的安装程序：它会显示已安装的版本，并提供 **更新到 X.Y.Z**。或者下载新的 zip，再次运行 `install.bat`。两种方式都只会替换模组文件，你的设置会保留。

## <a name="uninstall"></a>卸载

运行安装程序，点击 **移除模组**，然后点击 **是，移除**。或者双击 zip 中的 **`uninstall.bat`**。两者都会移除 `override.cfg`（仅当它是本模组写入的），恢复备份的 `override.cfg`，并删除模组文件、模组设置和调试日志。

手动操作：关闭游戏，删除游戏文件夹中的 `override.cfg` 和 `mods\buckshot_modmenu.gd`。

## <a name="manual-installation"></a>手动安装

1. 在游戏文件夹（`Buckshot Roulette.exe` 所在的位置）中创建 `mods` 文件夹，并把 `mods/buckshot_modmenu.gd` 复制进去。
2. 在 exe 旁边创建文件 `override.cfg`（不带 BOM 的 UTF-8）。路径必须是 **绝对路径**，并使用正斜杠 `/`：

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

如果已经有其他模组的 `override.cfg`，不要替换文件，而是把 `BuckshotModMenu=...` 这一行加到它的 `[autoload]` 部分。

还是不行？请查看 [故障排除](Troubleshooting-zh-Hans)，或在 [Q&A 中提问](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a)。
